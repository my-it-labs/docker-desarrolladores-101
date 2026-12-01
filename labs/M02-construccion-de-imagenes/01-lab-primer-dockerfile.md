# Lab — Contenerizar una API

[← Página anterior](00-anatomia-de-un-dockerfile.md) · [Siguiente página →](02-lab-contexto-y-dockerignore.md)

En este lab practicas las **instrucciones de un [Dockerfile](../glosario/02-imagenes.md#dockerfile)** escribiendo, desde cero, el de una API
mínima en Python (Flask + gunicorn) con dos rutas: `/` y `/saludo/<nombre>`. La construyes, la
arrancas, la llamas con `curl` y compruebas que la imagen, y no el contenedor, es lo que guarda tu aplicación.

### Objetivo

Comprender qué hace cada instrucción de un Dockerfile (`FROM`, `WORKDIR`, `COPY`, `RUN`, `EXPOSE`,
`CMD`): cómo funciona, cómo debe ser, cómo se detectan sus debilidades y cómo se mejora.

### Punto de partida

- Codespace del curso abierto, con una terminal (**Terminal → New Terminal**).
- Ejercicio: [`ejercicios/M02-01-primer-dockerfile/`](../../ejercicios/M02-01-primer-dockerfile/), con
  `app.py` y `requirements.txt`. **No hay Dockerfile**: lo escribes tú. La versión terminada está en `solucion/`.
- Puerto del lab: `8021`.

Si repites el lab, borra primero lo que creó la vez anterior:

```bash
# Borra el contenedor y la imagen de este lab, si existen
docker rm -f m02-01-api
docker rmi saludos:m02-01
```

```bash
# Entra en la carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M02-01-primer-dockerfile
```

### Qué está pasando

Para que una API funcione en otra máquina hacen falta tres cosas: el intérprete (Python 3.12), las
dependencias (Flask y gunicorn, en versiones concretas) y el código. Sin Docker, cada persona del
equipo los instala a mano y cada servidor acaba un poco distinto («en mi máquina funciona»). El
Dockerfile es la **receta escrita** de ese montaje: cualquiera que lo construya obtiene la misma imagen.

| Pieza | En un proyecto real | En este lab |
|-------|---------------------|-------------|
| Intérprete y sistema | La versión de Python del servidor | [Imagen base](../glosario/02-imagenes.md#imagen-base) `python:3.12-slim` |
| Dependencias | Lo que instala `pip` en el servidor | `requirements.txt` → `RUN pip install` |
| Código | El repositorio desplegado | `app.py` → `COPY` |
| Servidor HTTP | gunicorn, uwsgi… | gunicorn en el puerto 8000 del contenedor |
| Acceso desde fuera | Balanceador, proxy | `-p 8021:8000` en tu Codespace |

### 1 — Mirar lo que vas a empaquetar

Antes de escribir la receta, mira los ingredientes. Abre la API en el editor:

```bash
# Abre el código de la API
code app.py
```

```python
"""API mínima «saludos»: dos rutas que devuelven JSON."""
from flask import Flask, jsonify

app = Flask(__name__)


@app.get("/")
def inicio():
    # Ruta raíz: identifica el servicio
    return jsonify(servicio="saludos", estado="ok")


@app.get("/saludo/<nombre>")
def saludo(nombre):
    # Saluda al nombre que llega en la URL
    return jsonify(mensaje=f"Hola, {nombre}")
```

Y sus dependencias, con versión fijada:

```bash
# Muestra las dependencias de la API
cat requirements.txt
```

**Resultado esperado:**

```text
flask==3.1.0
gunicorn==23.0.0
```

**Cómo se lee:** el objeto que arranca la API se llama `app` y está en `app.py`; por eso gunicorn la
encontrará como `app:app` (módulo `app`, objeto `app`).

### 2 — Escribir el Dockerfile

Escribes la receta. Cada bloque comentado es una decisión: de qué imagen partir, dónde trabajar,
qué instalar y qué ejecutar. Crea el fichero `Dockerfile` en la carpeta del ejercicio:

```bash
# Crea y abre el Dockerfile
code Dockerfile
```

Pega este contenido y guarda:

```dockerfile
# Imagen base: Python 3.12 sobre Debian reducido
FROM python:3.12-slim

# Carpeta de trabajo dentro de la imagen; las rutas relativas parten de aquí
WORKDIR /app

# Primero solo la lista de dependencias, para instalarlas en su propia capa
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Después el código de la aplicación
COPY app.py .

# Documenta el puerto en el que escucha la API (no lo publica)
EXPOSE 8000

# Proceso principal del contenedor, en forma exec (sin shell intermedio)
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

| Instrucción | Cuándo actúa | Qué hace aquí |
|-------------|--------------|---------------|
| `FROM` | Al construir | Parte de Python 3.12 ya instalado |
| `WORKDIR /app` | Al construir y al arrancar | Crea `/app` y la deja como carpeta actual |
| `COPY requirements.txt .` | Al construir | Copia el fichero a `/app/requirements.txt` (`.` es la carpeta de trabajo) |
| `RUN pip install …` | Al construir | Ejecuta un comando y guarda el resultado como [capa](../glosario/02-imagenes.md#capa); `--no-cache-dir` evita guardar la caché de descargas de pip |
| `COPY app.py .` | Al construir | Copia el código |
| `EXPOSE 8000` | Nunca ejecuta nada | Deja escrito en la imagen que la app escucha en 8000 |
| `CMD [...]` | Al arrancar el contenedor | Lanza gunicorn escuchando en todas las interfaces (`0.0.0.0`) del contenedor |

> [!NOTE]
> `RUN` se ejecuta **al construir** y su resultado queda en la imagen; `CMD` se ejecuta **cada vez
> que arranca** un contenedor. Instalar dependencias en `CMD` las reinstalaría en cada arranque.

### 3 — Construir la imagen

Conviertes la receta en una imagen con nombre `saludos` y [etiqueta](../glosario/01-contenedores.md#etiqueta) `m02-01`. El punto final es la
carpeta que se envía al [motor](../glosario/01-contenedores.md#motor) para construir (el [contexto](../glosario/02-imagenes.md#contexto-de-construccion)).

```bash
# Construye la imagen a partir del Dockerfile de esta carpeta
docker build -t saludos:m02-01 .
```

**Resultado esperado** (los tiempos y el `sha256` cambian; si es la primera vez que usas
`python:3.12-slim` verás además las líneas de descarga de sus capas, y si ya construiste antes una
imagen con los mismos pasos, alguno saldrá como `CACHED`):

```text
[+] Building 2.8s (10/10) FINISHED                                                   docker:default
 => [internal] load build definition from Dockerfile                                           0.0s
 => => transferring dockerfile: 613B                                                           0.0s
 => [internal] load metadata for docker.io/library/python:3.12-slim                            0.0s
 => [internal] load .dockerignore                                                              0.0s
 => => transferring context: 2B                                                                0.0s
 => [1/5] FROM docker.io/library/python:3.12-slim                                              0.0s
 => CACHED [2/5] WORKDIR /app                                                                  0.0s
 => [internal] load build context                                                              0.0s
 => => transferring context: 63B                                                               0.0s
 => [3/5] COPY requirements.txt .                                                              0.0s
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt                                   2.6s
 => [5/5] COPY app.py .                                                                        0.0s
 => exporting to image                                                                         0.1s
 => => exporting layers                                                                        0.1s
 => => writing image sha256:ef2ba9a77495890f7bd1662935fb0c4f314c9947f8865b170c386ae3cb3656c2   0.0s
 => => naming to docker.io/library/saludos:m02-01                                              0.0s
```

**Cómo se lee:** cinco pasos numerados (`[1/5]` … `[5/5]`), uno por instrucción que trabaja con
ficheros; `EXPOSE` y `CMD` no aparecen porque solo escriben configuración. Casi todo el tiempo se va
en `RUN pip install` (2,6 s): es el paso que descarga e instala.

### 4 — Ver la imagen

Compruebas que la imagen existe y cuánto ocupa.

```bash
# Lista la imagen del lab
docker image ls saludos:m02-01
```

**Resultado esperado** (el ID y la fecha cambian):

```text
REPOSITORY   TAG       IMAGE ID       CREATED                  SIZE
saludos      m02-01    ef2ba9a77495   Less than a second ago   134MB
```

**Cómo se lee:** 134 MB = los 119 MB de `python:3.12-slim` más unos 15 MB de Flask, gunicorn y sus
dependencias. Tu código pesa menos de 1 kB.

### 5 — Arrancar la API

Creas un contenedor de la imagen, en segundo plano, y [publicas su puerto](../glosario/01-contenedores.md#publicacion-de-puertos) 8000 en el 8021 del Codespace.

```bash
# Arranca la API en segundo plano y publica el puerto 8000 del contenedor en el 8021
docker run -d --name m02-01-api -p 8021:8000 saludos:m02-01
```

**Resultado esperado** (el identificador cambia):

```text
05bb9ebcff7bf2f449839e6e68d75088fff4d53b9c03848070e3cfb6060c0a05
```

Mira los logs para confirmar que gunicorn ha arrancado:

```bash
# Muestra lo que ha escrito el proceso principal del contenedor
docker logs m02-01-api
```

**Resultado esperado** (las fechas y el PID del worker cambian):

```text
[2026-11-30 21:18:36 +0000] [1] [INFO] Starting gunicorn 23.0.0
[2026-11-30 21:18:36 +0000] [1] [INFO] Listening at: http://0.0.0.0:8000 (1)
[2026-11-30 21:18:36 +0000] [1] [INFO] Using worker: sync
[2026-11-30 21:18:36 +0000] [7] [INFO] Booting worker with pid: 7
```

**Cómo se lee:** gunicorn escucha en el 8000 **del contenedor** y es el proceso `1`: el primero y
principal del contenedor, el que lanzó `CMD`.

### 6 — Llamar a la API

Llamas a las dos rutas desde la terminal del Codespace a través del puerto publicado.

```bash
# Llama a la ruta raíz
curl -s localhost:8021/
```

**Resultado esperado:**

```text
{"estado":"ok","servicio":"saludos"}
```

```bash
# Llama a la ruta de saludo con un nombre
curl -s localhost:8021/saludo/Ana
```

**Resultado esperado:**

```text
{"mensaje":"Hola, Ana"}
```

**Cómo se lee:** la petición entra por el 8021 del Codespace, Docker la reenvía al 8000 del
contenedor y gunicorn la entrega a Flask. También puedes abrirla en el navegador: pestaña
**Puertos** (**Ports** en inglés) del panel inferior → icono del globo («Abrir en el navegador») del puerto `8021` y añade
`/saludo/Ana` a la URL.

### 7 — Borrar el contenedor y volver a arrancar desde la imagen

Compruebas qué se pierde al borrar el contenedor: nada de la aplicación, porque está en la imagen.

```bash
# Borra el contenedor (lo para si está en marcha)
docker rm -f m02-01-api
```

**Resultado esperado:**

```text
m02-01-api
```

```bash
# La imagen sigue ahí
docker image ls saludos:m02-01
```

**Resultado esperado:**

```text
REPOSITORY   TAG       IMAGE ID       CREATED          SIZE
saludos      m02-01    ef2ba9a77495   15 seconds ago   134MB
```

```bash
# Crea un contenedor nuevo de la misma imagen
docker run -d --name m02-01-api -p 8021:8000 saludos:m02-01
```

```bash
# Comprueba que responde igual
curl -s localhost:8021/saludo/Luis
```

**Resultado esperado:**

```text
{"mensaje":"Hola, Luis"}
```

**Cómo se lee:** el contenedor es desechable; la imagen es la que contiene Python, las dependencias y
el código. Arrancar otro contenedor es instantáneo porque no reinstala nada.

## Comprueba tu entendimiento

**La carpeta de trabajo**
Ejecuta `docker exec m02-01-api pwd` y `docker exec m02-01-api ls /app`.
→ `/app`, y dentro `app.py`, `requirements.txt` y una carpeta `__pycache__` que Python ha creado al
arrancar (vive en el contenedor, no en la imagen).

**Lo que hace cada instrucción**
Ejecuta `docker history saludos:m02-01 | head -7`.
→ Las instrucciones de tu Dockerfile, de la última a la primera: `CMD` y `EXPOSE` con 0 B, `COPY app.py`
con 380 B, `RUN pip install` con 14,6 MB y `COPY requirements.txt` con 30 B.

## Investiga

**¿Qué pasa si cambio el código y no reconstruyo?** Cambia en `app.py` el texto `Hola` por `Buenas`,
guarda y vuelve a llamar a la API:

```bash
# Llama a la API después de editar app.py (sin reconstruir)
curl -s localhost:8021/saludo/Ana
```

```text
{"mensaje":"Hola, Ana"}
```

El contenedor sigue con el código que se copió **al construir**. Reconstruye:

```bash
# Reconstruye la imagen con el código nuevo
docker build -t saludos:m02-01 .
```

```text
[+] Building 0.1s (10/10) FINISHED                                                   docker:default
...
 => [1/5] FROM docker.io/library/python:3.12-slim                                              0.0s
 => CACHED [2/5] WORKDIR /app                                                                  0.0s
 => CACHED [3/5] COPY requirements.txt .                                                       0.0s
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt                            0.0s
 => [5/5] COPY app.py .                                                                        0.0s
...
```

(Se omiten las líneas `internal` y `exporting`.) Si llamas otra vez, **sigue diciendo `Hola`**: el
contenedor en marcha usa la imagen anterior. Recréalo:

```bash
# Sustituye el contenedor por uno de la imagen nueva
docker rm -f m02-01-api
docker run -d --name m02-01-api -p 8021:8000 saludos:m02-01
```

```bash
# Llama a la API con la imagen nueva
curl -s localhost:8021/saludo/Ana
```

```text
{"mensaje":"Buenas, Ana"}
```

Fíjate también en que el build ha tardado 0,1 s y solo ha repetido `COPY app.py`: el resto venía de
la [caché](../glosario/02-imagenes.md#cache-de-construccion). Por eso `requirements.txt` se copia **antes** que el código (lo trabaja el lab
[03 — Capas y caché](03-lab-capas-y-cache.md)). Vuelve a dejar `Hola` en `app.py` si quieres.

## Experimenta

`CMD` admite dos formas: **exec** (una lista JSON, la que has usado) y **shell** (texto suelto, que
Docker ejecuta con `/bin/sh -c`). Vas a cambiar a la [forma shell](../glosario/02-imagenes.md#forma-exec-shell) y medir cuánto tarda en pararse el
contenedor.

Primero mide con la forma exec:

```bash
# Mide cuánto tarda en pararse con CMD en forma exec
time docker stop m02-01-api
```

```text
m02-01-api

real    0m0.220s
user    0m0.008s
sys     0m0.006s
```

Ahora, en el `Dockerfile`, sustituye la línea `CMD` por:

```dockerfile
CMD gunicorn --bind 0.0.0.0:8000 app:app
```

**Antes de ejecutar, predice:** ¿cambiará algo al construir? ¿Y al parar el contenedor?

```bash
# Reconstruye y recrea el contenedor con CMD en forma shell
docker build -t saludos:m02-01 .
docker rm -f m02-01-api
docker run -d --name m02-01-api -p 8021:8000 saludos:m02-01
```

Al final del build aparece un aviso:

```text
 1 warning found (use docker --debug to expand):
 - JSONArgsRecommended: JSON arguments recommended for CMD to prevent unintended behavior related to
 OS signals (line 18)
```

Mira qué procesos hay dentro:

```bash
# Lista los procesos del contenedor
docker top m02-01-api
```

```text
UID                 PID                 PPID                C                   STIME               TTY                 TIME                CMD
root                179251              179202              0                   22:19               ?                   00:00:00            /bin/sh -c gunicorn --bind 0.0.0.0:8000 app:app
root                179373              179251              3                   22:19               ?                   00:00:00            /usr/local/bin/python3.12 /usr/local/bin/gunicorn --bind 0.0.0.0:8000 app:app
root                179398              179373              5                   22:19               ?                   00:00:00            /usr/local/bin/python3.12 /usr/local/bin/gunicorn --bind 0.0.0.0:8000 app:app
```

```bash
# Mide cuánto tarda en pararse con CMD en forma shell
time docker stop m02-01-api
```

```text
m02-01-api

real    0m10.141s
user    0m0.012s
sys     0m0.012s
```

**Qué ha pasado:** con la forma shell, el [proceso principal](../glosario/02-imagenes.md#cmd-entrypoint) del contenedor es `/bin/sh`, no gunicorn.
`docker stop` envía la [señal](../glosario/05-diagnostico.md#senal) de parada (`SIGTERM`) al proceso principal; el shell no se la pasa a
gunicorn, Docker espera 10 s y lo mata a la fuerza (`SIGKILL`). Con la forma exec, gunicorn recibe la
señal, cierra ordenadamente (en sus logs verías `Handling signal: term`) y el contenedor se para en
0,2 s. Vuelve a poner la línea `CMD` en forma exec y reconstruye.

## Reto

### 1 — ¿EXPOSE publica el puerto?

**La situación:** un compañero ve `EXPOSE 8000` en el Dockerfile y propone quitar el `-p 8021:8000`
del `docker run` porque «ya está expuesto».

**Qué haces:** con la imagen en forma exec, borra el contenedor y arráncalo **sin** `-p`. Intenta
llamarlo por el 8021 y mira sus puertos con `docker port`. Después prueba `docker run -P` (mayúscula).

**Pistas:** `docker port <contenedor>` lista los puertos publicados; `docker image inspect --format
'{{json .Config.ExposedPorts}}'` muestra lo que registra `[EXPOSE](../glosario/03-datos-red-configuracion.md#expose)`.

**Lo que buscas:** saber qué hace `EXPOSE` y qué hace `-p`, con una evidencia de cada uno.

<details>
<summary>Ver solución</summary>

```bash
# Arranca sin publicar ningún puerto
docker rm -f m02-01-api
docker run -d --name m02-01-api saludos:m02-01
```

```bash
# Intenta llamar por el 8021
curl localhost:8021/
```

```text
curl: (7) Failed to connect to localhost port 8021 after 0 ms: Could not connect to server
```

`docker port m02-01-api` no devuelve nada: no hay puertos publicados. La imagen sí recuerda el puerto:

```bash
# Muestra los puertos que documenta la imagen
docker image inspect --format '{{json .Config.ExposedPorts}}' saludos:m02-01
```

```text
{"8000/tcp":{}}
```

Con `-P`, Docker publica **todos los puertos de `EXPOSE`** en puertos libres del host elegidos al azar:

```bash
# Publica los puertos documentados en puertos aleatorios
docker rm -f m02-01-api
docker run -d --name m02-01-api -P saludos:m02-01
docker port m02-01-api
```

```text
8000/tcp -> 0.0.0.0:32768
8000/tcp -> [::]:32768
```

```bash
# Llama por el puerto que ha tocado (el tuyo puede ser otro)
curl -s localhost:32768/
```

```text
{"estado":"ok","servicio":"saludos"}
```

`EXPOSE` es documentación dentro de la imagen: dice en qué puerto escucha la app, y lo usan `-P` y
otras herramientas. Quien publica es `-p` (o `-P`) al arrancar. **La regla:** la imagen dice dónde
escucha; quien la ejecuta decide por dónde se entra.

</details>

## Errores frecuentes

| Síntoma | Causa probable | Cómo arreglarlo |
|---------|----------------|-----------------|
| `ERROR: failed to build: failed to solve: failed to read dockerfile: open Dockerfile: no such file or directory` | Estás en otra carpeta o el fichero se llama distinto (`dockerfile`, `Dockerfile.txt`) | Entra en la carpeta del ejercicio y comprueba el nombre con `ls` |
| `ERROR: Could not open requirements file: [Errno 2] No such file or directory: 'requirements.txt'` en el paso `RUN pip install` | `RUN pip install` va antes que `COPY requirements.txt .` | Copia el fichero antes de instalar |
| `docker: Error response from daemon: Conflict. The container name "/m02-01-api" is already in use` | Queda el contenedor de un intento anterior | `docker rm -f m02-01-api` (bloque de abajo) |
| `curl: (7) Failed to connect` | Falta `-p 8021:8000` o el contenedor se ha parado | `docker ps` para verlo; `docker logs m02-01-api` si se ha parado |
| `curl: (56) Recv failure: Connection reset by peer` | gunicorn escucha en `127.0.0.1` dentro del contenedor | En `CMD`, `--bind 0.0.0.0:8000` |
| Los cambios de `app.py` no se ven | No has reconstruido o no has recreado el contenedor | `docker build`, `docker rm -f` y `docker run` otra vez |

```bash
# Borra el contenedor del lab
docker rm -f m02-01-api
```

### Cierre

Para dejar el Codespace limpio:

```bash
# Borra el contenedor y la imagen de este lab
docker rm -f m02-01-api
docker rmi saludos:m02-01
```

## Conclusiones

### Qué es un Dockerfile

La receta, en texto y versionada con el código, que convierte una carpeta de proyecto en una imagen.
Unas instrucciones actúan al **construir** (`FROM`, `WORKDIR`, `COPY`, `RUN`) y dejan capas; otras
solo escriben **configuración** que se usa al arrancar (`CMD`, `EXPOSE`). En este lab, siete
instrucciones han producido una imagen de 134 MB que arranca la API en cualquier Docker.

### Cómo debe ser

| Requisito | En el lab |
|-----------|-----------|
| Base concreta y adecuada | `FROM python:3.12-slim` |
| Carpeta de trabajo explícita | `WORKDIR /app` |
| Dependencias antes que el código | `COPY requirements.txt` → `RUN pip install` → `COPY app.py` |
| Sin restos de instalación | `pip install --no-cache-dir` |
| Proceso principal en forma exec | `CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]` |
| Escuchar en todas las interfaces del contenedor | `--bind 0.0.0.0:8000` |
| Puerto documentado | `EXPOSE 8000` |

### Dónde se rompe y cómo lo has detectado

| Fallo | Cómo lo has visto | Qué provoca |
|-------|-------------------|-------------|
| Cambiar código sin reconstruir | `curl` seguía diciendo `Hola` | Se prueba una versión distinta de la que se cree |
| `CMD` en forma shell | Aviso `JSONArgsRecommended`, `/bin/sh -c` en `docker top`, `docker stop` de 10 s | Paradas lentas y cierres bruscos de la aplicación |
| Confiar en `EXPOSE` para publicar | `curl: (7) Failed to connect` sin `-p` | La API no es accesible |

### Cómo se perfecciona

Con un `.dockerignore` para no enviar ni copiar lo que no hace falta (lab 02), ordenando las
instrucciones para aprovechar la caché (lab 03), eligiendo y fijando la imagen base (lab 05) y
ejecutando la aplicación con un [usuario sin privilegios](../glosario/06-publicacion-seguridad.md#user) (M06).

### En una frase

> 🔑 Un Dockerfile describe al construir lo que la imagen **tiene** (base, dependencias, código) y
> deja escrito lo que hará al **arrancar** (`CMD`); el contenedor solo es una ejecución desechable de esa imagen.
