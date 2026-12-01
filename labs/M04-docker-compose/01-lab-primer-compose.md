# Lab — Primer compose.yaml

[← Página anterior](00-de-comandos-a-compose.md) · [Siguiente página →](02-lab-dependencias-y-healthchecks.md)

En este lab practicas el **[proyecto Compose](../glosario/04-compose.md#proyecto-compose) y su ciclo de vida** escribiendo desde cero el
`compose.yaml` de una API de mensajes con su PostgreSQL (`ejercicios/M04-01-primer-compose/`): un
servicio que se construye con su [Dockerfile](../glosario/02-imagenes.md#dockerfile), otro que usa una imagen pública, una red y un [volumen](../glosario/03-datos-red-configuracion.md#volumen)
con nombre. Después lo levantas, lo consultas, lo paras y lo destruyes, y compruebas qué pasa con los
datos en cada caso.

### Objetivo

Comprender qué es un proyecto [Compose](../glosario/04-compose.md#docker-compose) y su ciclo de vida: cómo funciona, cómo debe ser, cómo se
detectan sus debilidades y cómo se mejora.

### Punto de partida

- Codespace del curso abierto (**Terminal → New Terminal**).
- Ejercicio: `ejercicios/M04-01-primer-compose/`, con la API (`app.py`), su `Dockerfile` y su
  `requirements.txt`. **No** hay `compose.yaml`: lo escribes tú. La solución completa está en `solucion/`.
- Puerto del host: `8041`. Imagen: `mensajes:m04-01`. Credenciales de la base de datos de ejemplo: `curso` / `curso` / `curso`.

```bash
# Entra en la carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M04-01-primer-compose
```

Si repites el lab, deja limpio lo de la vez anterior (solo afecta a este proyecto):

```bash
# Elimina contenedores, red y volumen de este proyecto, si existen
docker compose down -v
```

### Qué está pasando

En un proyecto real, «arrancar el entorno» suele ser una página de la wiki con comandos que hay que
copiar en orden. Compose sustituye esa página por un fichero: describe **qué servicios** forman la
aplicación y **cómo** se conectan, y la herramienta se encarga de crearlos, conectarlos y destruirlos
como un conjunto llamado **proyecto**.

| En un proyecto real | En este laboratorio |
|---------------------|---------------------|
| El servicio que programas, con su Dockerfile | `api`: Flask + gunicorn, construida con `build: .` |
| Una dependencia que no programas | `db`: `postgres:16-alpine` |
| La red privada entre ellos | `interna` |
| Los datos que deben sobrevivir a una actualización | volumen `datos` |
| «Arrancar el entorno» / «tirarlo» | `docker compose up -d` / `docker compose down` |

La API tiene tres rutas: `GET /` (estado), `GET /mensajes` (lista) y `POST /mensajes` (guarda uno).
Lee la cadena de conexión de la variable `DATABASE_URL`: no sabe dónde corre la base de datos hasta que
alguien se lo dice.

### 1 — Ver qué hay en la carpeta

Antes de escribir el fichero, comprueba con qué cuentas: el código y su Dockerfile.

```bash
# Lista los ficheros del ejercicio, incluidos los ocultos
ls -A
```

**Resultado esperado:**

```text
.dockerignore
Dockerfile
app.py
requirements.txt
solucion
```

Abre `app.py` con `code app.py` y busca la línea que lee la [variable de entorno](../glosario/01-contenedores.md#variable-de-entorno):

```python
# La conexión llega por variable de entorno: la API no sabe dónde corre la base de datos
DATABASE_URL = os.environ["DATABASE_URL"]
```

### 2 — Escribir el compose.yaml

Describes los dos servicios, la red y el volumen. Crea el fichero `compose.yaml`:

```bash
# Crea y abre el fichero en el editor
code compose.yaml
```

Pega este contenido y guarda:

```yaml
# API de mensajes + PostgreSQL

services:
  api:
    build: .                      # construye la imagen con el Dockerfile de esta carpeta
    image: mensajes:m04-01        # y le pone este nombre
    ports:
      - "8041:8000"               # puerto del host : puerto del contenedor
    environment:
      DATABASE_URL: postgresql://curso:curso@db:5432/curso
    networks:
      - interna
    depends_on:
      - db                        # arranca db antes que api

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: curso
      POSTGRES_PASSWORD: curso
      POSTGRES_DB: curso
    volumes:
      - datos:/var/lib/postgresql/data
    networks:
      - interna

networks:
  interna:

volumes:
  datos:
```

| Clave | Qué describe |
|-------|--------------|
| `services:` | Los contenedores de la aplicación; cada clave (`api`, `db`) es un servicio y también su nombre en la red |
| `build:` + `image:` | Construir con el Dockerfile de `.` y etiquetar el resultado como `mensajes:m04-01` |
| `image:` (solo) | Usar una imagen ya hecha, sin construir |
| `ports:` | Publicar el `8000` del contenedor en el `8041` del host |
| `environment:` | Variables de entorno; en `DATABASE_URL`, el host es `db`, el [nombre del servicio](../glosario/04-compose.md#servicio) |
| `networks:` / `volumes:` de arriba | Se declaran una vez y los servicios los usan por su nombre |

### 3 — Validar el fichero

Antes de arrancar nada, pides a Compose que lea el fichero y te diga qué ha entendido. Si hubiera un
error de sangría o una clave mal escrita, aparecería aquí.

```bash
# Lista los servicios que ha encontrado Compose
docker compose config --services
```

**Resultado esperado:**

```text
db
api
```

```bash
# Lista los volúmenes declarados
docker compose config --volumes
```

```text
datos
```

**Cómo se lee:** `db` sale antes que `api` porque Compose ordena los servicios según `depends_on`.

### 4 — Construir la imagen de la API

El servicio `api` tiene `build:`, así que su imagen se construye desde el Dockerfile. Lo haces como
paso propio para ver qué produce.

```bash
# Construye las imágenes de los servicios que tienen build:
docker compose build
```

**Resultado esperado** (final de la salida; la primera vez descarga la [imagen base](../glosario/02-imagenes.md#imagen-base) e instala las dependencias):

```text
#13 exporting to image
#13 exporting layers 0.1s done
#13 writing image sha256:cf7b44418073aa82aef386af2352ce0fa4fd21d34821484ce1fc71ac2194494d done
#13 naming to docker.io/library/mensajes:m04-01 done
#13 DONE 0.1s

#14 resolving provenance for metadata file
#14 DONE 0.0s
 mensajes:m04-01  Built
```

```bash
# Comprueba que la imagen existe con el nombre de image:
docker images mensajes
```

```text
REPOSITORY   TAG       IMAGE ID       CREATED              SIZE
mensajes     m04-01    cf7b44418073   About a minute ago   147MB
```

### 5 — Levantar el proyecto

Creas la red, el volumen y los dos contenedores con un solo comando, en segundo plano (`-d`).

```bash
# Crea y arranca todo lo que describe compose.yaml
docker compose up -d
```

**Resultado esperado:**

```text
 Network m04-01-primer-compose_interna  Creating
 Network m04-01-primer-compose_interna  Created
 Volume m04-01-primer-compose_datos  Creating
 Volume m04-01-primer-compose_datos  Created
 Container m04-01-primer-compose-db-1  Creating
 Container m04-01-primer-compose-db-1  Created
 Container m04-01-primer-compose-api-1  Creating
 Container m04-01-primer-compose-api-1  Created
 Container m04-01-primer-compose-db-1  Starting
 Container m04-01-primer-compose-db-1  Started
 Container m04-01-primer-compose-api-1  Starting
 Container m04-01-primer-compose-api-1  Started
```

**Cómo se lee:** todo lleva el prefijo `m04-01-primer-compose`, el nombre de la carpeta en minúsculas:
es el **nombre del proyecto**. La red y el volumen se llaman `<proyecto>_<nombre>`; los contenedores,
`<proyecto>-<servicio>-1`. Y el orden es el de `depends_on`: primero `db`, después `api`.

### 6 — Ver el estado del conjunto

```bash
# Contenedores de este proyecto
docker compose ps
```

**Resultado esperado** (los tiempos cambian):

```text
NAME                          IMAGE                COMMAND                  SERVICE   CREATED         STATUS         PORTS
m04-01-primer-compose-api-1   mensajes:m04-01      "gunicorn --bind 0.0…"   api       4 seconds ago   Up 3 seconds   0.0.0.0:8041->8000/tcp, [::]:8041->8000/tcp
m04-01-primer-compose-db-1    postgres:16-alpine   "docker-entrypoint.s…"   db        4 seconds ago   Up 3 seconds   5432/tcp
```

| Columna | En este proyecto |
|---------|------------------|
| `SERVICE` | El nombre del servicio en `compose.yaml` (con él se dan las órdenes: `logs api`, `exec db`) |
| `PORTS` de `api` | `8041` del host → `8000` del contenedor |
| `PORTS` de `db` | `5432/tcp` sin flecha: escucha dentro de la red, pero no está publicado en el host |

### 7 — Usar la API

Compruebas que la API responde y que llega a la base de datos: guardas un mensaje y lo lees.

```bash
# Estado de la API
curl -s localhost:8041/
```

```text
{"estado":"ok","servicio":"mensajes"}
```

```bash
# Lista los mensajes: la tabla está vacía
curl -s localhost:8041/mensajes
```

```text
[]
```

```bash
# Guarda un mensaje
curl -s -X POST localhost:8041/mensajes -H 'Content-Type: application/json' -d '{"texto": "Hola desde Compose"}'
```

```text
{"id":1,"texto":"Hola desde Compose"}
```

```bash
# Lista los mensajes
curl -s localhost:8041/mensajes
```

```text
[{"id":1,"texto":"Hola desde Compose"}]
```

También puedes abrir la pestaña **Puertos** (**Ports** si VS Code está en inglés) del panel inferior y pulsar el globo («Abrir en el
navegador») del puerto `8041`, y añadir `/mensajes` a la dirección.

### 8 — Leer los logs de un servicio

Los logs de cada servicio se consultan por su nombre, sin saber cómo se llama el contenedor.

```bash
# Logs de la API
docker compose logs api
```

**Resultado esperado** (fechas y direcciones cambian):

```text
api-1  | [2026-11-30 21:17:56 +0000] [1] [INFO] Starting gunicorn 23.0.0
api-1  | [2026-11-30 21:17:56 +0000] [1] [INFO] Listening at: http://0.0.0.0:8000 (1)
api-1  | [2026-11-30 21:17:56 +0000] [1] [INFO] Using worker: sync
api-1  | [2026-11-30 21:17:56 +0000] [7] [INFO] Booting worker with pid: 7
api-1  | 172.22.0.1 - - [30/Nov/2026:21:18:00 +0000] "GET / HTTP/1.1" 200 38 "-" "curl/8.18.0"
api-1  | 172.22.0.1 - - [30/Nov/2026:21:18:00 +0000] "GET /mensajes HTTP/1.1" 200 3 "-" "curl/8.18.0"
api-1  | 172.22.0.1 - - [30/Nov/2026:21:18:00 +0000] "POST /mensajes HTTP/1.1" 201 38 "-" "curl/8.18.0"
api-1  | 172.22.0.1 - - [30/Nov/2026:21:18:00 +0000] "GET /mensajes HTTP/1.1" 200 40 "-" "curl/8.18.0"
```

Cada línea lleva delante el servicio (`api-1`). Sin nombre de servicio, `docker compose logs` mezcla
los de todos; con `--tail 5` ves solo las últimas líneas.

### 9 — Entrar en un servicio

Compruebas el dato directamente en PostgreSQL, ejecutando `psql` dentro del servicio `db`:

```bash
# Consulta la tabla desde dentro del contenedor de la base de datos
docker compose exec db psql -U curso -c 'SELECT * FROM mensajes;'
```

**Resultado esperado:**

```text
 id |       texto        
----+--------------------
  1 | Hola desde Compose
(1 row)
```

Y compruebas desde la API qué es `db` para ella:

```bash
# Resuelve el nombre del servicio db desde dentro de la API
docker compose exec api python -c 'import socket; print(socket.gethostbyname("db"))'
```

```text
172.22.0.2
```

**Cómo se lee:** `db` es un nombre de la red `interna`; la dirección puede cambiar, el nombre no. Por eso
`DATABASE_URL` usa el nombre.

### 10 — Parar y volver a arrancar

`stop` para los contenedores sin eliminarlos; `start` los arranca otra vez tal como estaban.

```bash
# Para los contenedores del proyecto
docker compose stop
```

```text
 Container m04-01-primer-compose-api-1  Stopping
 Container m04-01-primer-compose-api-1  Stopped
 Container m04-01-primer-compose-db-1  Stopping
 Container m04-01-primer-compose-db-1  Stopped
```

```bash
# Contenedores del proyecto, también los parados
docker compose ps -a
```

```text
NAME                          IMAGE                COMMAND                  SERVICE   CREATED          STATUS                              PORTS
m04-01-primer-compose-api-1   mensajes:m04-01      "gunicorn --bind 0.0…"   api       13 seconds ago   Exited (0) Less than a second ago   
m04-01-primer-compose-db-1    postgres:16-alpine   "docker-entrypoint.s…"   db        13 seconds ago   Exited (0) Less than a second ago   
```

Se para en orden inverso al de arranque: primero `api`, que depende de `db`. Sin `-a`, `docker compose ps`
no enseñaría nada.

```bash
# Arranca los mismos contenedores
docker compose start
```

```text
 Container m04-01-primer-compose-db-1  Starting
 Container m04-01-primer-compose-db-1  Started
 Container m04-01-primer-compose-api-1  Starting
 Container m04-01-primer-compose-api-1  Started
```

```bash
# El mensaje sigue ahí
curl -s localhost:8041/mensajes
```

```text
[{"id":1,"texto":"Hola desde Compose"}]
```

### 11 — Destruir el proyecto conservando los datos

`down` elimina contenedores y red, pero **no** los volúmenes con nombre.

```bash
# Elimina contenedores y red del proyecto
docker compose down
```

**Resultado esperado:**

```text
 Container m04-01-primer-compose-api-1  Stopping
 Container m04-01-primer-compose-api-1  Stopped
 Container m04-01-primer-compose-api-1  Removing
 Container m04-01-primer-compose-api-1  Removed
 Container m04-01-primer-compose-db-1  Stopping
 Container m04-01-primer-compose-db-1  Stopped
 Container m04-01-primer-compose-db-1  Removing
 Container m04-01-primer-compose-db-1  Removed
 Network m04-01-primer-compose_interna  Removing
 Network m04-01-primer-compose_interna  Removed
```

```bash
# El volumen sigue existiendo
docker volume ls --filter name=m04-01
```

```text
DRIVER    VOLUME NAME
local     m04-01-primer-compose_datos
```

Levanta el proyecto otra vez y pide los mensajes:

```bash
# Contenedores nuevos, mismo volumen
docker compose up -d
```

```text
 Network m04-01-primer-compose_interna  Creating
 Network m04-01-primer-compose_interna  Created
 Container m04-01-primer-compose-db-1  Creating
 Container m04-01-primer-compose-db-1  Created
 Container m04-01-primer-compose-api-1  Creating
 Container m04-01-primer-compose-api-1  Created
 Container m04-01-primer-compose-db-1  Starting
 Container m04-01-primer-compose-db-1  Started
 Container m04-01-primer-compose-api-1  Starting
 Container m04-01-primer-compose-api-1  Started
```

```bash
# Espera un par de segundos y lista los mensajes
curl -s localhost:8041/mensajes
```

```text
[{"id":1,"texto":"Hola desde Compose"}]
```

**Cómo se lee:** esta vez no aparece `Volume … Created`: el volumen ya existía y el nuevo contenedor
`db` lo ha montado con los datos dentro.

### 12 — Destruir el proyecto con sus datos

`down -v` elimina también los volúmenes del proyecto.

```bash
# Elimina contenedores, red y volúmenes del proyecto
docker compose down -v
```

```text
 Container m04-01-primer-compose-api-1  Stopping
 Container m04-01-primer-compose-api-1  Stopped
 Container m04-01-primer-compose-api-1  Removing
 Container m04-01-primer-compose-api-1  Removed
 Container m04-01-primer-compose-db-1  Stopping
 Container m04-01-primer-compose-db-1  Stopped
 Container m04-01-primer-compose-db-1  Removing
 Container m04-01-primer-compose-db-1  Removed
 Volume m04-01-primer-compose_datos  Removing
 Network m04-01-primer-compose_interna  Removing
 Volume m04-01-primer-compose_datos  Removed
 Network m04-01-primer-compose_interna  Removed
```

```bash
# Levanta de nuevo: volumen vacío
docker compose up -d
```

```text
 Network m04-01-primer-compose_interna  Creating
 Network m04-01-primer-compose_interna  Created
 Volume m04-01-primer-compose_datos  Creating
 Volume m04-01-primer-compose_datos  Created
...
 Container m04-01-primer-compose-api-1  Started
```

(Omitidas las líneas de creación y arranque de los contenedores, iguales que en el paso 5.)

```bash
# Espera un par de segundos y lista los mensajes
curl -s localhost:8041/mensajes
```

```text
[]
```

**Cómo se lee:** la base de datos se ha inicializado desde cero sobre un volumen nuevo. `down -v` es
la forma de volver a empezar limpio; también es la forma de perder los datos sin querer.

## Comprueba tu entendimiento

**El servicio se llama por su nombre**
Ejecuta `docker compose logs db --tail 5`.
→ Las últimas líneas de PostgreSQL, con el prefijo `db-1  |` y `database system is ready to accept connections`; no has tenido que escribir `m04-01-primer-compose-db-1`.

**`ps` es del proyecto, no de Docker**
Ejecuta `docker compose ps` y después `docker ps`.
→ El primero solo enseña `api` y `db` de este proyecto; el segundo, todos los contenedores en marcha del Codespace.

**`down` frente a `down -v`**
Guarda un mensaje con `POST /mensajes`, ejecuta `docker compose down`, `docker compose up -d` y pide `/mensajes`.
→ El mensaje sigue. Repite con `down -v`: la lista vuelve vacía `[]`.

## Investiga

**¿Qué ha entendido Compose de tu fichero?** La fuente en crudo es tu `compose.yaml`; el modelo
completo, con lo que Compose rellena, lo da:

```bash
# Modelo completo del servicio api
docker compose config api
```

Busca en la salida `condition: service_started` bajo `depends_on`, la ruta absoluta en `context:` y
el nombre real de la red: `name: m04-01-primer-compose_interna`.

**¿Qué proyectos Compose tienes vivos?** Si vienes de otros labs, puede haber más de uno.

```bash
# Proyectos Compose en este Docker, con el fichero de cada uno
docker compose ls
```

## Experimenta

Vas a cambiar **solo** el servicio `api` y volver a ejecutar `docker compose up -d`. Antes de
hacerlo, **predice**: ¿qué contenedores se recrean, `api`, `db` o los dos? ¿Se pierden los datos de `db`?

Añade a `environment:` del servicio `api` una variable que gunicorn lee para arrancar dos procesos de trabajo:

```yaml
    environment:
      DATABASE_URL: postgresql://curso:curso@db:5432/curso
      GUNICORN_CMD_ARGS: --workers 2
```

```bash
# Aplica el cambio
docker compose up -d
```

**Resultado esperado:**

```text
 Container m04-01-primer-compose-db-1  Running
 Container m04-01-primer-compose-api-1  Recreate
 Container m04-01-primer-compose-api-1  Recreated
 Container m04-01-primer-compose-api-1  Starting
 Container m04-01-primer-compose-api-1  Started
```

```bash
# Procesos de trabajo de gunicorn
docker compose logs api | grep Booting
```

```text
api-1  | [2026-11-30 21:18:33 +0000] [7] [INFO] Booting worker with pid: 7
api-1  | [2026-11-30 21:18:33 +0000] [8] [INFO] Booting worker with pid: 8
```

**Cómo se lee:** `up -d` compara el fichero con lo que hay: `db` no ha cambiado (`Running`) y solo
`api` se recrea. El contenedor `db` y su volumen no se tocan. Quita la variable
y vuelve a ejecutar `docker compose up -d` para dejar la API como estaba.

## Reto

### 1 — Dos copias del mismo proyecto

**La situación:** un compañero quiere levantar una segunda copia del entorno, con sus propios datos,
para probar una migración sin tocar la tuya. Propone usar el mismo `compose.yaml` con otro nombre de
proyecto: `docker compose -p m04-01-copia up -d`.

**Qué haces:** con tu proyecto en marcha, lanza la copia tal cual, mira qué falla y bórrala con
`docker compose -p m04-01-copia down -v`. Después cambia `compose.yaml` para que el puerto del host
de la API se pueda elegir con una variable `PUERTO_API` y que, si no se da, siga siendo `8041`.
Levanta la copia en el `8141`, guarda en ella un mensaje y comprueba que tu proyecto no lo ve.

**Pistas:** Compose sustituye `${VARIABLE:-valor_por_defecto}` en cualquier valor del fichero. La
variable se puede poner delante del comando: `PUERTO_API=8141 docker compose …`.

**Lo que buscas:** dos proyectos en `docker compose ls`, el mensaje nuevo en `localhost:8141/mensajes`
y no en `localhost:8041/mensajes`.

<details>
<summary>Ver solución</summary>

La copia tal cual crea su red, su volumen y sus contenedores, pero la API no puede [publicar el puerto](../glosario/01-contenedores.md#publicacion-de-puertos):

```text
Error response from daemon: failed to set up container networking: driver failed programming external connectivity on endpoint m04-01-copia-api-1 (36eaa65aa96aff6a8b4d6543b0c243e072df33a50cf0b01d6c8f902be147eceb): Bind for 0.0.0.0:8041 failed: port is already allocated
```

El cambio en `compose.yaml`:

```yaml
    ports:
      - "${PUERTO_API:-8041}:8000"
```

```bash
# La copia, en el 8141 y con su propio nombre de proyecto
PUERTO_API=8141 docker compose -p m04-01-copia up -d
```

```bash
# Un mensaje solo en la copia
curl -s -X POST localhost:8141/mensajes -H 'Content-Type: application/json' -d '{"texto": "Solo en la copia"}'
```

```bash
# Tu proyecto no lo ve
curl -s localhost:8041/mensajes
```

```bash
# Los dos proyectos, con el mismo fichero
docker compose ls --filter name=m04-01
```

```text
{"id":1,"texto":"Solo en la copia"}
[]
NAME                    STATUS              CONFIG FILES
m04-01-copia            running(2)          /workspaces/docker-desarrolladores-101/ejercicios/M04-01-primer-compose/compose.yaml
m04-01-primer-compose   running(2)          /workspaces/docker-desarrolladores-101/ejercicios/M04-01-primer-compose/compose.yaml
```

Cada proyecto tiene su red (`m04-01-copia_interna`) y su volumen (`m04-01-copia_datos`), así que los
datos están separados; lo único que comparten es el host, y en el host un puerto solo puede tenerlo uno.
Bórrala al terminar:

```bash
# Elimina la copia con sus datos
docker compose -p m04-01-copia down -v
```

**La regla:** el nombre del proyecto aísla contenedores, redes y volúmenes; los puertos del host no
se aíslan, así que lo que deba variar entre copias se saca a variables con valor por defecto.

</details>

### Cierre

Deja limpio el ejercicio:

```bash
# Elimina contenedores, red y volumen de este proyecto
docker compose down -v
```

```bash
# Elimina la imagen construida en este lab
docker rmi mensajes:m04-01
```

## Errores frecuentes

| Síntoma | Causa probable | Cómo arreglarlo |
|---------|----------------|-----------------|
| `no configuration file provided: not found` | Estás en otra carpeta o el fichero no se llama `compose.yaml` | `cd /workspaces/docker-desarrolladores-101/ejercicios/M04-01-primer-compose` y `ls` para ver el nombre |
| `yaml: line N: did not find expected key` o `additional properties … not allowed` | Sangría con tabuladores o desalineada, o clave mal escrita | Sangra con espacios, dos por nivel, y valida con `docker compose config --services` |
| `Bind for 0.0.0.0:8041 failed: port is already allocated` | Otro proyecto (este mismo con `-p`, la solución o una pasada anterior) tiene el `8041` | `docker compose ls` para verlo y `docker compose -p <proyecto> down` en el que sobra |
| `curl: (7) Failed to connect to localhost port 8041` | El proyecto no está arrancado o la API ha terminado | `docker compose ps -a` y `docker compose logs api` |
| Los mensajes han desaparecido | Has hecho `down -v` (o la solución usa otro proyecto y otro volumen) | Es lo esperado: `down -v` borra los volúmenes del proyecto |
| Desde la terminal `curl localhost:8041` responde, pero la API no llega a `db` (timeout de conexión en los logs) | En algunos Codespaces las reglas de red de Docker bloquean el tráfico entre contenedores de redes de Compose | Ejecuta `bash scripts/red-docker-codespace.sh` desde la raíz del repositorio (ver abajo) |

Para el último caso:

```bash
# Desde la raíz del repositorio: abre el tráfico entre contenedores de redes de Compose
cd /workspaces/docker-desarrolladores-101 && bash scripts/red-docker-codespace.sh
```

<details>
<summary>Qué hace por dentro (scripts/red-docker-codespace.sh)</summary>

```bash
# En algunos Codespaces conviven reglas de iptables-legacy y de nft. Las legacy dejan
# FORWARD en DROP y solo abren docker0, así que los contenedores de una red de Compose
# (interfaces br-*) no se alcanzan entre sí. Este script abre br-* en esas reglas.
if ! sudo iptables-legacy -S FORWARD 2>/dev/null | grep -q -- '-P FORWARD DROP'; then
  echo "FORWARD legacy no descarta tráfico: no hace falta nada."
  exit 0
fi
for sentido in -i -o; do
  if ! sudo iptables-legacy -C FORWARD "$sentido" br-+ -j ACCEPT 2>/dev/null; then
    sudo iptables-legacy -I FORWARD "$sentido" br-+ -j ACCEPT
  fi
done
echo "Redes de Compose abiertas: los contenedores ya se ven entre sí."
```

</details>

## Conclusiones

### Qué es un proyecto Compose

Un conjunto de contenedores, redes y volúmenes que nacen de un mismo fichero y comparten un nombre de
proyecto (por defecto, la carpeta). Todas las órdenes (`up`, `ps`, `logs`, `exec`, `down`) actúan
sobre ese conjunto y llaman a cada pieza por su **nombre de servicio**.

```text
compose.yaml ──► proyecto m04-01-primer-compose
                  ├─ red      m04-01-primer-compose_interna
                  ├─ volumen  m04-01-primer-compose_datos
                  ├─ api      m04-01-primer-compose-api-1  (8041 → 8000)
                  └─ db       m04-01-primer-compose-db-1   (solo en la red)
```

### Cómo debe ser

| Requisito | En el lab |
|-----------|-----------|
| El servicio propio se construye desde su Dockerfile y tiene nombre de imagen | `build: .` + `image: mensajes:m04-01` |
| Los servicios se encuentran por nombre, no por dirección | `DATABASE_URL` con host `db`; `db` resuelve a `172.22.0.2`, que puede cambiar |
| Solo se publica lo que hay que usar desde fuera | `api` en `8041`; `db` sin puerto en el host |
| Los datos viven en un volumen con nombre | `datos`, que sobrevive a `down` |

### Dónde se rompe y cómo lo has detectado

| Fallo | Cómo lo has visto | Qué provoca |
|-------|-------------------|-------------|
| `down -v` | `/mensajes` devuelve `[]` tras volver a levantar | Pérdida de los datos del proyecto |
| Dos proyectos con el mismo puerto | `port is already allocated` en el reto | La segunda API no arranca |
| `ps` sin `-a` tras `stop` | Lista vacía aunque los contenedores existen | Creer que se han borrado |

### Cómo se perfecciona

- Saca a variables con valor por defecto lo que cambia entre entornos o copias (`${PUERTO_API:-8041}`).
- Revisa siempre con `docker compose config` antes de arrancar un fichero nuevo o modificado.
- Reserva `down -v` para cuando quieras empezar de cero, y que el equipo sepa qué datos borra.
- Haz que la API espere a una base de datos **lista**, no solo arrancada: es el lab [02](02-lab-dependencias-y-healthchecks.md).

### En una frase

> 🔑 Un `compose.yaml` convierte una aplicación de varios contenedores en un proyecto con nombre que se levanta, se consulta y se destruye entero; `down` conserva los volúmenes y `down -v` no.
