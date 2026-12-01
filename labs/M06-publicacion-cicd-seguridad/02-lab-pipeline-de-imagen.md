# Lab — Pipeline de imagen

[← Página anterior](01-lab-registro-y-publicacion.md) · [Siguiente página →](03-lab-escaneo-de-vulnerabilidades.md)

En este lab practicas la **integración continua de imágenes**: un workflow de [GitHub Actions](../glosario/06-publicacion-seguridad.md#github-actions) que, en
cada push a tu fork, prueba una API mínima dentro de un contenedor, construye su imagen, la [escanea](../glosario/06-publicacion-seguridad.md#escaneo)
y solo entonces la publica en [GitHub Container Registry](../glosario/06-publicacion-seguridad.md#ghcr) (GHCR) con una [etiqueta](../glosario/01-contenedores.md#etiqueta) por commit. Antes de
subirlo, ejecutas tú los mismos pasos en el Codespace. El ejercicio está en
`ejercicios/M06-02-pipeline-de-imagen/`.

### Objetivo

Comprender qué es la integración continua de una imagen: cómo funciona un [pipeline](../glosario/06-publicacion-seguridad.md#pipeline) que prueba,
construye, escanea y publica, cómo debe ser para que solo llegue al [registro](../glosario/01-contenedores.md#registro) lo que ha pasado
todos los controles, cómo se detecta cuándo se rompe y cómo se mejora.

### Punto de partida

- Codespace del curso abierto **sobre tu fork** (el pipeline se ejecuta en GitHub, en tu repositorio).
- Ejercicio: `ejercicios/M06-02-pipeline-de-imagen/` con la API (`app.py`), sus pruebas
  (`test_app.py`), las dependencias (`requirements.txt`, `requirements-pruebas.txt`) y el `Dockerfile`.
- El workflow ya escrito: `solucion/imagen.yml`. En el lab lo copias a `.github/workflows/`.
- Sin cuentas ni [secretos](../glosario/03-datos-red-configuracion.md#secreto) que crear: GHCR se usa con el token que GitHub da a cada ejecución.
- Puerto: `8062` para probar la imagen en el Codespace.

Entra en la carpeta del ejercicio:

```bash
# Carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M06-02-pipeline-de-imagen
```

Si repites el lab, borra antes lo que dejó la vez anterior:

```bash
# Contenedor e imagen locales de este lab
docker rm -f m06-pipeline
docker rmi m06-saludos:ci
```

### Qué está pasando

En un equipo, la imagen que se despliega no la construye nadie en su portátil: la construye un
**pipeline** a partir de un commit, siempre con los mismos pasos y en una máquina limpia. Así se sabe
qué código lleva cada imagen y se garantiza que no se publica nada sin probar.

| En la realidad | En este laboratorio |
|----------------|---------------------|
| Servidor de CI (GitHub Actions, GitLab CI, Jenkins) | GitHub Actions de tu fork |
| Pruebas del servicio antes de empaquetarlo | `pytest` dentro de un contenedor `python:3.12-slim` |
| Control de seguridad antes de publicar | [Trivy](../glosario/06-publicacion-seguridad.md#trivy) sobre la imagen recién construida |
| Registro de la empresa | GHCR: `ghcr.io/<tu-usuario>/m06-saludos` |
| Credencial del pipeline | `GITHUB_TOKEN`, que caduca al terminar la ejecución |
| Saber qué commit está desplegado | Etiqueta `sha-<commit>` y [etiquetas OCI](../glosario/02-imagenes.md#etiqueta-oci) con la revisión |

Cada paso del pipeline es un comando que también puedes lanzar en tu Codespace. Si algo falla en
GitHub, se reproduce aquí con el mismo comando.

### 1 — Ver qué se prueba

Abre las pruebas:

```bash
# Pruebas de la API
code test_app.py
```

```python
def test_saludo_capitaliza_el_nombre():
    assert saludo("  ana  ") == "Hola, Ana"
```

Hay tres pruebas: la función `saludo` y dos llamadas HTTP con el cliente de pruebas de Flask. El
`Dockerfile` copia solo `app.py`: las pruebas y `pytest` no van en la imagen (están en `.dockerignore`).

### 2 — Ejecutar las pruebas en un contenedor

Las pruebas corren en un contenedor de `python:3.12-slim` con la carpeta montada en **solo lectura**
(`:ro`): no hace falta Python en tu máquina y no quedan ficheros de caché creados por root en tu
carpeta. Es el mismo comando que ejecutará el pipeline:

```bash
# Instala dependencias de pruebas y lanza pytest dentro de un contenedor de un solo uso
docker run --rm -e PYTHONDONTWRITEBYTECODE=1 -v "$PWD:/app:ro" -w /app python:3.12-slim \
  sh -c "pip install -q --no-cache-dir --root-user-action=ignore --disable-pip-version-check -r requirements-pruebas.txt && pytest -q -p no:cacheprovider test_app.py"
```

**Resultado esperado** (los milisegundos cambian):

```text
...                                                                      [100%]
3 passed in 0.13s
```

**Cómo se lee:** cada punto es una prueba que pasa. El contenedor termina con código 0, que es lo que
mira el pipeline para seguir.

### 3 — Construir la imagen

```bash
# Construye la imagen que publicaría el pipeline
docker build -t m06-saludos:ci .
```

**Resultado esperado** (final; antes aparece la instalación de dependencias):

```text
...
#10 exporting to image
#10 exporting layers done
#10 writing image sha256:e9bd2715a6c1d50d91864c7a41df674a9d60d25d4928459284cc88d911edd3f5 done
#10 naming to docker.io/library/m06-saludos:ci done
#10 DONE 0.0s
```

Pruébala en el puerto `8062`:

```bash
# Arranca la API construida
docker run -d --name m06-pipeline -p 8062:8000 m06-saludos:ci
```

```bash
# Llama a la API
curl -s http://localhost:8062/saludo/ana
```

**Resultado esperado:**

```text
{"mensaje":"Hola, Ana"}
```

### 4 — Escanear la imagen como lo hará el pipeline

El pipeline no publica una imagen con [vulnerabilidades](../glosario/06-publicacion-seguridad.md#cve) **críticas que tengan arreglo**. Lanza el
mismo escaneo con Trivy en un contenedor (la caché de su base de datos se guarda en el [volumen](../glosario/03-datos-red-configuracion.md#volumen)
`m06-trivy-cache`; el escaneo lo estudias a fondo en el lab siguiente). La primera vez descarga la
base de datos de vulnerabilidades, unos 140 MB. Los recuentos cambian cada día con esa base de datos:

```bash
# --severity CRITICAL --ignore-unfixed --exit-code 1: falla solo si hay críticas con versión corregida
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v m06-trivy-cache:/root/.cache \
  aquasec/trivy:0.58.1 image --no-progress --severity CRITICAL --ignore-unfixed --exit-code 1 m06-saludos:ci
```

**Resultado esperado** (extracto):

```text
2026-11-30T21:20:55Z	INFO	[vulndb] Need to update DB
2026-11-30T21:20:55Z	INFO	[vulndb] Downloading vulnerability DB...
...
2026-11-30T21:21:05Z	INFO	Detected OS	family="debian" version="13.8"
...

m06-saludos:ci (debian 13.8)
============================
Total: 0 (CRITICAL: 0)
```

**Cómo se lee:** ninguna vulnerabilidad crítica con arreglo disponible, así que el [código de salida](../glosario/05-diagnostico.md#codigo-de-salida)
es 0 y el pipeline seguiría hasta publicar.

### 5 — Crear el workflow

GitHub ejecuta los ficheros YAML que hay en `.github/workflows/` de la raíz del repositorio. Crea la
carpeta:

```bash
# Carpeta de workflows en la raíz de tu fork
mkdir -p /workspaces/docker-desarrolladores-101/.github/workflows
```

Copia el workflow de la solución:

```bash
# El workflow del lab
cp solucion/imagen.yml /workspaces/docker-desarrolladores-101/.github/workflows/imagen.yml
```

Ábrelo:

```bash
# Ábrelo en el editor
code /workspaces/docker-desarrolladores-101/.github/workflows/imagen.yml
```

Estas son sus partes:

```yaml
on:
  push:
    branches: [main]
    paths:
      - "ejercicios/M06-02-pipeline-de-imagen/**"
      - ".github/workflows/imagen.yml"
    tags: ["v*"]
  workflow_dispatch:

permissions:
  contents: read
  packages: write
```

| Parte | Qué hace |
|-------|----------|
| `on.push.branches` + `paths` | Se ejecuta con cada push a `main` que cambie este ejercicio o el propio workflow, no con cualquier commit del curso |
| `on.push.tags` | Una etiqueta de Git `v1.2.3` también lo lanza (para publicar versiones estables) |
| `workflow_dispatch` | Añade el botón **Run workflow** para lanzarlo a mano |
| `permissions` | El `GITHUB_TOKEN` de la ejecución solo puede leer el código y escribir paquetes; nada más |

Los pasos, en orden; si uno falla, los siguientes no se ejecutan:

```yaml
      - name: Pruebas (pytest en contenedor)        # 1. el comando del paso 2
      - name: Construir la imagen                   # 2. docker build -t m06-saludos:ci
      - name: Escanear con Trivy                    # 3. el comando del paso 4
      - name: Calcular etiquetas                    # 4. docker/metadata-action@v5.6.1
      - name: Iniciar sesión en GHCR                # 5. docker/login-action@v3.3.0
      - name: Construir y publicar                  # 6. docker/build-push-action@v6.10.0
```

El paso 4 calcula los nombres de la imagen y sus etiquetas OCI a partir del evento de Git:

```yaml
          images: ${{ env.IMAGEN }}          # ghcr.io/<dueño del repo>/m06-saludos
          flavor: latest=false
          tags: |
            type=sha,prefix=sha-             # sha-1a2b3c4: el commit corto, inmutable
            type=ref,event=branch            # main: se mueve con cada commit de la rama
            type=semver,pattern={{version}}  # 1.0.0, solo con una etiqueta de Git v1.0.0
            type=raw,value=estable,enable=${{ startsWith(github.ref, 'refs/tags/v') }}
```

El paso 5 [inicia sesión](../glosario/06-publicacion-seguridad.md#docker-login) con `${{ secrets.GITHUB_TOKEN }}`, un token que GitHub crea para la ejecución
y que caduca al terminar: no hay contraseña guardada en ningún sitio. Las acciones van con versión
fijada (`@v5.6.1`) para que el pipeline no cambie solo cuando sus autores publiquen otra.

### 6 — Activar Actions en tu fork

GitHub desactiva los workflows en los forks hasta que los activas:

1. Abre tu fork en GitHub (`https://github.com/<tu-usuario>/docker-desarrolladores-101`).
2. Pulsa la pestaña **Actions**.
3. Si aparece el aviso «Workflows aren't being run on this forked repository», pulsa
   **I understand my workflows, go ahead and enable them**.

### 7 — Subir el workflow

Vuelve a la raíz del repositorio:

```bash
# Raíz del fork
cd /workspaces/docker-desarrolladores-101
```

Añade el workflow al índice:

```bash
# Prepara el fichero nuevo
git add .github/workflows/imagen.yml
```

Haz el commit:

```bash
# Commit con el workflow
git commit -m "M06-02: pipeline de imagen"
```

Súbelo:

```bash
# Push a tu fork: lanza el workflow
git push
```

### 8 — Ver la ejecución

1. En tu fork, pestaña **Actions**.
2. En la lista de la izquierda, **Imagen M06-02**. A la derecha aparece una ejecución con el mensaje
   del commit, «M06-02: pipeline de imagen», primero con un círculo amarillo (en curso).
3. Pulsa la ejecución y después el job **imagen**.

**Resultado esperado:** los pasos en orden, cada uno con un ✓ verde al terminar: **Descargar el código
del commit**, **Pruebas (pytest en contenedor)**, **Construir la imagen**, **Escanear con Trivy**,
**Calcular etiquetas**, **Iniciar sesión en GHCR** y **Construir y publicar**. Despliega **Pruebas
(pytest en contenedor)**: verás la misma línea `3 passed` que en el paso 2. Despliega **Calcular
etiquetas**: en su salida aparecen las dos etiquetas, `ghcr.io/<tu-usuario>/m06-saludos:sha-<commit>`
y `ghcr.io/<tu-usuario>/m06-saludos:main`, y las etiquetas OCI (`org.opencontainers.image.revision`
con el commit completo, `org.opencontainers.image.source` con la URL de tu fork…).

### 9 — Ver la imagen publicada

1. En la página principal de tu fork, columna derecha, sección **Packages**: aparece **m06-saludos**
   (también está en tu perfil, pestaña **Packages**).
2. Ábrelo: muestra las etiquetas `main` y `sha-<commit>` sobre la misma versión, y el comando
   `docker pull ghcr.io/<tu-usuario>/m06-saludos:main`.

El paquete queda enlazado a tu fork (por la etiqueta `org.opencontainers.image.source`) y hereda su
visibilidad: como el fork es público, el paquete también, y se descarga sin iniciar sesión. Si en tu
caso sale **privado** (por ejemplo, porque el repositorio es privado), hazlo público en **Package
settings** → **Change visibility** → **Public**. Desde la terminal (cambia `<tu-usuario>` por tu
usuario de GitHub en minúsculas):

```bash
# Descarga la imagen que ha publicado el pipeline
docker pull ghcr.io/<tu-usuario>/m06-saludos:main
```

```bash
# Commit del que salió, leído de la propia imagen
docker inspect --format '{{index .Config.Labels "org.opencontainers.image.revision"}}' ghcr.io/<tu-usuario>/m06-saludos:main
```

**Resultado esperado:** el hash completo del commit «M06-02: pipeline de imagen», el mismo que da
`git rev-parse HEAD`.

### 10 — Romper las pruebas y ver que no se publica

Un compañero «simplifica» la función `saludo` y quita el `.title()`. Vuelve a la carpeta del ejercicio:

```bash
# Carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M06-02-pipeline-de-imagen
```

En `app.py` (`code app.py`) cambia la línea del `return` de `saludo` por:

```python
    return f"Hola, {nombre.strip()}"
```

Antes de subirlo, lanza las pruebas como en el paso 2:

```bash
# Las mismas pruebas que ejecutará el pipeline
docker run --rm -e PYTHONDONTWRITEBYTECODE=1 -v "$PWD:/app:ro" -w /app python:3.12-slim \
  sh -c "pip install -q --no-cache-dir --root-user-action=ignore --disable-pip-version-check -r requirements-pruebas.txt && pytest -q -p no:cacheprovider test_app.py"
```

**Resultado esperado** (extracto):

```text
F.F                                                                      [100%]
=================================== FAILURES ===================================
_______________________ test_saludo_capitaliza_el_nombre _______________________

    def test_saludo_capitaliza_el_nombre():
>       assert saludo("  ana  ") == "Hola, Ana"
E       AssertionError: assert 'Hola, ana' == 'Hola, Ana'
...
=========================== short test summary info ============================
FAILED test_app.py::test_saludo_capitaliza_el_nombre - AssertionError: assert...
FAILED test_app.py::test_saludo_por_http - AssertionError: assert {'mensaje':...
2 failed, 1 passed in 0.15s
```

Súbelo igualmente, para ver qué hace el pipeline:

```bash
# Commit con el error
git commit -am "M06-02: saludo sin mayúscula"
```

```bash
# Push a tu fork
git push
```

**Resultado esperado** en **Actions** → **Imagen M06-02**: la ejecución nueva termina con una ✗ roja.
Dentro del job, **Pruebas (pytest en contenedor)** está en rojo con las mismas líneas `FAILED` de
arriba y `Process completed with exit code 1`; los pasos siguientes aparecen sin ejecutar. En
**Packages** → **m06-saludos** no hay una etiqueta `sha-` nueva y `main` sigue apuntando a la imagen
anterior, la buena.

Deja `app.py` como estaba (`nombre.strip().title()`), haz commit y push, y comprueba que la ejecución
vuelve a verde.

## Comprueba tu entendimiento

**El pipeline decide con el código de salida**
Con el error del paso 10 en `app.py`, lanza las pruebas del paso 2 añadiendo `> /dev/null; echo "código de salida: $?"` al final.
→ `código de salida: 1`. Con `app.py` corregido, `código de salida: 0`. Ese número es lo único que
GitHub Actions mira para marcar el paso en rojo o en verde.

**Las pruebas no viajan en la imagen**
Ejecuta `docker run --rm m06-saludos:ci ls /app`.
→ Solo `app.py` y `requirements.txt`: `.dockerignore` deja fuera `test_app.py` y `requirements-pruebas.txt`.

## Investiga

**¿Qué etiquetas OCI pone el pipeline?** Con la imagen descargada en el paso 9, mira todas:

```bash
# Todas las etiquetas OCI de la imagen publicada
docker inspect --format '{{json .Config.Labels}}' ghcr.io/<tu-usuario>/m06-saludos:main
```

Busca `org.opencontainers.image.source` (la URL de tu fork: así GHCR enlaza el paquete con el
repositorio), `org.opencontainers.image.revision` (el commit) y `org.opencontainers.image.version`
(`main` en un push a la rama). Compáralas con las que pusiste a mano con `--label` en el lab anterior.

**¿Qué hace cada acción?** Cada `uses:` es un repositorio de GitHub en una versión concreta. Abre
`https://github.com/docker/metadata-action/tree/v5.6.1` y busca en su README los tipos de etiqueta
(`type=sha`, `type=ref`, `type=semver`, `type=raw`).

## Experimenta

**¿Se ejecuta el pipeline si cambias otra cosa del repositorio?** Antes de probar, predice qué pasará
en **Actions** si haces un commit que solo cambia un fichero de otro ejercicio.

Añade una línea en blanco al final de `ejercicios/M06-01-registro-y-publicacion/app.py`, haz commit y
push (`git commit -am "Prueba de paths"` y `git push`).

→ No aparece ninguna ejecución nueva de **Imagen M06-02**: el [filtro](../glosario/06-publicacion-seguridad.md#filtro-paths) `paths` solo deja pasar cambios
en `ejercicios/M06-02-pipeline-de-imagen/**` o en el propio workflow. Si quieres lanzarlo sin cambiar
nada, en **Actions** → **Imagen M06-02** → **Run workflow** → **Run workflow** (es `workflow_dispatch`).

## Reto

### 1 — Una versión estable desde una etiqueta de Git

**La situación:** la imagen de `main` es la de desarrollo: cambia con cada commit. Operaciones pide
algo que no se mueva cuando el equipo decida «esta es la buena»: una versión `1.0.0` y un nombre
`estable` que apunte siempre a la última versión publicada.

**Qué haces:** con el pipeline en verde, crea en tu fork una etiqueta de Git `v1.0.0` sobre el commit
actual y súbela. Después, mira en **Packages** → **m06-saludos** qué etiquetas tiene la imagen.

**Pistas:** `git tag` crea una etiqueta en el commit actual y `git push origin <etiqueta>` la sube. El
workflow ya escucha `tags: ["v*"]`; los filtros `paths` no se aplican a las etiquetas.

**Lo que buscas:** una ejecución nueva de **Imagen M06-02** lanzada por `v1.0.0` y, en el paquete,
`1.0.0`, `estable` y `sha-<commit>` sobre la misma versión de la imagen (mismo [digest](../glosario/02-imagenes.md#digest)), junto a la
`main` de antes.

<details>
<summary>Ver solución</summary>

```bash
# Etiqueta de Git en el commit actual
git tag v1.0.0
```

```bash
# Sube solo esa etiqueta
git push origin v1.0.0
```

En **Actions**, la ejecución aparece con el nombre `v1.0.0`. En **Calcular etiquetas**, metadata-action
genera `sha-<commit>` (`type=sha`), `1.0.0` (`type=semver` quita la `v`) y `estable` (`type=raw`, que
solo se activa si la referencia empieza por `refs/tags/v`); `type=ref,event=branch` no genera nada
porque no es un push a una rama. En el paquete, `1.0.0`, `estable` y `sha-<commit>` comparten digest.
Como el commit es el mismo que el último de `main`, el contenido también es el mismo: no se ha
reconstruido nada distinto, solo se le han puesto nombres de versión.

Cuando publiques `v1.1.0`, `estable` se moverá a ella y `1.0.0` seguirá apuntando a esta.

**La regla:** las etiquetas de desarrollo (`main`, `sha-…`) salen de cada commit; las estables salen
de una decisión explícita (una etiqueta de Git) y las genera el mismo pipeline, con las mismas pruebas
y el mismo escaneo, nunca alguien a mano.

</details>

### Cierre del lab

```bash
# Contenedor e imagen locales del lab
docker rm -f m06-pipeline
docker rmi m06-saludos:ci
```

El volumen `m06-trivy-cache` se reutiliza en el lab siguiente; si no vas a hacerlo, bórralo con
`docker volume rm m06-trivy-cache`. Para que el pipeline no se ejecute más, borra
`.github/workflows/imagen.yml`, haz commit y push; el paquete se borra desde **Package settings** →
**Delete this package**.

## Errores frecuentes

| Síntoma | Causa probable | Cómo arreglarlo |
|---------|----------------|-----------------|
| No aparece ninguna ejecución en **Actions** | Actions no está activado en el fork, o el commit no toca la carpeta del ejercicio | Paso 6; o lanza el workflow con **Run workflow** |
| `refusing to allow a GitHub App to create or update workflow` al hacer `git push` | El token del Codespace no tiene permiso para escribir workflows | Crea el fichero desde la web del fork: **Add file** → **Create new file**, nombre `.github/workflows/imagen.yml`, pega el contenido de `solucion/imagen.yml` |
| **Iniciar sesión en GHCR** o **Construir y publicar** falla con `denied: installation not allowed to Create organization package` o `permission_denied: write_package` | Falta `permissions: packages: write`, o el fork tiene los permisos de workflow [en solo lectura](../glosario/03-datos-red-configuracion.md#solo-lectura) | Comprueba `permissions` en el YAML; en el fork, **Settings** → **Actions** → **General** → **Workflow permissions** |
| `ERROR: Could not open requirements file: [Errno 2] No such file or directory: 'requirements-pruebas.txt'` | Has lanzado el comando fuera de la carpeta del ejercicio | Entra en ella (bloque de abajo) |
| `docker pull ghcr.io/…` devuelve `denied` o `unauthorized` | El paquete es privado o el usuario va en mayúsculas | Hazlo público (paso 9) y escribe el usuario en minúsculas |

```bash
# Carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M06-02-pipeline-de-imagen
```

## Conclusiones

### Qué es la integración continua de una imagen

Un proceso automático que, a partir de un commit, ejecuta siempre la misma cadena en una máquina
limpia y solo publica si todos los eslabones terminan con código 0:

```text
commit ─► pruebas ─► build ─► escaneo ─► etiquetas ─► login ─► push a GHCR
            │ ✗        │ ✗       │ ✗
            └──────────┴─────────┴──► se para: no se publica nada
```

### Cómo debe ser

| Requisito | En el lab |
|-----------|-----------|
| Reproducible en local | Las pruebas y el escaneo son los mismos comandos en el Codespace y en Actions |
| Publicar solo lo que pasa los controles | Los pasos de publicación van después de pruebas y escaneo |
| Credenciales de corta duración y mínimo permiso | `GITHUB_TOKEN` con `contents: read` y `packages: write` |
| [Etiqueta inmutable](../glosario/06-publicacion-seguridad.md#etiqueta-inmutable) por commit | `sha-<commit>` y `org.opencontainers.image.revision` |
| Desarrollo y estable separados | `main` en cada push; `1.0.0` y `estable` con una etiqueta `v1.0.0` |
| Dependencias del pipeline fijadas | `@v5.6.1`, `aquasec/trivy:0.58.1`, `python:3.12-slim` |
| Solo se ejecuta cuando toca | Filtro `paths` |

### Dónde se rompe y cómo lo has detectado

| Fallo | Cómo lo has visto | Qué provoca |
|-------|-------------------|-------------|
| Un cambio rompe la regla de negocio | Pruebas en rojo en local y en Actions, `exit code 1` | El pipeline se para y `main` sigue siendo la imagen buena |
| Publicar antes de comprobar | (Evitado por el orden de los pasos) | Una imagen rota o vulnerable en el registro |
| Etiquetas solo móviles (`main`, `latest`) | `main` cambia con cada push | Sin `sha-…` no se sabe qué commit está desplegado |
| Acciones sin versión fijada | (Evitado con `@vX.Y.Z`) | El pipeline cambia sin que nadie toque el YAML |

### Cómo se perfecciona

Fijando las acciones por su hash de commit en lugar de por etiqueta (`uses: docker/login-action@9780b0c…`),
para que nadie pueda mover la versión; separando pruebas, escaneo y publicación en jobs distintos con
`needs:`; añadiendo caché de [capas](../glosario/02-imagenes.md#capa) (`cache-from: type=gha`) para acelerar el build; firmando la imagen
y generando su SBOM (`provenance`, `sbom` en `build-push-action`), y protegiendo las etiquetas `v*`
para que solo ciertas personas puedan crear una versión estable.

### En una frase

> 🔑 Un pipeline de imagen convierte cada commit en una imagen probada, escaneada y con nombre propio,
> y se niega a publicar cuando algo falla: la imagen buena sigue siendo la última que pasó.
