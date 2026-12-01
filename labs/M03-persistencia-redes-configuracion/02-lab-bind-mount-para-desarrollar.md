# Lab — Bind mount para desarrollar

[← Página anterior](01-lab-volumenes.md) · [Siguiente página →](03-lab-redes-y-nombres.md)

En este lab practicas el **[bind mount](../glosario/03-datos-red-configuracion.md#bind-mount)** frente a la **imagen empaquetada** con una API Flask mínima (`ejercicios/M03-02-bind-mount-para-desarrollar/`) que responde con un mensaje. Primero la ejecutas tal como se despliega y ves que cambiar el código no cambia nada; después montas tu carpeta dentro del contenedor y la API se recarga cada vez que guardas.

### Objetivo

Comprender qué es un bind mount para desarrollar frente a una imagen empaquetada: cómo funciona, cómo debe usarse, cómo se detecta que un montaje tapa algo que la imagen necesitaba y cómo se evita.

### Punto de partida

- Una terminal en el Codespace del curso (**Terminal → New Terminal**).
- Ejercicio: `ejercicios/M03-02-bind-mount-para-desarrollar/`, con `app.py` (la API), `requirements.txt` y un `Dockerfile` completo.
- El lab [publica el puerto](../glosario/01-contenedores.md#publicacion-de-puertos) `8032` del Codespace.

```bash
# Entra en la carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M03-02-bind-mount-para-desarrollar
```

Si repites el lab, borra antes lo que deja (los `No such container` no son un error):

```bash
# Borra los contenedores del lab
docker rm -f m03-bind-empaquetada m03-bind-dev m03-bind-venv
```

Y vuelve a dejar en `app.py` la línea `MENSAJE = "Hola desde la versión 1"`.

### Qué está pasando

Una imagen bien hecha lleva el código **copiado dentro**: es lo que la hace reproducible, porque en producción corre exactamente lo que se probó. Pero para programar es un estorbo: cada cambio pide `docker build` y recrear el contenedor.

Un **bind mount** monta una carpeta del anfitrión dentro del contenedor. Si montas tu carpeta de código sobre la ruta donde la imagen tiene la aplicación (`/app`), el contenedor ejecuta lo que tienes en el editor. Con un servidor que recarga al detectar cambios, guardar es suficiente. La imagen sigue siendo la misma; lo que cambia es de dónde salen los ficheros de `/app`.

| | Ejecución empaquetada | Desarrollo con bind mount |
|---|---|---|
| Contenedor | `m03-bind-empaquetada` | `m03-bind-dev` |
| Código | El que `COPY app.py .` metió en la imagen | El de tu carpeta, montado con `-v "$PWD":/app` |
| Servidor | gunicorn (el `CMD` de la imagen) | `flask --debug`, que recarga al guardar |
| En un proyecto real | Lo que se despliega | Tu puesto de trabajo |

### 1 — Leer la API y su Dockerfile

Abre los dos ficheros en el editor:

```bash
# Abre el código de la API
code app.py
```

```python
"""API mínima para comparar la imagen empaquetada con el código montado desde el host."""
from flask import Flask, jsonify, request

app = Flask(__name__)
# Respuestas JSON con tildes legibles (sin ó)
app.json.ensure_ascii = False

# Cambia este texto durante el lab para ver quién sirve el código: la imagen o tu carpeta
MENSAJE = "Hola desde la versión 1"


@app.get("/")
def inicio():
    # SERVER_SOFTWARE dice qué servidor atiende la petición (gunicorn o el de desarrollo de Flask)
    return jsonify(mensaje=MENSAJE, servidor=request.environ.get("SERVER_SOFTWARE"))
```

```bash
# Abre el Dockerfile
code Dockerfile
```

```dockerfile
# Imagen de la API: lista para ejecutarse empaquetada, sin nada del host
FROM python:3.12-slim

# Sin ficheros .pyc (no ensucian la carpeta del host al montarla) y salida sin búfer (logs al momento)
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Dependencias en su propia capa
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# El código queda copiado DENTRO de la imagen
COPY app.py .

EXPOSE 8000

# Ejecución empaquetada: servidor de producción, sin recarga
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

Las dependencias se instalan en el Python del sistema de la imagen, **fuera** de `/app`. Eso importará en el reto.

### 2 — Construir la imagen

```bash
# Construye la imagen de la API
docker build -t saludos-dev:m03-02 .
```

**Resultado esperado** (extracto final; los hashes cambian):

```text
...
#10 exporting to image
#10 exporting layers 0.0s done
#10 writing image sha256:2ea114e36cbd74c62d8d1da0401169ac70bfa530efa0b7cfc4b6e0e62ab9100d done
#10 naming to docker.io/library/saludos-dev:m03-02 done
#10 DONE 0.0s
```

### 3 — Ejecutarla empaquetada

Arrancas la imagen tal como se desplegaría: sin montajes y con su `CMD`.

```bash
# La API empaquetada, publicada en el 8032
docker run -d --name m03-bind-empaquetada -p 8032:8000 saludos-dev:m03-02
```

```bash
# Llama a la API
curl -s localhost:8032/
```

**Resultado esperado:**

```text
{"mensaje":"Hola desde la versión 1","servidor":"gunicorn/23.0.0"}
```

`servidor` confirma que responde gunicorn, el servidor de la imagen.

### 4 — Cambiar el código y ver que no cambia nada

Edita `app.py` en el editor: cambia `versión 1` por `versión 2` en la línea de `MENSAJE` y guarda.

```python
MENSAJE = "Hola desde la versión 2"
```

```bash
# Vuelve a llamar a la API
curl -s localhost:8032/
```

**Resultado esperado:**

```text
{"mensaje":"Hola desde la versión 1","servidor":"gunicorn/23.0.0"}
```

Sigue la versión 1. Mira qué código tiene el contenedor:

```bash
# La línea MENSAJE del app.py que hay DENTRO del contenedor
docker exec m03-bind-empaquetada grep "MENSAJE =" app.py
```

**Resultado esperado:**

```text
MENSAJE = "Hola desde la versión 1"
```

El contenedor tiene su copia, la que se hizo al construir. Tu `app.py` y el suyo ya son ficheros distintos. Para ver la versión 2 en modo empaquetado habría que reconstruir y recrear.

```bash
# Quita el contenedor empaquetado
docker rm -f m03-bind-empaquetada
```

### 5 — Arrancar en modo desarrollo con tu carpeta montada

Misma imagen, dos cambios en `docker run`:

- `-v "$PWD":/app` monta tu carpeta actual sobre `/app`, encima del código copiado en la imagen.
- Después del nombre de la imagen, un comando que sustituye al `CMD`: el servidor de desarrollo de Flask con `--debug`, que vigila los ficheros y recarga al detectar un cambio.

```bash
# La misma imagen con tu carpeta montada y el servidor de desarrollo
docker run -d --name m03-bind-dev -p 8032:8000 -v "$PWD":/app saludos-dev:m03-02 flask --app app run --debug --host 0.0.0.0 --port 8000
```

```bash
# Llama a la API
curl -s localhost:8032/
```

**Resultado esperado:**

```text
{
  "mensaje": "Hola desde la versión 2",
  "servidor": "Werkzeug/3.1.9"
}
```

Sin reconstruir, la API ya dice `versión 2`: está leyendo tu `app.py`. Responde Werkzeug, el servidor de desarrollo de Flask, que además da el JSON con sangría. `--host 0.0.0.0` hace falta para que escuche en la red del contenedor y no solo en su `localhost`.

```bash
# Log del servidor de desarrollo
docker logs m03-bind-dev
```

**Resultado esperado** (el PIN y la IP cambian; la línea `WARNING` sale en rojo):

```text
 * Serving Flask app 'app'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:8000
 * Running on http://172.17.0.2:8000
Press CTRL+C to quit
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 344-669-954
172.17.0.1 - - [30/Nov/2026 21:20:09] "GET / HTTP/1.1" 200 -
```

El propio servidor avisa de que no es para producción: el depurador permite ejecutar código desde el navegador si salta un error.

### 6 — Editar y ver la recarga

Edita otra vez `app.py`: pon `versión 3` y guarda. Espera 2 s.

```bash
# Últimas líneas del log
docker logs m03-bind-dev 2>&1 | tail -5
```

**Resultado esperado** (la hora y el PIN cambian):

```text
172.17.0.1 - - [30/Nov/2026 21:20:09] "GET / HTTP/1.1" 200 -
 * Detected change in '/app/app.py', reloading
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 344-669-954
```

```bash
# Llama a la API
curl -s localhost:8032/
```

**Resultado esperado:**

```text
{
  "mensaje": "Hola desde la versión 3",
  "servidor": "Werkzeug/3.1.9"
}
```

Has cambiado el código de un contenedor en marcha guardando un fichero. Esto es el ciclo de desarrollo: editar, guardar, probar.

## Comprueba tu entendimiento

**El montaje es tu carpeta, no una copia**
Ejecuta `docker exec m03-bind-dev grep "MENSAJE =" app.py`.
→ `MENSAJE = "Hola desde la versión 3"`: el mismo texto que tienes en el editor, al contrario que en el paso 4.

**La imagen no ha cambiado**
Ejecuta `docker run --rm saludos-dev:m03-02 grep "MENSAJE =" app.py`.
→ `MENSAJE = "Hola desde la versión 1"`: la imagen sigue con el código del `docker build`. Lo que se desplegaría es la versión 1 hasta que reconstruyas.

## Investiga

**¿Qué ve el contenedor en `/app`?**

```bash
# Contenido de /app dentro del contenedor de desarrollo
docker exec m03-bind-dev ls -la /app
```

**Resultado esperado** (fechas y tamaños pueden variar):

```text
total 20
drwxrwxr-x 3 1000 1000  140 Nov 30 21:20 .
drwxr-xr-x 1 root root 4096 Nov 30 21:20 ..
-rw-rw-r-- 1 1000 1000   10 Nov 30 21:20 .dockerignore
-rw-rw-r-- 1 1000 1000  571 Nov 30 21:20 Dockerfile
-rw-rw-r-- 1 1000 1000  584 Nov 30 21:20 app.py
-rw-rw-r-- 1 1000 1000   30 Nov 30 21:20 requirements.txt
drwxrwxr-x 2 1000 1000  120 Nov 30 21:20 solucion
```

Está el `Dockerfile`, la carpeta `solucion` y el `.dockerignore`: ficheros que la imagen nunca copió en `/app`. Es tu carpeta entera. Los ficheros son del usuario `1000`, tu usuario en el Codespace; dentro del contenedor no hay nadie con ese número, por eso sale el número y no un nombre.

**¿Qué tipo de montaje es?**

```bash
# Montajes del contenedor de desarrollo
docker inspect m03-bind-dev --format '{{json .Mounts}}'
```

```text
[{"Type":"bind","Source":"/workspaces/docker-desarrolladores-101/ejercicios/M03-02-bind-mount-para-desarrollar","Destination":"/app","Mode":"","RW":true,"Propagation":"rprivate"}]
```

`"Type":"bind"` y una ruta del anfitrión en `Source`, frente al `"Type":"volume"` con nombre de un [volumen](../glosario/03-datos-red-configuracion.md#volumen). `"RW":true`: el contenedor también puede **escribir** en tu carpeta.

**¿Qué pasa si el contenedor escribe en tu carpeta?**

```bash
# Crea un fichero desde dentro del contenedor
docker exec m03-bind-dev touch /app/creado-dentro.txt
```

```bash
# Míralo desde el anfitrión
ls -l creado-dentro.txt
```

**Resultado esperado** (la fecha cambia):

```text
-rw-r--r-- 1 root root 0 Nov 30 22:20 creado-dentro.txt
```

El fichero aparece en tu carpeta y es de `root`, porque el proceso del contenedor corre como `root`. Es la razón de `PYTHONDONTWRITEBYTECODE=1` en el [Dockerfile](../glosario/02-imagenes.md#dockerfile): sin ella, Python dejaría carpetas `__pycache__` de `root` en tu proyecto. Bórralo (`-f` evita la pregunta por ser de otro usuario):

```bash
# Borra el fichero creado desde el contenedor
rm -f creado-dentro.txt
```

## Experimenta

**Montaje sin servidor de recarga.** Predice: si arrancas la imagen con tu carpeta montada pero con su `CMD` de siempre (gunicorn), ¿qué versión responde al arrancar? ¿Y después de cambiar `app.py`?

```bash
# Tu carpeta montada, pero con gunicorn (el CMD de la imagen)
docker rm -f m03-bind-dev
docker run -d --name m03-bind-dev -p 8032:8000 -v "$PWD":/app saludos-dev:m03-02
```

```bash
# Llama a la API
curl -s localhost:8032/
```

```text
{"mensaje":"Hola desde la versión 3","servidor":"gunicorn/23.0.0"}
```

Al arrancar lee tu carpeta: versión 3. Ahora pon `versión 4` en `app.py`, guarda y llama otra vez:

```text
{"mensaje":"Hola desde la versión 3","servidor":"gunicorn/23.0.0"}
```

Sigue la 3: gunicorn cargó el código al arrancar y no vigila los ficheros. Reinicia el contenedor:

```bash
# Reinicia el proceso del contenedor
docker restart m03-bind-dev
```

```bash
# Llama a la API
curl -s localhost:8032/
```

```text
{"mensaje":"Hola desde la versión 4","servidor":"gunicorn/23.0.0"}
```

El montaje decide **qué** ficheros ve el contenedor; el servidor decide **cuándo** los vuelve a leer. Hacen falta las dos cosas para que guardar sea suficiente.

## Reto

### 1 — El montaje que tapa las dependencias

**La situación:** una compañera propone instalar las dependencias en un entorno virtual dentro de `/app/.venv`, «para tenerlo todo junto», como se hace con `node_modules` en un proyecto Node. El Dockerfile que propone está en `solucion/Dockerfile.venv`. En modo empaquetado funciona. Tú sospechas que en modo desarrollo, con tu carpeta montada en `/app`, no.

**Qué haces:**

1. Construye la imagen de la propuesta con la etiqueta `saludos-dev:m03-02-venv`.
2. Arráncala como en el paso 5 (tu carpeta en `/app`, servidor de desarrollo), con el nombre `m03-bind-venv`.
3. Explica el error y arréglalo **sin cambiar el Dockerfile**, solo con opciones de `docker run`.

```bash
# Construye la imagen de la propuesta
docker build -f solucion/Dockerfile.venv -t saludos-dev:m03-02-venv .
```

**Pistas:** en tu carpeta no hay ninguna `.venv`. Un `-v` con solo una ruta del contenedor (`-v /ruta`) crea un [volumen anónimo](../glosario/03-datos-red-configuracion.md#volumen-anonimo) en esa ruta, y la imagen lo llena con lo que ella tiene ahí. Si un montaje está dentro de otro, el más concreto gana.

**Lo que buscas:** primero, que el contenedor no arranque y saber por qué; después, `curl -s localhost:8032/` respondiendo con `Werkzeug` y tu carpeta montada.

<details>
<summary>Ver solución</summary>

```bash
# Libera el 8032: quita el contenedor de desarrollo de los pasos anteriores
docker rm -f m03-bind-dev
```

```bash
# Tu carpeta sobre /app con la imagen que instala en /app/.venv
docker run -d --name m03-bind-venv -p 8032:8000 -v "$PWD":/app saludos-dev:m03-02-venv flask --app app run --debug --host 0.0.0.0 --port 8000
```

```text
dffb82e718f51666a167cebcf4109efd567aa0595279d70b9fc056709ffc1252
docker: Error response from daemon: failed to create task for container: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: exec: "flask": executable file not found in $PATH: unknown

Run 'docker run --help' for more information
```

El contenedor se crea pero no arranca: `flask` estaba en `/app/.venv/bin`, y tu carpeta, montada sobre `/app`, no tiene `.venv`. El montaje ha tapado las dependencias que la imagen instaló. El arreglo: un volumen anónimo en `/app/.venv`, más concreto que `/app`. La primera vez, Docker lo llena con lo que la imagen tiene en esa ruta.

```bash
# Tu carpeta en /app y un volumen propio para /app/.venv
docker rm -f m03-bind-venv
docker run -d --name m03-bind-venv -p 8032:8000 -v "$PWD":/app -v /app/.venv saludos-dev:m03-02-venv flask --app app run --debug --host 0.0.0.0 --port 8000
```

```bash
# Llama a la API
curl -s localhost:8032/
```

```text
{
  "mensaje": "Hola desde la versión 4",
  "servidor": "Werkzeug/3.1.9"
}
```

```bash
# Los dos montajes del contenedor
docker inspect m03-bind-venv --format '{{range .Mounts}}{{.Type}} {{.Destination}}{{println}}{{end}}'
```

```text
bind /app
volume /app/.venv

```

Funciona, pero hay que acordarse del segundo `-v` cada vez, y Docker deja en tu carpeta una `.venv` vacía de `root` como punto de montaje. La solución de fondo es la del Dockerfile del ejercicio: instalar las dependencias **fuera** de la ruta que se monta. Limpia el contenedor (con `-v`, para su volumen anónimo) y la carpeta vacía:

```bash
# Borra el contenedor, su volumen anónimo y la carpeta vacía que dejó
docker rm -f -v m03-bind-venv
rmdir .venv
```

**La regla:** un bind mount sustituye por completo lo que la imagen tenía en esa ruta; lo que la aplicación necesita y no está en tu carpeta tiene que vivir fuera de la ruta montada.

</details>

## Errores frecuentes

| Síntoma | Causa probable | Cómo arreglarlo |
|---------|----------------|-----------------|
| Cambias el código y la API sigue igual | Contenedor sin montaje (imagen empaquetada) o servidor sin recarga (gunicorn) | Arranca con `-v "$PWD":/app` y el servidor de desarrollo (paso 5) |
| `curl: (56) Recv failure: Connection reset by peer` con el servidor de desarrollo | Falta `--host 0.0.0.0`: Flask escucha solo en el `localhost` del contenedor | Añade `--host 0.0.0.0` al comando `flask run` |
| `exec: "flask": executable file not found in $PATH` | El montaje en `/app` tapa dependencias instaladas dentro de `/app` | Instala fuera de la ruta montada o añade un volumen para esa subcarpeta (reto) |
| La API muestra un `app.py` que no es el tuyo | Has lanzado `docker run` desde otra carpeta: `$PWD` es la carpeta actual | Entra en la carpeta del ejercicio (abajo) y recrea el contenedor |
| Ficheros de `root` en tu proyecto (`__pycache__`, ficheros creados por la app) | El proceso del contenedor escribe como `root` en tu carpeta montada | `PYTHONDONTWRITEBYTECODE=1`; bórralos con `rm -f`; en M06 se ejecuta como [usuario no privilegiado](../glosario/06-publicacion-seguridad.md#user) |

```bash
# Entra en la carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M03-02-bind-mount-para-desarrollar
```

### Cierre

Deja limpio lo que ha creado este lab:

```bash
# Borra los contenedores y las imágenes del lab
docker rm -f m03-bind-empaquetada m03-bind-dev m03-bind-venv
docker rmi saludos-dev:m03-02 saludos-dev:m03-02-venv
```

## Conclusiones

### Qué es un bind mount para desarrollar

Una carpeta del anfitrión montada tal cual en una ruta del contenedor. Montada sobre la ruta del código, convierte la imagen empaquetada en un entorno de desarrollo: mismo sistema, mismo Python, mismas dependencias, pero el código es el de tu editor.

```text
 imagen saludos-dev:m03-02         contenedor m03-bind-dev
   /app/app.py  (versión 1)   ──►    /app  ◄── bind ── tu carpeta (versión 3)
   python + flask + gunicorn         python + flask   (de la imagen)
```

### Cómo debe ser

| Requisito | En el lab |
|-----------|-----------|
| Se monta solo la carpeta del código | `-v "$PWD":/app` desde la carpeta del ejercicio |
| Las dependencias viven fuera de la ruta montada | `pip install` en el Python del sistema, no en `/app/.venv` |
| Servidor con recarga en desarrollo, sin recarga en producción | `flask --debug` frente al `CMD` con gunicorn |
| La imagen que se despliega no depende del montaje | `docker run --rm saludos-dev:m03-02 …` sigue mostrando la versión 1 |

### Dónde se rompe y cómo lo has detectado

| Fallo | Cómo lo has visto | Qué provoca |
|-------|-------------------|-------------|
| Código copiado en la imagen | `versión 1` tras editar; `docker exec … grep` muestra la copia | Pruebas sobre un código que no es el tuyo |
| Montaje sin recarga | gunicorn sigue en la versión 3 hasta `docker restart` | Cambios que «no hacen nada» |
| Montaje que tapa la imagen | `exec: "flask": executable file not found` | El contenedor ni arranca |
| Escrituras como `root` en tu carpeta | `ls -l` muestra `root root` | Ficheros que tu usuario no puede editar |

### Cómo se perfecciona

Declarando el modo desarrollo en un [fichero de Compose](../glosario/04-compose.md#compose-yaml) (M04, con su bind mount y su comando), separando las dependencias de la ruta del código desde el Dockerfile, ejecutando el contenedor con tu usuario o con un usuario no privilegiado (M06) y recordando que lo que se prueba antes de desplegar es la imagen empaquetada, no el contenedor de desarrollo.

### En una frase

> 🔑 El bind mount pone tu carpeta en lugar de lo que la imagen tenía en esa ruta: rápido para programar, pero lo que se despliega sigue siendo la imagen.
