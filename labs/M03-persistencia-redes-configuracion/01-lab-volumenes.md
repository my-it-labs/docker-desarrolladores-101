# Lab — Volúmenes

[← Página anterior](00-datos-y-redes-en-docker.md) · [Siguiente página →](02-lab-bind-mount-para-desarrollar.md)

En este lab practicas el **[volumen con nombre](../glosario/03-datos-red-configuracion.md#volumen)** con una base de datos PostgreSQL (`postgres:16-alpine`) y una tabla de tareas de ejemplo (`ejercicios/M03-01-volumenes/datos.sql`). Cargas los datos, borras el contenedor, creas otro y compruebas que las filas siguen ahí. Después repites lo mismo sin volumen y ves cómo se pierden.

### Objetivo

Comprender qué es un volumen con nombre: cómo funciona, cómo debe usarse para los datos de un servicio, cómo se detecta que unos datos no están en un volumen y cómo se mejora la carga inicial de datos.

### Punto de partida

- Una terminal en el Codespace del curso (**Terminal → New Terminal**).
- Ejercicio: `ejercicios/M03-01-volumenes/`, con el fichero `datos.sql` (una tabla `tareas` con tres filas). La imagen `postgres:16-alpine` se descarga sola la primera vez.
- Credenciales de la base de datos de ejemplo: usuario `curso`, contraseña `curso`, base de datos `curso`. No se publica ningún puerto: entras con `docker exec`.

```bash
# Entra en la carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M03-01-volumenes
```

Si repites el lab, borra antes lo que deja (los mensajes `No such container` o `no such volume` solo dicen que no había nada que borrar):

```bash
# Borra los contenedores del lab (y sus volúmenes anónimos) y el volumen con nombre
docker rm -f -v m03-volumenes-db m03-volumenes-efimera
docker volume rm m03-volumenes-datos
```

### Qué está pasando

Una base de datos en un contenedor guarda sus ficheros en una ruta interna; en PostgreSQL es `/var/lib/postgresql/data`. Si esa ruta está en la [capa escribible](../glosario/01-contenedores.md#capa-escribible) del contenedor, el día que alguien hace `docker rm` (para actualizar la imagen, para cambiar una variable, por error) los datos se van con él. En un proyecto real eso es la base de datos de desarrollo de todo el equipo, o los ficheros que suben los usuarios.

Un **volumen con nombre** es un almacenamiento que gestiona Docker, independiente de cualquier contenedor. Se monta en la ruta de datos y el contenedor pasa a ser lo que debe ser: desechable.

| Pieza | En este laboratorio |
|-------|---------------------|
| Servicio con estado | PostgreSQL 16 (`postgres:16-alpine`) |
| Datos | Tabla `tareas` con tres filas, en `datos.sql` |
| Ruta de datos dentro del contenedor | `/var/lib/postgresql/data` |
| Volumen | `m03-volumenes-datos` |
| Contenedores | `m03-volumenes-db` (con volumen) y `m03-volumenes-efimera` (sin él) |

### 1 — Mirar los datos de ejemplo

Antes de cargar nada, mira qué vas a cargar. Abre el fichero en el editor:

```bash
# Abre el script SQL de ejemplo
code datos.sql
```

```sql
-- Datos de ejemplo: una lista de tareas con tres filas
CREATE TABLE tareas (
    id     serial PRIMARY KEY,
    titulo text    NOT NULL,
    hecha  boolean NOT NULL DEFAULT false
);

INSERT INTO tareas (titulo, hecha) VALUES
    ('Instalar Docker', true),
    ('Crear un volumen', false),
    ('Recrear el contenedor', false);
```

Una tabla y tres filas: lo justo para reconocer si los datos siguen ahí o no.

### 2 — Crear el volumen

Creas el volumen antes que el contenedor, con un nombre que diga para qué es. Así queda claro que el volumen es una pieza propia, que existe aunque no haya contenedores.

```bash
# Crea un volumen con nombre
docker volume create m03-volumenes-datos
```

**Resultado esperado:**

```text
m03-volumenes-datos
```

```bash
# Lista los volúmenes de este lab
docker volume ls --filter name=m03-volumenes
```

**Resultado esperado:**

```text
DRIVER    VOLUME NAME
local     m03-volumenes-datos
```

`local` es el driver: los datos se guardan en el disco del propio anfitrión Docker.

### 3 — Ver dónde vive el volumen

`docker volume inspect` dice qué es el volumen y dónde están sus ficheros.

```bash
# Muestra la ficha del volumen
docker volume inspect m03-volumenes-datos
```

**Resultado esperado** (la fecha cambia):

```text
[
    {
        "CreatedAt": "2026-11-30T22:18:23+01:00",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/m03-volumenes-datos/_data",
        "Name": "m03-volumenes-datos",
        "Options": null,
        "Scope": "local"
    }
]
```

**Cómo se lee:**

| Campo | Qué dice |
|-------|----------|
| `Mountpoint` | La carpeta real del anfitrión Docker donde se guardan los ficheros del volumen. Es zona de Docker: no se edita a mano |
| `Driver` | Quién almacena los datos; `local` es el disco del anfitrión |
| `Scope` | `local`: el volumen existe solo en este anfitrión Docker |

### 4 — Arrancar PostgreSQL con el volumen

Creas el contenedor de la base de datos con las variables que pide la imagen oficial (usuario, contraseña y base de datos) y montas el volumen en su ruta de datos con `-v nombre:ruta`.

```bash
# PostgreSQL con sus datos en el volumen m03-volumenes-datos
docker run -d --name m03-volumenes-db -e POSTGRES_USER=curso -e POSTGRES_PASSWORD=curso -e POSTGRES_DB=curso -v m03-volumenes-datos:/var/lib/postgresql/data postgres:16-alpine
```

**Resultado esperado** (el ID cambia en cada ejecución):

```text
c8655b4ad84c60c7dfd93a99eb0e3df07873987d5e2a7a8c7be8eb21f8f9d764
```

La primera vez, PostgreSQL inicializa la base de datos, lo que lleva unos segundos. Espera 5 s y pregunta si ya acepta conexiones:

```bash
# Comprueba que PostgreSQL ya acepta conexiones
docker exec m03-volumenes-db pg_isready -U curso
```

**Resultado esperado:**

```text
/run/postgresql:5432 - accepting connections
```

Si sale `no response`, espera un poco más y repite.

### 5 — Cargar los datos

Le pasas `datos.sql` al cliente `psql` que hay dentro del contenedor. La opción `-i` de `docker exec` deja abierta la entrada estándar, y `< datos.sql` la llena con el fichero de tu carpeta: el fichero no tiene que estar dentro del contenedor.

```bash
# Ejecuta datos.sql dentro de la base de datos curso
docker exec -i m03-volumenes-db psql -U curso -d curso < datos.sql
```

**Resultado esperado:**

```text
CREATE TABLE
INSERT 0 3
```

```bash
# Consulta la tabla
docker exec m03-volumenes-db psql -U curso -d curso -c "SELECT * FROM tareas ORDER BY id;"
```

**Resultado esperado:**

```text
 id |        titulo         | hecha 
----+-----------------------+-------
  1 | Instalar Docker       | t
  2 | Crear un volumen      | f
  3 | Recrear el contenedor | f
(3 rows)
```

Cambia también un dato, para comprobar después que no solo sobrevive lo cargado sino también lo modificado:

```bash
# Marca como hecha la tarea 2
docker exec m03-volumenes-db psql -U curso -d curso -c "UPDATE tareas SET hecha = true WHERE id = 2;"
```

**Resultado esperado:**

```text
UPDATE 1
```

### 6 — Borrar el contenedor

Eliminas el contenedor entero, como harías para actualizar la imagen de PostgreSQL.

```bash
# Elimina el contenedor (aunque esté en marcha)
docker rm -f m03-volumenes-db
```

**Resultado esperado:**

```text
m03-volumenes-db
```

```bash
# El volumen sigue existiendo sin contenedor
docker volume ls --filter name=m03-volumenes
```

**Resultado esperado:**

```text
DRIVER    VOLUME NAME
local     m03-volumenes-datos
```

`docker rm` borra el contenedor y su capa escribible, pero no toca los volúmenes con nombre.

### 7 — Recrear el contenedor y buscar los datos

Creas un contenedor nuevo con exactamente el mismo comando: misma imagen, mismo volumen.

```bash
# Un contenedor nuevo sobre el mismo volumen
docker run -d --name m03-volumenes-db -e POSTGRES_USER=curso -e POSTGRES_PASSWORD=curso -e POSTGRES_DB=curso -v m03-volumenes-datos:/var/lib/postgresql/data postgres:16-alpine
```

```bash
# Primeras líneas del log del contenedor nuevo
docker logs m03-volumenes-db 2>&1 | head -5
```

**Resultado esperado** (la fecha cambia):

```text

PostgreSQL Database directory appears to contain a database; Skipping initialization

2026-11-30 21:18:30.157 UTC [1] LOG:  starting PostgreSQL 16.16 on x86_64-pc-linux-musl, compiled by gcc (Alpine 15.2.0) 15.2.0, 64-bit
2026-11-30 21:18:30.157 UTC [1] LOG:  listening on IPv4 address "0.0.0.0", port 5432
```

La imagen ha encontrado una base de datos en `/var/lib/postgresql/data` y **no la ha inicializado**: la ha reutilizado. Por eso este arranque es inmediato.

```bash
# Consulta la tabla en el contenedor nuevo
docker exec m03-volumenes-db psql -U curso -d curso -c "SELECT * FROM tareas ORDER BY id;"
```

**Resultado esperado:**

```text
 id |        titulo         | hecha 
----+-----------------------+-------
  1 | Instalar Docker       | t
  2 | Crear un volumen      | t
  3 | Recrear el contenedor | f
(3 rows)
```

Las tres filas y el cambio de la tarea 2 siguen ahí: el contenedor es otro, los datos son los mismos.

### 8 — Repetirlo sin volumen

Ahora el mismo PostgreSQL **sin** `-v`, en otro contenedor.

```bash
# PostgreSQL sin volumen con nombre
docker run -d --name m03-volumenes-efimera -e POSTGRES_USER=curso -e POSTGRES_PASSWORD=curso -e POSTGRES_DB=curso postgres:16-alpine
```

Espera 5 s a que se inicialice y carga los mismos datos:

```bash
# Carga datos.sql en el contenedor sin volumen
docker exec -i m03-volumenes-efimera psql -U curso -d curso < datos.sql
```

**Resultado esperado:**

```text
CREATE TABLE
INSERT 0 3
```

Mira qué tiene montado este contenedor, aunque no le hayas pedido ningún volumen:

```bash
# Montajes del contenedor, en JSON
docker inspect m03-volumenes-efimera --format '{{json .Mounts}}'
```

**Resultado esperado** (el nombre del volumen es aleatorio):

```text
[{"Type":"volume","Name":"00237216c8e61eb1ecccd2c6ff0e430e448319b3047e7f90af10f699413c0ff3","Source":"/var/lib/docker/volumes/00237216c8e61eb1ecccd2c6ff0e430e448319b3047e7f90af10f699413c0ff3/_data","Destination":"/var/lib/postgresql/data","Driver":"local","Mode":"","RW":true,"Propagation":""}]
```

Hay un volumen, pero **anónimo**: la imagen de PostgreSQL declara `VOLUME /var/lib/postgresql/data` en su [Dockerfile](../glosario/02-imagenes.md#dockerfile) y Docker crea uno con un nombre aleatorio para cada contenedor. Nadie lo va a reutilizar, porque nadie sabe su nombre.

Borra el contenedor con `-v`, que elimina también sus [volúmenes anónimos](../glosario/03-datos-red-configuracion.md#volumen-anonimo), y créalo de nuevo:

```bash
# Elimina el contenedor y su volumen anónimo
docker rm -f -v m03-volumenes-efimera
```

```bash
# Crea otro contenedor igual, sin volumen
docker run -d --name m03-volumenes-efimera -e POSTGRES_USER=curso -e POSTGRES_PASSWORD=curso -e POSTGRES_DB=curso postgres:16-alpine
```

Espera 5 s y busca la tabla:

```bash
# Busca la tabla en el contenedor nuevo
docker exec m03-volumenes-efimera psql -U curso -d curso -c "SELECT * FROM tareas ORDER BY id;"
```

**Resultado esperado:**

```text
ERROR:  relation "tareas" does not exist
LINE 1: SELECT * FROM tareas ORDER BY id;
                      ^
```

Base de datos nueva, vacía: los datos se fueron con el contenedor anterior.

```bash
# Limpia el contenedor sin volumen
docker rm -f -v m03-volumenes-efimera
```

## Comprueba tu entendimiento

**El volumen no depende del contenedor**
Ejecuta `docker rm -f m03-volumenes-db`, vuelve a crearlo con el comando del paso 7 y consulta la tabla.
→ Siguen las tres filas, con la tarea 2 marcada como hecha (`t`).

**Volumen con nombre frente a anónimo**
Ejecuta `docker inspect m03-volumenes-db --format '{{json .Mounts}}'`.
→ `"Name":"m03-volumenes-datos"` y `"Destination":"/var/lib/postgresql/data"`, frente al nombre de 64 caracteres del contenedor sin volumen del paso 8.

## Investiga

**¿Por qué Docker creó un volumen que no pediste?** Pregunta a la imagen qué rutas declara como volumen:

```bash
# Rutas que la imagen declara con VOLUME
docker image inspect postgres:16-alpine --format '{{json .Config.Volumes}}'
```

```text
{"/var/lib/postgresql/data":{}}
```

Es la misma ruta en la que montaste `m03-volumenes-datos`. Si le das un volumen con nombre en esa ruta, Docker usa el tuyo; si no, crea uno anónimo.

**¿Qué hay dentro del volumen?** El `Mountpoint` del paso 3 es zona del motor Docker. Para mirar dentro sin tocarlo, monta el volumen en un contenedor de usar y tirar (`--rm` lo borra al terminar) y lista su contenido:

```bash
# Lista el contenido del volumen desde un contenedor temporal
docker run --rm -v m03-volumenes-datos:/datos postgres:16-alpine ls /datos
```

**Resultado esperado** (extracto):

```text
PG_VERSION
base
global
...
postgresql.conf
postmaster.opts
postmaster.pid
```

```bash
# Versión de PostgreSQL que creó estos datos
docker run --rm -v m03-volumenes-datos:/datos postgres:16-alpine cat /datos/PG_VERSION
```

```text
16
```

Son los ficheros de un PostgreSQL 16. Dos contenedores pueden montar el mismo volumen a la vez: así se hacen las copias de seguridad de un volumen sin parar el servicio que lo usa (aunque para una base de datos lo correcto es `pg_dump`, que da una copia coherente).

## Experimenta

**¿Se puede borrar un volumen en uso?** Con `m03-volumenes-db` en marcha, predice qué pasa si intentas borrar su volumen. Después compruébalo:

```bash
# Intenta borrar el volumen que usa un contenedor
docker volume rm m03-volumenes-datos
```

```text
Error response from daemon: remove m03-volumenes-datos: volume is in use - [4060ceaa710429582d9515cfb86a532f04e63ff2f0e4506a3e7a57b03f0411d6]
```

Docker se niega y te dice qué contenedor lo usa (el ID cambia). Es una protección: para borrar los datos primero hay que quitar el contenedor.

**¿Qué pasa con el volumen anónimo si borras sin `-v`?** Predice si sobrevive. Crea otra vez el contenedor sin volumen y apunta su nombre de volumen en una variable de la terminal:

```bash
# Contenedor sin volumen con nombre
docker run -d --name m03-volumenes-efimera -e POSTGRES_USER=curso -e POSTGRES_PASSWORD=curso -e POSTGRES_DB=curso postgres:16-alpine
```

```bash
# Guarda en VOL el nombre del volumen anónimo y bórralo sin -v
VOL=$(docker inspect m03-volumenes-efimera --format '{{(index .Mounts 0).Name}}')
docker rm -f m03-volumenes-efimera
```

```bash
# ¿Sigue existiendo el volumen anónimo?
docker volume ls --filter name=$VOL
```

```text
DRIVER    VOLUME NAME
local     676db6c049008f61e65121ad3d77898bc6514aae0791fc85f4efe066e44debf9
```

Sigue ahí, huérfano: ocupa disco y nadie lo va a usar. Así se llena el disco de un equipo de desarrollo con el tiempo. Bórralo por su nombre:

```bash
# Borra el volumen anónimo huérfano
docker volume rm $VOL
```

## Reto

### 1 — Datos de ejemplo sin cargarlos a mano

**La situación:** cada persona del equipo que se une al proyecto tiene que acordarse de lanzar el `docker exec -i … < datos.sql` del paso 5. Un compañero propone que PostgreSQL los cargue solo al arrancar. La imagen oficial ejecuta, **solo cuando inicializa una base de datos vacía**, los `.sql` que encuentre en `/docker-entrypoint-initdb.d/`.

**Qué haces:**

1. Borra el contenedor y el volumen (`docker rm -f m03-volumenes-db` y `docker volume rm m03-volumenes-datos`) para empezar de cero.
2. Crea el volumen y arranca PostgreSQL como en el paso 4, añadiendo un segundo montaje que ponga `datos.sql` en `/docker-entrypoint-initdb.d/`, [en solo lectura](../glosario/03-datos-red-configuracion.md#solo-lectura).
3. Espera 5 s y consulta la tabla, sin haber cargado nada a mano.
4. Borra el contenedor, recréalo con el mismo comando y mira el log y el número de filas.

**Pistas:** un fichero del anfitrión se monta con `-v "$PWD/datos.sql":/ruta/dentro/datos.sql:ro`. Un contenedor puede llevar varios `-v`.

**Lo que buscas:** en el primer arranque, el log muestra que ejecuta `datos.sql` y la tabla tiene tres filas; en el segundo, el log dice `Skipping initialization` y sigue habiendo **tres** filas, no seis.

<details>
<summary>Ver solución</summary>

```bash
# Empieza de cero: sin contenedor ni volumen
docker rm -f m03-volumenes-db
docker volume rm m03-volumenes-datos
```

```bash
# Volumen con nombre + datos.sql montado como script de inicialización
docker volume create m03-volumenes-datos
docker run -d --name m03-volumenes-db -e POSTGRES_USER=curso -e POSTGRES_PASSWORD=curso -e POSTGRES_DB=curso -v m03-volumenes-datos:/var/lib/postgresql/data -v "$PWD/datos.sql":/docker-entrypoint-initdb.d/datos.sql:ro postgres:16-alpine
```

```bash
# Qué hizo la imagen con los scripts de inicialización
docker logs m03-volumenes-db 2>&1 | grep -A3 "docker-entrypoint-initdb.d"
```

```text
/usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/datos.sql
CREATE TABLE
INSERT 0 3

```

Tras borrar el contenedor y recrearlo con el mismo `docker run`:

```bash
# Arranque sobre un volumen que ya tiene datos
docker logs m03-volumenes-db 2>&1 | head -3
```

```text

PostgreSQL Database directory appears to contain a database; Skipping initialization

```

```bash
# Cuenta las filas
docker exec m03-volumenes-db psql -U curso -d curso -c "SELECT count(*) FROM tareas;"
```

```text
 count 
-------
     3
(1 row)
```

Los scripts de `/docker-entrypoint-initdb.d/` se ejecutan solo sobre un volumen vacío, así que no duplican datos al recrear el contenedor. La otra cara: si cambias `datos.sql`, el cambio **no** se aplica a un volumen que ya tiene datos; hay que borrar el volumen o aplicar el cambio con una migración. La solución completa está en `solucion/arrancar.sh`:

```bash
# Arranca la solución (desde la carpeta solucion)
cd solucion && bash arrancar.sh
```

**La regla:** el volumen guarda el estado; la imagen y los scripts de inicialización solo deciden cómo se crea la primera vez.

</details>

## Errores frecuentes

| Síntoma | Causa probable | Cómo arreglarlo |
|---------|----------------|-----------------|
| `psql: error: connection to server on socket "/run/postgresql/.s.PGSQL.5432" failed` justo después de arrancar | PostgreSQL aún está inicializando la base de datos | Espera 5 s y repite; `pg_isready` (abajo) dice cuándo está lista |
| `ERROR: relation "tareas" already exists` seguido de `INSERT 0 3` al cargar `datos.sql` | El volumen ya tenía la tabla de una ejecución anterior; el `CREATE` falla, pero el `INSERT` se ejecuta y **duplica** las filas | Carga los datos una sola vez por volumen. Para empezar de cero, borra contenedor y volumen (bloque de «Punto de partida») |
| `docker: Error response from daemon: Conflict. The container name "/m03-volumenes-db" is already in use` | Ya existe un contenedor con ese nombre | Bórralo antes de crearlo otra vez (abajo) |
| Los datos «desaparecen» aunque usaste `-v` | Un error al escribir el nombre crea otro volumen vacío (`m03-volumen-datos`, sin la `s`) | Comprueba con `docker volume ls --filter name=m03` que solo existe `m03-volumenes-datos` |
| `volume is in use` al borrar el volumen | Hay un contenedor, aunque esté parado, que lo usa | Borra antes el contenedor y luego el volumen |

```bash
# Comprueba si PostgreSQL acepta conexiones
docker exec m03-volumenes-db pg_isready -U curso
```

```bash
# Borra el contenedor que ocupa el nombre
docker rm -f m03-volumenes-db
```

```bash
# Lista los volúmenes cuyo nombre contiene m03
docker volume ls --filter name=m03
```

### Cierre

Deja limpio lo que ha creado este lab:

```bash
# Borra el contenedor y el volumen del lab
docker rm -f m03-volumenes-db
docker volume rm m03-volumenes-datos
```

## Conclusiones

### Qué es un volumen con nombre

Un almacenamiento que gestiona Docker, con vida propia, que se monta en una ruta del contenedor. Lo que el proceso escribe en esa ruta va al volumen, no a la capa escribible. El contenedor se puede borrar y recrear; el volumen sigue en `/var/lib/docker/volumes/m03-volumenes-datos/_data` hasta que alguien lo borra con `docker volume rm`.

```text
 m03-volumenes-db (1.º)   ✗ borrado
 m03-volumenes-db (2.º)   ──monta──►  m03-volumenes-datos  (3 filas, tarea 2 hecha)
```

### Cómo debe ser

| Requisito | En el lab |
|-----------|-----------|
| Montado en la ruta de datos del servicio | `/var/lib/postgresql/data`, la que la imagen declara con `VOLUME` |
| Con un nombre que diga de qué es | `m03-volumenes-datos`, no un hash de 64 caracteres |
| Independiente del contenedor | Sobrevive a `docker rm -f`; `docker volume rm` es una decisión aparte |
| Inicialización que no duplica | Scripts en `/docker-entrypoint-initdb.d/`, que solo corren sobre un volumen vacío |

### Dónde se rompe y cómo lo has detectado

| Fallo | Cómo lo has visto | Qué provoca |
|-------|-------------------|-------------|
| Sin volumen con nombre | `relation "tareas" does not exist` tras recrear | Pérdida de todos los datos al cambiar de contenedor |
| Volumen anónimo huérfano | `docker volume ls --filter name=$VOL` tras un `docker rm` sin `-v` | Disco ocupado por datos que nadie va a usar |
| Borrar un volumen en uso | `volume is in use` | Nada: Docker lo impide, y es lo que quieres |
| Cambiar el script de inicialización | `Skipping initialization` en el log | El cambio no llega a un volumen con datos |

### Cómo se perfecciona

Nombrando cada volumen por servicio y proyecto, declarándolo junto al servicio en un [fichero de Compose](../glosario/04-compose.md#compose-yaml) (M04) para que nadie lo olvide, haciendo copias con la herramienta del propio servicio (`pg_dump` para PostgreSQL) en lugar de copiar ficheros en caliente y aplicando los cambios de esquema con migraciones, no con el script de inicialización.

### En una frase

> 🔑 El contenedor es desechable porque sus datos no viven en él: viven en un volumen con nombre que sobrevive a cualquier `docker rm`.
