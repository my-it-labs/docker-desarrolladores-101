# Lab — Secretos en el build

[← Página anterior](04-lab-usuario-no-privilegiado.md) · [Siguiente página →](../M07-microservicios-kubernetes/README.md)

En este lab practicas los **[secretos de construcción](../glosario/06-publicacion-seguridad.md#secreto-de-construccion)**: un [Dockerfile](../glosario/02-imagenes.md#dockerfile) que necesita un token para
«descargar dependencias privadas» lo copia, lo usa y lo borra. Recuperas el token de la imagen como
lo haría cualquiera que pueda descargarla, ves la segunda forma típica de filtrarlo (un argumento de
construcción) y lo arreglas con un [secreto de BuildKit](../glosario/06-publicacion-seguridad.md#secreto-de-buildkit), que no deja rastro. El ejercicio está en
`ejercicios/M06-05-secretos-en-el-build/`.

### Objetivo

Comprender qué es un [secreto](../glosario/03-datos-red-configuracion.md#secreto) de construcción: cómo se filtra a una imagen aunque se «borre», cómo
debe pasarse al build para que no quede en ninguna [capa](../glosario/02-imagenes.md#capa), cómo se detecta que una imagen lleva uno y
cómo se mejora el proceso para que no pueda volver a colarse.

### Punto de partida

- Codespace del curso abierto, con una terminal.
- Ejercicio: `ejercicios/M06-05-secretos-en-el-build/` con:
  - `token.txt`: un token **de ejemplo**, sin valor real (`m06-token-de-ejemplo-4f9a2c71`);
  - `Dockerfile`: copia el token, lo usa y lo borra en otro `RUN`;
  - `Dockerfile.arg`: recibe el token como `ARG`.
- No hay puertos: la imagen solo imprime un mensaje.

Entra en la carpeta del ejercicio:

```bash
# Carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M06-05-secretos-en-el-build
```

Si repites el lab, borra antes lo que dejó la vez anterior:

```bash
# Imágenes de este lab
docker rmi -f m06-secretos:copia m06-secretos:arg m06-secretos:secreto m06-secretos:etapas m06-secretos:construccion
```

```bash
# Ficheros extraídos de las imágenes (están en el .gitignore del ejercicio)
rm -rf capas *.tar
```

### Qué está pasando

Muchos builds necesitan una credencial: un token para un repositorio privado de paquetes (PyPI, npm,
Maven), una clave para clonar un repositorio interno, unas credenciales para descargar un modelo. La
credencial hace falta **durante** el build, pero no debe acabar **en** la imagen, porque la imagen se
publica y la descarga mucha gente (y muchos sistemas).

| En la realidad | En este laboratorio |
|----------------|---------------------|
| Token de un repositorio privado de paquetes | `token.txt` |
| Paso del build que descarga lo privado | `RUN test -s … && echo "Descarga privada autorizada …"` |
| Imagen publicada en un [registro](../glosario/01-contenedores.md#registro) | `m06-secretos:copia`, que cualquiera podría descargar |
| Quien la descarga y la [inspecciona](../glosario/05-diagnostico.md#docker-inspect) | Tú, con `docker history` y `docker save` |

Una imagen es una pila de capas, y cada instrucción que cambia ficheros añade una. Borrar un fichero
en una capa posterior no lo quita de la anterior: solo lo oculta.

### 1 — Ver el Dockerfile que «borra» el token

```bash
# Dockerfile del ejercicio
code Dockerfile
```

```dockerfile
# Se copia el token para usarlo durante la construcción…
COPY token.txt /tmp/token.txt
RUN test -s /tmp/token.txt && echo "Descarga privada autorizada con un token de $(wc -c < /tmp/token.txt) bytes"

# …y se borra después, «para que no quede en la imagen»
RUN rm /tmp/token.txt
```

### 2 — Construir la imagen

```bash
# Imagen que copia y luego borra el token
docker build -t m06-secretos:copia .
```

**Resultado esperado** (extracto; los ID cambian):

```text
...
#7 [3/5] COPY token.txt /tmp/token.txt
#7 DONE 0.0s

#8 [4/5] RUN test -s /tmp/token.txt && echo "Descarga privada autorizada con un token de $(wc -c < /tmp/token.txt) bytes"
#8 0.116 Descarga privada autorizada con un token de 30 bytes
#8 DONE 0.1s

#9 [5/5] RUN rm /tmp/token.txt
#9 DONE 0.2s

#10 exporting to image
...
#10 naming to docker.io/library/m06-secretos:copia done
```

### 3 — Comprobar que el token «no está»

```bash
# Contenido de /tmp en un contenedor de la imagen
docker run --rm m06-secretos:copia ls -A /tmp
```

**Resultado esperado** (nada):

```text

```

Desde un contenedor, `/tmp` está vacío. Parece resuelto.

### 4 — Mirar el historial de la imagen

```bash
# Capas de la imagen, de la más nueva a la más antigua
docker history m06-secretos:copia | head -n 6
```

**Resultado esperado** (las fechas cambian):

```text
IMAGE          CREATED              CREATED BY                                      SIZE      COMMENT
ccf4c9729cd1   About a minute ago   CMD ["python" "-c" "print('imagen lista')"]     0B        buildkit.dockerfile.v0
<missing>      About a minute ago   RUN /bin/sh -c rm /tmp/token.txt # buildkit     0B        buildkit.dockerfile.v0
<missing>      About a minute ago   RUN /bin/sh -c test -s /tmp/token.txt && ech…   0B        buildkit.dockerfile.v0
<missing>      About a minute ago   COPY token.txt /tmp/token.txt # buildkit        30B       buildkit.dockerfile.v0
<missing>      10 minutes ago       WORKDIR /app                                    0B        buildkit.dockerfile.v0
```

**Cómo se lee:** la capa del `COPY` pesa **30 B**, exactamente el tamaño del token. El `rm` añade una
capa de 0 B: no resta nada, solo marca el fichero como borrado.

### 5 — Exportar la imagen

`docker save` escribe la imagen completa (todas sus capas) en un fichero tar, igual que la tiene
cualquiera que la haya descargado del registro:

```bash
# Exporta la imagen a un tar
docker save -o m06-secretos-copia.tar m06-secretos:copia
```

Descomprímelo en una carpeta `capas`:

```bash
# Extrae el tar de la imagen
mkdir -p capas && tar -xf m06-secretos-copia.tar -C capas
```

```bash
# Estructura de la imagen exportada
ls capas
```

**Resultado esperado:**

```text
blobs
index.json
manifest.json
oci-layout
repositories
```

**Cómo se lee:** es el formato OCI. Las capas son ficheros tar dentro de `blobs/sha256/`, con su
[digest](../glosario/02-imagenes.md#digest) como nombre; `manifest.json` dice en qué orden se apilan.

### 6 — Buscar la capa del token

Recorre las capas y lista las que contienen un fichero llamado `token.txt`:

```bash
# Muestra cada capa cuyo listado incluye token.txt
for capa in capas/blobs/sha256/*; do tar -tf "$capa" 2>/dev/null | grep -q "token.txt" && echo "$capa"; done
```

**Resultado esperado** (los digests cambian):

```text
capas/blobs/sha256/6230f60cbfaf2e296cf846de808edb437c04e07ff0383cd23d03c13271e1bd69
capas/blobs/sha256/a286d35acf5a8e1f0c02a3bc89ebe3aa4a5704b05891339d63f90bbefbe4ee77
```

Mira qué tiene cada una (usa los nombres que te hayan salido a ti):

```bash
# Contenido de la primera capa
tar -tvf capas/blobs/sha256/6230f60cbfaf2e296cf846de808edb437c04e07ff0383cd23d03c13271e1bd69
```

**Resultado esperado:**

```text
drwxrwxrwt 0/0               0 2026-11-30 22:27 tmp/
-rw-rw-r-- 0/0              30 2026-11-30 22:27 tmp/token.txt
```

```bash
# Contenido de la segunda capa
tar -tvf capas/blobs/sha256/a286d35acf5a8e1f0c02a3bc89ebe3aa4a5704b05891339d63f90bbefbe4ee77
```

**Resultado esperado:**

```text
drwxr-xr-x 0/0               0 2026-11-30 22:27 etc/
drwxrwxrwt 0/0               0 2026-11-30 22:27 tmp/
-rw------- 0/0               0 2026-11-30 22:27 tmp/.wh.token.txt
```

**Cómo se lee:** la primera es la capa del `COPY`, con el token de 30 bytes. La segunda es la del
`rm`: no contiene el token, sino `.wh.token.txt`, un fichero vacío (*[whiteout](../glosario/06-publicacion-seguridad.md#whiteout)*) que le dice a Docker
«al apilar las capas, oculta `token.txt`». El token sigue en la imagen.

### 7 — Recuperar el token

```bash
# -O: escribe el fichero por la salida estándar en lugar de extraerlo
tar -xOf capas/blobs/sha256/6230f60cbfaf2e296cf846de808edb437c04e07ff0383cd23d03c13271e1bd69 tmp/token.txt
```

**Resultado esperado:**

```text
m06-token-de-ejemplo-4f9a2c71
```

Cualquiera con acceso a la imagen tiene el token.

### 8 — La otra forma de filtrarlo: un argumento de construcción

Pasar el token con `--build-arg` parece más limpio: no hay fichero que copiar. Mira `Dockerfile.arg`:

```dockerfile
ARG TOKEN
RUN test -n "$TOKEN" && echo "Descarga privada autorizada con un token de ${#TOKEN} caracteres"
```

Constrúyelo pasándole el contenido de `token.txt` (el `grep` deja solo las líneas que interesan):

```bash
# Token como argumento de construcción
docker build -f Dockerfile.arg --build-arg TOKEN="$(cat token.txt)" -t m06-secretos:arg . 2>&1 | grep -E "WARN|Descarga|naming"
```

**Resultado esperado:**

```text
#1 WARN: SecretsUsedInArgOrEnv: Do not use ARG or ENV instructions for sensitive data (ARG "TOKEN") (line 6)
#6 [3/3] RUN test -n "$TOKEN" && echo "Descarga privada autorizada con un token de ${#TOKEN} caracteres"
#7 naming to docker.io/library/m06-secretos:arg done
```

[BuildKit](../glosario/02-imagenes.md#buildkit) ya avisa por el nombre del argumento. Mira el historial completo:

```bash
# --no-trunc: la instrucción completa de cada capa
docker history --no-trunc --format "{{.CreatedBy}}" m06-secretos:arg | head -n 3
```

**Resultado esperado:**

```text
CMD ["python" "-c" "print('imagen lista')"]
RUN |1 TOKEN=m06-token-de-ejemplo-4f9a2c71 /bin/sh -c test -n "$TOKEN" && echo "Descarga privada autorizada con un token de ${#TOKEN} caracteres" # buildkit
ARG TOKEN=m06-token-de-ejemplo-4f9a2c71
```

**Cómo se lee:** el valor de cada `ARG` usado por un `RUN` queda escrito en los metadatos de la imagen
(`|1 TOKEN=…`). Ni siquiera hace falta extraer capas: basta `docker history`.

### 9 — Pasar el token como secreto de BuildKit

BuildKit puede montar un secreto como fichero **solo durante un `RUN`**, sin copiarlo a ninguna capa
ni guardarlo en los metadatos. Abre el `Dockerfile`:

```bash
# Dockerfile del ejercicio
code Dockerfile
```

Sustituye las líneas del `COPY`, el `RUN test …` y el `RUN rm …` por un solo `RUN` con
`--mount=type=secret`:

```dockerfile
# docker build --secret id=token,src=token.txt …  →  /run/secrets/token, solo en este RUN
RUN --mount=type=secret,id=token,required=true \
    test -s /run/secrets/token && echo "Descarga privada autorizada con un token de $(wc -c < /run/secrets/token) bytes"
```

`id=token` es el nombre del secreto; BuildKit lo monta en `/run/secrets/token`. `required=true` hace
que el build falle si no se lo pasas. El `Dockerfile` completo está en `solucion/Dockerfile`.

Construye pasando el secreto con `--secret` (el fichero se lee de tu disco, no del contexto):

```bash
# --secret id=token,src=token.txt: el secreto «token» es el contenido de token.txt
docker build --secret id=token,src=token.txt -t m06-secretos:secreto .
```

**Resultado esperado** (extracto):

```text
...
#6 [stage-0 3/3] RUN --mount=type=secret,id=token,required=true     test -s /run/secrets/token && echo "Descarga privada autorizada con un token de $(wc -c < /run/secrets/token) bytes"
#6 0.134 Descarga privada autorizada con un token de 30 bytes
#6 DONE 0.1s
...
#7 naming to docker.io/library/m06-secretos:secreto done
```

El build ha usado el token igual que antes.

### 10 — Comprobar que no queda rastro

En el historial:

```bash
# Instrucciones completas de la imagen nueva
docker history --no-trunc --format "{{.CreatedBy}}" m06-secretos:secreto | head -n 3
```

**Resultado esperado:**

```text
CMD ["python" "-c" "print('imagen lista')"]
RUN /bin/sh -c test -s /run/secrets/token && echo "Descarga privada autorizada con un token de $(wc -c < /run/secrets/token) bytes" # buildkit
WORKDIR /app
```

Solo el comando, sin valor. Ahora en las capas. Vacía la carpeta `capas`:

```bash
# Carpeta limpia para la imagen nueva
rm -rf capas && mkdir capas
```

```bash
# Exporta la imagen nueva
docker save -o m06-secretos-secreto.tar m06-secretos:secreto
```

```bash
# Extrae sus capas
tar -xf m06-secretos-secreto.tar -C capas
```

```bash
# Busca una capa con token.txt
for capa in capas/blobs/sha256/*; do tar -tf "$capa" 2>/dev/null | grep -q "token.txt" && echo "$capa"; done; echo "búsqueda terminada"
```

**Resultado esperado:**

```text
búsqueda terminada
```

Y lo definitivo: buscar el **valor** del token en todo lo exportado (capas, configuración, [manifiestos](../glosario/06-publicacion-seguridad.md#manifiesto)):

```bash
# -r: recursivo; --text: busca también dentro de ficheros binarios
grep -r --text "m06-token-de-ejemplo" capas; echo "coincidencias: $?"
```

**Resultado esperado:**

```text
coincidencias: 1
```

**Cómo se lee:** `grep` termina con código 1 cuando no encuentra nada. El token no está en ninguna parte
de la imagen.

## Comprueba tu entendimiento

**El valor está en la imagen vieja**
Extrae `m06-secretos:copia` en otra carpeta con `mkdir capas-copia && docker save m06-secretos:copia | tar -x -C capas-copia`
y busca el valor con `grep -r -l --text "m06-token-de-ejemplo" capas-copia` (`-l`: solo el nombre del fichero).
→ Una línea, `capas-copia/blobs/sha256/6230…`: la capa del `COPY` (el digest será el tuyo). Sin `-l`,
`grep` imprime además el contenido binario de la capa alrededor del token. Borra la carpeta con `rm -rf capas-copia`.

**El secreto no se ve desde el contenedor final**
Ejecuta `docker run --rm m06-secretos:secreto ls /run/secrets`.
→ `ls: cannot access '/run/secrets': No such file or directory`: el montaje solo existe durante el
`RUN` que lo pide.

## Experimenta

**¿Qué pasa si construyes sin pasar el secreto?** El `Dockerfile` dice `required=true`. Antes de
probar, predice si el build fallará.

```bash
# Mismo build, sin --secret
docker build -t m06-secretos:secreto . 2>&1 | grep -E "^#6|naming"
```

```text
#6 [stage-0 3/3] RUN --mount=type=secret,id=token,required=true     test -s /run/secrets/token && echo "Descarga privada autorizada con un token de $(wc -c < /run/secrets/token) bytes"
#6 CACHED
#7 naming to docker.io/library/m06-secretos:secreto done
```

No falla: el paso está en **caché** y BuildKit ni siquiera lo ejecuta. El secreto no forma parte de
la clave de la caché, así que cambiar el token tampoco provoca una reconstrucción. Sin caché:

```bash
# Sin caché y sin --secret
docker build --no-cache -t m06-secretos:secreto . 2>&1 | tail -n 3
```

```text
   9 |     
--------------------
ERROR: failed to build: failed to solve: secret token: not found
```

Ahora sí: sin secreto, el paso no puede ejecutarse. Si rotas un token y necesitas que el build lo use,
reconstruye con `--no-cache` (o cambia algo en esa instrucción).

## Mejora

**Que el token no pueda entrar en el contexto.** Aunque ya no se copie, `token.txt` sigue dentro del
contexto de construcción: un `COPY . .` despistado lo metería en la imagen. Añádelo al
`.dockerignore` (`code .dockerignore`) en una línea nueva:

```text
token.txt
```

Comprueba que el Dockerfile antiguo, el que copiaba el token, ya no puede hacerlo. `git show` saca la
versión original del Dockerfile del último commit y la pasa al build por la entrada estándar:

```bash
# Construye el Dockerfile original (del último commit) con el contexto actual
git show HEAD:./Dockerfile | docker build -f - -t m06-secretos:copia .
```

**Resultado esperado** (extracto):

```text
#7 [3/5] COPY token.txt /tmp/token.txt
#7 ERROR: failed to calculate checksum of ref f5f95e78-d3b0-4fb8-bd2b-d7cfa2ec4649::s3w6ux4ssy60xc2tsd5lymnx1: "/token.txt": not found
...
ERROR: failed to build: failed to solve: failed to compute cache key: failed to calculate checksum of ref f5f95e78-d3b0-4fb8-bd2b-d7cfa2ec4649::s3w6ux4ssy60xc2tsd5lymnx1: "/token.txt": not found
```

Y el build con secreto sigue funcionando, porque `--secret src=token.txt` lee el fichero de tu disco,
no del contexto:

```bash
# Build con secreto y token.txt fuera del contexto
docker build --secret id=token,src=token.txt -t m06-secretos:secreto . 2>&1 | grep -E "Descarga|CACHED|naming|ERROR"
```

```text
#5 CACHED
#6 [stage-0 3/3] RUN --mount=type=secret,id=token,required=true     test -s /run/secrets/token && echo "Descarga privada autorizada con un token de $(wc -c < /run/secrets/token) bytes"
#6 CACHED
#7 naming to docker.io/library/m06-secretos:secreto done
```

## Reto

### 1 — ¿Basta con un build multietapa?

**La situación:** un compañero propone otra solución que ha visto en Internet: usar el token en una
etapa de construcción y copiar a la imagen final solo el resultado. «Como la etapa no se publica, el
token no sale de la máquina».

**Qué haces:** crea un `Dockerfile.etapas` con una etapa `construccion` que copia `token.txt`, lo usa
para generar `/tmp/paquete.txt`, y una etapa final que solo copia `paquete.txt`. Constrúyelo, busca el
token en la imagen final y después construye y examina la etapa `construccion`.

**Pistas:** `FROM … AS construccion`, `COPY --from=construccion`; `docker build --target construccion`
construye solo hasta esa etapa. Para el `COPY token.txt`, quita antes `token.txt` del `.dockerignore`
si lo añadiste en «Mejora».

**Lo que buscas:** saber si el token está en la imagen final (con el `grep -r --text` del paso 10) y
si está en la etapa intermedia.

<details>
<summary>Ver solución</summary>

`Dockerfile.etapas` (también en `solucion/Dockerfile.etapas`):

```dockerfile
# Etapa de construcción: usa el token y prepara lo que la imagen final necesita
FROM python:3.12-slim AS construccion
COPY token.txt /tmp/token.txt
RUN test -s /tmp/token.txt && echo "paquete privado descargado" > /tmp/paquete.txt

# Imagen final: solo se lleva el resultado, no el token
FROM python:3.12-slim
WORKDIR /app
COPY --from=construccion /tmp/paquete.txt .
CMD ["python", "-c", "print('imagen lista')"]
```

```bash
# Imagen final
docker build -f Dockerfile.etapas -t m06-secretos:etapas .
```

```bash
# Exporta y extrae la imagen final en una carpeta vacía
rm -rf capas && mkdir capas && docker save m06-secretos:etapas | tar -x -C capas
```

```bash
# Busca el valor del token
grep -r --text "m06-token-de-ejemplo" capas; echo "coincidencias: $?"
```

```text
coincidencias: 1
```

En la imagen final no está: el compañero tiene razón en eso. Ahora la etapa intermedia:

```bash
# Construye solo hasta la etapa construccion
docker build -f Dockerfile.etapas --target construccion -t m06-secretos:construccion .
```

```bash
# Lee el token de la etapa
docker run --rm m06-secretos:construccion cat /tmp/token.txt
```

```text
m06-token-de-ejemplo-4f9a2c71
```

El token vive en la caché de construcción de cualquier máquina que haya hecho el build (tu Codespace,
el runner del [pipeline](../glosario/06-publicacion-seguridad.md#pipeline)) y en la etapa intermedia, que basta un `--target` para convertir en imagen y,
por error, publicar. [Multietapa](../glosario/02-imagenes.md#build-multietapa) protege la imagen final; el secreto de BuildKit protege también todo
lo demás.

**La regla:** un secreto de construcción se pasa con `RUN --mount=type=secret` y `--secret`, nunca con
`COPY`, `ARG` o `ENV`, ni siquiera en una etapa que «no se publica».

</details>

### Cierre del lab

```bash
# Imágenes del lab
docker rmi -f m06-secretos:copia m06-secretos:arg m06-secretos:secreto m06-secretos:etapas m06-secretos:construccion
```

```bash
# Ficheros extraídos y exportados
rm -rf capas *.tar
```

## Errores frecuentes

| Síntoma | Causa probable | Cómo arreglarlo |
|---------|----------------|-----------------|
| `ERROR: failed to build: failed to solve: secret token: not found` | Construyes sin `--secret id=token,src=token.txt`, o el `id` no coincide con el del Dockerfile | Pasa el secreto con el mismo `id` (bloque de abajo) |
| `"/token.txt": not found` en un `COPY` | `token.txt` está en `.dockerignore` | Es lo que se busca: usa el secreto, no `COPY` |
| El build no usa el token nuevo después de cambiarlo | El paso está en caché y el secreto no cuenta para la caché | `docker build --no-cache --secret …` |
| `tar: This does not look like a tar archive` en el bucle | Algún blob es JSON (manifiesto o configuración), no una capa | Es normal: `2>/dev/null` oculta esos avisos |
| `cat: /run/secrets/token: No such file or directory` en un contenedor | El secreto solo existe durante el `RUN` del build | Si la aplicación necesita una credencial al ejecutarse, pásala al ejecutar (variable o fichero montado), nunca en la imagen |

```bash
# Build con el secreto
docker build --secret id=token,src=token.txt -t m06-secretos:secreto .
```

## Conclusiones

### Qué es un secreto de construcción

Una credencial que el build necesita para producir la imagen pero que la imagen no necesita para
funcionar. Todo lo que se escribe en una capa (`COPY`, un fichero creado en un `RUN`) o en los
metadatos (`ARG`, `ENV`) viaja con la imagen para siempre, aunque una capa posterior lo «borre».

```text
COPY token.txt     → capa 30 B: tmp/token.txt            ◄── se recupera con docker save + tar
RUN rm token.txt   → capa 0 B: tmp/.wh.token.txt (oculta, no borra)
ARG TOKEN          → metadatos: RUN |1 TOKEN=…           ◄── se lee con docker history --no-trunc
RUN --mount=type=secret,id=token → /run/secrets/token solo durante el RUN; ninguna capa, ningún metadato
```

### Cómo debe ser

| Requisito | En el lab |
|-----------|-----------|
| El secreto solo existe mientras se usa | `RUN --mount=type=secret,id=token` |
| Se pasa al build desde fuera | `docker build --secret id=token,src=token.txt` |
| Falla si falta | `required=true` → `secret token: not found` |
| No puede entrar en el contexto | `token.txt` en `.dockerignore` |
| Verificable en la imagen | `docker history --no-trunc` y `grep -r --text` sin coincidencias |

### Dónde se rompe y cómo lo has detectado

| Fallo | Cómo lo has visto | Qué provoca |
|-------|-------------------|-------------|
| `COPY` + `RUN rm` | Capa de 30 B en `docker history`; `tar -xOf` devuelve el token | Token en manos de quien descargue la imagen |
| `ARG` con el token | `RUN |1 TOKEN=m06-token-…` en `docker history --no-trunc` | Lo mismo, sin extraer nada |
| Multietapa con `COPY` del token | `--target construccion` y `cat /tmp/token.txt` | Token en la caché y en una etapa que se puede publicar |
| Caché con secreto rotado | `#6 CACHED` sin `--secret` | Un build que no usa el token nuevo |

### Cómo se perfecciona

En el pipeline, pasando el secreto desde el gestor de secretos del CI (`secrets:` de
`docker/build-push-action`, que lo convierte en `--secret`) en lugar de escribirlo en un fichero; para
clonar repositorios privados, `RUN --mount=type=ssh` con el agente SSH en vez de una clave; usando
tokens de vida corta y de solo lectura; y escaneando las imágenes en busca de secretos
(`trivy image --scanners secret`) como red de seguridad. Si un secreto llega a publicarse, la única
solución es **revocarlo**: borrar la imagen no garantiza que nadie la haya descargado.

### En una frase

> 🔑 Lo que entra en una capa no sale de la imagen: los secretos del build se montan con
> `--mount=type=secret` el tiempo justo y nunca se copian, se pasan como `ARG` ni se «borran» después.
