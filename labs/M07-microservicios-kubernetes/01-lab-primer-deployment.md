# Lab — La imagen en Kubernetes

[← Página anterior](00-de-compose-a-orquestacion.md)

En este lab practicas las tres piezas básicas de [Kubernetes](../glosario/07-orquestacion.md#kubernetes) (**[Pod](../glosario/07-orquestacion.md#pod)**, **[Deployment](../glosario/07-orquestacion.md#deployment)** y **[Service](../glosario/07-orquestacion.md#service)**) con una API Flask mínima que responde con el nombre del contenedor que la ha atendido (`ejercicios/M07-01-primer-deployment/`). Construyes su imagen como siempre, la cargas en un Kubernetes local ([kind](../glosario/07-orquestacion.md#kind)), la despliegas con tres réplicas, la expones en un puerto y compruebas qué pasa cuando borras un Pod o pides más.

### Objetivo

Comprender qué son un Pod, un Deployment y un Service: cómo funcionan, cómo debe ser su [manifiesto](../glosario/07-orquestacion.md#manifiesto-k8s), cómo se detectan sus debilidades y cómo se mejora el despliegue de una imagen propia.

### Punto de partida

- Codespace del curso abierto, con Docker, `kind` y `kubectl` (los instala el Codespace al crearse).
- Ejercicio: `ejercicios/M07-01-primer-deployment/`, con la API (`app.py`), sus dependencias (`requirements.txt`) y su `Dockerfile`. Los manifiestos de Kubernetes los creas tú.
- Puertos: `8171` para probar la imagen con `docker run` y `8071` para el clúster.
- La solución completa está en `ejercicios/M07-01-primer-deployment/solucion/`.

Si repites el lab, o si quedó vivo algo de un intento anterior, limpia lo suyo. Este bloque para el contenedor de prueba:

```bash
# Para el contenedor de prueba del lab, si sigue en marcha
docker rm -f m07-saludos
```

Y este borra el clúster del curso, si existe:

```bash
# Borra el clúster kind «curso-docker» y libera el puerto 8071
bash /workspaces/docker-desarrolladores-101/scripts/cluster-down.sh
```

Entra en la carpeta del ejercicio. Todos los comandos del lab se lanzan desde aquí:

```bash
# Carpeta del ejercicio
cd /workspaces/docker-desarrolladores-101/ejercicios/M07-01-primer-deployment
```

### Qué está pasando

Hasta ahora, quien arrancaba tus contenedores eras tú: un `docker run` o un `docker compose up`. Si uno se caía, `restart:` lo levantaba en la misma máquina, y si querías tres copias tenías que repartir el tráfico tú. En un entorno compartido eso lo hace un **[orquestador](../glosario/07-orquestacion.md#orquestador)**: tú le describes el estado que quieres en un **manifiesto** YAML y él lo mantiene.

| En un proyecto real | En este lab |
|---------------------|-------------|
| Un clúster de varias máquinas gestionado por plataforma | kind: Kubernetes dentro de un contenedor Docker, con un solo [nodo](../glosario/07-orquestacion.md#nodo) |
| La imagen se descarga del registro de la empresa | `kind load` copia tu imagen local al nodo, sin registro |
| Un servicio con varias réplicas detrás de un balanceador | Un Deployment de 3 réplicas y un Service `NodePort` en `localhost:8071` |
| Saber qué réplica atendió una petición (logs, trazas) | La API devuelve el nombre del Pod en cada respuesta |

La API es deliberadamente pequeña: `/` devuelve un mensaje y el **nombre del host**, que en Docker es el ID corto del contenedor y en Kubernetes es el nombre del Pod; `/salud` responde `ok` para que Kubernetes sepa cuándo está lista.

> [!NOTE]
> Este lab usa Kubernetes como desarrollador: desplegar tu imagen y entender las piezas. La
> administración del clúster (instalación, almacenamiento, ingress, permisos, Helm) queda fuera del
> alcance del curso.

### 1 — Leer la API y su Dockerfile

Antes de desplegar, mira qué vas a desplegar. Abre la API en el editor:

```bash
# Abre la API en el editor
code app.py
```

Las dos rutas que importan en el lab:

```python
# El mensaje es configuración de ejecución: llega por variable de entorno, no está en la imagen.
MENSAJE = os.environ.get("MENSAJE", "Hola desde un contenedor")


@app.get("/")
def saludo():
    # socket.gethostname() es el nombre del contenedor: en Docker, su ID corto;
    # en Kubernetes, el nombre del Pod.
    return jsonify(mensaje=MENSAJE, pod=socket.gethostname())


@app.get("/salud")
def salud():
    # Ruta que consulta la readinessProbe: si responde 200, el Pod recibe tráfico.
    return jsonify(estado="ok")
```

Y abre el `Dockerfile`:

```bash
# Abre el Dockerfile en el editor
code Dockerfile
```

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
RUN useradd --uid 10001 --no-create-home appuser
USER 10001
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

Nada de Kubernetes: es un [Dockerfile](../glosario/02-imagenes.md#dockerfile) como los de los módulos anteriores, con dependencias antes que el código y [usuario sin privilegios](../glosario/06-publicacion-seguridad.md#user). La misma imagen servirá para `docker run` y para el clúster.

### 2 — Construir la imagen

Construyes la imagen con la etiqueta `saludos:m07`, la que usará después el manifiesto.

```bash
# Construye la imagen de la API
docker build -t saludos:m07 .
```

**Resultado esperado** (final de la salida; el hash y los tiempos cambian):

```text
...
#10 [6/6] RUN useradd --uid 10001 --no-create-home appuser
#10 DONE 0.2s

#11 exporting to image
#11 exporting layers 0.1s done
#11 writing image sha256:6d13127d240d9d528fa1e4d360ab3b587825944012cc72b17f4fa242316ea852 done
#11 naming to docker.io/library/saludos:m07 done
#11 DONE 0.1s
```

Fíjate en el inicio del hash de la imagen (`6d13127d240d` en esta ejecución): lo volverás a ver dentro del nodo de Kubernetes.

### 3 — Probarla con Docker

Primero, la imagen como siempre: un contenedor suelto en el puerto `8171`.

```bash
# Arranca un contenedor de prueba en segundo plano (--rm: se borra al pararlo)
docker run -d --rm --name m07-saludos -p 8171:8000 saludos:m07
```

Pide la raíz de la API:

```bash
# Llama a la API del contenedor
curl -s localhost:8171
```

**Resultado esperado** (el ID del contenedor cambia):

```text
{"mensaje":"Hola desde un contenedor","pod":"d784c5eba590"}
```

**Cómo se lee:** `pod` es el nombre del host dentro del contenedor, que Docker hace coincidir con el ID corto del contenedor. Hay una sola copia y siempre responde la misma.

Para el contenedor de prueba; a partir de aquí la imagen la arranca Kubernetes:

```bash
# Para (y borra, por --rm) el contenedor de prueba
docker stop m07-saludos
```

### 4 — Crear el clúster local

Creas un Kubernetes de un nodo con kind. El script del curso deja el clúster `curso-docker` listo y con el puerto `30080` del nodo publicado en `localhost:8071`. La primera vez descarga la imagen del nodo, así que tarda más que las siguientes.

```bash
# Crea el clúster kind del curso (si ya existe, no lo recrea)
bash ../../scripts/cluster-up.sh
```

**Resultado esperado** (la IP del proxy y la edad del nodo cambian):

```text
[kind-net-fix] creando red docker kind solo IPv4
[kind-net-fix] proxy CONNECT en 172.23.0.1:3128 (imagenes kind → Internet del Codespace)
Creando el clúster curso-docker (un nodo)…
Creating cluster "curso-docker" ...
 ✓ Ensuring node image (kindest/node:v1.32.0) 🖼
 ✓ Preparing nodes 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
Set kubectl context to "kind-curso-docker"
...
[kind-net-fix] containerd usa proxy en curso-docker-control-plane
Esperando a que el nodo esté Ready…
node/curso-docker-control-plane condition met

Clúster listo. Contexto de kubectl: kind-curso-docker
NAME                         STATUS   ROLES           AGE   VERSION
curso-docker-control-plane   Ready    control-plane   20s   v1.32.0
```

Se han omitido las líneas intermedias de cada paso de kind (`• … ...`) y su mensaje de bienvenida.

**Cómo se lee:** el nodo `curso-docker-control-plane` es un contenedor Docker que dentro ejecuta Kubernetes entero. `Ready` quiere decir que ya acepta Pods. `kubectl`, la herramienta de [línea de comandos](../glosario/07-orquestacion.md#kubectl) de Kubernetes, ya apunta a este clúster (contexto `kind-curso-docker`).

<details>
<summary>Qué hace por dentro (<code>scripts/cluster-up.sh</code> e <code>infra/kind/cluster.yaml</code>)</summary>

```bash
# Arregla la red de Docker del Codespace para kind ANTES de crear el nodo
bash "$ROOT/scripts/kind-net-fix.sh" || true

if kind get clusters 2>/dev/null | grep -qx "$CLUSTER_NAME"; then
  echo "El clúster $CLUSTER_NAME ya existe."
else
  # Sin HTTP(S)_PROXY: kubeadm lo cogería y la creación se quedaría colgada.
  env -u HTTP_PROXY -u HTTPS_PROXY -u http_proxy -u https_proxy \
    kind create cluster --name "$CLUSTER_NAME" --config "$CONFIG"
fi

# DESPUÉS de crear el nodo, le pone el proxy de salida para bajar imágenes
bash "$ROOT/scripts/kind-net-fix.sh" || true

kubectl config use-context "kind-${CLUSTER_NAME}" >/dev/null
kubectl wait --for=condition=Ready nodes --all --timeout=180s
```

La configuración del clúster:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: curso-docker
nodes:
  - role: control-plane                 # un solo nodo, que también ejecuta los Pods
    image: kindest/node:v1.32.0@sha256:c48c62eac5da28cdadcf560d1d8616cfa6783b58f0d94cf63ad1bf49600cb027
    extraPortMappings:
      - containerPort: 30080            # NodePort del Service del lab
        hostPort: 8071                  # puerto del Codespace
        listenAddress: "127.0.0.1"
        protocol: TCP
```

`kind-net-fix.sh` existe por la red de Docker de Codespaces, que sin él deja a los contenedores de kind sin salida a Internet.

</details>

Comprueba el nodo con `kubectl`:

```bash
# Lista los nodos del clúster
kubectl get nodes
```

**Resultado esperado:**

```text
NAME                         STATUS   ROLES           AGE   VERSION
curso-docker-control-plane   Ready    control-plane   25s   v1.32.0
```

### 5 — Llevar la imagen al nodo

El nodo de kind tiene su propio almacén de imágenes, separado del Docker del Codespace: `saludos:m07` no está ahí. En un proyecto real la descargaría de un registro; aquí la copias directamente.

```bash
# Copia la imagen local saludos:m07 al nodo del clúster
kind load docker-image saludos:m07 --name curso-docker
```

**Resultado esperado:**

```text
Image: "saludos:m07" with ID "sha256:6d13127d240d9d528fa1e4d360ab3b587825944012cc72b17f4fa242316ea852" not yet present on node "curso-docker-control-plane", loading...
```

**Cómo se lee:** el ID es el mismo hash del paso 2: la imagen que ejecutará Kubernetes es, byte a byte, la que has construido.

### 6 — Escribir el Deployment

El **Deployment** describe el [estado deseado](../glosario/04-compose.md#estado-deseado): tres Pods iguales con la imagen `saludos:m07`, que solo reciben tráfico cuando `/salud` responde. Crea el fichero `deployment.yaml`:

```bash
# Crea el manifiesto del Deployment
code deployment.yaml
```

Pega este contenido y guarda:

```yaml
# Deployment: mantiene 3 Pods vivos con la imagen saludos:m07.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: saludos
spec:
  replicas: 3                     # cuántas copias quieres en marcha
  selector:
    matchLabels:
      app: saludos                # qué Pods son «míos»
  template:                       # plantilla de cada Pod
    metadata:
      labels:
        app: saludos
    spec:
      containers:
        - name: api
          image: saludos:m07
          imagePullPolicy: IfNotPresent   # usa la imagen cargada con kind load, sin ir a un registro
          ports:
            - containerPort: 8000
          readinessProbe:                 # el equivalente al healthcheck de Compose
            httpGet:
              path: /salud
              port: 8000
            periodSeconds: 5
```

| Campo | Qué decide | En Docker era… |
|-------|-----------|----------------|
| `replicas: 3` | Cuántos Pods mantiene vivos | Lanzar `docker run` tres veces |
| `selector` + `labels` | Qué Pods cuenta como suyos | Nada equivalente: Docker no agrupa contenedores |
| `template` | Cómo es cada Pod | Los parámetros de `docker run` |
| `image` + `imagePullPolicy` | Qué imagen y si la busca en un registro | `docker run saludos:m07` |
| `readinessProbe` | Cuándo un Pod está listo para recibir tráfico | `healthcheck:` en [Compose](../glosario/04-compose.md#docker-compose) |

### 7 — Aplicar el Deployment

`kubectl apply` envía el manifiesto al clúster. No arranca contenedores él mismo: registra el estado deseado y el controlador del Deployment se pone a cumplirlo.

```bash
# Envía el Deployment al clúster
kubectl apply -f deployment.yaml
```

**Resultado esperado:**

```text
deployment.apps/saludos created
```

Mira los Pods enseguida:

```bash
# Lista los Pods del espacio de nombres por defecto
kubectl get pods
```

**Resultado esperado** (los sufijos de los nombres cambian en cada ejecución):

```text
NAME                     READY   STATUS              RESTARTS   AGE
saludos-757f4c87-bj7jg   0/1     ContainerCreating   0          0s
saludos-757f4c87-gp2cb   0/1     ContainerCreating   0          0s
saludos-757f4c87-ttpvt   0/1     ContainerCreating   0          0s
```

**Cómo se lee:** tres Pods, aún creándose. El nombre es `saludos` (el Deployment), un sufijo de la plantilla (`757f4c87`) y uno aleatorio por Pod. `READY 0/1` indica que su único contenedor todavía no ha pasado la `readinessProbe`.

### 8 — Esperar a que el despliegue termine

`kubectl rollout status` espera hasta que todas las réplicas están listas. Es la forma fiable de saber que se puede probar: un `curl` antes de que termine puede devolver una respuesta vacía.

```bash
# Espera a que las 3 réplicas estén disponibles
kubectl rollout status deployment/saludos
```

**Resultado esperado** (el número de líneas `Waiting…` varía):

```text
Waiting for deployment "saludos" rollout to finish: 0 of 3 updated replicas are available...
Waiting for deployment "saludos" rollout to finish: 1 of 3 updated replicas are available...
Waiting for deployment "saludos" rollout to finish: 2 of 3 updated replicas are available...
deployment "saludos" successfully rolled out
```

Lista los Pods con más detalle:

```bash
# Pods con su IP y el nodo donde corren
kubectl get pods -o wide
```

**Resultado esperado** (nombres e IP cambian):

```text
NAME                     READY   STATUS    RESTARTS   AGE   IP           NODE                         NOMINATED NODE   READINESS GATES
saludos-757f4c87-bj7jg   1/1     Running   0          6s    10.244.0.7   curso-docker-control-plane   <none>           <none>
saludos-757f4c87-gp2cb   1/1     Running   0          6s    10.244.0.6   curso-docker-control-plane   <none>           <none>
saludos-757f4c87-ttpvt   1/1     Running   0          6s    10.244.0.5   curso-docker-control-plane   <none>           <none>
```

**Cómo se lee:** cada Pod tiene **su propia IP** dentro del clúster (`10.244.0.x`) y todos corren en el único nodo. En un clúster de varios nodos, la columna `NODE` mostraría el reparto entre máquinas. Todavía no hay forma de llegar a ellos desde fuera: falta el Service.

### 9 — Escribir el Service

El **Service** da un punto de entrada estable delante de los Pods con la etiqueta `app=saludos`, da igual cuántos sean o cómo se llamen. El tipo `NodePort` lo publica en el puerto `30080` del nodo, que kind lleva a `localhost:8071`. Crea el fichero `service.yaml`:

```bash
# Crea el manifiesto del Service
code service.yaml
```

Pega este contenido y guarda:

```yaml
# Service: un punto de entrada estable delante de los Pods con la etiqueta app=saludos.
apiVersion: v1
kind: Service
metadata:
  name: saludos
spec:
  type: NodePort
  selector:
    app: saludos            # reparte entre los Pods con esta etiqueta
  ports:
    - port: 80              # puerto del Service dentro del clúster
      targetPort: 8000      # puerto del contenedor
      nodePort: 30080       # puerto del nodo; kind lo publica en 127.0.0.1:8071
```

Aplícalo:

```bash
# Envía el Service al clúster
kubectl apply -f service.yaml
```

**Resultado esperado:**

```text
service/saludos created
```

```bash
# Muestra el Service y sus puertos
kubectl get service saludos
```

**Resultado esperado** (la `CLUSTER-IP` cambia):

```text
NAME      TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
saludos   NodePort   10.96.236.16   <none>        80:30080/TCP   0s
```

**Cómo se lee:** `80:30080/TCP` es el puerto del Service dentro del clúster (`80`) y el del nodo (`30080`). Es el equivalente a `ports: ["8071:8000"]` de Compose, pero vale para las tres réplicas a la vez.

### 10 — Llamar varias veces a la API

Llama seis veces seguidas al puerto del clúster. Cada `curl` abre una conexión nueva y el Service decide qué Pod la atiende.

```bash
# Seis llamadas seguidas a la API desplegada en Kubernetes
for i in 1 2 3 4 5 6; do curl -s localhost:8071; done
```

**Resultado esperado** (el reparto es aleatorio: cambian los nombres y su orden):

```text
{"mensaje":"Hola desde un contenedor","pod":"saludos-757f4c87-gp2cb"}
{"mensaje":"Hola desde un contenedor","pod":"saludos-757f4c87-gp2cb"}
{"mensaje":"Hola desde un contenedor","pod":"saludos-757f4c87-gp2cb"}
{"mensaje":"Hola desde un contenedor","pod":"saludos-757f4c87-ttpvt"}
{"mensaje":"Hola desde un contenedor","pod":"saludos-757f4c87-ttpvt"}
{"mensaje":"Hola desde un contenedor","pod":"saludos-757f4c87-ttpvt"}
```

**Cómo se lee:** las respuestas vienen de Pods distintos detrás de un único puerto. El reparto es aleatorio, no por turnos: con pocas llamadas puede que un Pod no salga. Repite el bucle y verás aparecer el tercero.

> [!TIP]
> También puedes abrirlo en el navegador: pestaña **Puertos** (**Ports** si VS Code está en inglés) del panel inferior → icono del globo
> («Abrir en el navegador») del puerto `8071`. El navegador reutiliza la conexión, así que verás el
> mismo Pod varias veces seguidas.

### 11 — Borrar un Pod

Simulas que un contenedor muere: borras el primer Pod de la lista. `kubectl get pods -o name` saca los nombres (`pod/saludos-…`) y `head -n 1` se queda con el primero.

```bash
# Borra el primer Pod de la lista
kubectl delete $(kubectl get pods -o name | head -n 1)
```

**Resultado esperado** (el nombre cambia):

```text
pod "saludos-757f4c87-bj7jg" deleted
```

Vuelve a listar los Pods:

```bash
# Lista los Pods después del borrado
kubectl get pods
```

**Resultado esperado:**

```text
NAME                     READY   STATUS    RESTARTS   AGE
saludos-757f4c87-gp2cb   1/1     Running   0          13s
saludos-757f4c87-lkclw   1/1     Running   0          1s
saludos-757f4c87-ttpvt   1/1     Running   0          13s
```

**Cómo se lee:** siguen siendo tres, pero uno es nuevo (`lkclw`, con `AGE` de un segundo). No se ha «reiniciado» el Pod borrado (`RESTARTS` sigue en `0`): el Deployment ha visto que faltaba uno y ha creado otro, con otro nombre y otra IP. Por eso el estado no puede vivir dentro del contenedor.

### 12 — Escalar

Pides cinco réplicas en lugar de tres. Es un cambio del estado deseado, no un comando que arranque contenedores uno a uno.

```bash
# Cambia el número de réplicas del Deployment a 5
kubectl scale deployment saludos --replicas=5
```

**Resultado esperado:**

```text
deployment.apps/saludos scaled
```

```bash
# Espera a que las nuevas réplicas estén listas
kubectl rollout status deployment/saludos
```

**Resultado esperado:**

```text
Waiting for deployment "saludos" rollout to finish: 3 of 5 updated replicas are available...
Waiting for deployment "saludos" rollout to finish: 4 of 5 updated replicas are available...
deployment "saludos" successfully rolled out
```

```bash
# Lista los Pods
kubectl get pods
```

**Resultado esperado:**

```text
NAME                     READY   STATUS    RESTARTS   AGE
saludos-757f4c87-522jg   1/1     Running   0          1s
saludos-757f4c87-78rrc   1/1     Running   0          1s
saludos-757f4c87-gp2cb   1/1     Running   0          14s
saludos-757f4c87-lkclw   1/1     Running   0          2s
saludos-757f4c87-ttpvt   1/1     Running   0          14s
```

Vuelve a tres para seguir con el lab:

```bash
# Devuelve el Deployment a 3 réplicas
kubectl scale deployment saludos --replicas=3
```

**Resultado esperado:**

```text
deployment.apps/saludos scaled
```

**Cómo se lee:** `kubectl scale` cambia `replicas` en el clúster, pero no en tu `deployment.yaml`. Si vuelves a hacer `kubectl apply -f deployment.yaml`, manda otra vez lo que dice el fichero. En un proyecto real el fichero, versionado en Git, es la fuente de verdad.

### 13 — Imagen y configuración de ejecución

Con todo en marcha, compara qué ha cambiado respecto a Docker:

| | Docker (paso 3) | Kubernetes (pasos 6–12) |
|---|-----------------|-------------------------|
| Imagen | `saludos:m07` | `saludos:m07`, la misma (mismo hash) |
| Quién la arranca | Tú, con `docker run` | El Deployment, según `deployment.yaml` |
| Copias | Una | Las que diga `replicas` |
| Puerto | `-p 8171:8000` en cada contenedor | Un Service para todas las réplicas |
| Si muere | Se queda parado (o `restart:` en la misma máquina) | Se crea otro Pod |
| Salud | `healthcheck:` informativo | `readinessProbe` decide si recibe tráfico |

La imagen es el **qué**; el manifiesto es el **cómo se ejecuta**. Un cambio en el código pide una imagen nueva; un cambio en réplicas, puertos o variables solo pide cambiar el manifiesto.

## Comprueba tu entendimiento

**La imagen del nodo es la tuya**
Lista las imágenes del nodo de kind y busca `saludos`: `docker exec curso-docker-control-plane crictl images | grep saludos`.
→ Aparece `docker.io/library/saludos   m07   6d13127d240d9` (con tu hash): el mismo ID que `docker image ls saludos` en el Codespace.

**El Deployment repone lo que falta**
Borra otro Pod con el bloque del paso 11 y lista los Pods.
→ Siguen tres, uno con `AGE` de pocos segundos y `RESTARTS` en `0`.

**El Service no depende de los nombres**
Repite el bucle del paso 10 después de borrar el Pod.
→ Responden los Pods que existen ahora; el borrado ya no aparece y no ha cambiado nada en `service.yaml`.

## Investiga

¿Cómo sabe el Service a qué Pods mandar las peticiones, si no los nombras en ningún sitio? Mira primero las etiquetas de los Pods:

```bash
# Pods con sus etiquetas
kubectl get pods --show-labels
```

**Resultado esperado:**

```text
NAME                     READY   STATUS    RESTARTS   AGE   LABELS
saludos-757f4c87-gp2cb   1/1     Running   0          24s   app=saludos,pod-template-hash=757f4c87
saludos-757f4c87-lkclw   1/1     Running   0          12s   app=saludos,pod-template-hash=757f4c87
saludos-757f4c87-ttpvt   1/1     Running   0          24s   app=saludos,pod-template-hash=757f4c87
```

Después, a quién reparte el Service:

```bash
# Direcciones a las que reparte el Service saludos
kubectl get endpoints saludos
```

**Resultado esperado:**

```text
NAME      ENDPOINTS                                         AGE
saludos   10.244.0.5:8000,10.244.0.6:8000,10.244.0.8:8000   18s
```

Compara esas IP con la columna `IP` de `kubectl get pods -o wide`: son las de los Pods con `app=saludos` que están listos, en el puerto `8000` del contenedor (`targetPort`). Para verlo todo junto ([selector](../glosario/07-orquestacion.md#etiqueta-selector), puertos y destinos):

```bash
# Detalle del Service
kubectl describe service saludos
```

**Resultado esperado** (extracto; las IP cambian):

```text
Name:                     saludos
Namespace:                default
Selector:                 app=saludos
Type:                     NodePort
...
Port:                     <unset>  80/TCP
TargetPort:               8000/TCP
NodePort:                 <unset>  30080/TCP
Endpoints:                10.244.0.5:8000,10.244.0.6:8000,10.244.0.8:8000
...
```

Se han omitido las líneas de etiquetas, anotaciones, familia de IP y eventos.

## Experimenta

Vas a romper la `readinessProbe` a propósito durante una actualización. **Predice antes:** si la nueva versión del Deployment nunca está lista, ¿se queda la API sin servicio?

En `deployment.yaml`, cambia la ruta de la [probe](../glosario/07-orquestacion.md#readiness-probe) de `/salud` a una que no existe:

```yaml
          readinessProbe:
            httpGet:
              path: /no-existe
```

Guarda y aplica:

```bash
# Envía el Deployment con la probe rota
kubectl apply -f deployment.yaml
```

**Resultado esperado:**

```text
deployment.apps/saludos configured
```

Espera el despliegue, pero solo 30 segundos:

```bash
# Espera como mucho 30 s a que termine la actualización
kubectl rollout status deployment/saludos --timeout=30s
```

**Resultado esperado:**

```text
Waiting for deployment "saludos" rollout to finish: 1 out of 3 new replicas have been updated...
error: timed out waiting for the condition
```

```bash
# Lista los Pods
kubectl get pods
```

**Resultado esperado:**

```text
NAME                       READY   STATUS    RESTARTS   AGE
saludos-5f4966f9d4-85k2g   0/1     Running   0          30s
saludos-757f4c87-gp2cb     1/1     Running   0          54s
saludos-757f4c87-lkclw     1/1     Running   0          42s
saludos-757f4c87-ttpvt     1/1     Running   0          54s
```

```bash
# Llama a la API mientras la actualización está atascada
for i in 1 2 3 4 5 6; do curl -s localhost:8071; done
```

**Resultado esperado:**

```text
{"mensaje":"Hola desde un contenedor","pod":"saludos-757f4c87-gp2cb"}
{"mensaje":"Hola desde un contenedor","pod":"saludos-757f4c87-ttpvt"}
{"mensaje":"Hola desde un contenedor","pod":"saludos-757f4c87-ttpvt"}
{"mensaje":"Hola desde un contenedor","pod":"saludos-757f4c87-gp2cb"}
{"mensaje":"Hola desde un contenedor","pod":"saludos-757f4c87-ttpvt"}
{"mensaje":"Hola desde un contenedor","pod":"saludos-757f4c87-lkclw"}
```

El motivo está en los eventos del Pod nuevo:

```bash
# Busca la probe y sus fallos en el detalle de los Pods
kubectl describe pod -l app=saludos | grep -i readiness
```

**Resultado esperado** (extracto):

```text
    Readiness:      http-get http://:8000/no-existe delay=0s timeout=1s period=5s #success=1 #failure=3
  Warning  Unhealthy  3s (x7 over 29s)  kubelet            Readiness probe failed: HTTP probe failed with statuscode: 404
    Readiness:      http-get http://:8000/salud delay=0s timeout=1s period=5s #success=1 #failure=3
...
```

**Cómo se lee:** el Deployment sustituye los Pods de forma gradual. Ha creado **un** Pod nuevo (otra plantilla: `5f4966f9d4`) y espera a que esté listo antes de retirar uno viejo. Como nunca lo está (`404` en `/no-existe`), la actualización se atasca, pero los tres Pods viejos siguen atendiendo y el Service no manda nada al nuevo. Un fallo en la nueva versión no ha cortado el servicio.

Deja la ruta como estaba (`path: /salud`), guarda y aplica:

```bash
# Envía el Deployment corregido
kubectl apply -f deployment.yaml
```

**Resultado esperado:**

```text
deployment.apps/saludos configured
```

```bash
# Comprueba que vuelven a estar los 3 Pods de la plantilla buena
kubectl get pods
```

**Resultado esperado:**

```text
NAME                     READY   STATUS    RESTARTS   AGE
saludos-757f4c87-gp2cb   1/1     Running   0          63s
saludos-757f4c87-lkclw   1/1     Running   0          51s
saludos-757f4c87-ttpvt   1/1     Running   0          63s
```

El Pod de la plantilla rota ha desaparecido y el despliegue vuelve a estar completo.

## Reto

### 1 — Cambiar el mensaje sin reconstruir la imagen

**La situación:** el equipo quiere que la API desplegada en el clúster salude con `Hola desde Kubernetes`. Un compañero propone editar `app.py`, reconstruir la imagen y volver a cargarla en kind. Tú sabes que la API lee el mensaje de la [variable de entorno](../glosario/01-contenedores.md#variable-de-entorno) `MENSAJE` (paso 1).

**Qué haces:** añade la variable `MENSAJE` al contenedor `api` en `deployment.yaml`, sin tocar `app.py` ni la imagen; aplica el manifiesto, espera a que termine el despliegue y llama a la API.

**Pistas:** dentro del contenedor, al mismo nivel que `image` y `readinessProbe`, va una lista `env:` con elementos `name` y `value`. Después, `kubectl apply`, `kubectl rollout status` y el bucle del paso 10.

**Lo que buscas:** que todas las respuestas digan `"mensaje":"Hola desde Kubernetes"`, que sus Pods tengan nombres nuevos y que la imagen siga siendo `saludos:m07`.

<details>
<summary>Ver solución</summary>

El final del contenedor en `deployment.yaml` (está completo en `solucion/reto/deployment.yaml`):

```yaml
          readinessProbe:                 # el equivalente al healthcheck de Compose
            httpGet:
              path: /salud
              port: 8000
            periodSeconds: 5
          env:                            # configuración de ejecución: no cambia la imagen
            - name: MENSAJE
              value: "Hola desde Kubernetes"
```

```bash
# Envía el Deployment con la variable
kubectl apply -f deployment.yaml
```

```text
deployment.apps/saludos configured
```

```bash
# Espera a que se sustituyan los Pods
kubectl rollout status deployment/saludos
```

```text
Waiting for deployment "saludos" rollout to finish: 1 out of 3 new replicas have been updated...
...
Waiting for deployment "saludos" rollout to finish: 2 out of 3 new replicas have been updated...
...
Waiting for deployment "saludos" rollout to finish: 1 old replicas are pending termination...
deployment "saludos" successfully rolled out
```

Se han omitido las líneas `Waiting…` repetidas.

```bash
# Llama a la API
for i in 1 2 3 4 5 6; do curl -s localhost:8071; done
```

```text
{"mensaje":"Hola desde Kubernetes","pod":"saludos-7d65b6c49c-nhhtl"}
{"mensaje":"Hola desde Kubernetes","pod":"saludos-7d65b6c49c-nhhtl"}
{"mensaje":"Hola desde Kubernetes","pod":"saludos-7d65b6c49c-nhhtl"}
{"mensaje":"Hola desde Kubernetes","pod":"saludos-7d65b6c49c-qkfqw"}
{"mensaje":"Hola desde Kubernetes","pod":"saludos-7d65b6c49c-dtsdr"}
{"mensaje":"Hola desde Kubernetes","pod":"saludos-7d65b6c49c-qkfqw"}
```

```bash
# Las plantillas del Deployment: una por versión
kubectl get replicaset
```

```text
NAME                 DESIRED   CURRENT   READY   AGE
saludos-5f4966f9d4   0         0         0       42s
saludos-757f4c87     0         0         0       66s
saludos-7d65b6c49c   3         3         3       3s
```

Todas las respuestas traen el mensaje nuevo y vienen de Pods de otra plantilla (`7d65b6c49c`). Cada cambio en la plantilla del Pod crea un **[ReplicaSet](../glosario/07-orquestacion.md#replicaset)** nuevo y sustituye los Pods de forma gradual; los anteriores se quedan a `0` para poder volver atrás (`kubectl rollout undo deployment/saludos`). En un entorno real, la misma imagen recorre desarrollo, pruebas y producción y solo cambia el manifiesto de cada uno.

**La regla:** lo que cambia por entorno va en el manifiesto (configuración de ejecución); lo que cambia por versión del código va en la imagen. Cambiar una variable no exige reconstruir.

</details>

## Errores frecuentes

| Síntoma | Causa probable | Cómo arreglarlo |
|---------|----------------|-----------------|
| `bash ../../scripts/cluster-up.sh` se queda parado en `Creating cluster` sin terminar | La red de Docker del Codespace deja sin tráfico la red `kind` | Cancela con `Ctrl+C`, ejecuta `bash /workspaces/docker-desarrolladores-101/scripts/kind-net-fix.sh`, borra el clúster con `bash /workspaces/docker-desarrolladores-101/scripts/cluster-down.sh` y vuelve a crearlo |
| Un Pod en `ImagePullBackOff` con una imagen pública (no `saludos`) | El nodo no tiene salida a Internet por la red del Codespace | `bash /workspaces/docker-desarrolladores-101/scripts/kind-net-fix.sh` y espera unos segundos: el Pod reintenta solo |
| Pods de `saludos` en `ErrImagePull` o `ImagePullBackOff` | No has hecho `kind load` y, con `IfNotPresent`, el nodo busca `saludos:m07` en [Docker Hub](../glosario/06-publicacion-seguridad.md#docker-hub), donde no existe | `kind load docker-image saludos:m07 --name curso-docker` (paso 5); el Pod lo reintenta solo |
| Pods en `ErrImageNeverPull` | Lo mismo, con `imagePullPolicy: Never`: no busca en registros y la imagen no está en el nodo | `kind load docker-image saludos:m07 --name curso-docker` |
| `curl -s localhost:8071` no devuelve nada | Has llamado antes de que los Pods estén listos, o justo cuando un Pod se retira en una actualización | `kubectl rollout status deployment/saludos` y vuelve a llamar |
| `kind create` falla con `port is already allocated` en el `8071` | Otro clúster kind o contenedor usa ese puerto | `docker ps --filter publish=8071` para ver cuál es; si es un clúster anterior del curso, `bash /workspaces/docker-desarrolladores-101/scripts/cluster-down.sh` |
| `kubectl` responde `The connection to the server localhost:8080 was refused` | No hay clúster creado o `kubectl` no tiene contexto | `bash /workspaces/docker-desarrolladores-101/scripts/cluster-up.sh` |
| Cambias el mensaje en `app.py`, reconstruyes y los Pods siguen con el viejo | El nodo conserva la imagen anterior con la misma etiqueta y los Pods no se recrean | Usa una etiqueta nueva (`saludos:m07-v2`), cárgala con `kind load` y ponla en `image:` |

## Cierre

Borra el clúster; libera el puerto `8071`:

```bash
# Borra el clúster kind del curso
bash ../../scripts/cluster-down.sh
```

**Resultado esperado:**

```text
Deleting cluster "curso-docker" ...
Deleted nodes: ["curso-docker-control-plane"]
Clúster curso-docker eliminado.
```

Y la imagen del lab:

```bash
# Borra la imagen del lab
docker rmi saludos:m07
```

**Resultado esperado** (el hash cambia):

```text
Untagged: saludos:m07
Deleted: sha256:6d13127d240d9d528fa1e4d360ab3b587825944012cc72b17f4fa242316ea852
```

## Conclusiones

### Qué son un Pod, un Deployment y un Service

```text
  docker build ──▶ saludos:m07 ──kind load──▶ nodo
                                               │
  deployment.yaml ──▶ Deployment (replicas: 3, plantilla del Pod)
                          │ crea y repone
                          ▼
                     Pod  Pod  Pod   (app=saludos, IP propia, nombre efímero)
                          ▲
  service.yaml ─────▶ Service (selector app=saludos, NodePort 30080 → localhost:8071)
```

El **Pod** es lo que se ejecuta: tu contenedor con una IP y un nombre que no duran. El **Deployment** mantiene el número de Pods que pides con la plantilla que describes. El **Service** da un punto de entrada estable que reparte entre los Pods listos de una etiqueta.

### Cómo debe ser

| Requisito | En el lab |
|-----------|-----------|
| La imagen es la misma que en Docker | Mismo hash en `docker build`, `kind load` y `crictl images` |
| La imagen tiene que estar donde el nodo la busca | `kind load` aquí; un registro en un proyecto real |
| El estado no vive en el Pod | Al borrar un Pod, el nuevo tiene otro nombre y otra IP |
| Una probe de disponibilidad real | `readinessProbe` a `/salud`: sin ella, el Pod recibiría tráfico antes de estar listo |
| El Service encuentra los Pods por etiqueta | `selector: app=saludos` y `kubectl get endpoints` con sus IP |
| La configuración de ejecución en el manifiesto | `MENSAJE` cambiado sin reconstruir (reto) |

### Dónde se rompe y cómo lo has detectado

| Fallo | Cómo lo has visto | Qué provoca |
|-------|-------------------|-------------|
| La imagen no está en el nodo | `ErrImagePull` / `ErrImageNeverPull` en `kubectl get pods` | Los Pods no arrancan |
| La probe apunta a una ruta que no existe | `0/1` en `READY`, `rollout status` que no termina, `404` en `describe` | La actualización se atasca (pero la versión anterior sigue atendiendo) |
| Probar antes de que termine el despliegue | Respuesta vacía de `curl` | Falsa alarma: parece que la API no funciona |
| `kubectl scale` y luego `apply` | `replicas` vuelve al valor del fichero | El clúster y el fichero se contradicen |

### Cómo se perfecciona

- La imagen se publica en un registro con una [etiqueta inmutable](../glosario/06-publicacion-seguridad.md#etiqueta-inmutable) (el commit, como en M06) y el manifiesto la referencia; nada de `kind load` ni de reutilizar etiquetas.
- Los manifiestos se versionan en Git junto al código y se aplican desde el [pipeline](../glosario/06-publicacion-seguridad.md#pipeline), no a mano.
- Se añaden `resources` (CPU y memoria) y una `livenessProbe` para que Kubernetes reinicie un proceso colgado, no solo lo saque del reparto.
- Para cortar a cero las respuestas vacías durante una actualización, el contenedor espera unos segundos antes de parar (`preStop`) mientras el Service lo retira del reparto.
- El acceso desde fuera se hace con un Ingress o un balanceador, no con `NodePort`; eso ya es administración del clúster y queda fuera del curso.

### En una frase

> 🔑 Tu imagen no cambia al llegar a Kubernetes: lo nuevo es un manifiesto que declara cuántas copias, cómo saber que están listas y por dónde se llega a ellas, y un orquestador que lo mantiene solo.
