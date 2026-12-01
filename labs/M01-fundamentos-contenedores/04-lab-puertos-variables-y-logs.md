# Lab — Puertos, variables y logs

[← Página anterior](03-lab-ciclo-de-vida.md) · [Siguiente página →](../M02-construccion-de-imagenes/README.md)

En este lab practicas los **parámetros de ejecución** de un [contenedor](../glosario/01-contenedores.md#contenedor): el puerto que publica, las [variables de entorno](../glosario/01-contenedores.md#variable-de-entorno) que recibe y los [logs](../glosario/01-contenedores.md#logs) que produce. El ejercicio es un servicio web ya hecho, la [imagen](../glosario/01-contenedores.md#imagen) pública `mendhak/http-https-echo:42`, que responde a cada petición HTTP con un JSON que describe esa petición y la registra en su log. Lo pones en marcha, lo consultas por dentro y cambias su comportamiento recreándolo con otros parámetros, sin reconstruir la imagen.

### Objetivo

Comprender qué son los parámetros de ejecución de un contenedor (puertos, variables de entorno y logs): cómo funcionan, cómo debe configurarse un servicio con ellos, cómo se detecta un puerto o una variable mal puestos y cómo se cambia la configuración sin tocar la imagen.

### Punto de partida

- Una terminal en el Codespace del curso (**Terminal → New Terminal**), en `/workspaces/docker-desarrolladores-101`.
- No hace falta carpeta de ejercicio: solo se usa la imagen pública `mendhak/http-https-echo:42`.
- El lab [publica el puerto](../glosario/01-contenedores.md#publicacion-de-puertos) `8014` del Codespace.

Si repites el lab, elimina antes el contenedor que deja:

```bash
# Borra el contenedor de este lab, si existe
docker rm -f m01-04-eco
```

### Qué está pasando

Una misma imagen se despliega en sitios distintos: en tu portátil, en el entorno de pruebas, en producción. En cada uno escucha en un puerto distinto, se conecta a otra base de datos y registra con otro nivel de detalle. Si para cada sitio hubiera que construir una imagen, la imagen probada no sería la que se despliega. Por eso las imágenes bien hechas leen su configuración de **variables de entorno**, y lo que cambia de un sitio a otro se pasa al **crear el contenedor**.

| Parámetro | Opción de `docker run` | Qué decide | En este laboratorio |
|-----------|------------------------|------------|---------------------|
| Puerto publicado | `-p 8014:8080` | Qué puerto del anfitrión lleva a qué puerto del contenedor | `8014` del Codespace → puerto del servicio |
| Variable de entorno | `-e HTTP_PORT=9000` | Un valor que la aplicación lee al arrancar | Puerto interno, formato del log… |
| Logs | (los produce la aplicación) | Lo que el proceso escribe en su salida estándar; el [motor](../glosario/01-contenedores.md#motor) lo guarda | Una entrada por cada petición |

El servicio del lab es un «eco»: devuelve lo que le pides. Es útil en un proyecto real para ver qué cabeceras y qué cuerpo llegan de verdad a un servicio detrás de un proxy, y aquí sirve para ver el efecto de cada parámetro sin escribir código.

### 1 — Descargar la imagen

```bash
# Descarga el servicio eco con su versión fijada
docker pull mendhak/http-https-echo:42
```

**Resultado esperado** (extracto; se omiten las líneas de progreso; el número de capas y la línea `Already exists` dependen de lo que ya tengas descargado):

```text
42: Pulling from mendhak/http-https-echo
...
Digest: sha256:a265f55c86cb3baead76fdf379dc8e9e6440ed121874e101e60b833e05bce8d4
Status: Downloaded newer image for mendhak/http-https-echo:42
docker.io/mendhak/http-https-echo:42
```

La [etiqueta](../glosario/01-contenedores.md#etiqueta) `42` es una versión concreta. Con `latest`, el día que el autor publique otra versión tu lab cambiaría sin que tú hayas tocado nada.

### 2 — Leer qué espera la imagen

Antes de arrancar un servicio de otro, mira qué puertos declara y qué variables trae por defecto. Lo dice la [configuración de la imagen](../glosario/02-imagenes.md#configuracion-de-la-imagen).

```bash
# Puertos que declara la imagen
docker image inspect mendhak/http-https-echo:42 --format '{{json .Config.ExposedPorts}}'
```

**Resultado esperado:**

```text
{"8080/tcp":{},"8443/tcp":{}}
```

```bash
# Variables de entorno que trae la imagen
docker image inspect mendhak/http-https-echo:42 --format '{{json .Config.Env}}'
```

**Resultado esperado:**

```text
["PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin","NODE_VERSION=22.23.2","YARN_VERSION=1.22.22","HTTP_PORT=8080","HTTPS_PORT=8443"]
```

**Cómo se lee:** el servicio escucha HTTP en el `8080` y HTTPS en el `8443`, y esos números salen de las variables `HTTP_PORT` y `HTTPS_PORT`. Que una imagen declare un puerto es documentación: **no lo publica**. Para llegar a él desde fuera del contenedor hay que publicarlo al crearlo.

### 3 — Arrancar el servicio publicando su puerto

Arrancas el servicio en segundo plano y publicas su puerto `8080` en el `8014` del Codespace. En `-p`, el número de la izquierda es el del anfitrión y el de la derecha el del contenedor.

```bash
# Arranca el eco: puerto 8014 del Codespace -> 8080 del contenedor
docker run -d --name m01-04-eco -p 8014:8080 mendhak/http-https-echo:42
```

**Resultado esperado** (el ID cambia en cada ejecución):

```text
3f4b2c0be535efa511794303b10ceaa1fc7db6a4089bb223b4d2aa7e905cf083
```

```bash
# Estado y puertos del contenedor
docker ps --filter name=m01-04-eco
```

**Resultado esperado:**

```text
CONTAINER ID   IMAGE                        COMMAND                  CREATED         STATUS         PORTS                                                   NAMES
3f4b2c0be535   mendhak/http-https-echo:42   "docker-entrypoint.s…"   2 seconds ago   Up 2 seconds   8443/tcp, 0.0.0.0:8014->8080/tcp, [::]:8014->8080/tcp   m01-04-eco
```

**Cómo se lee:** `0.0.0.0:8014->8080/tcp` es la publicación: cualquier conexión al `8014` del Codespace llega al `8080` del contenedor (`[::]` es lo mismo en IPv6). `8443/tcp` aparece sin flecha: la imagen lo declara pero no lo has publicado.

> [!TIP]
> En la pestaña **Puertos** (**Ports** si VS Code está en inglés) del panel inferior de VS Code aparece el `8014`. Al pasar el ratón por su **Dirección reenviada** aparece el icono del globo («Abrir en el navegador»): con él ves el mismo JSON en una pestaña nueva. Codespaces reenvía automáticamente cada puerto que publica un contenedor; la visibilidad es **Private** (solo tú, con tu sesión de GitHub).

### 4 — Llamar al servicio

```bash
# Petición GET con un parámetro (-w añade un salto de línea al final)
curl -s -w '\n' 'http://localhost:8014/hola?curso=docker'
```

**Resultado esperado** (cambian la versión de `curl` en `user-agent` y el `hostname`):

```json
{
  "path": "/hola",
  "headers": {
    "host": "localhost:8014",
    "user-agent": "curl/8.18.0",
    "accept": "*/*"
  },
  "method": "GET",
  "url": "/hola?curso=docker",
  "body": "",
  "cookies": {},
  "fresh": false,
  "hostname": "localhost",
  "ip": "::ffff:172.17.0.1",
  "ips": [],
  "protocol": "http",
  "httpVersion": "1.1",
  "query": {
    "curso": "docker"
  },
  "signedCookies": {},
  "subdomains": [],
  "xhr": false,
  "os": {
    "hostname": "3f4b2c0be535"
  },
  "connection": {}
}
```

**Cómo se lee:**

| Campo | Qué dice |
|-------|----------|
| `path`, `query` | Lo que has pedido: `/hola` con `curso=docker` |
| `ip` | Desde dónde le llega la petición: `172.17.0.1`, la pasarela de la red de Docker. Tu `curl` no habla con el contenedor directamente; pasa por la publicación del puerto |
| `os.hostname` | El nombre de máquina dentro del contenedor: por defecto, su ID corto |

### 5 — Leer los logs

Lo que el proceso de un contenedor escribe en su salida estándar lo guarda el motor. `docker logs` lo muestra.

```bash
# Todo lo que ha escrito el contenedor desde que arrancó
docker logs m01-04-eco
```

**Resultado esperado** (extracto: la primera línea y la última; en medio va el mismo JSON del paso 4):

```text
Listening on ports 8080 for http, and 8443 for https.
{
    "path": "/hola",
...
    "connection": {}
}
::ffff:172.17.0.1 - - [30/Nov/2026:21:18:55 +0000] "GET /hola?curso=docker HTTP/1.1" 200 503 "-" "curl/8.18.0"
```

**Cómo se lee:** la primera línea es el arranque y confirma en qué puertos escucha. Por cada petición, el servicio escribe el JSON completo y una línea de acceso con la IP, la hora, el método, la ruta, el código HTTP (`200`) y los bytes enviados.

### 6 — Seguir los logs en directo

Para ver las peticiones según llegan, deja los logs abiertos en una terminal y lanza peticiones desde otra. Abre una segunda terminal con **Terminal → New Terminal**.

**Terminal 1** — sigue el log (`-f`) sin repetir lo anterior (`--tail 0`):

```bash
# Sigue los logs del eco; Ctrl+C para salir
docker logs -f --tail 0 m01-04-eco
```

**Terminal 2** — una petición GET:

```bash
# Petición GET a otra ruta, sin mostrar la respuesta
curl -s -o /dev/null http://localhost:8014/pedidos/42
```

**Terminal 2** — una petición POST con datos:

```bash
# Petición POST con un cuerpo de formulario
curl -s -o /dev/null -X POST -d 'nombre=ana' http://localhost:8014/clientes
```

**Resultado esperado en la terminal 1** (extracto; se omiten los campos repetidos del JSON):

```text
{
    "path": "/pedidos/42",
...
    "method": "GET",
...
}
::ffff:172.17.0.1 - - [30/Nov/2026:21:18:56 +0000] "GET /pedidos/42 HTTP/1.1" 200 477 "-" "curl/8.18.0"
{
    "path": "/clientes",
...
    "method": "POST",
    "url": "/clientes",
    "body": "nombre=ana",
...
}
::ffff:172.17.0.1 - - [30/Nov/2026:21:18:56 +0000] "POST /clientes HTTP/1.1" 200 569 "-" "curl/8.18.0"
```

Cada petición aparece en la terminal 1 en cuanto la lanzas, con el cuerpo del POST incluido. Sal con <kbd>Ctrl</kbd>+<kbd>C</kbd>: solo dejas de mirar, el contenedor sigue en marcha.

### 7 — Ver los procesos del contenedor

```bash
# Procesos del contenedor: PID en el anfitrión, usuario numérico y comando
docker top m01-04-eco -o pid,uid,args
```

**Resultado esperado** (el PID cambia en cada ejecución):

```text
PID                 UID                 COMMAND
172831              1000                node ./index.js
```

**Cómo se lee:** un solo proceso, `node ./index.js`: el servicio es una aplicación Node.js. Se ejecuta con el usuario `1000`, no como `root`, porque así lo configura la imagen. No hay sistema de arranque ni otros servicios: el contenedor es ese proceso.

### 8 — Ver la configuración con la que se creó

`docker inspect` del contenedor muestra las variables con las que se está ejecutando. Ahora mismo, las de la imagen, porque no has pasado ninguna.

```bash
# Variables de entorno del contenedor
docker inspect m01-04-eco --format '{{json .Config.Env}}'
```

**Resultado esperado:**

```text
["PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin","NODE_VERSION=22.23.2","YARN_VERSION=1.22.22","HTTP_PORT=8080","HTTPS_PORT=8443"]
```

### 9 — Recrear el servicio con otros parámetros

Vas a cambiar dos cosas sin tocar la imagen: el puerto interno en el que escucha (`HTTP_PORT=9000`) y el formato del log, para que cada JSON ocupe una sola línea (`LOG_WITHOUT_NEWLINE=true`). Las variables y los puertos se fijan al crear el contenedor, así que eliminas el actual y creas otro.

```bash
# Elimina el contenedor actual
docker rm -f m01-04-eco
```

El puerto publicado tiene que apuntar al nuevo puerto interno: `8014:9000`.

```bash
# Recrea el eco con otro puerto interno y log en una línea
docker run -d --name m01-04-eco -p 8014:9000 -e HTTP_PORT=9000 -e LOG_WITHOUT_NEWLINE=true mendhak/http-https-echo:42
```

```bash
# Código HTTP de una petición
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8014/pedidos/42
```

**Resultado esperado:**

```text
200
```

```bash
# Logs del contenedor nuevo
docker logs m01-04-eco
```

**Resultado esperado** (la hora y el `hostname` cambian):

```text
Listening on ports 9000 for http, and 8443 for https.
{"path":"/pedidos/42","headers":{"host":"localhost:8014","user-agent":"curl/8.18.0","accept":"*/*"},"method":"GET","url":"/pedidos/42","body":"","cookies":{},"fresh":false,"hostname":"localhost","ip":"::ffff:172.17.0.1","ips":[],"protocol":"http","httpVersion":"1.1","query":{},"signedCookies":{},"subdomains":[],"xhr":false,"os":{"hostname":"b9a0a06a4d0e"},"connection":{}}
::ffff:172.17.0.1 - - [30/Nov/2026:21:19:01 +0000] "GET /pedidos/42 HTTP/1.1" 200 477 "-" "curl/8.18.0"
```

```bash
# Variables de entorno del contenedor nuevo
docker inspect m01-04-eco --format '{{json .Config.Env}}'
```

**Resultado esperado:**

```text
["HTTP_PORT=9000","LOG_WITHOUT_NEWLINE=true","PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin","NODE_VERSION=22.23.2","YARN_VERSION=1.22.22","HTTPS_PORT=8443"]
```

**Cómo se lee:** el servicio escucha en el `9000` (lo dice su primera línea de log), cada petición ocupa una línea y `docker inspect` muestra tus variables delante de las de la imagen. `HTTP_PORT=9000` ha **sustituido** al `HTTP_PORT=8080` de la imagen; las que no has tocado (`HTTPS_PORT`, `PATH`) se mantienen. Misma imagen, otro comportamiento.

## Comprueba tu entendimiento

**Reiniciar no cambia la configuración**
Reinicia el contenedor y vuelve a mirar sus variables.

```bash
# Reinicia el contenedor
docker restart m01-04-eco
```

```bash
# Variables tras el reinicio
docker inspect m01-04-eco --format '{{json .Config.Env}}'
```

→ Las mismas variables que antes del reinicio, `HTTP_PORT=9000` incluida. Para cambiar un parámetro hay que recrear el contenedor, como en el paso 9.

**Un puerto publicado hacia donde nadie escucha**
Recrea el contenedor diciéndole al servicio que escuche en el `9000` pero publicando el `8080`.

```bash
# Elimina el contenedor
docker rm -f m01-04-eco
```

```bash
# Publicación y puerto interno que no coinciden
docker run -d --name m01-04-eco -p 8014:8080 -e HTTP_PORT=9000 mendhak/http-https-echo:42
```

```bash
# Petición mostrando el error (-S)
curl -sS http://localhost:8014/
```

→ El contenedor está `Up` y su log dice `Listening on ports 9000`, pero la petición falla:

```text
curl: (56) Recv failure: Connection reset by peer
```

El motor acepta la conexión en el `8014` y la lleva al `8080` del contenedor, donde no escucha nadie. El contenedor en marcha no garantiza que el servicio sea alcanzable: el puerto de la derecha de `-p` tiene que ser el que usa la aplicación.

## Investiga

**¿Qué publicaciones tiene un contenedor?** `docker ps` las resume; `docker port` las lista una por línea, y `docker inspect` las guarda en `HostConfig.PortBindings`:

```bash
# Publicaciones del contenedor actual
docker port m01-04-eco
```

```text
8080/tcp -> 0.0.0.0:8014
8080/tcp -> [::]:8014
```

**¿Cómo veo solo los logs recientes y con hora del motor?** `docker logs` admite `--since` (desde hace cuánto), `--tail` (cuántas líneas del final) y `--timestamps` (la hora a la que el motor recibió cada línea, útil cuando la aplicación no escribe la suya):

```bash
# Las dos últimas líneas del último minuto, con la hora del motor
docker logs --since 1m --timestamps --tail 2 m01-04-eco
```

Con el contenedor de «Comprueba», en el que ninguna petición ha llegado al servicio, solo sale la línea de arranque, precedida de la hora del motor (cambia en cada ejecución):

```text
2026-11-30T21:26:18.364959105Z Listening on ports 9000 for http, and 8443 for https.
```

Lanza unas peticiones a un contenedor bien publicado y repite: verás también las líneas de acceso, cada una con su hora.

## Experimenta

El servicio tiene una variable, `ECHO_INCLUDE_ENV_VARS`, que añade a la respuesta las variables de entorno del proceso. **Antes de ejecutar**, predice: si además pasas una variable inventada, `SALUDO=hola`, ¿aparecerá en la respuesta? ¿Y `HTTP_PORT`, que no has pasado tú?

```bash
# Elimina el contenedor
docker rm -f m01-04-eco
```

```bash
# El eco devolviendo también sus variables de entorno
docker run -d --name m01-04-eco -p 8014:8080 -e ECHO_INCLUDE_ENV_VARS=1 -e SALUDO=hola mendhak/http-https-echo:42
```

```bash
# Petición a la raíz
curl -s -w '\n' http://localhost:8014/
```

**Resultado** (extracto: el final del JSON):

```json
...
  "connection": {},
  "env": {
    "NODE_VERSION": "22.23.2",
    "HOSTNAME": "dc8dfdd30b0a",
    "YARN_VERSION": "1.22.22",
    "SHLVL": "1",
    "HOME": "/home/node",
    "ECHO_INCLUDE_ENV_VARS": "1",
    "HTTP_PORT": "8080",
    "PATH": "/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
    "HTTPS_PORT": "8443",
    "SALUDO": "hola",
    "PWD": "/app"
  }
}
```

**Cómo se lee:** el proceso ve la suma de las variables de la imagen (`HTTP_PORT`, `NODE_VERSION`), las tuyas (`SALUDO`, aunque la aplicación no la use) y las que pone el propio entorno (`HOSTNAME`, `HOME`, `PWD`). Por eso las variables de entorno son la vía estándar para configurar un contenedor, y también por eso **no deben llevar [secretos](../glosario/03-datos-red-configuracion.md#secreto)** en servicios que puedan exponerlas: este eco se las enseña a cualquiera que haga una petición. Las credenciales se tratan en el M03.

## Mejora

Un servicio real recibe peticiones de [comprobación de salud](../glosario/04-compose.md#health-check) cada pocos segundos (`/salud`, `/health`) que llenan el log y esconden lo importante. Esta imagen permite excluir rutas del log detallado con `LOG_IGNORE_PATH`. Recrea el eco con esa variable y el log en una línea:

```bash
# Elimina el contenedor
docker rm -f m01-04-eco
```

```bash
# Eco que no registra el detalle de /salud
docker run -d --name m01-04-eco -p 8014:8080 -e LOG_WITHOUT_NEWLINE=true -e LOG_IGNORE_PATH=/salud mendhak/http-https-echo:42
```

Lanza dos comprobaciones de salud y una petición de negocio:

```bash
# Comprobación de salud
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8014/salud
```

```bash
# Otra comprobación de salud
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8014/salud
```

```bash
# Petición de negocio
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8014/pedidos/7
```

Las tres responden `200`. Mira el log:

```bash
# Logs del contenedor
docker logs m01-04-eco
```

```text
Listening on ports 8080 for http, and 8443 for https.
::ffff:172.17.0.1 - - [30/Nov/2026:21:19:18 +0000] "GET /salud HTTP/1.1" 200 467 "-" "curl/8.18.0"
::ffff:172.17.0.1 - - [30/Nov/2026:21:19:18 +0000] "GET /salud HTTP/1.1" 200 467 "-" "curl/8.18.0"
{"path":"/pedidos/7","headers":{"host":"localhost:8014","user-agent":"curl/8.18.0","accept":"*/*"},"method":"GET","url":"/pedidos/7","body":"","cookies":{},"fresh":false,"hostname":"localhost","ip":"::ffff:172.17.0.1","ips":[],"protocol":"http","httpVersion":"1.1","query":{},"signedCookies":{},"subdomains":[],"xhr":false,"os":{"hostname":"3886a510a006"},"connection":{}}
::ffff:172.17.0.1 - - [30/Nov/2026:21:19:18 +0000] "GET /pedidos/7 HTTP/1.1" 200 475 "-" "curl/8.18.0"
```

Las peticiones a `/salud` dejan solo su línea de acceso; el detalle en JSON queda para `/pedidos/7`. Has cambiado lo que registra un servicio en marcha con un parámetro de ejecución, sin tocar su código ni su imagen.

## Reto

### 1 — Otra configuración para otro entorno, con la misma imagen

**La situación:** el equipo de frontend quiere usar el eco en su entorno de integración, donde las normas son otras: el servicio tiene que escuchar dentro del contenedor en el puerto `3000`, no debe devolver el JSON al cliente (la respuesta tiene que ir vacía, solo con el código `200`) y cada petición tiene que quedar registrada en una sola línea. Desde fuera se sigue llamando al `8014`. Alguien propone construir una imagen propia «con esa configuración».

**Qué haces:** recrea `m01-04-eco` con la misma imagen `mendhak/http-https-echo:42` y los parámetros de ejecución necesarios. Después compruébalo con una petición que enseñe las cabeceras de la respuesta, con el log y con `docker inspect`.

**Pistas:** ya conoces `HTTP_PORT` y `LOG_WITHOUT_NEWLINE`. La variable que decide si el eco devuelve el JSON al cliente es `ECHO_BACK_TO_CLIENT`. `curl -i` muestra las cabeceras de la respuesta junto con el cuerpo.

**Lo que buscas:** `curl -s -i http://localhost:8014/pedidos/42` devuelve `HTTP/1.1 200 OK` con `Content-Length: 0`; el log tiene la primera línea `Listening on ports 3000` y la petición en una línea; `docker port m01-04-eco` muestra `3000/tcp -> 0.0.0.0:8014`.

<details>
<summary>Ver solución</summary>

```bash
# Elimina el contenedor anterior
docker rm -f m01-04-eco
```

```bash
# Eco con la configuración del entorno de integración
docker run -d --name m01-04-eco -p 8014:3000 -e HTTP_PORT=3000 -e ECHO_BACK_TO_CLIENT=false -e LOG_WITHOUT_NEWLINE=true mendhak/http-https-echo:42
```

```bash
# Petición mostrando las cabeceras de la respuesta
curl -s -i http://localhost:8014/pedidos/42
```

```text
HTTP/1.1 200 OK
X-Powered-By: HTTP/2 Express (http2-express)
Date: Mon, 30 Nov 2026 21:19:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5
Content-Length: 0
```

```bash
# Logs del contenedor
docker logs m01-04-eco
```

```text
Listening on ports 3000 for http, and 8443 for https.
{"path":"/pedidos/42","headers":{"host":"localhost:8014","user-agent":"curl/8.18.0","accept":"*/*"},"method":"GET","url":"/pedidos/42","body":"","cookies":{},"fresh":false,"hostname":"localhost","ip":"::ffff:172.17.0.1","ips":[],"protocol":"http","httpVersion":"1.1","query":{},"signedCookies":{},"subdomains":[],"xhr":false,"os":{"hostname":"47a099f4e0fc"},"connection":{}}
::ffff:172.17.0.1 - - [30/Nov/2026:21:19:20 +0000] "GET /pedidos/42 HTTP/1.1" 200 - "-" "curl/8.18.0"
```

```bash
# Publicaciones del contenedor
docker port m01-04-eco
```

```text
3000/tcp -> 0.0.0.0:8014
3000/tcp -> [::]:8014
```

```bash
# Variables con las que se ha creado
docker inspect m01-04-eco --format '{{json .Config.Env}}'
```

```text
["HTTP_PORT=3000","ECHO_BACK_TO_CLIENT=false","LOG_WITHOUT_NEWLINE=true","PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin","NODE_VERSION=22.23.2","YARN_VERSION=1.22.22","HTTPS_PORT=8443"]
```

La respuesta va vacía (`Content-Length: 0`) y en la línea de acceso los bytes enviados son `-`; el detalle de la petición sigue en el log. Los tres requisitos se cumplen con tres `-e` y un `-p`. Construir una imagen propia habría duplicado la imagen por entorno, y la que se prueba ya no sería la que se despliega. Lo que sí cambia de un entorno a otro es la línea de `docker run`, que en el M04 pasa a un [fichero de Compose](../glosario/04-compose.md#compose-yaml).

**La regla:** lo que cambia entre entornos (puertos, formato de log, comportamiento) va en parámetros de ejecución; la imagen se construye una vez y se configura al crear cada contenedor.

</details>

## Deja limpio el entorno

```bash
# Elimina el contenedor del lab
docker rm -f m01-04-eco
```

## Errores frecuentes

| Síntoma | Causa probable | Cómo arreglarlo |
|---------|----------------|-----------------|
| `curl: (56) Recv failure: Connection reset by peer` con el contenedor `Up` | El puerto de la derecha de `-p` no es el que usa el servicio (por ejemplo, `-p 8014:8080` con `HTTP_PORT=9000`) | Mira el puerto real en la primera línea de `docker logs m01-04-eco` y recrea el contenedor con `-p 8014:<ese puerto>` |
| `curl: (7) Failed to connect to localhost port 8014` | No hay ningún contenedor publicando el `8014`: está detenido, no existe o lo creaste sin `-p` | Comprueba `docker ps -a --filter name=m01-04-eco` y su columna `PORTS` |
| `Bind for 0.0.0.0:8014 failed: port is already allocated` | Otro contenedor ya publica el `8014` | Elimina el contenedor del lab con el bloque de «Punto de partida» y vuelve a crearlo |
| Cambias una variable y el servicio sigue igual | Has reiniciado el contenedor (`docker restart`) en lugar de recrearlo | Elimina el contenedor y créalo con el nuevo `-e` |
| `docker logs -f` no devuelve la terminal | Es lo que hace `-f`: se queda siguiendo el log | Sal con <kbd>Ctrl</kbd>+<kbd>C</kbd>; el contenedor sigue en marcha |
| `Conflict. The container name "/m01-04-eco" is already in use` | Ya existe un contenedor con ese nombre | Elimínalo antes de crear el nuevo |

```bash
# Puerto real en el que escucha el servicio (primera línea del log)
docker logs m01-04-eco
```

```bash
# Estado y puertos del contenedor del lab
docker ps -a --filter name=m01-04-eco
```

```bash
# Elimina el contenedor del lab
docker rm -f m01-04-eco
```

## Conclusiones

### Qué son los parámetros de ejecución

Lo que se decide al crear un contenedor y no está en la imagen: qué puertos del anfitrión llevan a qué puertos del contenedor (`-p`), qué variables de entorno recibe el proceso (`-e`) y su nombre. Los logs son la otra cara: lo que el proceso escribe en su salida estándar, que el motor guarda y `docker logs` enseña.

### Cómo debe ser

| Requisito | En el lab |
|-----------|-----------|
| La imagen lee su configuración de variables de entorno | `HTTP_PORT`, `LOG_WITHOUT_NEWLINE`, `ECHO_BACK_TO_CLIENT`, `LOG_IGNORE_PATH` |
| La imagen se fija por versión, no por `latest` | `mendhak/http-https-echo:42` |
| El puerto publicado apunta al puerto en el que escucha el proceso | `-p 8014:9000` con `HTTP_PORT=9000` |
| El servicio escribe sus logs en la salida estándar | `docker logs` y `docker logs -f` los muestran sin entrar en el contenedor |
| La configuración se puede consultar sin entrar | `docker inspect … .Config.Env` y `docker port` |

### Dónde se rompe y cómo lo has detectado

| Fallo | Cómo lo has visto | Qué provoca |
|-------|-------------------|-------------|
| Publicar un puerto en el que no escucha nadie | `Connection reset by peer` con el contenedor `Up` y el log diciendo `Listening on ports 9000` | Servicio «arrancado» pero inalcanzable |
| Cambiar una variable con `docker restart` | `docker inspect` muestra las mismas variables tras el reinicio | El cambio no se aplica |
| Variables visibles para quien no debe | `ECHO_INCLUDE_ENV_VARS` devuelve todas las variables, `SALUDO` incluida | Un secreto en una variable acabaría en una respuesta HTTP |
| Logs con ruido | Cada `/salud` añadía un JSON completo | Lo importante se pierde entre comprobaciones |

### Cómo se perfecciona

Documentando en el propio proyecto qué variables lee cada imagen y qué puerto usa, fijando versiones de las imágenes, escribiendo logs de una línea por evento en la salida estándar y llevando la línea de `docker run` a un fichero versionado ([Compose](../glosario/04-compose.md#docker-compose), M04) para que recrear el contenedor con otros parámetros no dependa de recordar las opciones.

### En una frase

> 🔑 La imagen es la misma en todas partes; lo que cambia de un entorno a otro (puertos, variables) se fija al crear el contenedor, y para cambiarlo se recrea el contenedor, no se reconstruye la imagen.
