# Lab — Etiquetas y versiones

[← Página anterior](05-lab-imagen-base.md) · [Siguiente página →](../M03-persistencia-redes-configuracion/README.md)

En este lab practicas la diferencia entre **[etiqueta](../glosario/01-contenedores.md#etiqueta) e identidad** de una imagen con una API mínima en
Python que informa de su versión. Publicas la 1.0.0 con varias etiquetas (`1.0.0`, `1.0`, `1`,
`latest`), construyes la 1.1.0 y ves qué etiquetas se mueven, qué contenedores siguen con la versión
anterior y cómo se reconoce una imagen sin depender de su nombre. Todo en tu Docker local; subirla a
un [registro](../glosario/01-contenedores.md#registro) es parte de M06.

### Objetivo

Comprender qué es una etiqueta de imagen frente al ID y al [digest](../glosario/02-imagenes.md#digest), y cómo se versiona una imagen:
cómo funciona, cómo debe ser, cómo se detectan sus debilidades y cómo se mejora.

### Punto de partida

- Codespace del curso abierto, con una terminal (**Terminal → New Terminal**).
- Ejercicio: [`ejercicios/M02-06-etiquetas-y-versiones/`](../../ejercicios/M02-06-etiquetas-y-versiones/),
  con `app.py` (`VERSION = "1.0.0"`), `requirements.txt`, `.dockerignore` y `Dockerfile`. La solución
  del reto (versión pasada al construir) está en `solucion/`.
- Puertos del lab: `8026` y `8126`.

Si repites el lab, borra primero lo que creó la vez anterior:

```bash
# Borra los contenedores del lab, si existen
docker rm -f m02-06-api m02-06-api-nueva
```

```bash
# Borra todas las etiquetas del repositorio local saludos-m02-06
docker rmi $(docker image ls saludos-m02-06 --format '{{.Repository}}:{{.Tag}}')
```

Si no hay ninguna, `docker rmi` responde `requires at least 1 argument`: no había nada que borrar.

```bash
# Entra en la carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M02-06-etiquetas-y-versiones
```

### Qué está pasando

Una imagen tiene un **ID** (el `sha256` de su configuración, que la identifica en tu Docker) y puede
tener cualquier número de **etiquetas**: nombres legibles `repositorio:etiqueta` que apuntan a un ID.
Una etiqueta no es parte de la imagen: es un puntero que se puede mover a otra imagen en cualquier momento.

Con versionado semántico (`MAYOR.MENOR.PARCHE`), un equipo publica cada versión con varias etiquetas a
la vez, cada una con una promesa distinta:

| Etiqueta | Promesa | Quién la usa |
|----------|---------|--------------|
| `1.0.0` | Esta versión exacta, siempre | Producción, para saber qué hay desplegado |
| `1.0` | El último parche de la 1.0 | Quien acepta correcciones sin cambios de funcionalidad |
| `1` | La última 1.x, compatible con la 1.0 | Quien acepta funcionalidades nuevas compatibles |
| `latest` | Lo último que alguien etiquetó así | Pruebas rápidas; nunca para saber qué se ejecuta |

Cuando la imagen se sube a un registro, este le asigna un **digest**: el `sha256` del manifiesto, la
identidad inmutable que comparten todas las copias de esa imagen en cualquier máquina.

### 1 — Construir la versión 1.0.0

Construyes la imagen con su etiqueta de versión exacta y, además, una **[etiqueta OCI](../glosario/02-imagenes.md#etiqueta-oci)**
(`--label`): un metadato estándar que viaja dentro de la [configuración de la imagen](../glosario/02-imagenes.md#configuracion-de-la-imagen).

```bash
# Construye la 1.0.0 y guarda la versión también como etiqueta OCI
docker build -t saludos-m02-06:1.0.0 --label org.opencontainers.image.version=1.0.0 .
```

**Resultado esperado** (el `sha256` y los tiempos cambian; si no has construido antes estas
dependencias, `pip install` trabaja unos segundos en lugar de salir `CACHED`):

```text
[+] Building 0.1s (10/10) FINISHED                                                   docker:default
 => [internal] load build definition from Dockerfile                                           0.0s
 => => transferring dockerfile: 613B                                                           0.0s
 => [internal] load metadata for docker.io/library/python:3.12-slim                            0.0s
 => [internal] load .dockerignore                                                              0.0s
 => => transferring context: 130B                                                              0.0s
 => [1/5] FROM docker.io/library/python:3.12-slim                                              0.0s
 => [internal] load build context                                                              0.0s
 => => transferring context: 606B                                                              0.0s
 => CACHED [2/5] WORKDIR /app                                                                  0.0s
 => CACHED [3/5] COPY requirements.txt .                                                       0.0s
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt                            0.0s
 => [5/5] COPY app.py .                                                                        0.0s
 => exporting to image                                                                         0.0s
 => => exporting layers                                                                        0.0s
 => => writing image sha256:cda7f27be798dc0f40f7a943afeeba5c04070859c36e4b4dbecd97a81eb52679   0.0s
 => => naming to docker.io/library/saludos-m02-06:1.0.0                                        0.0s
```

**Cómo se lee:** `writing image sha256:cda7…` es el ID; `naming to …saludos-m02-06:1.0.0`, la etiqueta
que apunta a él. El [nombre completo](../glosario/06-publicacion-seguridad.md#nombre-completo) es `docker.io/library/saludos-m02-06`: sin registro delante, Docker
supone [Docker Hub](../glosario/06-publicacion-seguridad.md#docker-hub), aunque la imagen no ha salido de tu Codespace.

### 2 — Añadir las etiquetas de la versión

`docker tag` crea un nombre nuevo para una imagen que ya existe. No copia nada.

```bash
# Etiqueta la 1.0.0 también como 1.0
docker tag saludos-m02-06:1.0.0 saludos-m02-06:1.0
```

```bash
# Etiqueta la 1.0.0 también como 1
docker tag saludos-m02-06:1.0.0 saludos-m02-06:1
```

```bash
# Etiqueta la 1.0.0 también como latest
docker tag saludos-m02-06:1.0.0 saludos-m02-06:latest
```

```bash
# Lista todas las etiquetas del repositorio
docker image ls saludos-m02-06
```

**Resultado esperado** (el ID y las fechas cambian):

```text
REPOSITORY       TAG       IMAGE ID       CREATED                  SIZE
saludos-m02-06   1         cda7f27be798   Less than a second ago   134MB
saludos-m02-06   1.0       cda7f27be798   Less than a second ago   134MB
saludos-m02-06   1.0.0     cda7f27be798   Less than a second ago   134MB
saludos-m02-06   latest    cda7f27be798   Less than a second ago   134MB
```

**Cómo se lee:** cuatro filas, **un solo ID**. Es una imagen con cuatro nombres; los 134 MB no se
cuadruplican (la columna repite el tamaño de la misma imagen).

### 3 — Arrancar «la última»

Arrancas la API sin indicar etiqueta, como hace mucha gente.

```bash
# Arranca la API sin etiqueta: Docker usa latest
docker run -d --name m02-06-api -p 8026:8000 saludos-m02-06
```

```bash
# Pregunta a la API qué versión es
curl -s localhost:8026/
```

**Resultado esperado:**

```text
{"servicio":"saludos","version":"1.0.0"}
```

**Cómo se lee:** sin etiqueta, Docker añade `:latest`. Hoy `latest` apunta a la 1.0.0.

### 4 — Publicar la versión 1.1.0

Sacas una versión nueva compatible. En `app.py` cambia `VERSION = "1.0.0"` por `VERSION = "1.1.0"` y guarda:

```bash
# Abre el código de la API
code app.py
```

```python
VERSION = "1.1.0"
```

Construyes la 1.1.0 dándole a la vez sus cuatro etiquetas (`-t` se puede repetir):

```bash
# Construye la 1.1.0 con todas sus etiquetas y la etiqueta OCI
docker build -t saludos-m02-06:1.1.0 -t saludos-m02-06:1.1 -t saludos-m02-06:1 -t saludos-m02-06:latest --label org.opencontainers.image.version=1.1.0 .
```

**Resultado esperado:**

```text
[+] Building 0.1s (10/10) FINISHED                                                   docker:default
 => [internal] load build definition from Dockerfile                                           0.0s
 => => transferring dockerfile: 613B                                                           0.0s
 => [internal] load metadata for docker.io/library/python:3.12-slim                            0.0s
 => [internal] load .dockerignore                                                              0.0s
 => => transferring context: 130B                                                              0.0s
 => [1/5] FROM docker.io/library/python:3.12-slim                                              0.0s
 => [internal] load build context                                                              0.0s
 => => transferring context: 566B                                                              0.0s
 => CACHED [2/5] WORKDIR /app                                                                  0.0s
 => CACHED [3/5] COPY requirements.txt .                                                       0.0s
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt                            0.0s
 => [5/5] COPY app.py .                                                                        0.0s
 => exporting to image                                                                         0.0s
 => => exporting layers                                                                        0.0s
 => => writing image sha256:231a4cc066a9d36e57b7f1a2b8d94ce0812cb01a5dadb3735dfc8d1ce6bb62f8   0.0s
 => => naming to docker.io/library/saludos-m02-06:1.1.0                                        0.0s
 => => naming to docker.io/library/saludos-m02-06:1.1                                          0.0s
 => => naming to docker.io/library/saludos-m02-06:1                                            0.0s
 => => naming to docker.io/library/saludos-m02-06:latest                                       0.0s
```

### 5 — Ver qué etiquetas se han movido

```bash
# Lista todas las etiquetas del repositorio
docker image ls saludos-m02-06
```

**Resultado esperado:**

```text
REPOSITORY       TAG       IMAGE ID       CREATED                  SIZE
saludos-m02-06   1         231a4cc066a9   Less than a second ago   134MB
saludos-m02-06   1.1       231a4cc066a9   Less than a second ago   134MB
saludos-m02-06   1.1.0     231a4cc066a9   Less than a second ago   134MB
saludos-m02-06   latest    231a4cc066a9   Less than a second ago   134MB
saludos-m02-06   1.0       cda7f27be798   3 seconds ago            134MB
saludos-m02-06   1.0.0     cda7f27be798   3 seconds ago            134MB
```

**Cómo se lee:**

| Etiqueta | Antes | Ahora | ¿Se ha movido? |
|----------|-------|-------|----------------|
| `1.0.0` | `cda7…` | `cda7…` | No: una versión exacta no se mueve |
| `1.0` | `cda7…` | `cda7…` | No: la 1.1.0 no es un parche de la 1.0 |
| `1` | `cda7…` | `231a…` | Sí: la 1.1.0 es la última 1.x |
| `latest` | `cda7…` | `231a…` | Sí |

### 6 — El contenedor que ya estaba en marcha

Preguntas otra vez a la API que arrancaste en el paso 3 «con `latest`».

```bash
# Pregunta la versión al contenedor arrancado antes
curl -s localhost:8026/
```

**Resultado esperado:**

```text
{"servicio":"saludos","version":"1.0.0"}
```

```bash
# Mira con qué imagen corre ese contenedor
docker ps --filter name=m02-06-api
```

**Resultado esperado** (el ID del contenedor y los tiempos cambian):

```text
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                                         NAMES
42b40582e334   cda7f27be798   "gunicorn --bind 0.0…"   3 seconds ago   Up 2 seconds   0.0.0.0:8026->8000/tcp, [::]:8026->8000/tcp   m02-06-api
```

**Cómo se lee:** un contenedor se crea a partir de un **ID**, no de una etiqueta. Al mover `latest`,
`docker ps` ya no puede mostrar `saludos-m02-06` para este contenedor y enseña el ID `cda7f27be798`:
sigue con la 1.0.0 hasta que se recree.

### 7 — Un contenedor nuevo con `latest`

Arrancas un segundo contenedor igual que el primero, en el otro puerto del lab.

```bash
# Arranca otro contenedor sin etiqueta, ahora que latest se ha movido
docker run -d --name m02-06-api-nueva -p 8126:8000 saludos-m02-06
```

```bash
# Pregunta la versión al contenedor nuevo
curl -s localhost:8126/
```

**Resultado esperado:**

```text
{"servicio":"saludos","version":"1.1.0"}
```

```bash
# Compara los dos contenedores
docker ps --filter name=m02-06
```

**Resultado esperado:**

```text
CONTAINER ID   IMAGE            COMMAND                  CREATED         STATUS         PORTS                                         NAMES
1d9be6bf7d5e   saludos-m02-06   "gunicorn --bind 0.0…"   2 seconds ago   Up 2 seconds   0.0.0.0:8126->8000/tcp, [::]:8126->8000/tcp   m02-06-api-nueva
42b40582e334   cda7f27be798     "gunicorn --bind 0.0…"   5 seconds ago   Up 4 seconds   0.0.0.0:8026->8000/tcp, [::]:8026->8000/tcp   m02-06-api
```

**Cómo se lee:** el mismo `docker run … saludos-m02-06` ha dado dos versiones distintas según cuándo se
lanzó. Es lo que pasa con dos servidores desplegados con `latest` en días diferentes. La identidad real de cada uno:

```bash
# Muestra con qué nombre se pidió cada contenedor y qué imagen tiene de verdad
docker inspect --format '{{.Name}} {{.Config.Image}} -> {{.Image}}' m02-06-api m02-06-api-nueva
```

**Resultado esperado:**

```text
/m02-06-api saludos-m02-06 -> sha256:cda7f27be798dc0f40f7a943afeeba5c04070859c36e4b4dbecd97a81eb52679
/m02-06-api-nueva saludos-m02-06 -> sha256:231a4cc066a9d36e57b7f1a2b8d94ce0812cb01a5dadb3735dfc8d1ce6bb62f8
```

Los dos se pidieron con el mismo nombre (`.Config.Image`); cada uno tiene una imagen distinta (`.Image`).

### 8 — ID de imagen frente a digest de registro

Miras los digests de tu repositorio local.

```bash
# Lista las imágenes del repositorio con la columna de digest
docker image ls --digests saludos-m02-06
```

**Resultado esperado:**

```text
REPOSITORY       TAG       DIGEST    IMAGE ID       CREATED          SIZE
saludos-m02-06   1         <none>    231a4cc066a9   11 seconds ago   134MB
saludos-m02-06   1.1       <none>    231a4cc066a9   11 seconds ago   134MB
saludos-m02-06   1.1.0     <none>    231a4cc066a9   11 seconds ago   134MB
saludos-m02-06   latest    <none>    231a4cc066a9   11 seconds ago   134MB
saludos-m02-06   1.0       <none>    cda7f27be798   14 seconds ago   134MB
saludos-m02-06   1.0.0     <none>    cda7f27be798   14 seconds ago   134MB
```

Y los de las imágenes de Python que vienen de Docker Hub:

```bash
# Lista las imágenes de python con la columna de digest
docker image ls --digests python
```

**Resultado esperado** (depende de qué imágenes de Python tengas; los digests cambian con cada publicación):

```text
REPOSITORY   TAG                 DIGEST                                                                    IMAGE ID       CREATED         SIZE
...
python       3.12-slim           sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016   d497f3e5689c   6 days ago      119MB
...
```

(Solo se muestra la línea de `3.12-slim`; se omiten las de otras imágenes de Python que puedas tener.) Lo mismo, con `inspect`:

```bash
# Compara ID y digests de registro de tu imagen
docker image inspect --format '{{.Id}} {{.RepoDigests}}' saludos-m02-06:1.1.0
```

**Resultado esperado:**

```text
sha256:231a4cc066a9d36e57b7f1a2b8d94ce0812cb01a5dadb3735dfc8d1ce6bb62f8 []
```

```bash
# Compara ID y digests de registro de la imagen base
docker image inspect --format '{{.Id}} {{.RepoDigests}}' python:3.12-slim
```

**Resultado esperado:**

```text
sha256:d497f3e5689c500c07dd6c13dee73cd21ed4da604e09ecd99059843c09ab8cd6 [python@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016]
```

**Cómo se lee:**

| | [ID de imagen](../glosario/02-imagenes.md#id-de-imagen) | Digest de registro |
|--|--------------|--------------------|
| Qué es | `sha256` de la configuración de la imagen en tu Docker | `sha256` del manifiesto en el registro |
| Cuándo existe | Al construir o descargar | Al subir a un registro o descargar de él |
| Tu `saludos-m02-06` | `231a4cc0…` | No tiene (`<none>`, `[]`): nunca ha estado en un registro |
| `python:3.12-slim` | `d497f3e5…` | `python@sha256:5b5fe805…` |
| Para qué | Distinguir imágenes en una máquina | Pedir exactamente la misma imagen desde cualquier máquina (`imagen@sha256:…`) |

Cuando en M06 subas la imagen a un registro, recibirá su digest.

### 9 — La versión dentro de la imagen

La etiqueta OCI viaja dentro de la configuración: no depende del nombre con el que se pida la imagen.

```bash
# Muestra las etiquetas OCI de la imagen a la que apunta latest
docker image inspect --format '{{json .Config.Labels}}' saludos-m02-06:latest
```

**Resultado esperado:**

```text
{"org.opencontainers.image.version":"1.1.0"}
```

```bash
# Pregunta solo por la versión de la imagen a la que apunta 1
docker image inspect --format '{{index .Config.Labels "org.opencontainers.image.version"}}' saludos-m02-06:1
```

**Resultado esperado:**

```text
1.1.0
```

**Cómo se lee:** pidas la imagen como `latest`, `1` o por su ID, la etiqueta OCI dice qué versión es.
`org.opencontainers.image.*` es un conjunto de nombres estándar (`version`, `revision`, `source`,
`created`…) que entienden los registros y las herramientas de [escaneo](../glosario/06-publicacion-seguridad.md#escaneo).

## Comprueba tu entendimiento

**Buscar por versión, no por nombre**
Ejecuta `docker image ls --filter 'label=org.opencontainers.image.version=1.1.0' --filter 'reference=saludos-m02-06'`.
→ Las cuatro etiquetas de la 1.1.0 (`1`, `1.1`, `1.1.0`, `latest`), todas con el ID `231a4cc066a9`.

## Experimenta

**Antes de ejecutar, predice:** si borras la etiqueta `1.0`, ¿se borra la imagen de la 1.0.0? ¿Y si
después borras `1.0.0`?

Primero quitas el contenedor que usa esa imagen:

```bash
# Borra el contenedor que usa la 1.0.0
docker rm -f m02-06-api
```

```bash
# Borra la etiqueta 1.0
docker rmi saludos-m02-06:1.0
```

```text
Untagged: saludos-m02-06:1.0
```

```bash
# Borra la etiqueta 1.0.0
docker rmi saludos-m02-06:1.0.0
```

```text
Untagged: saludos-m02-06:1.0.0
Deleted: sha256:cda7f27be798dc0f40f7a943afeeba5c04070859c36e4b4dbecd97a81eb52679
```

**Qué ha pasado:** `docker rmi` con una etiqueta **quita el nombre** (`Untagged`). La imagen solo se
borra (`Deleted`) cuando se queda sin etiquetas. Por eso has borrado antes el contenedor: Docker no
deja quitar la última etiqueta de una imagen que usa un contenedor (ver «Errores frecuentes»).

## Reto

### 1 — La versión, escrita una sola vez

**La situación:** en este lab la versión se escribe en tres sitios: `app.py`, el `-t` y el `--label`.
Un compañero publicó una imagen `1.2.0` con `VERSION = "1.1.0"` en el código porque se le olvidó
cambiarlo, y la API dice una versión que no es la suya.

**Qué haces:** cambia el [Dockerfile](../glosario/02-imagenes.md#dockerfile) y `app.py` para que la versión entre **una sola vez**, al construir,
con `--build-arg VERSION=1.2.0`, y llegue a la etiqueta OCI y a la respuesta de la API. Construye
`saludos-m02-06:1.2.0`, arráncala en el 8026 (borra antes lo que haya en ese puerto) y comprueba las dos cosas.

**Pistas:** `ARG VERSION` declara el parámetro; `LABEL clave="${VERSION}"` y `ENV NOMBRE="${VERSION}"`
lo usan; en Python, `os.environ.get("NOMBRE", "valor por defecto")` lee una [variable de entorno](../glosario/01-contenedores.md#variable-de-entorno). Piensa
dónde poner el `ARG` para no invalidar la [caché](../glosario/02-imagenes.md#cache-de-construccion) de `pip install` (lab 03).

**Lo que buscas:** `curl -s localhost:8026/` responde `"version":"1.2.0"` y `.Config.Labels` dice `1.2.0`, habiendo escrito `1.2.0` solo en el comando.

<details>
<summary>Ver solución</summary>

`app.py` lee la versión del entorno:

```python
"""API mínima «saludos» que informa de su versión."""
import os

from flask import Flask, jsonify

# La versión llega desde la imagen (ENV APP_VERSION, que se fija al construir con --build-arg VERSION=...)
VERSION = os.environ.get("APP_VERSION", "desarrollo")

app = Flask(__name__)


@app.get("/")
def inicio():
    # Ruta raíz: identifica el servicio y la versión que está corriendo
    return jsonify(servicio="saludos", version=VERSION)


@app.get("/saludo/<nombre>")
def saludo(nombre):
    # Saluda al nombre que llega en la URL
    return jsonify(mensaje=f"Hola, {nombre}")
```

El Dockerfile recibe la versión al final, después de las [capas](../glosario/02-imagenes.md#capa) caras:

```dockerfile
# API «saludos» con la versión como dato de construcción: se escribe una sola vez
# Construir: docker build --build-arg VERSION=1.2.0 -t saludos-m02-06:1.2.0 .
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

# La versión entra aquí, al final, para no invalidar la caché de las capas de arriba
ARG VERSION=desarrollo
# Etiqueta OCI estándar: la ven docker inspect y los registros
LABEL org.opencontainers.image.title="saludos" \
      org.opencontainers.image.version="${VERSION}"
# Variable de entorno: la lee la aplicación en tiempo de ejecución
ENV APP_VERSION="${VERSION}"

EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

```bash
# Construye la 1.2.0 escribiendo la versión una sola vez
docker build --build-arg VERSION=1.2.0 -t saludos-m02-06:1.2.0 .
```

```text
[+] Building 0.1s (10/10) FINISHED                                                   docker:default
...
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt                            0.0s
 => [5/5] COPY app.py .                                                                        0.0s
...
 => => naming to docker.io/library/saludos-m02-06:1.2.0                                        0.0s
```

```bash
# Arranca la 1.2.0 en el 8026
docker rm -f m02-06-api
docker run -d --name m02-06-api -p 8026:8000 saludos-m02-06:1.2.0
```

```bash
# Pregunta la versión
curl -s localhost:8026/
```

```text
{"servicio":"saludos","version":"1.2.0"}
```

```bash
# Comprueba las etiquetas OCI
docker image inspect --format '{{json .Config.Labels}}' saludos-m02-06:1.2.0
```

```text
{"org.opencontainers.image.title":"saludos","org.opencontainers.image.version":"1.2.0"}
```

Sin `--build-arg`, la imagen dice `desarrollo`: se ve enseguida que no es una versión publicada. La
solución completa está en `solucion/`. En un [pipeline](../glosario/06-publicacion-seguridad.md#pipeline) (M06), ese valor saldrá de la etiqueta de Git, y
`org.opencontainers.image.revision` llevará el commit exacto.

**La regla:** la versión es un dato del build, no del código: se escribe una vez, al construir, y de
ahí llega a la etiqueta, a los metadatos y a la aplicación.

</details>

## Errores frecuentes

| Síntoma | Causa probable | Cómo arreglarlo |
|---------|----------------|-----------------|
| `Error response from daemon: conflict: unable to remove repository reference "saludos-m02-06:latest" (must force) - container … is using its referenced image …` | Es la última etiqueta de una imagen que usa un contenedor | Borra antes el contenedor (`docker rm -f m02-06-api m02-06-api-nueva`) |
| `docker run saludos-m02-06` arranca una versión que no esperabas | Sin etiqueta se usa `latest`, que apunta a lo último que alguien etiquetó así | Arranca siempre con la versión exacta: `saludos-m02-06:1.1.0` |
| `docker ps` muestra un ID en la columna `IMAGE` en lugar del nombre | La etiqueta con la que se creó el contenedor apunta ya a otra imagen | Es informativo: el contenedor sigue con la imagen antigua hasta que lo recrees |
| `--digests` muestra `<none>` en tus imágenes | Nunca han estado en un registro | Es lo esperado; el digest aparece al subirla (M06) |
| La API dice una versión y la etiqueta, otra | La versión está escrita en varios sitios | Pásala una sola vez con `--build-arg` (reto) |

### Cierre

Para dejar el Codespace limpio:

```bash
# Borra los contenedores de este lab
docker rm -f m02-06-api m02-06-api-nueva
```

```bash
# Borra todas las etiquetas del repositorio local saludos-m02-06
docker rmi $(docker image ls saludos-m02-06 --format '{{.Repository}}:{{.Tag}}')
```

## Conclusiones

### Qué son la etiqueta, el ID y el digest

La **etiqueta** es un nombre que apunta a una imagen y se puede mover; el **ID** identifica la imagen
dentro de un Docker; el **digest** la identifica en un registro y en cualquier máquina que la
descargue. En este lab, `latest` y `1` pasaron de `cda7…` a `231a…` al publicar la 1.1.0, mientras el
contenedor arrancado antes seguía en `cda7…`.

### Cómo debe ser

| Requisito | En el lab |
|-----------|-----------|
| Cada versión con su etiqueta exacta e inmutable | `1.0.0`, `1.1.0` |
| Etiquetas de rama que se mueven a propósito | `1.1`, `1`, `latest` |
| Desplegar por versión exacta (o por digest), nunca por `latest` | `docker run … saludos-m02-06:1.1.0` |
| Metadatos estándar dentro de la imagen | `org.opencontainers.image.version` |
| La versión, escrita una vez | `--build-arg VERSION=…` → `LABEL` y `ENV` |

### Dónde se rompe y cómo lo has detectado

| Fallo | Cómo lo has visto | Qué provoca |
|-------|-------------------|-------------|
| Desplegar con `latest` | Dos contenedores del mismo `docker run`, versiones 1.0.0 y 1.1.0 | No saber qué se ejecuta en cada sitio |
| Confiar en el nombre del contenedor | `docker ps` enseña `cda7f27be798`; `.Config.Image` dice `saludos-m02-06` en los dos | Diagnósticos equivocados |
| Versión escrita en varios sitios | Reto: el código dice una versión y la etiqueta, otra | Imágenes que mienten sobre lo que son |

### Cómo se perfecciona

Subiendo cada imagen a un registro y desplegando por digest (M06), generando las etiquetas desde el
pipeline a partir de la etiqueta de Git, añadiendo `org.opencontainers.image.revision` con el commit y
`source` con el repositorio, y configurando el registro para que las etiquetas de versión exacta no
se puedan sobrescribir.

### En una frase

> 🔑 Una etiqueta es un puntero que se mueve; para saber qué se ejecuta, mira el ID o el digest y la
> versión que la propia imagen lleva dentro.
