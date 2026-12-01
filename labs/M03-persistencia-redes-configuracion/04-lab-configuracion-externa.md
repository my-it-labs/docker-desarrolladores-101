# Lab — Configuración externa

[← Página anterior](03-lab-redes-y-nombres.md) · [Siguiente página →](05-lab-credenciales.md)

En este lab practicas la **configuración fuera de la imagen** con una API Flask (`ejercicios/M03-04-configuracion-externa/`) que responde con la configuración que ha recibido y de dónde sale cada valor. Construyes la imagen una vez y la arrancas varias veces: sin nada, con `-e`, con un [fichero de entorno](../glosario/03-datos-red-configuracion.md#env-file) de desarrollo, con otro de producción y con un fichero de configuración montado [en solo lectura](../glosario/03-datos-red-configuracion.md#solo-lectura). Así ves qué valor gana cuando llegan varios.

### Objetivo

Comprender qué es la configuración fuera de la imagen: cómo funciona cada forma de pasarla, cómo debe organizarse por entornos, cómo se detecta qué ha recibido de verdad un contenedor y cómo se evitan sus trampas.

### Punto de partida

- Una terminal en el Codespace del curso (**Terminal → New Terminal**).
- Ejercicio: `ejercicios/M03-04-configuracion-externa/`, con la API (`app.py`, `requirements.txt`, `Dockerfile`), dos ficheros de entorno (`dev.env` y `prod.env`) y un fichero de configuración (`ajustes.json`).
- El lab [publica el puerto](../glosario/01-contenedores.md#publicacion-de-puertos) `8034` del Codespace (y el `8134` en el reto).

```bash
# Entra en la carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M03-04-configuracion-externa
```

Si repites el lab, borra antes los contenedores que deja (los `No such container` no son un error):

```bash
# Borra los contenedores del lab
docker rm -f m03-config-api m03-config-dev m03-config-prod
```

### Qué está pasando

La imagen que se prueba tiene que ser la que se despliega. Si para producción se construyera otra imagen «con la configuración de producción», lo desplegado no sería lo probado. Por eso lo que cambia entre entornos (el nombre del entorno, el nivel de depuración, un límite, un texto) llega **al crear el contenedor**: es el factor III de los [doce factores](../glosario/03-datos-red-configuracion.md#doce-factores), *configuración en el entorno*.

Docker ofrece varios caminos, y la API del ejercicio los combina con una [precedencia](../glosario/03-datos-red-configuracion.md#precedencia) fija:

| Prioridad | Fuente | Cómo llega | En este laboratorio |
|-----------|--------|------------|---------------------|
| 1 (la más baja) | Valor por defecto del código | `POR_DEFECTO` en `app.py` | `saludo: Hola`, `max_tareas: 10`… |
| 2 | Fichero de configuración | Montado en `/config/ajustes.json` | `ajustes.json` |
| 3 (la más alta) | [Variable de entorno](../glosario/01-contenedores.md#variable-de-entorno) `APP_<CLAVE>` | `ENV` del [Dockerfile](../glosario/02-imagenes.md#dockerfile), `--env-file`, `-e` | `APP_ENTORNO`, `APP_SALUDO`… |

### 1 — Leer cómo carga la configuración la API

Abre la API en el editor:

```bash
# Abre el código de la API
code app.py
```

```python
POR_DEFECTO = {"entorno": "local", "saludo": "Hola", "depuracion": "false", "max_tareas": "10"}
FICHERO = os.environ.get("APP_CONFIG_FILE", "/config/ajustes.json")


def cargar_configuracion():
    config = dict(POR_DEFECTO)
    origen = {clave: "código" for clave in config}
    # 2. El fichero, si alguien lo ha montado
    if os.path.exists(FICHERO):
        with open(FICHERO, encoding="utf-8") as f:
            for clave, valor in json.load(f).items():
                if clave in config:
                    config[clave], origen[clave] = str(valor), f"fichero {FICHERO}"
    # 3. Las variables de entorno mandan sobre todo lo anterior
    for clave in config:
        variable = f"APP_{clave.upper()}"
        if variable in os.environ:
            config[clave], origen[clave] = os.environ[variable], f"variable {variable}"
    return config, origen


CONFIG, ORIGEN = cargar_configuracion()
```

La configuración se lee **una vez, al arrancar**. Y abre también el `Dockerfile`; tiene una línea de configuración:

```dockerfile
# Valor por defecto seguro: si nadie dice otra cosa, la imagen se comporta como producción
ENV APP_ENTORNO=produccion
```

### 2 — Construir la imagen una sola vez

Esta es la única construcción del lab: todo lo demás es la misma imagen con distinta configuración.

```bash
# Construye la imagen de la API
docker build -t config-api:m03-04 .
```

**Resultado esperado** (extracto final; los hashes cambian):

```text
...
#10 writing image sha256:a7eda92d05b8f661ed94bffa411399e26ec715740ca210a8accbc6afc70f4f18 done
#10 naming to docker.io/library/config-api:m03-04 done
#10 DONE 0.0s
```

### 3 — Arrancarla sin configuración

```bash
# La API sin ninguna configuración externa
docker run -d --name m03-config-api -p 8034:8000 config-api:m03-04
```

```bash
# Pide la configuración efectiva
curl -s localhost:8034/
```

**Resultado esperado:**

```text
{
  "config": {
    "depuracion": "false",
    "entorno": "produccion",
    "max_tareas": "10",
    "saludo": "Hola"
  },
  "origen": {
    "depuracion": "código",
    "entorno": "variable APP_ENTORNO",
    "max_tareas": "código",
    "saludo": "código"
  }
}
```

Todo viene del código salvo `entorno`, que viene de una variable aunque tú no hayas pasado ninguna: la del `ENV` del Dockerfile. Para el proceso, un `ENV` de la imagen es una variable de entorno como cualquier otra.

### 4 — Cambiar un valor con `-e`

Para cambiar la configuración de un contenedor hay que recrearlo: las variables se fijan al crearlo.

```bash
# Recrea la API con un saludo propio
docker rm -f m03-config-api
docker run -d --name m03-config-api -p 8034:8000 -e APP_SALUDO="Hola desde -e" config-api:m03-04
```

```bash
# Pide la configuración efectiva
curl -s localhost:8034/
```

**Resultado esperado:**

```text
{
  "config": {
    "depuracion": "false",
    "entorno": "produccion",
    "max_tareas": "10",
    "saludo": "Hola desde -e"
  },
  "origen": {
    "depuracion": "código",
    "entorno": "variable APP_ENTORNO",
    "max_tareas": "código",
    "saludo": "variable APP_SALUDO"
  }
}
```

Aquí las comillas son de la terminal: bash las quita y Docker recibe `Hola desde -e`.

### 5 — Un fichero de entorno para desarrollo

Con varias variables, `-e` se vuelve una línea interminable. `--env-file` las lee de un fichero, una por línea. Abre el de desarrollo:

```bash
# Abre el fichero de entorno de desarrollo
code dev.env
```

```text
# Configuración de desarrollo: una variable por línea, CLAVE=valor, sin comillas
APP_ENTORNO=desarrollo
APP_DEPURACION=true
APP_SALUDO=Hola, equipo de desarrollo
```

```bash
# Recrea la API con la configuración de desarrollo
docker rm -f m03-config-api
docker run -d --name m03-config-api -p 8034:8000 --env-file dev.env config-api:m03-04
```

```bash
# Pide la configuración efectiva
curl -s localhost:8034/
```

**Resultado esperado:**

```text
{
  "config": {
    "depuracion": "true",
    "entorno": "desarrollo",
    "max_tareas": "10",
    "saludo": "Hola, equipo de desarrollo"
  },
  "origen": {
    "depuracion": "variable APP_DEPURACION",
    "entorno": "variable APP_ENTORNO",
    "max_tareas": "código",
    "saludo": "variable APP_SALUDO"
  }
}
```

`entorno` ya no es `produccion`: `APP_ENTORNO=desarrollo` del fichero ha sustituido al `ENV` de la imagen.

### 6 — Otro fichero para producción

Misma imagen, otro fichero. Ábrelo con `code prod.env`:

```text
# Configuración de producción (sin secretos: las credenciales van aparte)
APP_ENTORNO=produccion
APP_DEPURACION=false
APP_MAX_TAREAS=50
```

```bash
# Recrea la API con la configuración de producción
docker rm -f m03-config-api
docker run -d --name m03-config-api -p 8034:8000 --env-file prod.env config-api:m03-04
```

```bash
# Pide la configuración efectiva
curl -s localhost:8034/
```

**Resultado esperado:**

```text
{
  "config": {
    "depuracion": "false",
    "entorno": "produccion",
    "max_tareas": "50",
    "saludo": "Hola"
  },
  "origen": {
    "depuracion": "variable APP_DEPURACION",
    "entorno": "variable APP_ENTORNO",
    "max_tareas": "variable APP_MAX_TAREAS",
    "saludo": "código"
  }
}
```

### 7 — `-e` y `--env-file` a la vez

En producción alguien necesita activar la depuración un momento, sin tocar `prod.env`. Pasa las dos cosas:

```bash
# Producción, pero con la depuración activada por -e
docker rm -f m03-config-api
docker run -d --name m03-config-api -p 8034:8000 --env-file prod.env -e APP_DEPURACION=true config-api:m03-04
```

```bash
# Pide la configuración efectiva
curl -s localhost:8034/
```

**Resultado esperado:**

```text
{
  "config": {
    "depuracion": "true",
    "entorno": "produccion",
    "max_tareas": "50",
    "saludo": "Hola"
  },
  "origen": {
    "depuracion": "variable APP_DEPURACION",
    "entorno": "variable APP_ENTORNO",
    "max_tareas": "variable APP_MAX_TAREAS",
    "saludo": "código"
  }
}
```

Gana `-e`. Para ver qué recibió exactamente el contenedor, sin fiarte de lo que diga la aplicación, pregunta a Docker:

```bash
# Variables con las que se creó el contenedor, una por línea
docker inspect m03-config-api --format '{{range .Config.Env}}{{println .}}{{end}}'
```

**Resultado esperado:**

```text
APP_ENTORNO=produccion
APP_DEPURACION=false
APP_MAX_TAREAS=50
APP_DEPURACION=true
PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
LANG=C.UTF-8
GPG_KEY=7169605F62C751356D054A26A821E680E5FA6305
PYTHON_VERSION=3.12.16
PYTHON_SHA256=b5796915dc45ff745cfb4e990a7e7c93d6f546328a102ce31448d69ebc37575c
PYTHONDONTWRITEBYTECODE=1
PYTHONUNBUFFERED=1

```

**Cómo se lee:**

| Líneas | De dónde salen |
|--------|----------------|
| Las tres primeras | `prod.env` |
| `APP_DEPURACION=true` | `-e`; aparece **después**, y en una lista de variables gana la última |
| `PATH` … `PYTHON_SHA256` | `ENV` de la [imagen base](../glosario/02-imagenes.md#imagen-base) `python:3.12-slim` |
| `PYTHONDONTWRITEBYTECODE`, `PYTHONUNBUFFERED` | `ENV` del Dockerfile del ejercicio |

El `APP_ENTORNO=produccion` del Dockerfile no sale dos veces: `prod.env` lo ha sustituido con el mismo valor.

### 8 — Un fichero de configuración montado en solo lectura

Hay configuración que se expresa mejor en un fichero estructurado. Mira `ajustes.json` con `code ajustes.json`:

```json
{
  "saludo": "Bienvenido (desde el fichero)",
  "max_tareas": 25
}
```

Lo montas en la ruta que la API espera, con `:ro` para que el contenedor no pueda cambiarlo, junto con `prod.env`:

```bash
# Producción + fichero de configuración montado en solo lectura
docker rm -f m03-config-api
docker run -d --name m03-config-api -p 8034:8000 --env-file prod.env -v "$PWD/ajustes.json":/config/ajustes.json:ro config-api:m03-04
```

```bash
# Pide la configuración efectiva
curl -s localhost:8034/
```

**Resultado esperado:**

```text
{
  "config": {
    "depuracion": "false",
    "entorno": "produccion",
    "max_tareas": "50",
    "saludo": "Bienvenido (desde el fichero)"
  },
  "origen": {
    "depuracion": "variable APP_DEPURACION",
    "entorno": "variable APP_ENTORNO",
    "max_tareas": "variable APP_MAX_TAREAS",
    "saludo": "fichero /config/ajustes.json"
  }
}
```

**Cómo se lee:** `saludo` sale del fichero (no había variable que lo pisara); `max_tareas` vale `50` y no `25`, porque `APP_MAX_TAREAS` de `prod.env` gana al fichero. Es la precedencia de la tabla del principio, comprobada.

Intenta cambiar el fichero desde dentro del contenedor:

```bash
# Intenta sobrescribir la configuración desde el contenedor
docker exec m03-config-api sh -c "echo {} > /config/ajustes.json"
```

**Resultado esperado:**

```text
sh: 1: cannot create /config/ajustes.json: Read-only file system
```

```bash
# Montajes del contenedor
docker inspect m03-config-api --format '{{json .Mounts}}'
```

**Resultado esperado:**

```text
[{"Type":"bind","Source":"/workspaces/docker-desarrolladores-101/ejercicios/M03-04-configuracion-externa/ajustes.json","Destination":"/config/ajustes.json","Mode":"ro","RW":false,"Propagation":"rprivate"}]
```

`"RW":false`: el contenedor lee la configuración, pero no la puede alterar.

## Comprueba tu entendimiento

**La precedencia, de memoria**
Sin ejecutar nada, di qué valdría `saludo` con `--env-file dev.env` y `ajustes.json` montado. Después compruébalo recreando el contenedor así y llamando a `curl -s localhost:8034/`.
→ `Hola, equipo de desarrollo`, con origen `variable APP_SALUDO`: la variable de `dev.env` gana al fichero. En cambio `max_tareas` vale `25`, con origen `fichero /config/ajustes.json`, porque `dev.env` no la define.

**El orden en la línea de comandos no cambia la prioridad**
Recrea el contenedor con `-e APP_DEPURACION=true --env-file prod.env` (el `-e` antes) y llama a la API.
→ `"depuracion": "true"` igualmente: Docker aplica primero el fichero y después los `-e`, estén donde estén.

## Investiga

**¿Cuándo lee la API el fichero?** Con el contenedor del paso 8 en marcha, edita `ajustes.json` y cambia el saludo por `Bienvenido, versión 2 del fichero`. Guarda y mira si el contenedor ve el cambio:

```bash
# El fichero, visto desde dentro del contenedor
docker exec m03-config-api cat /config/ajustes.json
```

```text
{
  "saludo": "Bienvenido, versión 2 del fichero",
  "max_tareas": 25
}
```

El contenedor ya ve el texto nuevo: VS Code guarda sobre el mismo fichero, y el montaje apunta a ese
fichero. Otros editores guardan creando un fichero nuevo y entonces el contenedor se queda con el
antiguo (ver «Errores frecuentes»). Ahora pregunta a la API:

```bash
# Solo las líneas del saludo
curl -s localhost:8034/ | grep '"saludo"'
```

```text
    "saludo": "Bienvenido (desde el fichero)"
    "saludo": "fichero /config/ajustes.json"
```

La API sigue con el saludo antiguo: leyó el fichero al arrancar. Reinicia el contenedor:

```bash
# Reinicia el proceso para que relea la configuración
docker restart m03-config-api
```

```bash
# Solo las líneas del saludo
curl -s localhost:8034/ | grep '"saludo"'
```

```text
    "saludo": "Bienvenido, versión 2 del fichero"
    "saludo": "fichero /config/ajustes.json"
```

Para un fichero montado basta reiniciar, porque el montaje es el mismo. Para una variable de entorno, no: hay que recrear el contenedor. Deja `ajustes.json` como estaba.

## Experimenta

**Comillas en un fichero de entorno.** En `dev.env`, escribe el saludo entre comillas, como lo harías en la terminal:

```text
APP_SALUDO="Hola, equipo de desarrollo"
```

Predice qué saludo devolverá la API. Después compruébalo:

```bash
# Recrea la API con el dev.env modificado
docker rm -f m03-config-api
docker run -d --name m03-config-api -p 8034:8000 --env-file dev.env config-api:m03-04
```

```bash
# Solo las líneas del saludo
curl -s localhost:8034/ | grep '"saludo"'
```

```text
    "saludo": "\"Hola, equipo de desarrollo\"",
    "saludo": "variable APP_SALUDO"
```

Las comillas forman parte del valor (`\"` es una comilla dentro del JSON). `--env-file` no es bash: no interpreta comillas, ni `$VARIABLES`, ni espacios al final. Todo lo que hay después del `=` es el valor. Quita las comillas de `dev.env`.

## Reto

### 1 — Una imagen, dos entornos a la vez

**La situación:** un compañero propone tener dos imágenes, `config-api:dev` y `config-api:prod`, cada una con su configuración copiada dentro. Tú defiendes que con una basta. Lo vas a demostrar con dos contenedores en marcha a la vez a partir de la **misma** imagen.

**Qué haces:** arranca `m03-config-dev` en el `8034` con `dev.env`, y `m03-config-prod` en el `8134` con `prod.env` y `ajustes.json` montado. Llama a los dos y compara la imagen de la que sale cada contenedor.

**Pistas:** el campo `.Image` de `docker inspect` da el identificador de la imagen de un contenedor, y `docker inspect` admite varios contenedores a la vez. El de la imagen está en `docker image inspect … --format '{{.Id}}'`.

**Lo que buscas:** dos respuestas con configuración distinta (`desarrollo` y `produccion`) y el mismo identificador de imagen en los dos contenedores.

<details>
<summary>Ver solución</summary>

```bash
# Borra el contenedor del recorrido para liberar el 8034
docker rm -f m03-config-api
```

```bash
# Dos contenedores de la misma imagen, con configuración distinta
docker run -d --name m03-config-dev -p 8034:8000 --env-file dev.env config-api:m03-04
docker run -d --name m03-config-prod -p 8134:8000 --env-file prod.env -v "$PWD/ajustes.json":/config/ajustes.json:ro config-api:m03-04
```

```bash
# Configuración del contenedor de desarrollo
curl -s localhost:8034/
```

```text
{
  "config": {
    "depuracion": "true",
    "entorno": "desarrollo",
    "max_tareas": "10",
    "saludo": "Hola, equipo de desarrollo"
  },
  "origen": {
    "depuracion": "variable APP_DEPURACION",
    "entorno": "variable APP_ENTORNO",
    "max_tareas": "código",
    "saludo": "variable APP_SALUDO"
  }
}
```

```bash
# Configuración del contenedor de producción
curl -s localhost:8134/
```

```text
{
  "config": {
    "depuracion": "false",
    "entorno": "produccion",
    "max_tareas": "50",
    "saludo": "Bienvenido (desde el fichero)"
  },
  "origen": {
    "depuracion": "variable APP_DEPURACION",
    "entorno": "variable APP_ENTORNO",
    "max_tareas": "variable APP_MAX_TAREAS",
    "saludo": "fichero /config/ajustes.json"
  }
}
```

```bash
# Imagen de cada contenedor y de la etiqueta
docker inspect m03-config-dev m03-config-prod --format '{{.Name}} {{.Image}}'
docker image inspect config-api:m03-04 --format '{{.Id}}'
```

```text
/m03-config-dev sha256:a7eda92d05b8f661ed94bffa411399e26ec715740ca210a8accbc6afc70f4f18
/m03-config-prod sha256:a7eda92d05b8f661ed94bffa411399e26ec715740ca210a8accbc6afc70f4f18
sha256:a7eda92d05b8f661ed94bffa411399e26ec715740ca210a8accbc6afc70f4f18
```

El mismo `sha256` (el tuyo será otro, pero igual en las tres líneas): exactamente los mismos bytes, dos comportamientos. Con dos imágenes, lo que probaste en desarrollo no sería lo que corre en producción, y cada cambio de configuración pediría un `docker build`. El montaje está en `solucion/arrancar.sh`.

**La regla:** se construye una imagen y se promueve tal cual de un entorno a otro; lo que cambia entre entornos se pasa al crear el contenedor.

</details>

## Errores frecuentes

| Síntoma | Causa probable | Cómo arreglarlo |
|---------|----------------|-----------------|
| Cambias `dev.env` y la API no se entera | Las variables se fijan al crear el contenedor; `docker restart` no las relee | Recrea el contenedor: `docker rm -f` y `docker run` de nuevo |
| El valor llega con comillas: `"\"Hola…\""` | `--env-file` no interpreta comillas | Escribe `CLAVE=valor` sin comillas (Experimenta) |
| El contenedor sale con `Exited (3)` y el log termina en `Worker failed to boot`; más arriba, `IsADirectoryError: [Errno 21] Is a directory: '/config/ajustes.json'` | La ruta del anfitrión en `-v` estaba mal escrita (`ajuste.json`): `-v` crea en su lugar una **carpeta** vacía y la monta | Borra la carpeta creada con `rmdir ajuste.json`, corrige la ruta y recrea. Con `--mount type=bind,…` Docker habría fallado al crear el contenedor en lugar de inventarse la carpeta |
| Editas `ajustes.json` y `docker exec … cat` muestra aún el contenido antiguo | Un fichero suelto montado sigue al fichero original; si el editor guarda creando un fichero nuevo, el contenedor se queda con el antiguo | Recrea el contenedor, o monta la carpeta que contiene el fichero en lugar del fichero |
| `cannot create /config/ajustes.json: Read-only file system` | El montaje es `:ro`, a propósito | La configuración se cambia en el anfitrión, no desde el contenedor |

```bash
# Comprueba qué variables ha recibido el contenedor
docker inspect m03-config-api --format '{{range .Config.Env}}{{println .}}{{end}}'
```

```bash
# Estado y últimas líneas del log del contenedor
docker ps -a --filter name=m03-config-api --format "{{.Status}}"
docker logs m03-config-api 2>&1 | tail -4
```

### Cierre

Deja limpio lo que ha creado este lab:

```bash
# Borra los contenedores y la imagen del lab
docker rm -f m03-config-api m03-config-dev m03-config-prod
docker rmi config-api:m03-04
```

## Conclusiones

### Qué es la configuración fuera de la imagen

Todo lo que cambia entre entornos llega al contenedor al crearlo, no al construir la imagen. Docker da tres vías (`ENV` en la imagen como valor por defecto, variables con `--env-file` y `-e`, y ficheros montados) y la aplicación decide cómo combinarlas.

```text
 config-api:m03-04 (una imagen)
   ├─ m03-config-dev   ← --env-file dev.env
   └─ m03-config-prod  ← --env-file prod.env + ajustes.json (ro)
```

### Cómo debe ser

| Requisito | En el lab |
|-----------|-----------|
| Una imagen para todos los entornos | El mismo `sha256` en `m03-config-dev` y `m03-config-prod` |
| Valores por defecto seguros en la imagen | `ENV APP_ENTORNO=produccion` |
| Un fichero de entorno por entorno, sin [secretos](../glosario/03-datos-red-configuracion.md#secreto) | `dev.env`, `prod.env` |
| Precedencia clara y documentada | Código < fichero < variable; `-e` gana a `--env-file` |
| Configuración montada en solo lectura | `ajustes.json:ro`, `"RW":false` |

### Dónde se rompe y cómo lo has detectado

| Fallo | Cómo lo has visto | Qué provoca |
|-------|-------------------|-------------|
| Comillas en `--env-file` | El saludo con `\"` en el JSON | Valores que no coinciden con lo esperado |
| Ruta de montaje mal escrita | `Exited (3)`, `IsADirectoryError` y una carpeta `ajuste.json` de `root` | El contenedor no arranca |
| Cambiar la configuración sin recrear | La API sigue con el valor antiguo hasta `docker restart` (fichero) o hasta recrear (variable) | Creer que un cambio está aplicado cuando no lo está |
| Fiarse de la aplicación | `docker inspect` muestra la variable dos veces | Dudas sobre qué valor se aplica |

### Cómo se perfecciona

Llevando los ficheros de entorno y los montajes a un [fichero de Compose](../glosario/04-compose.md#compose-yaml) por entorno (M04), validando la configuración al arrancar (que la API falle pronto si falta algo, en vez de usar un valor por defecto en silencio), mostrando al arrancar de dónde sale cada valor (como hace la API del lab) y dejando las credenciales fuera de todo esto (lab 05).

### En una frase

> 🔑 La imagen se construye una vez; cada entorno la configura al crear el contenedor, y `docker inspect` dice siempre qué ha recibido de verdad.
