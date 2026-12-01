# Lab — Servicios opcionales con perfiles

[← Página anterior](03-lab-compose-para-desarrollo.md) · [Siguiente página →](../M05-desarrollo-pruebas-diagnostico/README.md)

En este lab practicas los **[perfiles](../glosario/04-compose.md#perfil) de [Compose](../glosario/04-compose.md#docker-compose)** organizando una aplicación con API, base de datos y
un servicio auxiliar (`ejercicios/M04-04-perfiles/`). La API y PostgreSQL arrancan siempre; Adminer,
una interfaz web para consultar la base de datos, solo cuando alguien la pide con el perfil
`herramientas`. Ves cómo se activa un perfil, qué pasa al apagar sin él y cómo una tarea de usar y
tirar también cabe en un perfil.

### Objetivo

Comprender qué son los perfiles de Compose: cómo funcionan, cómo deben ser, cómo se detectan sus
debilidades y cómo se mejoran.

### Punto de partida

- Codespace del curso abierto (**Terminal → New Terminal**).
- Ejercicio: `ejercicios/M04-04-perfiles/`, con la API (`app.py`: `GET` y `POST /mensajes`), su
  `Dockerfile` y un `compose.yaml` con `api` y `db` (con [health check](../glosario/04-compose.md#health-check)). Adminer lo añades tú. La
  solución está en `solucion/`.
- Puertos del host: `8044` (API) y `8144` (Adminer). Imagen: `mensajes:m04-04`.
- Credenciales de la base de datos de ejemplo: usuario `curso`, contraseña `curso`, base de datos `curso`.

```bash
# Entra en la carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M04-04-perfiles
```

Si repites el lab, deja limpio todo el proyecto, **incluidos** los servicios de cualquier perfil:

```bash
# Elimina contenedores de todos los perfiles, red y volumen de este proyecto
docker compose --profile '*' down -v
```

### Qué está pasando

Alrededor de una aplicación suele haber servicios que no todo el mundo necesita siempre: un cliente
web de la base de datos, un servidor de correo falso, un generador de carga, un script que mete datos
de prueba. Si van en el `compose.yaml` sin más, arrancan cada vez y consumen memoria y puertos; si van
en otro fichero, se desincronizan.

Un **perfil** es una etiqueta en un servicio: `profiles: [herramientas]`. Un servicio con perfil no
arranca salvo que se active ese perfil; uno sin perfil arranca siempre.

| Servicio | Papel en una aplicación real | Perfil |
|----------|------------------------------|--------|
| `api` | Lo que programas | ninguno: siempre |
| `db` | La dependencia que necesita la API | ninguno: siempre |
| `adminer` | Herramienta para mirar los datos mientras desarrollas | `herramientas` |
| `semilla` (en el reto) | [Tarea puntual](../glosario/04-compose.md#docker-compose-run) que carga datos de prueba | `datos` |

### 1 — Levantar la aplicación base

Abre `compose.yaml` con `code compose.yaml`: dos servicios, `api` y `db`, la API esperando a la salud
de la base de datos. Construye y levanta:

```bash
# Construye la imagen de la API
docker compose build
```

```text
 mensajes:m04-04  Built
```

(Última línea de la salida.)

```bash
# Levanta API y base de datos
docker compose up -d
```

**Resultado esperado:**

```text
 Network m04-04-perfiles_default  Creating
 Network m04-04-perfiles_default  Created
 Volume m04-04-perfiles_datos  Creating
 Volume m04-04-perfiles_datos  Created
 Container m04-04-perfiles-db-1  Creating
 Container m04-04-perfiles-db-1  Created
 Container m04-04-perfiles-api-1  Creating
 Container m04-04-perfiles-api-1  Created
 Container m04-04-perfiles-db-1  Starting
 Container m04-04-perfiles-db-1  Started
 Container m04-04-perfiles-db-1  Waiting
 Container m04-04-perfiles-db-1  Healthy
 Container m04-04-perfiles-api-1  Starting
 Container m04-04-perfiles-api-1  Started
```

```bash
# Espera un par de segundos: la tabla está vacía
curl -sS localhost:8044/mensajes
```

```text
[]
```

### 2 — Añadir Adminer con un perfil

Añades el servicio auxiliar. En `compose.yaml`, pega este bloque dentro de `services:`, debajo del
servicio `db` (antes del `volumes:` final):

```yaml
  adminer:
    image: adminer:5
    profiles: [herramientas]         # solo arranca si se activa este perfil
    ports:
      - "8144:8080"
    environment:
      ADMINER_DEFAULT_SERVER: db     # servidor que Adminer propone en su formulario
    depends_on:
      db:
        condition: service_healthy
```

| Clave | Qué hace |
|-------|----------|
| `profiles: [herramientas]` | Deja el servicio fuera del arranque normal |
| `ports: "8144:8080"` | Adminer escucha en el `8080` del contenedor; en el host, el segundo puerto del lab |
| `ADMINER_DEFAULT_SERVER: db` | Rellena el campo del servidor con el [nombre del servicio](../glosario/04-compose.md#servicio) de la base de datos |

### 3 — Ver qué servicios activa cada perfil

Antes de arrancar, preguntas a Compose qué servicios entran en cada caso:

```bash
# Servicios sin activar ningún perfil
docker compose config --services
```

```text
db
api
```

```bash
# Servicios con el perfil herramientas
docker compose --profile herramientas config --services
```

```text
db
adminer
api
```

```bash
# Perfiles que existen en el fichero
docker compose config --profiles
```

```text
herramientas
```

**Cómo se lee:** sin perfil, `adminer` ni siquiera forma parte del modelo.

### 4 — Arrancar sin el perfil

Vuelves a lanzar el arranque normal, el que haría cualquiera del equipo:

```bash
# Arranque normal, sin perfiles
docker compose up -d
```

**Resultado esperado:**

```text
 Container m04-04-perfiles-db-1  Running
 Container m04-04-perfiles-api-1  Running
 Container m04-04-perfiles-db-1  Waiting
 Container m04-04-perfiles-db-1  Healthy
```

```bash
# Contenedores del proyecto
docker compose ps
```

```text
NAME                    IMAGE                COMMAND                  SERVICE   CREATED         STATUS                   PORTS
m04-04-perfiles-api-1   mensajes:m04-04      "gunicorn --bind 0.0…"   api       6 seconds ago   Up 3 seconds             0.0.0.0:8044->8000/tcp, [::]:8044->8000/tcp
m04-04-perfiles-db-1    postgres:16-alpine   "docker-entrypoint.s…"   db        6 seconds ago   Up 5 seconds (healthy)   5432/tcp
```

Adminer está en el fichero, pero no ha arrancado.

### 5 — Arrancar con el perfil

```bash
# Arranque con el perfil herramientas
docker compose --profile herramientas up -d
```

**Resultado esperado** (la línea `Waiting`/`Healthy` sale dos veces, una por cada servicio que espera a `db`):

```text
 Container m04-04-perfiles-db-1  Running
 Container m04-04-perfiles-api-1  Running
 Container m04-04-perfiles-adminer-1  Creating
 Container m04-04-perfiles-adminer-1  Created
 Container m04-04-perfiles-db-1  Waiting
 Container m04-04-perfiles-db-1  Waiting
 Container m04-04-perfiles-db-1  Healthy
 Container m04-04-perfiles-db-1  Healthy
 Container m04-04-perfiles-adminer-1  Starting
 Container m04-04-perfiles-adminer-1  Started
```

```bash
# Contenedores del proyecto
docker compose ps
```

```text
NAME                        IMAGE                COMMAND                  SERVICE   CREATED         STATUS                   PORTS
m04-04-perfiles-adminer-1   adminer:5            "entrypoint.sh docke…"   adminer   2 seconds ago   Up 2 seconds             0.0.0.0:8144->8080/tcp, [::]:8144->8080/tcp
m04-04-perfiles-api-1       mensajes:m04-04      "gunicorn --bind 0.0…"   api       8 seconds ago   Up 5 seconds             0.0.0.0:8044->8000/tcp, [::]:8044->8000/tcp
m04-04-perfiles-db-1        postgres:16-alpine   "docker-entrypoint.s…"   db        8 seconds ago   Up 8 seconds (healthy)   5432/tcp
```

**Cómo se lee:** `api` y `db` siguen `Running` (no se tocan); solo se crea `adminer`.

### 6 — Comprobar Adminer desde la terminal

Adminer es una página web. Desde la terminal compruebas que responde y que propone `db` como servidor:

```bash
# Título de la página de Adminer
curl -sS localhost:8144 | grep -o '<title>.*</title>'
```

```text
<title>Login - Adminer</title>
```

```bash
# Campo del servidor en el formulario de entrada
curl -sS localhost:8144 | grep -o 'name="auth\[server\]"[^>]*'
```

```text
name="auth[server]" value="db" title="hostname[:port] or :socket" placeholder="localhost" autocapitalize="off"
```

`value="db"` es lo que ha puesto `ADMINER_DEFAULT_SERVER`.

### 7 — Ver los datos en Adminer

Guarda antes un mensaje a través de la API, para tener algo que mirar:

```bash
# Guarda un mensaje
curl -sS -X POST localhost:8044/mensajes -H 'Content-Type: application/json' -d '{"texto": "Visto desde Adminer"}'
```

```text
{"id":1,"texto":"Visto desde Adminer"}
```

Ahora en el navegador:

1. En el panel inferior de VS Code, abre la pestaña **Puertos** (**Ports** si VS Code está en inglés) y pulsa el globo («Abrir en el navegador») del puerto `8144`.
2. En **Motor de base de datos**, elige `PostgreSQL` (por defecto sale `MySQL / MariaDB`).
3. Deja **Servidor** en `db`.
4. En **Usuario** escribe `curso`; en **Contraseña**, `curso`; en **Base de datos**, `curso`.
5. Pulsa **Login**.

Adminer sale en el idioma de tu navegador; en inglés, los campos son **System**, **Server**,
**Username**, **Password** y **Database**. El idioma se cambia arriba a la izquierda, en **Idioma**.
6. En la lista de tablas de la izquierda, pulsa `mensajes` y después **Select data**.

**Resultado esperado:** una tabla con la fila `1 | Visto desde Adminer`.

Adminer llega a PostgreSQL por el nombre `db` porque está en la misma red del proyecto; la base de
datos sigue sin [puerto publicado](../glosario/01-contenedores.md#publicacion-de-puertos) en el host.

### 8 — Activar el perfil con una variable

Escribir `--profile` en cada comando cansa y se olvida. La variable `COMPOSE_PROFILES` hace lo mismo
para todos los comandos que la vean. Para probarla, quitas primero el contenedor de Adminer:

```bash
# Para Adminer
docker compose stop adminer
```

```bash
# Elimina el contenedor de Adminer (sin preguntar)
docker compose rm -f adminer
```

```text
Going to remove m04-04-perfiles-adminer-1
 Container m04-04-perfiles-adminer-1  Removing
 Container m04-04-perfiles-adminer-1  Removed
```

```bash
# El perfil, activado por variable de entorno
COMPOSE_PROFILES=herramientas docker compose up -d
```

**Resultado esperado:**

```text
 Container m04-04-perfiles-db-1  Running
 Container m04-04-perfiles-adminer-1  Creating
 Container m04-04-perfiles-api-1  Running
 Container m04-04-perfiles-adminer-1  Created
 Container m04-04-perfiles-db-1  Waiting
 Container m04-04-perfiles-db-1  Waiting
 Container m04-04-perfiles-db-1  Healthy
 Container m04-04-perfiles-db-1  Healthy
 Container m04-04-perfiles-adminer-1  Starting
 Container m04-04-perfiles-adminer-1  Started
```

Si la exportas (`export COMPOSE_PROFILES=herramientas`), vale para toda la terminal; también se puede
poner en un fichero `.env` junto al `compose.yaml`.

### 9 — Apagar sin el perfil

Apagas como siempre, sin pensar en perfiles:

```bash
# Apaga el proyecto
docker compose down
```

**Resultado esperado:**

```text
 Container m04-04-perfiles-api-1  Stopping
 Container m04-04-perfiles-api-1  Stopped
 Container m04-04-perfiles-api-1  Removing
 Container m04-04-perfiles-api-1  Removed
 Container m04-04-perfiles-db-1  Stopping
 Container m04-04-perfiles-db-1  Stopped
 Container m04-04-perfiles-db-1  Removing
 Container m04-04-perfiles-db-1  Removed
 Network m04-04-perfiles_default  Removing
 Network m04-04-perfiles_default  Resource is still in use
```

```bash
# ¿Qué queda del proyecto?
docker compose ps -a
```

```text
NAME                        IMAGE       COMMAND                  SERVICE   CREATED        STATUS                  PORTS
m04-04-perfiles-adminer-1   adminer:5   "entrypoint.sh docke…"   adminer   1 second ago   Up Less than a second   0.0.0.0:8144->8080/tcp, [::]:8144->8080/tcp
```

**Cómo se lee:** sin el perfil activo, `down` no ve a `adminer`: lo deja encendido, con su puerto
`8144`, y por eso la red no se puede borrar (`Resource is still in use`).

### 10 — Apagar con el perfil

```bash
# Apaga también los servicios del perfil herramientas
docker compose --profile herramientas down
```

**Resultado esperado:**

```text
 Container m04-04-perfiles-adminer-1  Stopping
 Container m04-04-perfiles-adminer-1  Stopped
 Container m04-04-perfiles-adminer-1  Removing
 Container m04-04-perfiles-adminer-1  Removed
 Network m04-04-perfiles_default  Removing
 Network m04-04-perfiles_default  Removed
```

```bash
# Ya no queda nada del proyecto
docker compose ps -a
```

```text
NAME      IMAGE     COMMAND   SERVICE   CREATED   STATUS    PORTS
```

El [volumen](../glosario/03-datos-red-configuracion.md#volumen) `datos` sigue ahí (no has usado `-v`), con el mensaje dentro.

## Comprueba tu entendimiento

**Sin perfil no existe**
Ejecuta `docker compose config --services` y `docker compose --profile herramientas config --services`.
→ La primera lista tiene `db` y `api`; la segunda, además, `adminer`.

**Apagar sin dejar restos**
Levanta con `docker compose --profile herramientas up -d` y apaga con `docker compose --profile '*' down`.
→ Se eliminan `adminer`, `api` y `db`, y la red sale `Removed`, no `Resource is still in use`.

## Investiga

**¿Cómo decide Compose qué perfil está activo?** La fuente es la documentación del propio comando:

```bash
# Opciones globales de docker compose, entre ellas --profile
docker compose --help | grep -i profile
```

```text
      --profile stringArray        Specify a profile to enable
```

`stringArray`: se puede repetir (`--profile herramientas --profile datos`).

Busca también `COMPOSE_PROFILES` en la página oficial de [variables de entorno](../glosario/01-contenedores.md#variable-de-entorno) de Compose. Las tres
formas de activar un perfil son `--profile`, `COMPOSE_PROFILES` y nombrar el servicio en el comando:
esta última la pruebas en Experimenta.

## Experimenta

Vas a arrancar **solo** Adminer por su nombre, sin `--profile` y con el proyecto apagado. Antes de
ejecutar, **predice**: ¿dará error porque su perfil no está activo? ¿Arrancará `db`? ¿Y `api`?

```bash
# Arranca un servicio con perfil nombrándolo
docker compose up -d adminer
```

**Resultado esperado:**

```text
 Network m04-04-perfiles_default  Creating
 Network m04-04-perfiles_default  Created
 Volume m04-04-perfiles_datos  Creating
 Volume m04-04-perfiles_datos  Created
 Container m04-04-perfiles-db-1  Creating
 Container m04-04-perfiles-db-1  Created
 Container m04-04-perfiles-adminer-1  Creating
 Container m04-04-perfiles-adminer-1  Created
 Container m04-04-perfiles-db-1  Starting
 Container m04-04-perfiles-db-1  Started
 Container m04-04-perfiles-db-1  Waiting
 Container m04-04-perfiles-db-1  Healthy
 Container m04-04-perfiles-adminer-1  Starting
 Container m04-04-perfiles-adminer-1  Started
```

(Si el volumen ya existía de los pasos anteriores, no aparecen las dos líneas `Volume …`.)

```bash
# Servicios en marcha y su estado
docker compose ps --format 'table {{.Service}}\t{{.Status}}'
```

```text
SERVICE   STATUS
adminer   Up Less than a second
db        Up 2 seconds (healthy)
```

**Cómo se lee:** nombrar un servicio en el comando activa su perfil, y Compose arranca también sus
dependencias (`db`), pero nada más: `api` no está porque nadie la ha pedido. Apágalo con
`docker compose --profile herramientas down`.

## Reto

### 1 — Datos de prueba bajo demanda

**La situación:** para probar la API, el equipo mete a mano mensajes de prueba con `curl` cada vez que
levanta el entorno vacío. Alguien propone un servicio que los cargue, pero sin que se ejecute en cada
`docker compose up`.

**Qué haces:** añade a `compose.yaml` un servicio `semilla`, con la imagen `postgres:16-alpine` (trae
el cliente `psql`) y el perfil `datos`, que cree la tabla `mensajes` si no existe e inserte dos filas.
Con la aplicación levantada (`docker compose up -d`), ejecútalo **una vez** como tarea de usar y tirar
y comprueba que la API devuelve los mensajes nuevos.

**Pistas:** `command:` acepta una lista; `psql` admite varios `--command=…` seguidos, y la contraseña
la lee de la variable `PGPASSWORD`. El servicio debe esperar a la salud de `db`. Para lanzar una tarea
y borrar su contenedor al terminar: `docker compose run --rm <servicio>`. La tabla es
`mensajes (id serial PRIMARY KEY, texto text NOT NULL)`.

**Lo que buscas:** `INSERT 0 2` en la salida de la tarea, las dos filas en `curl -sS localhost:8044/mensajes`,
`datos` en `docker compose config --profiles` y ningún contenedor `semilla` en `docker compose ps -a`.

<details>
<summary>Ver solución</summary>

El servicio, dentro de `services:`:

```yaml
  semilla:
    image: postgres:16-alpine
    profiles: [datos]                # tarea de usar y tirar: solo cuando se pide
    environment:
      PGPASSWORD: curso
    command:
      - psql
      - --host=db
      - --username=curso
      - --dbname=curso
      - --command=CREATE TABLE IF NOT EXISTS mensajes (id serial PRIMARY KEY, texto text NOT NULL);
      - --command=INSERT INTO mensajes (texto) VALUES ('Dato de prueba 1'), ('Dato de prueba 2');
    depends_on:
      db:
        condition: service_healthy
```

```bash
# Perfiles del fichero
docker compose config --profiles
```

```text
datos
herramientas
```

```bash
# Ejecuta la tarea una vez; run activa su perfil por nombrarla
docker compose run --rm semilla
```

```text
 Container m04-04-perfiles-db-1  Running
CREATE TABLE
NOTICE:  relation "mensajes" already exists, skipping
INSERT 0 2
```

```bash
# La API ve los datos de prueba
curl -sS localhost:8044/mensajes
```

Los mensajes que ya tuvieras salen antes que los dos nuevos:

```text
[{"id":1,"texto":"Visto desde Adminer"},{"id":2,"texto":"Dato de prueba 1"},{"id":3,"texto":"Dato de prueba 2"}]
```

```bash
# Ningún contenedor de semilla: run --rm lo ha borrado
docker compose ps -a --format 'table {{.Service}}\t{{.Status}}'
```

```text
SERVICE   STATUS
api       Up 3 seconds
db        Up 5 seconds (healthy)
```

`NOTICE … already exists, skipping` sale porque la API ya había creado la tabla; el `IF NOT EXISTS`
hace que la tarea funcione tanto con la tabla creada como sin ella. Cada `run` inserta dos filas más:
no es idempotente, y por eso se lanza a mano y no en cada `up`.

**La regla:** los perfiles no son solo para servicios que se quedan encendidos; también sirven para
tareas puntuales del proyecto (cargar datos, migrar, generar carga) que viven en el mismo fichero y se
lanzan con `docker compose run --rm`.

</details>

### Cierre

Deja limpio el ejercicio, con todos los perfiles:

```bash
# Elimina contenedores de todos los perfiles, red y volumen de este proyecto
docker compose --profile '*' down -v
```

```bash
# Elimina la imagen construida en este lab
docker rmi mensajes:m04-04
```

## Errores frecuentes

| Síntoma | Causa probable | Cómo arreglarlo |
|---------|----------------|-----------------|
| `docker compose up -d` no arranca Adminer | Es lo esperado: su perfil no está activo | `docker compose --profile herramientas up -d` |
| `Network m04-04-perfiles_default  Resource is still in use` al hacer `down` | Un servicio de un perfil sigue encendido y `down` sin perfil no lo ve | `docker compose --profile herramientas down` (o `--profile '*'`) |
| `Bind for 0.0.0.0:8144 failed: port is already allocated` | Quedó vivo un Adminer de una pasada anterior o de la solución (proyecto `m04-04-solucion`) | `docker compose ls` y `docker compose -p m04-04-solucion --profile '*' down -v` |
| Adminer responde `Connection refused` al pulsar **Login** | En **Motor de base de datos** (**System**) sigue `MySQL / MariaDB`: intenta hablar MySQL con `db` | Elige `PostgreSQL` antes de pulsar **Login** |
| `docker compose run semilla` deja contenedores `m04-04-perfiles-semilla-run-…` en `Exited (0)` en `ps -a` | Falta `--rm`; y `down` no borra los contenedores de `run` | `docker compose run --rm semilla`; borra los que sobren con `docker compose --profile '*' down --remove-orphans` |
| `COMPOSE_PROFILES` parece no hacer nada | La exportaste en otra terminal | Ponla delante del comando o `export COMPOSE_PROFILES=herramientas` en la terminal que usas |
| Desde la terminal la API responde, pero Adminer o la API no llegan a `db` (timeout) | Reglas de red de Docker del Codespace que bloquean las redes de Compose | `bash scripts/red-docker-codespace.sh` desde la raíz del repositorio (ver abajo) |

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

### Qué son los perfiles de Compose

Etiquetas que dejan un servicio fuera del arranque normal. Un fichero describe toda la aplicación
(lo que siempre corre y lo opcional) y cada persona o [pipeline](../glosario/06-publicacion-seguridad.md#pipeline) activa lo que necesita:

```text
compose.yaml
  api       (sin perfil)       → siempre
  db        (sin perfil)       → siempre
  adminer   [herramientas]     → --profile herramientas · COMPOSE_PROFILES · up adminer
  semilla   [datos]            → docker compose run --rm semilla
```

### Cómo deben ser

| Requisito | En el lab |
|-----------|-----------|
| Lo imprescindible, sin perfil | `api` y `db` arrancan con un `docker compose up -d` a secas |
| Lo opcional, con un perfil de nombre claro | `adminer` en `herramientas`, `semilla` en `datos` |
| El auxiliar usa la red del proyecto y no obliga a publicar la base de datos | Adminer llega a `db` por nombre; `db` sigue sin puerto en el host |
| Apagado completo | `docker compose --profile '*' down -v` |

### Dónde se rompe y cómo lo has detectado

| Fallo | Cómo lo has visto | Qué provoca |
|-------|-------------------|-------------|
| `down` sin el perfil | `adminer` sigue `Up` y `Resource is still in use` | Contenedores y puertos huérfanos que chocan en el siguiente arranque |
| Esperar que `up adminer` falle sin perfil | Arrancan `adminer` y `db` | Servicios en marcha que no se esperaban |
| Tarea no idempotente en el arranque normal | Cada `run` de `semilla` inserta dos filas más | Datos duplicados si se lanzara en cada `up` |

### Cómo se perfecciona

- Pon `COMPOSE_PROFILES` en un `.env` local (no versionado) si siempre trabajas con las herramientas.
- Apaga con `--profile '*'` en scripts y en el cierre de cada sesión.
- Las tareas de un perfil, idempotentes (`IF NOT EXISTS`, `ON CONFLICT DO NOTHING`) para que repetirlas no ensucie.
- Los auxiliares, con versión fijada (`adminer:5`) como el resto de imágenes.

### En una frase

> 🔑 Un perfil deja en el mismo `compose.yaml` los servicios que no todos necesitan siempre: no arrancan hasta que se piden, y tampoco se apagan si al hacer `down` no se piden.
