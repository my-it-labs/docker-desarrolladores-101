# Lab — Build multietapa

[← Página anterior](03-lab-capas-y-cache.md) · [Siguiente página →](05-lab-imagen-base.md)

En este lab practicas el **build [multietapa](../glosario/02-imagenes.md#build-multietapa)** con un servicio «saludos» mínimo en Go (17 líneas, solo
la biblioteca estándar). Lo empaquetas primero en una sola etapa, sobre la imagen con el compilador de
Go, y después en dos: una etapa compila y la otra, mínima, solo recibe el binario. Comparas tamaños y
lo que hay dentro de cada imagen.

### Objetivo

Comprender qué es un build multietapa y por qué separa compilar de ejecutar: cómo funciona, cómo debe
ser, cómo se detectan sus debilidades y cómo se mejora.

### Punto de partida

- Codespace del curso abierto, con una terminal (**Terminal → New Terminal**).
- Ejercicio: [`ejercicios/M02-04-build-multietapa/`](../../ejercicios/M02-04-build-multietapa/), con
  `main.go`, `go.mod`, un `.dockerignore` y un `Dockerfile` de una etapa. **No hay
  `Dockerfile.multietapa`**: lo escribes tú. La versión terminada está en `solucion/`.
- No hace falta tener Go instalado: compila dentro de Docker.
- Puertos del lab: `8024` (una etapa) y `8124` (multietapa).

Si repites el lab, borra primero lo que creó la vez anterior:

```bash
# Borra los contenedores y las imágenes de este lab, si existen
docker rm -f m02-04-una-etapa m02-04-multietapa
docker rmi saludos-go:m02-04-una-etapa saludos-go:m02-04-multietapa saludos-go:m02-04-compilacion saludos-go:m02-04-scratch
```

```bash
# Entra en la carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M02-04-build-multietapa
```

### Qué está pasando

Para **construir** un programa hacen falta herramientas (compilador, gestor de paquetes, cabeceras,
cachés de descarga); para **ejecutarlo**, a menudo solo el resultado. Si todo va en la misma imagen,
cada servidor que la ejecuta descarga y guarda esas herramientas, y cada una es [superficie de ataque](../glosario/06-publicacion-seguridad.md#superficie-de-ataque):
más paquetes, más [vulnerabilidades](../glosario/06-publicacion-seguridad.md#cve) que parchear, más utilidades disponibles para quien entre en el contenedor.

Un [Dockerfile](../glosario/02-imagenes.md#dockerfile) **multietapa** tiene varios `FROM`. Cada uno abre una etapa nueva, que parte de cero; la
última es la imagen final. `COPY --from=<etapa>` trae ficheros de una etapa anterior, y todo lo demás
de esa etapa se queda fuera.

| Pieza | En un proyecto real | En este lab |
|-------|---------------------|-------------|
| Etapa de compilación | SDK de Go/Java/.NET/Node, `build-essential` para Python | `golang:1.23-alpine` |
| Artefacto | Binario, `.jar`, `dist/`, entorno virtual de Python | `/saludos` |
| Imagen de ejecución | Base mínima con el runtime justo | `gcr.io/distroless/static-debian12:nonroot` |

Go es el caso más visible porque compila a un único binario estático. En Python la idea es la misma:
una etapa con compiladores instala las dependencias en un entorno virtual (`/opt/venv`) y la etapa
final, sobre `python:3.12-slim`, copia solo ese entorno.

### 1 — Mirar el servicio

Abres el código: un servidor HTTP con una ruta, `GET /saludo/{nombre}`, escuchando en el puerto 8000.

```bash
# Abre el código del servicio
code main.go
```

```go
// Servicio «saludos» mínimo en Go: solo la biblioteca estándar (net/http).
package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {
	// GET /saludo/{nombre} → saludo en texto plano
	http.HandleFunc("GET /saludo/{nombre}", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hola, %s (desde Go)\n", r.PathValue("nombre"))
	})
	log.Println("Escuchando en :8000")
	log.Fatal(http.ListenAndServe(":8000", nil))
}
```

Y el Dockerfile de una etapa que trae el ejercicio:

```dockerfile
# Servicio Go en UNA etapa: la imagen final lleva el compilador y todo el SDK de Go
FROM golang:1.23-alpine

WORKDIR /src

# Código fuente y definición del módulo
COPY go.mod main.go ./

# Compila el binario dentro de la imagen
RUN go build -o /usr/local/bin/saludos .

EXPOSE 8000
CMD ["/usr/local/bin/saludos"]
```

**Cómo se lee:** la imagen final es `golang:1.23-alpine` más el binario: lleva el compilador, la
biblioteca estándar en código fuente y el código del servicio, aunque para ejecutar solo hace falta el binario.

### 2 — Construir en una etapa

Construyes la versión de una etapa.

```bash
# Construye la imagen de una sola etapa
docker build -t saludos-go:m02-04-una-etapa .
```

**Resultado esperado** (los tiempos cambian; si ya tenías `golang:1.23-alpine`, no aparecen las
líneas de descarga `sha256:… / …` ni `extracting`):

```text
[+] Building 13.0s (10/10) FINISHED                                                  docker:default
 => [internal] load build definition from Dockerfile                                           0.0s
 => => transferring dockerfile: 355B                                                           0.0s
 => [internal] load metadata for docker.io/library/golang:1.23-alpine                          1.1s
 => [auth] library/golang:pull token for registry-1.docker.io                                  0.0s
 => [internal] load .dockerignore                                                              0.0s
 => => transferring context: 93B                                                               0.0s
 => [1/4] FROM docker.io/library/golang:1.23-alpine@sha256:383395b794dffa5b53012a212365d40c8e  4.6s
 => => resolve docker.io/library/golang:1.23-alpine@sha256:383395b794dffa5b53012a212365d40c8e  0.0s
...
 => => sha256:d5791340ef181f05ef1e99760e4be81cb2008d99b2bc1e56b2faa9b6295d0 74.07MB / 74.07MB  2.3s
...
 => => extracting sha256:d5791340ef181f05ef1e99760e4be81cb2008d99b2bc1e56b2faa9b6295d0ac3      2.2s
...
 => [internal] load build context                                                              0.0s
 => => transferring context: 533B                                                              0.0s
 => [2/4] WORKDIR /src                                                                         0.3s
 => [3/4] COPY go.mod main.go ./                                                               0.0s
 => [4/4] RUN go build -o /usr/local/bin/saludos .                                             6.7s
 => exporting to image                                                                         0.3s
 => => exporting layers                                                                        0.2s
 => => writing image sha256:2dee49b484a50bc47f3414c9fd545ce5dbcdc97407ab42049e0519e23ca20746   0.0s
 => => naming to docker.io/library/saludos-go:m02-04-una-etapa                                 0.0s
```

(Se omiten el resto de [capas](../glosario/02-imagenes.md#capa) descargadas.) **Cómo se lee:** la base del SDK de Go descarga más de 74 MB
comprimidos y `go build` tarda unos 7 s compilando el servicio y la parte de la biblioteca estándar que usa.

### 3 — Arrancar y probar la versión de una etapa

```bash
# Arranca el servicio de una etapa publicado en el 8024
docker run -d --name m02-04-una-etapa -p 8024:8000 saludos-go:m02-04-una-etapa
```

```bash
# Llama al servicio
curl -s localhost:8024/saludo/Ana
```

**Resultado esperado:**

```text
Hola, Ana (desde Go)
```

**Cómo se lee:** funciona. La pregunta es cuánto se arrastra para que funcione.

### 4 — Escribir el Dockerfile multietapa

Escribes un segundo Dockerfile con dos etapas: `compilacion` produce el binario y la final solo lo
recibe. Crea el fichero `Dockerfile.multietapa`:

```bash
# Crea y abre el Dockerfile multietapa
code Dockerfile.multietapa
```

Pega este contenido y guarda:

```dockerfile
# Servicio Go en DOS etapas: se compila en una imagen grande y se ejecuta en una mínima

# --- Etapa 1: compilación (SDK de Go completo) ---
FROM golang:1.23-alpine AS compilacion
WORKDIR /src
COPY go.mod main.go ./
# Binario estático: sin dependencias de bibliotecas C del sistema
RUN CGO_ENABLED=0 go build -o /saludos .

# --- Etapa 2: ejecución (solo el binario) ---
FROM gcr.io/distroless/static-debian12:nonroot
# Copia el binario desde la etapa de compilación; nada más pasa a esta imagen
COPY --from=compilacion /saludos /saludos
EXPOSE 8000
# La imagen base ya define un usuario sin privilegios (nonroot)
ENTRYPOINT ["/saludos"]
```

| Pieza | Qué hace |
|-------|----------|
| `FROM … AS compilacion` | Abre la primera etapa y le pone nombre para referirse a ella |
| `CGO_ENABLED=0` | Compila sin enlazar bibliotecas C: el binario no necesita nada del sistema para arrancar. En `golang:1.23-alpine`, que no trae compilador de C, Go ya lo haría por defecto; escribirlo lo deja explícito y no depende de la base |
| `FROM gcr.io/distroless/static-debian12:nonroot` | Abre la etapa final sobre una imagen «[distroless](../glosario/02-imagenes.md#distroless)»: sin shell ni gestor de paquetes; solo certificados, zona horaria y un [usuario sin privilegios](../glosario/06-publicacion-seguridad.md#user) |
| `COPY --from=compilacion /saludos /saludos` | Copia un fichero de la otra etapa; el resto de esa etapa no llega a la imagen final |
| `ENTRYPOINT ["/saludos"]` | El ejecutable del contenedor (no hay shell con el que interpretar otra cosa) |

### 5 — Construir la versión multietapa

Con `-f` indicas qué Dockerfile usar; el [contexto](../glosario/02-imagenes.md#contexto-de-construccion) sigue siendo la carpeta actual.

```bash
# Construye la imagen multietapa
docker build -f Dockerfile.multietapa -t saludos-go:m02-04-multietapa .
```

**Resultado esperado** (los tiempos cambian; la primera vez se descarga la imagen distroless):

```text
[+] Building 9.2s (12/12) FINISHED                                                   docker:default
 => [internal] load build definition from Dockerfile.multietapa                                0.0s
 => => transferring dockerfile: 694B                                                           0.0s
 => [internal] load metadata for gcr.io/distroless/static-debian12:nonroot                     1.4s
 => [internal] load metadata for docker.io/library/golang:1.23-alpine                          0.2s
 => [internal] load .dockerignore                                                              0.0s
 => => transferring context: 93B                                                               0.0s
 => [compilacion 1/4] FROM docker.io/library/golang:1.23-alpine@sha256:383395b794dffa5b53012a  0.0s
 => [internal] load build context                                                              0.0s
 => => transferring context: 54B                                                               0.0s
 => [stage-1 1/2] FROM gcr.io/distroless/static-debian12:nonroot@sha256:afa5c872c891853ca7fcf  3.1s
 => => resolve gcr.io/distroless/static-debian12:nonroot@sha256:afa5c872c891853ca7fcf1f12c3ed  0.0s
...
 => CACHED [compilacion 2/4] WORKDIR /src                                                      0.0s
 => CACHED [compilacion 3/4] COPY go.mod main.go ./                                            0.0s
 => [compilacion 4/4] RUN CGO_ENABLED=0 go build -o /saludos .                                 7.5s
 => [stage-1 2/2] COPY --from=compilacion /saludos /saludos                                    0.0s
 => exporting to image                                                                         0.0s
 => => exporting layers                                                                        0.0s
 => => writing image sha256:b4c21ab2a1b68a00e95ff4f9375b32b56ddfb0fed90e0752de0ba30bdf1e8ee1   0.0s
 => => naming to docker.io/library/saludos-go:m02-04-multietapa                                0.0s
```

(Se omiten las líneas de descarga de las capas de distroless.) **Cómo se lee:**

| Línea | Qué dice |
|-------|----------|
| `[compilacion n/4]` | Pasos de la etapa con nombre `compilacion` |
| `[stage-1 n/2]` | Pasos de la etapa final, que no tiene nombre (Docker la llama `stage-1`) |
| `CACHED [compilacion 2/4]` y `3/4` | Son idénticos a los pasos 2 y 3 del build de una etapa: la [caché](../glosario/02-imagenes.md#cache-de-construccion) se comparte entre Dockerfiles |
| `[compilacion 4/4]` sin `CACHED` | El `RUN` es distinto (`CGO_ENABLED=0`, otra ruta de salida) |
| `exporting layers` 0.0s | Solo se exporta la etapa final: dos capas pequeñas |

### 6 — Comparar tamaños

```bash
# Lista las imágenes del servicio Go
docker image ls saludos-go
```

**Resultado esperado** (las fechas cambian):

```text
REPOSITORY   TAG                 IMAGE ID       CREATED          SIZE
saludos-go   m02-04-multietapa   b4c21ab2a1b6   2 seconds ago    9.57MB
saludos-go   m02-04-una-etapa    2dee49b484a5   23 seconds ago   327MB
```

**Cómo se lee:** 327 MB frente a 9,57 MB, unas 34 veces menos, para el mismo servicio. Cada
servidor que lo despliega descarga 9,57 MB en lugar de 327 MB.

### 7 — Probar la versión multietapa

```bash
# Arranca el servicio multietapa publicado en el 8124
docker run -d --name m02-04-multietapa -p 8124:8000 saludos-go:m02-04-multietapa
```

```bash
# Llama al servicio
curl -s localhost:8124/saludo/Ana
```

**Resultado esperado:**

```text
Hola, Ana (desde Go)
```

```bash
# Muestra los logs del servicio
docker logs m02-04-multietapa
```

**Resultado esperado** (la fecha cambia):

```text
2026/11/30 21:24:03 Escuchando en :8000
```

**Cómo se lee:** el mismo comportamiento; la imagen ya no lleva nada más que el binario y lo mínimo para ejecutarlo.

### 8 — Mirar dentro de cada imagen

Compruebas qué herramientas tiene a mano quien entre en cada contenedor. En la de una etapa:

```bash
# Ejecuta un shell en el contenedor de una etapa: lista la raíz y dice el usuario
docker exec m02-04-una-etapa sh -c "ls / && whoami"
```

**Resultado esperado:**

```text
bin
dev
etc
go
home
lib
media
mnt
opt
proc
root
run
sbin
src
srv
sys
tmp
usr
var
root
```

```bash
# Pregunta por el compilador de Go dentro del contenedor de una etapa
docker exec m02-04-una-etapa go version
```

**Resultado esperado:**

```text
go version go1.23.12 linux/amd64
```

Y en la multietapa:

```bash
# Intenta abrir un shell en el contenedor multietapa
docker exec m02-04-multietapa sh
```

**Resultado esperado:**

```text
OCI runtime exec failed: exec failed: unable to start container process: exec: "sh": executable file not found in $PATH: unknown
```

**Cómo se lee:** en la de una etapa hay shell, compilador, el código fuente en `/src` y el proceso
corre como `root`. En la multietapa no hay ni `sh` ni `ls`: quien entrase no tendría herramientas
con las que moverse. El usuario lo confirma la configuración de cada imagen:

```bash
# Muestra el usuario con el que arranca la imagen multietapa
docker image inspect --format '{{.Config.User}}' saludos-go:m02-04-multietapa
```

**Resultado esperado:**

```text
65532
```

En la de una etapa el mismo comando devuelve una línea vacía: sin `USER`, el proceso es `root`. El
65532 es el usuario `nonroot` de distroless; el uso de un usuario sin privilegios se trabaja a fondo en M06.

## Comprueba tu entendimiento

**Lo que no se copia no está**
Ejecuta `docker history saludos-go:m02-04-multietapa`.
→ Arriba, `ENTRYPOINT`, `EXPOSE` y `COPY /saludos /saludos` (7,46 MB); debajo, las capas
`bazel build …` de distroless (certificados, `passwd`, `tzdata`…). No aparece ningún paso de la etapa `compilacion`.

## Experimenta

`--target` detiene el build en una etapa concreta y la convierte en la imagen final.

**Antes de ejecutar, predice:** ¿cuánto ocupará la imagen si paras en la etapa `compilacion`? ¿Tardará mucho en construirse?

```bash
# Construye solo hasta la etapa de compilación
docker build -f Dockerfile.multietapa --target compilacion -t saludos-go:m02-04-compilacion .
```

```text
[+] Building 0.4s (9/9) FINISHED                                                     docker:default
...
 => CACHED [compilacion 2/4] WORKDIR /src                                                      0.0s
 => CACHED [compilacion 3/4] COPY go.mod main.go ./                                            0.0s
 => CACHED [compilacion 4/4] RUN CGO_ENABLED=0 go build -o /saludos .                          0.0s
...
```

```bash
# Lista las imágenes del servicio Go
docker image ls saludos-go
```

```text
REPOSITORY   TAG                  IMAGE ID       CREATED          SIZE
saludos-go   m02-04-compilacion   aa5e5f69e09c   12 seconds ago   327MB
saludos-go   m02-04-multietapa    b4c21ab2a1b6   12 seconds ago   9.57MB
saludos-go   m02-04-una-etapa     2dee49b484a5   33 seconds ago   327MB
```

**Qué ha pasado:** la etapa de compilación es, en la práctica, la imagen de una etapa (327 MB); se
construye al instante porque todos sus pasos están en caché. El build multietapa no hace que compilar
sea más ligero: hace que lo pesado **no viaje** en la imagen final. `--target` es útil para depurar
una etapa intermedia o para tener una etapa de pruebas en el mismo Dockerfile.

## Reto

### 1 — ¿Por qué no `scratch`?

**La situación:** `scratch` es la imagen vacía de Docker: cero bytes. Un compañero propone usarla en
la etapa final en lugar de distroless, «si el binario es estático, sobra todo lo demás».

**Qué haces:** crea `Dockerfile.scratch` copiando `Dockerfile.multietapa` y cambia el segundo `FROM`
por `FROM scratch`. Constrúyelo como `saludos-go:m02-04-scratch`, compara su tamaño, arráncalo en el
8124 (mira antes con qué usuario corre `m02-04-multietapa` y bórralo) y compara el usuario del proceso en cada imagen.

**Pistas:** `docker top <contenedor> -o user,pid,cmd` muestra el usuario de cada proceso;
`docker image inspect --format '{{.Config.User}}'`, el de la imagen.

**Lo que buscas:** decidir qué aporta distroless sobre `scratch`, con el dato de tamaño y el de usuario.

<details>
<summary>Ver solución</summary>

El segundo `FROM` queda así (el fichero completo está en `solucion/Dockerfile.scratch`):

```dockerfile
FROM scratch
```

```bash
# Construye la variante sobre scratch
docker build -f Dockerfile.scratch -t saludos-go:m02-04-scratch .
```

```bash
# Lista las imágenes del servicio Go
docker image ls saludos-go
```

```text
REPOSITORY   TAG                  IMAGE ID       CREATED                  SIZE
saludos-go   m02-04-scratch       a11090709ff0   Less than a second ago   7.46MB
saludos-go   m02-04-multietapa    b4c21ab2a1b6   13 seconds ago           9.57MB
saludos-go   m02-04-compilacion   aa5e5f69e09c   13 seconds ago           327MB
saludos-go   m02-04-una-etapa     2dee49b484a5   34 seconds ago           327MB
```

Antes de sustituir el contenedor, el usuario del proceso con distroless:

```bash
# Muestra el usuario del proceso en la variante distroless
docker top m02-04-multietapa -o user,pid,cmd
```

```text
USER                PID                 CMD
65532               232830              /saludos
```

```bash
# Sustituye el contenedor del 8124 por la variante scratch
docker rm -f m02-04-multietapa
docker run -d --name m02-04-scratch -p 8124:8000 saludos-go:m02-04-scratch
```

```bash
# Llama al servicio
curl -s localhost:8124/saludo/Ana
```

```text
Hola, Ana (desde Go)
```

```bash
# Muestra el usuario del proceso en la variante scratch
docker top m02-04-scratch -o user,pid,cmd
```

```text
USER                PID                 CMD
root                236248              /saludos
```

Funciona y ahorra 2 MB, pero corre como **root**, porque `scratch` no trae usuario (`.Config.User`
vacío) y ni siquiera un `/etc/passwd` donde definirlo. Tampoco trae certificados de CA (el servicio
no podría llamar a una API por HTTPS) ni zona horaria. Esos 2 MB de distroless son justo eso.

**La regla:** mínima no es vacía: la imagen de ejecución debe llevar solo lo que el programa necesita,
y un usuario sin privilegios, certificados y zona horaria suelen estar en esa lista.

</details>

## Errores frecuentes

| Síntoma | Causa probable | Cómo arreglarlo |
|---------|----------------|-----------------|
| `cgo: C compiler "gcc" not found` en `go build` | Se ha forzado `CGO_ENABLED=1` y `golang:1.23-alpine` no trae compilador de C | Compila con `CGO_ENABLED=0`: el binario no necesita C ni bibliotecas del sistema |
| `"/app/saludos": not found` al calcular `COPY --from` | La ruta del `COPY --from` no coincide con la de `go build -o` | Usa la misma ruta en los dos sitios (`/saludos`) |
| `failed to resolve source metadata for docker.io/library/compilado:latest: pull access denied` | El nombre de `--from` no coincide con el de `AS`, y Docker lo busca como imagen en [Docker Hub](../glosario/06-publicacion-seguridad.md#docker-hub) | Escribe igual el nombre en `FROM … AS compilacion` y en `--from=compilacion` |
| `exec: "sh": executable file not found` | Es lo esperado en distroless: no hay shell | Para depurar, construye con `--target compilacion` o usa la variante `:debug` de distroless |
| Construye el Dockerfile de una etapa en lugar del multietapa | Falta `-f Dockerfile.multietapa` | Indica el fichero con `-f` |

### Cierre

Para dejar el Codespace limpio:

```bash
# Borra los contenedores de este lab
docker rm -f m02-04-una-etapa m02-04-multietapa m02-04-scratch
```

```bash
# Borra las imágenes de este lab
docker rmi saludos-go:m02-04-una-etapa saludos-go:m02-04-multietapa saludos-go:m02-04-compilacion saludos-go:m02-04-scratch
```

## Conclusiones

### Qué es un build multietapa

Un Dockerfile con varios `FROM`: cada uno abre una etapa que empieza de cero, y solo la última se
convierte en la imagen. `COPY --from` es la única puerta entre etapas, así que a la imagen final solo
llega lo que se copia explícitamente. En este lab, de 327 MB con compilador y shell a 9,57 MB con un
binario y lo mínimo para ejecutarlo.

### Cómo debe ser

| Requisito | En el lab |
|-----------|-----------|
| Etapas con nombre | `FROM golang:1.23-alpine AS compilacion` |
| Artefacto autosuficiente | `CGO_ENABLED=0` → binario estático |
| Copia explícita y mínima | `COPY --from=compilacion /saludos /saludos` |
| Base final mínima pero no vacía | `distroless/static-debian12:nonroot`: certificados, zona horaria, usuario |
| Usuario sin privilegios | `65532` (`nonroot`) |

### Dónde se rompe y cómo lo has detectado

| Fallo | Cómo lo has visto | Qué provoca |
|-------|-------------------|-------------|
| Una sola etapa | `docker image ls`: 327 MB; `go version` y `sh` dentro | Descargas lentas, más superficie de ataque |
| Imagen final vacía (`scratch`) | `docker top`: el proceso corre como `root` | Sin usuario, sin certificados, sin zona horaria |
| No poder depurar | `exec: "sh": executable file not found` | Hay que depurar en la etapa de compilación (`--target`) o desde fuera |

### Cómo se perfecciona

Aplicando lo del lab 03 a cada etapa (copiar `go.mod` y descargar dependencias antes de copiar el
código), añadiendo una etapa de pruebas que se ejecute con `--target` en CI, y en Python con una
etapa que crea un entorno virtual con las dependencias y una final `python:3.12-slim` que copia solo
ese entorno. El [escaneo de vulnerabilidades](../glosario/06-publicacion-seguridad.md#escaneo) de M06 hará visible la diferencia de superficie.

### En una frase

> 🔑 Construir y ejecutar necesitan cosas distintas: el build multietapa construye con todo y entrega
> solo el resultado.
