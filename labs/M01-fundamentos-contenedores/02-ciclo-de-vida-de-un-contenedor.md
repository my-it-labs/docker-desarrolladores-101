# Ciclo de vida de un contenedor

[← Página anterior](01-lab-preparar-el-entorno.md) · [Siguiente página →](03-lab-ciclo-de-vida.md)

Esta demostración sigue un único [contenedor](../glosario/01-contenedores.md#contenedor) de un servidor web, `nginx:1.27-alpine`, por todos sus estados: creado sin arrancar, en marcha, detenido, otra vez en marcha y eliminado. En cada estado se consulta `docker ps -a` y `docker inspect` para ver qué cambia (estado, proceso, IP) y qué se mantiene (identidad, configuración). En lugar de `docker run`, que crea y arranca de una vez, aquí se usan los comandos separados para ver cada transición.

## Punto de partida

- Una terminal en el Codespace del curso (**Terminal → New Terminal**), en `/workspaces/docker-desarrolladores-101`.
- No hace falta carpeta de ejercicio: solo se usa la [imagen](../glosario/01-contenedores.md#imagen) pública `nginx:1.27-alpine`.
- Estado del sistema: ningún contenedor llamado `m01-02-web`. Si quedara uno de una vez anterior, se elimina así:

```bash
# Borra el contenedor de la demostración, si existe
docker rm -f m01-02-web
```

Los estados por los que pasa un contenedor y el comando que lleva de uno a otro:

```text
              docker create          docker start
   (imagen) ───────────────► Created ────────────► Up (running)
                                                    │      ▲
                                        docker stop │      │ docker start
                                                    ▼      │
                                                  Exited ──┘
                                                    │
                                          docker rm │
                                                    ▼
                                               (eliminado)
```

## Recorrido

### 1 — La imagen se descarga sin crear nada

`docker pull` solo trae la imagen del [registro](../glosario/01-contenedores.md#registro) al almacén local del [motor](../glosario/01-contenedores.md#motor). No crea ningún contenedor.

```bash
# Descarga la imagen del servidor web
docker pull nginx:1.27-alpine
```

**Resultado** (extracto; se omiten las líneas de progreso de cada capa):

```text
1.27-alpine: Pulling from library/nginx
f18232174bc9: Pulling fs layer
61ca4f733c80: Pulling fs layer
...
39c2ddfd6010: Pull complete
Digest: sha256:65645c7bb6a0661892a8b03b89d0743208a18dd2f3f17a54ef4b76fb8e2f2a10
Status: Downloaded newer image for nginx:1.27-alpine
docker.io/library/nginx:1.27-alpine
```

La imagen tiene ocho capas; cada línea con un identificador corto es una de ellas. La última línea es el [nombre completo](../glosario/06-publicacion-seguridad.md#nombre-completo): registro `docker.io`, imagen oficial (`library`), repositorio `nginx`, [etiqueta](../glosario/01-contenedores.md#etiqueta) `1.27-alpine`.

### 2 — Crear: el contenedor existe, pero no hay proceso

`docker create` prepara el contenedor (su [capa escribible](../glosario/01-contenedores.md#capa-escribible) y su configuración) sin arrancarlo.

```bash
# Crea el contenedor sin arrancarlo
docker create --name m01-02-web nginx:1.27-alpine
```

**Resultado** (el ID cambia en cada ejecución):

```text
697ba8f36358d7a5cb61d5e7486b45ef12e032efad005aa65100a14ae5c24146
```

```bash
# Lista el contenedor, esté en el estado que esté
docker ps -a --filter name=m01-02-web
```

```text
CONTAINER ID   IMAGE               COMMAND                  CREATED                  STATUS    PORTS     NAMES
697ba8f36358   nginx:1.27-alpine   "/docker-entrypoint.…"   Less than a second ago   Created             m01-02-web
```

`docker inspect` devuelve toda la información del contenedor en JSON; con `--format` se extraen tres campos: el estado, el PID del proceso en el anfitrión y la IP en la red `bridge` (entre comillas: `""` es que no tiene).

```bash
# Estado, PID e IP del contenedor
docker inspect m01-02-web --format 'estado={{.State.Status}} pid={{.State.Pid}} ip={{json .NetworkSettings.Networks.bridge.IPAddress}}'
```

```text
estado=created pid=0 ip=""
```

**Cómo se lee:** el estado `Created` y el `pid=0` dicen que el contenedor existe pero no hay ningún proceso. Sin proceso tampoco hay IP: la red se conecta al arrancar. Los `ID` largo y corto (`697ba8f36358`) son el mismo identificador.

### 3 — Arrancar: aparece el proceso y la IP

```bash
# Arranca el contenedor creado
docker start m01-02-web
```

```text
m01-02-web
```

```bash
# Lista el contenedor
docker ps -a --filter name=m01-02-web
```

```text
CONTAINER ID   IMAGE               COMMAND                  CREATED                  STATUS                  PORTS     NAMES
697ba8f36358   nginx:1.27-alpine   "/docker-entrypoint.…"   Less than a second ago   Up Less than a second   80/tcp    m01-02-web
```

```bash
# Estado, PID e IP del contenedor
docker inspect m01-02-web --format 'estado={{.State.Status}} pid={{.State.Pid}} ip={{json .NetworkSettings.Networks.bridge.IPAddress}}'
```

**Resultado** (el PID y la IP dependen de la máquina y de los contenedores que haya en marcha):

```text
estado=running pid=184369 ip="172.17.0.3"
```

**Cómo se lee:** `Up` y `running` son el mismo estado visto por dos comandos. `80/tcp` en `PORTS` es el puerto en el que escucha nginx **dentro** del contenedor; no está publicado hacia fuera (eso se trabaja en el lab 04). El PID es el número del proceso en el anfitrión.

`docker top` enseña los procesos del contenedor:

```bash
# Procesos del contenedor: PID en el anfitrión, usuario numérico y comando
docker top m01-02-web -o pid,uid,args
```

**Resultado** (el número de procesos `worker` es igual al de CPU de la máquina: en un Codespace de 2 núcleos salen 2):

```text
PID                 UID                 COMMAND
184369              0                   nginx: master process nginx -g daemon off;
184430              101                 nginx: worker process
184431              101                 nginx: worker process
184432              101                 nginx: worker process
184433              101                 nginx: worker process
184434              101                 nginx: worker process
184435              101                 nginx: worker process
184436              101                 nginx: worker process
184437              101                 nginx: worker process
```

El primer proceso tiene el mismo PID que devolvió `docker inspect`: es el proceso principal del contenedor, el que, si termina, termina el contenedor.

El servidor ya responde en la IP del contenedor (la de la salida de `docker inspect`):

```bash
# Pide solo las cabeceras de la página de inicio de nginx
curl -sI http://172.17.0.3/
```

```text
HTTP/1.1 200 OK
Server: nginx/1.27.5
Date: Mon, 30 Nov 2026 21:19:52 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Wed, 16 Apr 2025 12:55:34 GMT
Connection: keep-alive
ETag: "67ffa8c6-267"
Accept-Ranges: bytes
```

### 4 — Detener: el proceso termina, el contenedor sigue

`docker stop` envía al proceso principal la señal de terminar y espera a que acabe.

```bash
# Detiene el contenedor
docker stop m01-02-web
```

```text
m01-02-web
```

Sin `-a`, `docker ps` ya no lo enseña:

```bash
# Contenedores en marcha con ese nombre
docker ps --filter name=m01-02-web
```

```text
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

Con `-a` sigue ahí:

```bash
# Todos los contenedores con ese nombre
docker ps -a --filter name=m01-02-web
```

```text
CONTAINER ID   IMAGE               COMMAND                  CREATED         STATUS                              PORTS     NAMES
697ba8f36358   nginx:1.27-alpine   "/docker-entrypoint.…"   2 seconds ago   Exited (0) Less than a second ago             m01-02-web
```

```bash
# Estado, código de salida, PID e IP
docker inspect m01-02-web --format 'estado={{.State.Status}} salida={{.State.ExitCode}} pid={{.State.Pid}} ip={{json .NetworkSettings.Networks.bridge.IPAddress}}'
```

```text
estado=exited salida=0 pid=0 ip=""
```

**Cómo se lee:** `Exited (0)`: nginx ha terminado ordenadamente (código 0). Sin proceso, el PID vuelve a 0 y la IP se libera. El contenedor conserva su ID, su nombre, su configuración y su capa escribible.

### 5 — Volver a arrancar: mismo contenedor, proceso nuevo

```bash
# Arranca otra vez el contenedor detenido
docker start m01-02-web
```

```text
m01-02-web
```

```bash
# Estado, PID e IP tras el nuevo arranque
docker inspect m01-02-web --format 'estado={{.State.Status}} pid={{.State.Pid}} ip={{json .NetworkSettings.Networks.bridge.IPAddress}}'
```

```text
estado=running pid=185010 ip="172.17.0.3"
```

**Cómo se lee:** el ID del contenedor es el mismo (`697ba8f36358`), pero el PID ha cambiado de `184369` a `185010`: es un **proceso nuevo** en el mismo contenedor. La IP coincide en este caso porque nadie ha ocupado la anterior, pero no está garantizado: un contenedor no se debe localizar por su IP.

### 6 — Inspeccionar: estado completo y montajes

`docker inspect` sin `--format` devuelve todo el JSON. Esta es su parte de estado:

```bash
# Toda la información del contenedor (salida larga)
docker inspect m01-02-web
```

**Resultado** (extracto del principio; el JSON completo sigue con la configuración, la red y los montajes):

```text
[
    {
        "Id": "31c6c3f40625d831afcff34a990f629d1df4d271dfc16f88431bef972b8fea61",
        "Created": "2026-11-30T21:17:22.4951838Z",
        "Path": "/docker-entrypoint.sh",
        "Args": [
            "nginx",
            "-g",
            "daemon off;"
        ],
        "State": {
            "Status": "running",
            "Running": true,
            "Paused": false,
            "Restarting": false,
            "OOMKilled": false,
            "Dead": false,
            "Pid": 159468,
            "ExitCode": 0,
            "Error": "",
            "StartedAt": "2026-11-30T21:17:22.850555431Z",
            "FinishedAt": "2026-11-30T21:17:22.748562041Z"
        },
...
```

(Este extracto es de otra ejecución de la demostración, por eso el ID y el PID no coinciden con los de los pasos anteriores.)

| Campo | Qué dice |
|-------|----------|
| `Path` y `Args` | El comando que ejecuta el contenedor: el script de entrada de la imagen, que acaba lanzando `nginx -g "daemon off;"` |
| `State.Status` | El mismo estado que resume `docker ps` |
| `OOMKilled` | Si el kernel lo mató por superar el límite de memoria |
| `StartedAt` / `FinishedAt` | Último arranque y última parada: el contenedor recuerda su historia |

Los montajes ([volúmenes](../glosario/03-datos-red-configuracion.md#volumen) o carpetas del anfitrión conectadas al contenedor) están en `Mounts`:

```bash
# Montajes del contenedor
docker inspect m01-02-web --format '{{json .Mounts}}'
```

```text
[]
```

Lista vacía: este contenedor no tiene ningún volumen. Todo lo que escriba nginx va a su capa escribible.

### 7 — Eliminar: solo un contenedor parado

```bash
# Intenta eliminar el contenedor en marcha
docker rm m01-02-web
```

```text
Error response from daemon: cannot remove container "m01-02-web": container is running: stop the container before removing or force remove
```

Docker protege el contenedor en marcha: hay que detenerlo antes (o forzar con `-f`, que lo detiene de golpe y lo elimina).

```bash
# Detiene el contenedor
docker stop m01-02-web
```

```bash
# Ahora sí, lo elimina
docker rm m01-02-web
```

```text
m01-02-web
```

```bash
# Comprueba que ya no existe
docker ps -a --filter name=m01-02-web
```

```text
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

La imagen `nginx:1.27-alpine` sigue en el almacén local; de ella se puede crear otro contenedor al momento.

## Qué queda visto

| Estado | Proceso | IP | Qué lo lleva ahí | Se conserva |
|--------|---------|----|------------------|-------------|
| `Created` | No (`pid=0`) | No | `docker create` | Configuración y capa escribible |
| `Up` / `running` | Sí | Sí | `docker start` (o `docker run`) | Todo |
| `Exited` | No | No | `docker stop`, o el proceso termina solo | ID, nombre, configuración, capa escribible |
| (eliminado) | — | — | `docker rm` | Nada; la imagen sigue |

Un contenedor detenido no es un contenedor perdido: conserva su configuración y lo que tenga escrito en su capa escribible. La pregunta que abre el siguiente laboratorio es qué pasa exactamente con esos ficheros: **si un contenedor escribe datos, ¿qué los conserva y qué los destruye?** Se trabaja en [03 — Qué se pierde al eliminar un contenedor](03-lab-ciclo-de-vida.md), que se puede hacer sin haber seguido esta demostración.
