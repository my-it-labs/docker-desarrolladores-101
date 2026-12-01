# Lab — Credenciales

[← Página anterior](04-lab-configuracion-externa.md) · [Siguiente página →](../M04-docker-compose/README.md)

En este lab practicas el tratamiento de **credenciales en tiempo de ejecución** con una API Flask y un PostgreSQL (`ejercicios/M03-05-credenciales/`). Primero pasas la contraseña de la base de datos como [variable de entorno](../glosario/01-contenedores.md#variable-de-entorno) y buscas dónde queda a la vista. Después la pasas como un fichero montado [en solo lectura](../glosario/03-datos-red-configuracion.md#solo-lectura), con la [convención](../glosario/03-datos-red-configuracion.md#convencion-file) `*_FILE`, adaptas la API para leerla así y compruebas que el fichero queda [fuera de Git](../glosario/03-datos-red-configuracion.md#gitignore).

### Objetivo

Comprender cómo se tratan las credenciales en tiempo de ejecución: cómo llega una contraseña a un contenedor, cómo debe pasarse, cómo se detecta dónde queda expuesta y cómo se reduce esa exposición.

### Punto de partida

- Una terminal en el Codespace del curso (**Terminal → New Terminal**).
- Ejercicio: `ejercicios/M03-05-credenciales/`, con la API (`app.py`, `requirements.txt`, `Dockerfile`), los datos de ejemplo (`datos.sql`) y un `.gitignore`.
- Base de datos: usuario `curso`, base de datos `curso` y, en este lab, contraseña `s3cr3to-m03`, distinta del usuario para poder buscarla sin confusiones.
- El lab [publica el puerto](../glosario/01-contenedores.md#publicacion-de-puertos) `8035` del Codespace (la API). La base de datos no publica ninguno.

```bash
# Entra en la carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M03-05-credenciales
```

Si repites el lab, borra antes lo que deja (los mensajes `No such container` y `not found` no son un error):

```bash
# Borra los contenedores y la red del lab
docker rm -f m03-cred-db m03-cred-api
docker network rm m03-credenciales
```

### Qué está pasando

Una API necesita la contraseña de su base de datos, y esa contraseña no puede ir en la imagen: la imagen se publica en un registro y la puede descargar cualquiera con acceso. Así que llega al crear el contenedor, igual que el resto de la configuración. La forma más cómoda, una variable de entorno, es también la que más la expone: queda guardada en la configuración del contenedor y la hereda todo proceso hijo.

La alternativa habitual sin un gestor de [secretos](../glosario/03-datos-red-configuracion.md#secreto): la contraseña en un **fichero** del anfitrión, montado en solo lectura en `/run/secrets/`, y una variable que dice **dónde** está, terminada en `_FILE`. La variable ya no contiene el secreto, solo una ruta.

| Pieza | Con variable | Con fichero |
|-------|--------------|-------------|
| PostgreSQL | `POSTGRES_PASSWORD=s3cr3to-m03` | `POSTGRES_PASSWORD_FILE=/run/secrets/db_password` |
| API | `DB_PASSWORD=s3cr3to-m03` | `DB_PASSWORD_FILE=/run/secrets/db_password` |
| Dónde está el secreto | En la configuración del contenedor | En `secretos/db_password.txt`, fuera de Git |

### 1 — Construir la imagen y crear la red

```bash
# Construye la imagen de la API
docker build -t credenciales-api:m03-05 .
```

**Resultado esperado** (extracto final; los hashes cambian):

```text
...
#10 naming to docker.io/library/credenciales-api:m03-05 done
#10 DONE 0.0s
```

```bash
# Red propia para que la API encuentre a la base de datos por nombre
docker network create m03-credenciales
```

**Resultado esperado** (el ID cambia):

```text
71cb734770af831be2f5e91215310b3326aa983826632d775f53178fc013f9fc
```

### 2 — Arrancar los dos con la contraseña en variables

Así se hace a menudo, y así lo vas a hacer primero:

```bash
# PostgreSQL con la contraseña en una variable
docker run -d --name m03-cred-db --network m03-credenciales -e POSTGRES_USER=curso -e POSTGRES_DB=curso -e POSTGRES_PASSWORD=s3cr3to-m03 -v "$PWD/datos.sql":/docker-entrypoint-initdb.d/datos.sql:ro postgres:16-alpine
```

```bash
# La API con la contraseña en una variable
docker run -d --name m03-cred-api --network m03-credenciales -p 8035:8000 -e DB_HOST=m03-cred-db -e DB_USER=curso -e DB_NAME=curso -e DB_PASSWORD=s3cr3to-m03 credenciales-api:m03-05
```

Espera 5 s a que PostgreSQL se inicialice.

```bash
# Estado de la API y de dónde saca la contraseña
curl -s localhost:8035/
```

**Resultado esperado:**

```text
{"db_host":"m03-cred-db","password_desde":"variable DB_PASSWORD","servicio":"tareas"}
```

```bash
# Pide las tareas
curl -s localhost:8035/tareas
```

**Resultado esperado:**

```text
[{"hecha":true,"id":1,"titulo":"Instalar Docker"},{"hecha":false,"id":2,"titulo":"Crear un volumen"},{"hecha":false,"id":3,"titulo":"Recrear el contenedor"}]
```

Funciona. La API cuida de no devolver nunca la contraseña, solo de dónde la ha sacado. Ahora busca dónde se ve.

### 3 — Buscar la contraseña en `docker inspect`

Cualquiera que pueda usar Docker en esta máquina puede leer la configuración de un contenedor:

```bash
# Variables de la API que empiezan por DB_
docker inspect m03-cred-api --format '{{range .Config.Env}}{{println .}}{{end}}' | grep DB_
```

**Resultado esperado:**

```text
DB_HOST=m03-cred-db
DB_USER=curso
DB_NAME=curso
DB_PASSWORD=s3cr3to-m03
```

```bash
# Variables de PostgreSQL que contienen PASSWORD
docker inspect m03-cred-db --format '{{range .Config.Env}}{{println .}}{{end}}' | grep PASSWORD
```

**Resultado esperado:**

```text
POSTGRES_PASSWORD=s3cr3to-m03
```

La contraseña está en claro en la configuración de los dos contenedores. También la verían una herramienta de monitorización que recoja esa configuración o un volcado de diagnóstico que alguien adjunte a una incidencia.

### 4 — Buscarla dentro del contenedor

Las variables de entorno de un proceso están en `/proc/<pid>/environ`, separadas por un carácter nulo. El proceso principal del contenedor es el [PID 1](../glosario/05-diagnostico.md#pid-1). `tr` (en tu terminal) cambia los nulos por saltos de línea:

```bash
# Entorno del proceso principal de la API
docker exec m03-cred-api cat /proc/1/environ | tr '\0' '\n' | grep PASSWORD
```

**Resultado esperado:**

```text
DB_PASSWORD=s3cr3to-m03
```

Cualquier proceso que la API lance (un script, un comando de depuración) hereda ese entorno, y muchas herramientas de errores vuelcan el entorno completo en sus informes.

### 5 — Guardar la contraseña en un fichero fuera de Git

La contraseña va a vivir en un fichero de la carpeta `secretos/`. Crea la carpeta:

```bash
# Carpeta para los secretos locales
mkdir -p secretos
```

Crea el fichero `secretos/db_password.txt`:

```bash
# Abre (crea) el fichero del secreto
code secretos/db_password.txt
```

Escribe solo la contraseña y guarda:

```text
s3cr3to-m03
```

Antes de nada, comprueba que Git no va a subirlo. Abre `.gitignore` con `code .gitignore`:

```text
# Credenciales locales: nunca al repositorio
.env
secretos/
```

```bash
# ¿Qué regla ignora cada ruta?
git check-ignore -v secretos/db_password.txt .env
```

**Resultado esperado:**

```text
ejercicios/M03-05-credenciales/.gitignore:3:secretos/	secretos/db_password.txt
ejercicios/M03-05-credenciales/.gitignore:2:.env	.env
```

**Cómo se lee:** cada línea dice qué fichero `.gitignore`, qué línea y qué patrón ignoran la ruta. `.env` aún no existe, pero ya está cubierto: si alguien lo crea mañana, tampoco subirá.

```bash
# Cambios de esta carpeta que Git ve
git status --short .
```

**Resultado esperado:** ninguna línea, si no has cambiado nada más en la carpeta. El fichero del secreto no aparece: Git lo ignora.

### 6 — Enseñar a la API a leer la contraseña de un fichero

PostgreSQL ya entiende `POSTGRES_PASSWORD_FILE`. La API, todavía no: en `app.py`, la función `leer_password` solo mira `DB_PASSWORD`. Abre el fichero con `code app.py` y sustituye esa función entera por esta:

```python
def leer_password():
    """Contraseña de la base de datos y de dónde sale.

    Convención *_FILE: si DB_PASSWORD_FILE indica un fichero, se lee de ahí;
    si no, de la variable DB_PASSWORD.
    """
    ruta = os.environ.get("DB_PASSWORD_FILE")
    if ruta:
        with open(ruta, encoding="utf-8") as f:
            # strip(): el fichero suele terminar en salto de línea, que no es parte de la clave
            return f.read().strip(), f"fichero {ruta}"
    return os.environ.get("DB_PASSWORD", ""), "variable DB_PASSWORD"
```

La función devuelve dos cosas, la contraseña y de dónde sale, como la que había; el resto de la API no cambia. Guarda y reconstruye la imagen:

```bash
# Reconstruye la API con soporte para DB_PASSWORD_FILE
docker build -t credenciales-api:m03-05 .
```

### 7 — Arrancar los dos con el secreto montado

Recreas los dos contenedores. Ninguna variable lleva ya la contraseña: el fichero se monta en `/run/secrets/db_password` en solo lectura y las variables `*_FILE` apuntan a él.

```bash
# Borra los contenedores con la contraseña en variables
docker rm -f m03-cred-db m03-cred-api
```

```bash
# PostgreSQL leyendo la contraseña de un fichero
docker run -d --name m03-cred-db --network m03-credenciales -e POSTGRES_USER=curso -e POSTGRES_DB=curso -e POSTGRES_PASSWORD_FILE=/run/secrets/db_password -v "$PWD/secretos/db_password.txt":/run/secrets/db_password:ro -v "$PWD/datos.sql":/docker-entrypoint-initdb.d/datos.sql:ro postgres:16-alpine
```

```bash
# La API leyendo la contraseña del mismo fichero
docker run -d --name m03-cred-api --network m03-credenciales -p 8035:8000 -e DB_HOST=m03-cred-db -e DB_USER=curso -e DB_NAME=curso -e DB_PASSWORD_FILE=/run/secrets/db_password -v "$PWD/secretos/db_password.txt":/run/secrets/db_password:ro credenciales-api:m03-05
```

Espera 5 s.

```bash
# Estado de la API y de dónde saca la contraseña
curl -s localhost:8035/
```

**Resultado esperado:**

```text
{"db_host":"m03-cred-db","password_desde":"fichero /run/secrets/db_password","servicio":"tareas"}
```

```bash
# Pide las tareas
curl -s localhost:8035/tareas
```

**Resultado esperado:**

```text
[{"hecha":true,"id":1,"titulo":"Instalar Docker"},{"hecha":false,"id":2,"titulo":"Crear un volumen"},{"hecha":false,"id":3,"titulo":"Recrear el contenedor"}]
```

### 8 — Volver a buscar la contraseña

Repite las búsquedas de los pasos 3 y 4:

```bash
# Variables de la API que empiezan por DB_
docker inspect m03-cred-api --format '{{range .Config.Env}}{{println .}}{{end}}' | grep DB_
```

**Resultado esperado:**

```text
DB_HOST=m03-cred-db
DB_USER=curso
DB_NAME=curso
DB_PASSWORD_FILE=/run/secrets/db_password
```

```bash
# Variables de PostgreSQL que contienen PASSWORD
docker inspect m03-cred-db --format '{{range .Config.Env}}{{println .}}{{end}}' | grep PASSWORD
```

**Resultado esperado:**

```text
POSTGRES_PASSWORD_FILE=/run/secrets/db_password
```

```bash
# Entorno del proceso principal de la API
docker exec m03-cred-api cat /proc/1/environ | tr '\0' '\n' | grep PASSWORD
```

**Resultado esperado:**

```text
DB_PASSWORD_FILE=/run/secrets/db_password
```

Donde antes estaba la contraseña ahora hay una ruta. Y el fichero, dentro, no se puede modificar:

```bash
# Intenta sobrescribir el secreto desde el contenedor
docker exec m03-cred-api sh -c "echo otra > /run/secrets/db_password"
```

**Resultado esperado:**

```text
sh: 1: cannot create /run/secrets/db_password: Read-only file system
```

## Comprueba tu entendimiento

**Ninguna copia en la configuración**
Ejecuta `docker inspect m03-cred-api m03-cred-db | grep -c s3cr3to-m03`.
→ `0`: la contraseña no aparece en ningún campo de la configuración de los dos contenedores. En el paso 3 habría dado `2`.

**La API sin el fichero**
Recrea la API como en el paso 7 pero **sin** el `-v` del secreto, y pide `/tareas`.
→ Un `500 Internal Server Error` en HTML y, en `docker logs m03-cred-api`, `FileNotFoundError: [Errno 2] No such file or directory: '/run/secrets/db_password'`. La variable dice dónde mirar, pero el fichero tiene que estar montado. Vuelve a crearla como en el paso 7.

## Experimenta

**El salto de línea del final.** El fichero que has guardado termina, casi seguro, en un salto de línea. Compruébalo:

```bash
# Muestra el fichero carácter a carácter
od -c secretos/db_password.txt
```

```text
0000000   s   3   c   r   3   t   o   -   m   0   3  \n
0000014
```

Predice qué pasará si quitas el `.strip()` de `leer_password` (deja `return f.read(), f"fichero {ruta}"`), reconstruyes la imagen y recreas la API como en el paso 7. Después compruébalo:

```bash
# Pide las tareas con la API sin strip()
curl -s localhost:8035/tareas
```

```text
{"db_host":"m03-cred-db","error":"sin conexión con la base de datos"}
```

```bash
# Líneas de error del log de la API
docker logs m03-cred-api 2>&1 | grep ERROR
```

```text
[2026-11-30 21:26:12,056] ERROR in app: Sin conexión con la base de datos en m03-cred-db: connection failed: connection to server at "172.24.0.2", port 5432 failed: FATAL:  password authentication failed for user "curso"
```

La API envía `s3cr3to-m03\n` y PostgreSQL, que al leer su fichero quita los saltos de línea finales, espera `s3cr3to-m03`. Leer un secreto de fichero tiene esa letra pequeña. Vuelve a poner el `.strip()`, reconstruye y recrea la API.

## Mejora

**Que solo tú puedas leer el fichero.** Ahora mismo el fichero lo puede leer cualquier usuario del Codespace:

```bash
# Permisos del fichero del secreto
stat -c '%A %n' secretos/db_password.txt
```

```text
-rw-rw-r-- secretos/db_password.txt
```

(en el Codespace también puede salir `-rw-rw-rw-`, o `-rw-r--r--` en otros equipos: depende de cómo y dónde se cree el fichero). En todos los casos, los demás usuarios pueden leerlo. Restríngelo a tu usuario:

```bash
# Solo lectura y escritura para el propietario
chmod 600 secretos/db_password.txt
```

```bash
# Permisos tras el cambio
stat -c '%A %n' secretos/db_password.txt
```

```text
-rw------- secretos/db_password.txt
```

Recrea los dos contenedores como en el paso 7 y pide las tareas:

```bash
# Pide las tareas con el fichero en 600
curl -s localhost:8035/tareas
```

```text
[{"hecha":true,"id":1,"titulo":"Instalar Docker"},{"hecha":false,"id":2,"titulo":"Crear un volumen"},{"hecha":false,"id":3,"titulo":"Recrear el contenedor"}]
```

Sigue funcionando porque los dos contenedores leen el fichero como `root`: la API corre como `root` y el arranque de PostgreSQL lee el secreto antes de pasar a su usuario `postgres`. Si la API corriera con un [usuario sin privilegios](../glosario/06-publicacion-seguridad.md#user) (M06), el propietario del fichero tendría que coincidir con él.

## Reto

### 1 — ¿Dónde sigue visible?

**La situación:** con el fichero de secreto, un compañero concluye que «la contraseña ya no se ve en ningún sitio». Tú quieres saber exactamente dónde ha dejado de verse y dónde no.

**Qué haces:** con los contenedores del paso 7 en marcha, busca `s3cr3to-m03` en la configuración de los dos contenedores, en el entorno de la API (`env`), en los logs de PostgreSQL y en el fichero montado dentro de cada contenedor.

**Pistas:** `grep -c` cuenta las líneas que coinciden (y `0` es una respuesta); `docker exec <contenedor> env` lista el entorno; `docker logs <contenedor> 2>&1` incluye la salida de errores.

**Lo que buscas:** una lista de dónde aparece y dónde no, con la salida que lo demuestra.

<details>
<summary>Ver solución</summary>

```bash
# En la configuración de los dos contenedores
docker inspect m03-cred-api m03-cred-db | grep -c s3cr3to-m03
```

```text
0
```

```bash
# En el entorno de la API
docker exec m03-cred-api env | grep -c s3cr3to-m03
```

```text
0
```

```bash
# En los logs de PostgreSQL
docker logs m03-cred-db 2>&1 | grep -c s3cr3to-m03
```

```text
0
```

```bash
# En el fichero montado, dentro de cada contenedor
docker exec m03-cred-api cat /run/secrets/db_password
docker exec m03-cred-db cat /run/secrets/db_password
```

```text
s3cr3to-m03
s3cr3to-m03
```

Ha desaparecido de la configuración, del entorno y de los logs, que es por donde se filtra sin que nadie lo busque (informes de errores, volcados de diagnóstico, monitorización). Pero quien puede ejecutar `docker exec` lee el fichero, y en el anfitrión está en `secretos/db_password.txt`. El fichero de secreto reduce la [superficie](../glosario/06-publicacion-seguridad.md#superficie-de-ataque), no protege de quien controla Docker: tener acceso a Docker equivale a tener acceso de administrador. [Orquestadores](../glosario/07-orquestacion.md#orquestador) y gestores de secretos (los *secrets* de [Compose](../glosario/04-compose.md#docker-compose) y Swarm, los de [Kubernetes](../glosario/07-orquestacion.md#kubernetes), Vault) siguen esta misma idea de fichero montado, pero sin dejar el secreto en tu carpeta. El montaje completo está en `solucion/arrancar.sh`.

**La regla:** un secreto se pasa como fichero montado en solo lectura, nunca como variable, y el fichero vive fuera de Git; aun así, quien controla Docker lo puede leer.

</details>

## Errores frecuentes

| Síntoma | Causa probable | Cómo arreglarlo |
|---------|----------------|-----------------|
| `password authentication failed for user "curso"` en el log de la API | La API envía otra contraseña: un `DB_PASSWORD` distinto o un salto de línea sin quitar | Compara con el fichero; usa `.strip()` al leer (Experimenta) |
| `500 Internal Server Error` y `FileNotFoundError: … '/run/secrets/db_password'` en el log | `DB_PASSWORD_FILE` apunta a un fichero que no está montado | Añade `-v "$PWD/secretos/db_password.txt":/run/secrets/db_password:ro` |
| `od: secretos/db_password.txt: Is a directory` o `chmod: … Operation not permitted` | Arrancaste los contenedores antes de crear el fichero: con `-v`, si el origen no existe, Docker crea en su lugar una carpeta vacía, y de root | `docker rm -f m03-cred-db m03-cred-api`, `sudo rm -r secretos/db_password.txt`, crea el fichero (paso 5) y vuelve a arrancar |
| `password_desde` sigue diciendo `variable DB_PASSWORD` con `DB_PASSWORD_FILE` puesto | La imagen es anterior al cambio de `leer_password` | Reconstruye la imagen (paso 6) y recrea la API |
| La API no conecta tras cambiar la contraseña del fichero | PostgreSQL solo usa la contraseña al inicializar una base de datos vacía | Sin [volumen](../glosario/03-datos-red-configuracion.md#volumen), recrea la base de datos; con volumen, cambia la contraseña con `ALTER USER` |
| `secretos/db_password.txt` aparece en `git status` | Falta la regla en `.gitignore`, o el fichero ya estaba versionado | Comprueba con `git check-ignore -v`; si ya estaba versionado, sácalo con `git rm --cached` y cambia la contraseña: ya está en el historial |

```bash
# ¿Ignora Git el fichero del secreto?
git check-ignore -v secretos/db_password.txt
```

```bash
# Deja de versionar el fichero sin borrarlo de tu carpeta
git rm --cached secretos/db_password.txt
```

### Cierre

Deja limpio lo que ha creado este lab. La carpeta `secretos/` no se sube a Git; bórrala si no la vas a usar más:

```bash
# Borra los contenedores, la red y la imagen del lab
docker rm -f m03-cred-db m03-cred-api
docker network rm m03-credenciales
docker rmi credenciales-api:m03-05
```

```bash
# Borra el secreto local
rm -r secretos
```

## Conclusiones

### Qué es tratar credenciales en tiempo de ejecución

La contraseña no va en la imagen ni en el repositorio: llega al contenedor al crearlo. La forma de hacerlo decide quién la puede ver. Con una variable, queda en la configuración del contenedor y en el entorno de cada proceso; con un fichero montado en solo lectura y una variable `*_FILE` que solo dice la ruta, queda en un único sitio que se puede proteger.

```text
 secretos/db_password.txt  (anfitrión, fuera de Git, 600)
        │  -v …:/run/secrets/db_password:ro
        ├──► m03-cred-db   POSTGRES_PASSWORD_FILE=/run/secrets/db_password
        └──► m03-cred-api  DB_PASSWORD_FILE=/run/secrets/db_password
```

### Cómo debe ser

| Requisito | En el lab |
|-----------|-----------|
| Ni en la imagen ni en Git | `secretos/` y `.env` en `.gitignore`; `git check-ignore -v` lo confirma |
| Fuera de las variables de entorno | `docker inspect … \| grep -c s3cr3to-m03` da `0` |
| Montado en solo lectura | `:ro`; `Read-only file system` al intentar escribir |
| La aplicación entiende `*_FILE` | `leer_password` con `DB_PASSWORD_FILE` y `.strip()` |
| Fichero accesible solo para quien lo necesita | `chmod 600` |

### Dónde se rompe y cómo lo has detectado

| Fallo | Cómo lo has visto | Qué provoca |
|-------|-------------------|-------------|
| Contraseña en variable | `docker inspect` y `/proc/1/environ` la muestran | Fugas por diagnósticos, monitorización y procesos hijos |
| Salto de línea en el fichero | `od -c` muestra `\n`; `password authentication failed` sin `.strip()` | La aplicación no conecta |
| Fichero no montado | `FileNotFoundError` en el log | La API responde 500 |
| Acceso a Docker | `docker exec … cat /run/secrets/db_password` | Quien controla Docker lee cualquier secreto |

### Cómo se perfecciona

Declarando los secretos en Compose (M04), que los monta en `/run/secrets/` con la misma convención; no dejando nunca la contraseña en la imagen al construir (M06, [secretos de BuildKit](../glosario/06-publicacion-seguridad.md#secreto-de-buildkit)); usando un gestor de secretos en los entornos reales; ejecutando el contenedor con un usuario sin privilegios y dando el fichero solo a ese usuario, y cambiando la contraseña en cuanto haya sospecha de que se ha filtrado, sobre todo si llegó a un commit.

### En una frase

> 🔑 Una contraseña en una variable de entorno la lee cualquiera que mire el contenedor; como fichero montado en solo lectura y fuera de Git, solo está donde tiene que estar.
