# Glosario 6 — Publicación, CI/CD y seguridad

[← Hoja anterior](05-diagnostico.md) · [Índice del glosario](README.md) · [Siguiente hoja →](07-orquestacion.md)

Conceptos para sacar una imagen del puesto y hacerla verificable: registros y autenticación, nombre
completo, manifiesto y etiquetas que se mueven o no, trazabilidad, el pipeline que prueba, escanea y
publica, y la seguridad de la imagen (usuario no privilegiado, solo lectura y secretos de
construcción). Se presentan en M06 y la imagen resultante es la que despliega M07.

---

<a id="mapa"></a>
## 1. El mapa de familias

✔ = lo usas en el curso · ○ = hermano que no usamos, para que sepas que existe y cuándo se elige.

```text
Registros de imágenes
├── Públicos
│   └── ✔ Docker Hub (docker.io, el de por defecto) ........ M01 → M06
├── Ligados a la plataforma de código
│   ├── ✔ GHCR (ghcr.io) ................................... M06-02
│   └── ○ GitLab Container Registry (registry.gitlab.com)
├── De la nube
│   └── ○ Amazon ECR, Azure ACR, Google Artifact Registry
└── Propios
    ├── ✔ registry:2 con htpasswd (localhost:8061) ......... M06-01
    └── ○ Harbor (corporativo, con escaneo, firmas y replicación)

Pipelines de CI
├── ✔ GitHub Actions (.github/workflows/imagen.yml) ........ M06-02
└── ○ GitLab CI, Jenkins, Azure Pipelines (mismos pasos, otro YAML)

Escáneres de vulnerabilidades
├── ✔ Trivy (aquasec/trivy:0.58.1) ......................... M06-02, M06-03
├── ○ Grype (de Anchore; suele ir con Syft, que genera el SBOM)
└── ○ Docker Scout (integrado en Docker Desktop y Docker Hub)

Credenciales durante el build
├── ✔ RUN --mount=type=secret + docker build --secret ...... M06-05
├── ○ RUN --mount=type=ssh (clonar repositorios privados con el agente SSH)
└── ✗ COPY + RUN rm, ARG, ENV (quedan en la imagen) ......... M06-05
```

<a id="comparacion-registros"></a>
### Comparación: en qué registro publicar

| | ✔ Docker Hub | ✔ GHCR | ✔ `registry:2` | ○ Harbor |
|--|--|--|--|--|
| **Cómo funciona** | Registro público por defecto; `library/` son las imágenes oficiales | Registro de GitHub ligado a usuarios, organizaciones y repositorios | Un contenedor que habla la API de distribución OCI | Registro corporativo instalado por la empresa |
| **Cuándo se elige** | Imágenes públicas y bases oficiales | Proyectos en GitHub que publican desde Actions | Pruebas, laboratorios, redes aisladas | Control interno: escaneo, firmas, réplicas, etiquetas inmutables |
| **Qué cuesta** | Límite de descargas anónimas | Permisos del token (`packages: write`) | Sin interfaz ni escaneo; la autenticación la montas tú | Instalarlo y mantenerlo |
| **En el curso** | `nginx`, `postgres`, `python` desde M01 | `ghcr.io/<tu usuario>/…` desde el pipeline de M06-02 | `localhost:8061`, `401` sin credenciales y `200` con ellas (M06-01) | — |

<a id="comparacion-escaneres"></a>
### Comparación: qué escáner usar

| | ✔ Trivy | ○ Grype | ○ Docker Scout |
|--|--|--|--|
| **Cómo funciona** | Inventario de paquetes del sistema y de cada lenguaje cruzado con bases de CVE; también busca secretos y errores de configuración | Inventario (con Syft) cruzado con su base de vulnerabilidades | Servicio de Docker que analiza la imagen y propone bases actualizadas |
| **Cuándo se elige** | Un binario o contenedor sin cuenta, igual en local y en CI | Equipos que ya generan SBOM con Syft | Equipos que trabajan con Docker Desktop y Docker Hub |
| **Qué cuesta** | Descargar su base de datos (caché en un volumen) | Dos herramientas | Cuenta de Docker; algunas funciones de pago |
| **En el curso** | 566 vulnerabilidades en la imagen antigua de M06-03; puerta con `--exit-code 1` | — | — |

---

## 2. Los conceptos

<a id="registro-privado"></a>
### Registro privado

**Qué es:** un registro que exige autenticación para leer y escribir: GHCR privado, Harbor, ECR, o
`registry:2` con un fichero `htpasswd`.

**En el curso:** el de M06-01, `registry:2` en `localhost:8061` con el usuario `alumno` en
`auth/htpasswd` (contraseña cifrada con bcrypt).

**Dónde se rompe:** publicar sin sesión: `no basic auth credentials`, y el pipeline falla al final con
la imagen ya construida.

**Lo usas en:** <!--usos:registro-privado-->[M06](../M06-publicacion-cicd-seguridad/README.md) · [00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [01-lab](../M06-publicacion-cicd-seguridad/01-lab-registro-y-publicacion.md)<!--/usos-->

Relacionado: [registro](01-contenedores.md#registro), [`docker login`](#docker-login)

<a id="docker-hub"></a>
### Docker Hub

**Qué es:** el registro público por defecto de Docker (`docker.io`). Un nombre sin registro va a
Docker Hub, y sin espacio, a `library/`, donde están las imágenes oficiales.

**En el curso:** `python:3.12-slim` es `docker.io/library/python:3.12-slim`; `mendhak/http-https-echo:42`
es la imagen de un usuario (M01-00).

**Dónde se rompe:** `docker push saludos:m06-01` sin registro delante intenta publicar en Docker Hub
(M06-01); demasiadas descargas anónimas: `toomanyrequests` (M01-01).

**Lo usas en:** <!--usos:docker-hub-->[M01](../M01-fundamentos-contenedores/README.md) · [00-con](../M01-fundamentos-contenedores/00-contenedores-e-imagenes.md) · [01-lab](../M01-fundamentos-contenedores/01-lab-preparar-el-entorno.md) · [04-lab](../M02-construccion-de-imagenes/04-lab-build-multietapa.md) · [06-lab](../M02-construccion-de-imagenes/06-lab-etiquetas-y-versiones.md) · [00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [01-lab](../M06-publicacion-cicd-seguridad/01-lab-registro-y-publicacion.md) · [03-lab](../M06-publicacion-cicd-seguridad/03-lab-escaneo-de-vulnerabilidades.md) · [01-lab](../M07-microservicios-kubernetes/01-lab-primer-deployment.md)<!--/usos-->

Relacionado: [nombre completo](#nombre-completo), [comparación de registros](#comparacion-registros)

<a id="ghcr"></a>
### GHCR (GitHub Container Registry)

**Qué es:** el registro de imágenes de GitHub (`ghcr.io`), ligado a usuarios, organizaciones y
repositorios. Usa la etiqueta OCI `source` para enlazar el paquete con su repositorio.

**En el curso:** el workflow de M06-02 publica ahí con `GITHUB_TOKEN`: `main` en cada push y
`1.0.0` y `estable` con una etiqueta de Git `v1.0.0`.

**Dónde se rompe:** un token sin `packages: write` no puede publicar; un paquete privado no se puede
descargar sin iniciar sesión.

**Lo usas en:** <!--usos:ghcr-->[M01](../M01-fundamentos-contenedores/README.md) · [00-con](../M01-fundamentos-contenedores/00-contenedores-e-imagenes.md) · [M06](../M06-publicacion-cicd-seguridad/README.md) · [00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [01-lab](../M06-publicacion-cicd-seguridad/01-lab-registro-y-publicacion.md) · [02-lab](../M06-publicacion-cicd-seguridad/02-lab-pipeline-de-imagen.md)<!--/usos-->

Relacionado: [GitHub Actions](#github-actions), [`GITHUB_TOKEN`](#github-token)

<a id="docker-login"></a>
### `docker login` y `~/.docker/config.json`

**Qué es:** `docker login <registro>` comprueba las credenciales contra el registro y las guarda para
los siguientes `push` y `pull`; sin registro, en Docker Hub. Se guardan por registro en
`~/.docker/config.json`, en Base64 (que no es cifrado) si no hay credential helper.

**En el curso:** `docker login localhost:8061 --password-stdin` en M06-01, para que la contraseña no
quede en el historial; en M06-02, `docker/login-action` con `GITHUB_TOKEN`.

**Dónde se rompe:** `base64 -d` del `config.json` devuelve `alumno:curso-m06`: quien lea el fichero
suplanta al usuario (M06-01).

**Lo usas en:** <!--usos:docker-login-->[M06](../M06-publicacion-cicd-seguridad/README.md) · [00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [01-lab](../M06-publicacion-cicd-seguridad/01-lab-registro-y-publicacion.md) · [02-lab](../M06-publicacion-cicd-seguridad/02-lab-pipeline-de-imagen.md)<!--/usos-->

Relacionado: [credential helper](#credential-helper), [registro privado](#registro-privado)

<a id="credential-helper"></a>
### Credential helper

**Qué es:** un programa que guarda las credenciales de los registros en el llavero del sistema
(macOS Keychain, Windows Credential Manager, `pass`) en lugar de en `config.json`.

**En el curso:** se menciona en M06-01 como la forma de no dejar la contraseña en Base64.

**Dónde se rompe:** sin él, las credenciales quedan legibles en el disco del puesto.

**Lo usas en:** <!--usos:credential-helper-->[00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [01-lab](../M06-publicacion-cicd-seguridad/01-lab-registro-y-publicacion.md)<!--/usos-->

Relacionado: [`docker login`](#docker-login)

<a id="nombre-completo"></a>
### Nombre completo de una imagen

**Qué es:** `registro/espacio/repositorio:etiqueta@digest`. Lo que se omite se rellena: registro
`docker.io`, espacio `library`, etiqueta `latest`.

**En el curso:** `localhost:8061/saludos:1.0.0` en M06-01; `ghcr.io/mi-org/saludos:1.0.0@sha256:52ff70a1…`
como ejemplo en M06-00.

**Dónde se rompe:** el registro omitido: la imagen se publica (o se busca) en Docker Hub.

**Lo usas en:** <!--usos:nombre-completo-->[00-con](../M01-fundamentos-contenedores/00-contenedores-e-imagenes.md) · [02-cic](../M01-fundamentos-contenedores/02-ciclo-de-vida-de-un-contenedor.md) · [06-lab](../M02-construccion-de-imagenes/06-lab-etiquetas-y-versiones.md) · [M06](../M06-publicacion-cicd-seguridad/README.md) · [01-lab](../M06-publicacion-cicd-seguridad/01-lab-registro-y-publicacion.md)<!--/usos-->

Relacionado: [Docker Hub](#docker-hub), [digest](02-imagenes.md#digest), [etiqueta](01-contenedores.md#etiqueta)

<a id="manifiesto"></a>
### Manifiesto (de imagen)

**Qué es:** el documento JSON que lista la configuración y las capas de una imagen (con el digest de
cada una). Su hash es el digest de la imagen. En la hoja 7, «manifiesto» es otra cosa: el YAML de
un objeto de Kubernetes.

**En el curso:** `localhost:8061/saludos:1.1.0` → `sha256:52ff…` (manifiesto) → 8 capas (M06-01);
`docker save` exporta capas y manifiesto en M06-05.

**Dónde se rompe:** `docker push` sube solo las capas que faltan y mueve la etiqueta al manifiesto
nuevo: reutilizar una etiqueta cambia su contenido sin aviso.

**Lo usas en:** <!--usos:manifiesto-->[M06](../M06-publicacion-cicd-seguridad/README.md) · [00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [01-lab](../M06-publicacion-cicd-seguridad/01-lab-registro-y-publicacion.md) · [05-lab](../M06-publicacion-cicd-seguridad/05-lab-secretos-en-el-build.md)<!--/usos-->

Relacionado: [digest](02-imagenes.md#digest), [capa](02-imagenes.md#capa)

<a id="etiqueta-inmutable"></a>
### Etiqueta inmutable o móvil

**Qué es:** una etiqueta inmutable no se reasigna nunca (`1.4.2`, `sha-f4a0dab`); una móvil se mueve
a propósito con cada publicación (`1.4`, `1`, `main`, `latest`, `estable`). Muchos registros (Harbor,
ECR, GHCR) permiten prohibir sobrescribir las de versión exacta.

**En el curso:** `1.1.0` y `sha-f4a0dab` junto a `1.1` en el registro de M06-01; `sha-<commit>` y
`main` en el pipeline de M06-02.

**Dónde se rompe:** reutilizar una etiqueta de versión: la `1.0.0` cambia de digest (M06-01); solo
etiquetas móviles: no se sabe qué commit está desplegado.

**Lo usas en:** <!--usos:etiqueta-inmutable-->[00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [01-lab](../M06-publicacion-cicd-seguridad/01-lab-registro-y-publicacion.md) · [02-lab](../M06-publicacion-cicd-seguridad/02-lab-pipeline-de-imagen.md) · [01-lab](../M07-microservicios-kubernetes/01-lab-primer-deployment.md)<!--/usos-->

Relacionado: [etiqueta](01-contenedores.md#etiqueta), [`latest`](02-imagenes.md#latest), [trazabilidad](#trazabilidad)

<a id="trazabilidad"></a>
### Trazabilidad

**Qué es:** poder ir de una imagen desplegada al commit y al repositorio de los que salió. Se apoya en
el digest (qué contenido exacto es) y en la etiqueta OCI `org.opencontainers.image.revision` (de
qué commit salió).

**En el curso:** en M06-01, `revision` de la imagen descargada → `git log` del commit `f4a0dab`; en
M06-02, `docker/metadata-action` escribe `revision` y la etiqueta `sha-…`.

**Dónde se rompe:** confiar en el nombre: una etiqueta móvil no dice qué código lleva.

**Lo usas en:** <!--usos:trazabilidad-->[M06](../M06-publicacion-cicd-seguridad/README.md) · [00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [01-lab](../M06-publicacion-cicd-seguridad/01-lab-registro-y-publicacion.md)<!--/usos-->

Relacionado: [etiqueta OCI](02-imagenes.md#etiqueta-oci), [digest](02-imagenes.md#digest)

<a id="pipeline"></a>
### Pipeline de imagen (CI)

**Qué es:** el proceso automático que, a partir de un commit, ejecuta siempre la misma cadena en una
máquina limpia: pruebas → build → escaneo → etiquetas → login → publicación. Cada eslabón termina
con un código de salida; cualquiera distinto de 0 para la cadena y no se publica nada.

**En el curso:** `.github/workflows/imagen.yml` en M06-02, con las mismas órdenes de pruebas y escaneo
que en el Codespace.

**Dónde se rompe:** un cambio rompe la regla de negocio: pruebas en rojo, `exit code 1`, y `main`
sigue siendo la última imagen buena. Publicar antes de comprobar mete en el registro una imagen rota.

**Lo usas en:** <!--usos:pipeline-->[03-lab](../M02-construccion-de-imagenes/03-lab-capas-y-cache.md) · [06-lab](../M02-construccion-de-imagenes/06-lab-etiquetas-y-versiones.md) · [02-lab](../M04-docker-compose/02-lab-dependencias-y-healthchecks.md) · [03-lab](../M04-docker-compose/03-lab-compose-para-desarrollo.md) · [04-lab](../M04-docker-compose/04-lab-perfiles.md) · [M05](../M05-desarrollo-pruebas-diagnostico/README.md) · [01-lab](../M05-desarrollo-pruebas-diagnostico/01-lab-pruebas-en-contenedores.md) · [M06](../M06-publicacion-cicd-seguridad/README.md) · [00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [01-lab](../M06-publicacion-cicd-seguridad/01-lab-registro-y-publicacion.md) · [02-lab](../M06-publicacion-cicd-seguridad/02-lab-pipeline-de-imagen.md) · [03-lab](../M06-publicacion-cicd-seguridad/03-lab-escaneo-de-vulnerabilidades.md) · [04-lab](../M06-publicacion-cicd-seguridad/04-lab-usuario-no-privilegiado.md) · [05-lab](../M06-publicacion-cicd-seguridad/05-lab-secretos-en-el-build.md) · [01-lab](../M07-microservicios-kubernetes/01-lab-primer-deployment.md)<!--/usos-->

Relacionado: [GitHub Actions](#github-actions), [puerta de escaneo](#puerta-de-escaneo), [código de salida](05-diagnostico.md#codigo-de-salida)

<a id="github-actions"></a>
### GitHub Actions y workflow

**Qué es:** el servicio de CI de GitHub. Un workflow es un YAML en `.github/workflows/` con los eventos
que lo lanzan, sus jobs y sus pasos; los pasos pueden usar acciones publicadas
(`docker/metadata-action`, `docker/login-action`).

**En el curso:** `imagen.yml` de M06-02, con acciones fijadas por versión (`@v6.2.0`) y Trivy por
imagen (`aquasec/trivy:0.58.1`).

**Dónde se rompe:** acciones sin versión fijada: el pipeline cambia sin que nadie toque el YAML.

**Lo usas en:** <!--usos:github-actions-->[M06](../M06-publicacion-cicd-seguridad/README.md) · [00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [01-lab](../M06-publicacion-cicd-seguridad/01-lab-registro-y-publicacion.md) · [02-lab](../M06-publicacion-cicd-seguridad/02-lab-pipeline-de-imagen.md)<!--/usos-->

Relacionado: [pipeline](#pipeline), [`GITHUB_TOKEN`](#github-token), [filtro `paths`](#filtro-paths)

<a id="github-token"></a>
### `GITHUB_TOKEN`

**Qué es:** el token que GitHub crea para cada ejecución de un workflow, con los permisos declarados
en `permissions:` y que caduca al terminar. Sustituye a la contraseña personal de nadie.

**En el curso:** `contents: read` y `packages: write` para publicar en GHCR (M06-02).

**Dónde se rompe:** sin `packages: write`, el push a GHCR se rechaza; con permisos de más, una acción
comprometida puede hacer más daño.

**Lo usas en:** <!--usos:github-token-->[M06](../M06-publicacion-cicd-seguridad/README.md) · [01-lab](../M06-publicacion-cicd-seguridad/01-lab-registro-y-publicacion.md)<!--/usos-->

Relacionado: [GHCR](#ghcr), [GitHub Actions](#github-actions)

<a id="filtro-paths"></a>
### Filtro `paths`

**Qué es:** la condición de un workflow que solo lo lanza si el push cambia ciertas rutas.

**En el curso:** el workflow de M06-02 solo corre si cambian el ejercicio o el propio
`.github/workflows/imagen.yml`.

**Dónde se rompe:** una ruta olvidada en la lista: cambios que no lanzan el pipeline.

**Lo usas en:** <!--usos:filtro-paths-->[02-lab](../M06-publicacion-cicd-seguridad/02-lab-pipeline-de-imagen.md)<!--/usos-->

Relacionado: [GitHub Actions](#github-actions)

<a id="escaneo"></a>
### Escaneo de vulnerabilidades

**Qué es:** un inventario de todo lo que lleva la imagen (paquetes del sistema y librerías de cada
lenguaje) cruzado con una base de datos pública de vulnerabilidades. No mira tu código ni prueba la
aplicación: dice qué versiones vulnerables llevas y a cuál subir.

**En el curso:** M06-03: la imagen sobre Debian 11 da `Total: 566 (UNKNOWN: 20, LOW: 163, MEDIUM: 212,
HIGH: 164, CRITICAL: 7)` en el sistema y 27 en Python; con base y dependencias actuales, 229 y 8.

**Dónde se rompe:** escanear solo al construir (la misma imagen tiene más CVE cada mes); corregir a
medias (`urllib3==1.26.5` deja 7 de 8).

**Lo usas en:** <!--usos:escaneo-->[M02](../M02-construccion-de-imagenes/README.md) · [04-lab](../M02-construccion-de-imagenes/04-lab-build-multietapa.md) · [05-lab](../M02-construccion-de-imagenes/05-lab-imagen-base.md) · [06-lab](../M02-construccion-de-imagenes/06-lab-etiquetas-y-versiones.md) · [M06](../M06-publicacion-cicd-seguridad/README.md) · [00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [02-lab](../M06-publicacion-cicd-seguridad/02-lab-pipeline-de-imagen.md) · [03-lab](../M06-publicacion-cicd-seguridad/03-lab-escaneo-de-vulnerabilidades.md)<!--/usos-->

Relacionado: [Trivy](#trivy), [comparación de escáneres](#comparacion-escaneres), [CVE](#cve)

<a id="cve"></a>
### Vulnerabilidad (CVE)

**Qué es:** un fallo de seguridad conocido con identificador público (`CVE-año-número`), las versiones
afectadas y, si existe, la versión corregida (`Fixed Version` en el informe de Trivy).

**En el curso:** Flask 2.0.1 y gunicorn 20.0.4 con `HIGH` corregidas hace años; `libzstd1` con
versión corregida publicada (M06-03).

**Dónde se rompe:** CVE sin arreglo publicado: bloquearlas paraliza el pipeline sin que el equipo
pueda hacer nada (de ahí `--ignore-unfixed`).

**Lo usas en:** <!--usos:cve-->[04-lab](../M02-construccion-de-imagenes/04-lab-build-multietapa.md) · [05-lab](../M02-construccion-de-imagenes/05-lab-imagen-base.md) · [M06](../M06-publicacion-cicd-seguridad/README.md) · [00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [02-lab](../M06-publicacion-cicd-seguridad/02-lab-pipeline-de-imagen.md) · [03-lab](../M06-publicacion-cicd-seguridad/03-lab-escaneo-de-vulnerabilidades.md)<!--/usos-->

Relacionado: [severidad](#severidad), [escaneo](#escaneo)

<a id="severidad"></a>
### Severidad

**Qué es:** la gravedad que se asigna a una vulnerabilidad: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` (o
`UNKNOWN`). La puerta del pipeline suele fijarse en `HIGH,CRITICAL`.

**En el curso:** `--severity HIGH,CRITICAL` en M06-03: `Total: 9 (HIGH: 9, CRITICAL: 0)` en las
librerías de la imagen antigua; el pipeline de M06-02 bloquea solo con `--severity CRITICAL`.

**Dónde se rompe:** puerta solo por severidad, sin `--ignore-unfixed`: bloquea también la imagen
actualizada y el equipo acaba desactivándola.

**Lo usas en:** <!--usos:severidad-->[03-lab](../M06-publicacion-cicd-seguridad/03-lab-escaneo-de-vulnerabilidades.md)<!--/usos-->

Relacionado: [puerta de escaneo](#puerta-de-escaneo), [CVE](#cve)

<a id="trivy"></a>
### Trivy

**Qué es:** el escáner de vulnerabilidades (y de secretos) de imágenes de Aqua Security. Se ejecuta
como binario o como contenedor.

**En el curso:** `docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v m06-trivy-cache:/root/.cache
aquasec/trivy:0.58.1 image m06-escaneo:antigua` en M06-03; el mismo paso en el pipeline de M06-02.

**Dónde se rompe:** filtrar con `| grep Total` en la puerta: `echo $?` da el código de `grep`, no el
de Trivy. Para la puerta, redirige a `/dev/null`.

**Lo usas en:** <!--usos:trivy-->[M06](../M06-publicacion-cicd-seguridad/README.md) · [00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [02-lab](../M06-publicacion-cicd-seguridad/02-lab-pipeline-de-imagen.md) · [03-lab](../M06-publicacion-cicd-seguridad/03-lab-escaneo-de-vulnerabilidades.md)<!--/usos-->

Relacionado: [escaneo](#escaneo), [puerta de escaneo](#puerta-de-escaneo), [socket de Docker](01-contenedores.md#socket-de-docker)

<a id="puerta-de-escaneo"></a>
### Puerta de escaneo

**Qué es:** usar el escáner con `--exit-code 1` para que su código de salida pare el pipeline según
una política, en lugar de producir solo un informe.

**En el curso:** `--severity HIGH,CRITICAL --ignore-unfixed --exit-code 1` en M06-03 → `código de
salida: 1` con la imagen antigua; la imagen actualizada pasa.

**Dónde se rompe:** demasiado estricta (el equipo la desactiva) o demasiado laxa (no para nada). Las
excepciones aceptadas, con motivo, en un `.trivyignore`.

**Lo usas en:** <!--usos:puerta-de-escaneo-->[M06](../M06-publicacion-cicd-seguridad/README.md) · [00-de-](../M06-publicacion-cicd-seguridad/00-de-la-imagen-al-registro.md) · [03-lab](../M06-publicacion-cicd-seguridad/03-lab-escaneo-de-vulnerabilidades.md)<!--/usos-->

Relacionado: [`--ignore-unfixed`](#ignore-unfixed), [pipeline](#pipeline), [código de salida](05-diagnostico.md#codigo-de-salida)

<a id="ignore-unfixed"></a>
### `--ignore-unfixed`

**Qué es:** la opción de Trivy que descarta las vulnerabilidades sin versión corregida, para que la
puerta solo bloquee lo que el equipo puede arreglar.

**En el curso:** en la imagen antigua de M06-03, el sistema baja de 566 a 94 vulnerabilidades con
arreglo, y las altas de la imagen actualizada de 54 a 1.

**Dónde se rompe:** lo ignorado sigue ahí: hay que volver a escanear cuando aparezca el arreglo.

**Lo usas en:** <!--usos:ignore-unfixed-->[03-lab](../M06-publicacion-cicd-seguridad/03-lab-escaneo-de-vulnerabilidades.md)<!--/usos-->

Relacionado: [puerta de escaneo](#puerta-de-escaneo)

<a id="minimo-privilegio"></a>
### Mínimo privilegio

**Qué es:** ejecutar el proceso solo con los permisos que necesita: un usuario propio que no es root,
que lee su código pero no lo cambia, que escribe solo en sus carpetas de datos y, si es posible, ve
el resto en solo lectura.

**En el curso:** M06-04: como root, el proceso escribe `intruso:x:0:0` en `/etc/passwd`; con
`USER 10001:10001` y `--read-only --tmpfs /tmp`, `Permission denied` y `Read-only file system`.

**Dónde se rompe:** «contenedor aislado» no es «contenedor sin privilegios»: sin `USER`, el proceso es
root dentro y escribe como root en todo lo que se le monte.

**Lo usas en:** <!--usos:minimo-privilegio-->[M06](../M06-publicacion-cicd-seguridad/README.md) · [04-lab](../M06-publicacion-cicd-seguridad/04-lab-usuario-no-privilegiado.md)<!--/usos-->

Relacionado: [`USER`](#user), [`--read-only`](#read-only), [superficie de ataque](#superficie-de-ataque)

<a id="user"></a>
### `USER` (usuario no privilegiado)

**Qué es:** la instrucción del Dockerfile que fija el usuario con el que corren los `RUN` siguientes y
el contenedor. Mejor en número (`10001:10001`), para que se pueda comprobar sin leer `/etc/passwd`.

**En el curso:** `groupadd`/`useradd` con `10001`, `chown app:app /datos` y `USER 10001:10001` en
M06-04 (`.Config.User` = `10001:10001`); `nonroot` (`65532`) en distroless (M02-04).

**Dónde se rompe:** usuario nuevo con un bind mount de root: `[Errno 13] Permission denied`, y la
tentación de volver a root; `COPY --chown` del código: la aplicación puede modificarse a sí misma.

**Lo usas en:** <!--usos:user-->[M02](../M02-construccion-de-imagenes/README.md) · [01-lab](../M02-construccion-de-imagenes/01-lab-primer-dockerfile.md) · [04-lab](../M02-construccion-de-imagenes/04-lab-build-multietapa.md) · [02-lab](../M03-persistencia-redes-configuracion/02-lab-bind-mount-para-desarrollar.md) · [05-lab](../M03-persistencia-redes-configuracion/05-lab-credenciales.md) · [02-lab](../M05-desarrollo-pruebas-diagnostico/02-lab-diagnosticar-incidencias.md) · [M07](../M07-microservicios-kubernetes/README.md) · [01-lab](../M07-microservicios-kubernetes/01-lab-primer-deployment.md)<!--/usos-->

Relacionado: [mínimo privilegio](#minimo-privilegio), [bind mount](03-datos-red-configuracion.md#bind-mount)

<a id="read-only"></a>
### `--read-only`

**Qué es:** la opción de `docker run` que monta todo el sistema de ficheros del contenedor sin
escritura. Lo que la aplicación necesite escribir va a volúmenes o a `tmpfs`. En Kubernetes,
`readOnlyRootFilesystem`.

**En el curso:** nginx con `--read-only` en M01-03 (descubre sus rutas temporales); la API de M06-04
con `--read-only --tmpfs /tmp`.

**Dónde se rompe:** sin `/tmp` escribible: `Exited (255)` y `No usable temporary directory found`
(M06-04); nginx sin sus temporales: `Read-only file system` al arrancar (M01-03).

**Lo usas en:** <!--usos:read-only-->[M06](../M06-publicacion-cicd-seguridad/README.md) · [04-lab](../M06-publicacion-cicd-seguridad/04-lab-usuario-no-privilegiado.md)<!--/usos-->

Relacionado: [tmpfs](01-contenedores.md#tmpfs), [montaje en solo lectura](03-datos-red-configuracion.md#solo-lectura)

<a id="superficie-de-ataque"></a>
### Superficie de ataque

**Qué es:** lo que un atacante puede aprovechar dentro de la imagen: el usuario con el que corre, las
herramientas instaladas (shell, `curl`, compiladores), los ficheros escribibles y los paquetes con
vulnerabilidades.

**En el curso:** la base slim de M06-04 no trae `curl`, `wget` ni `gcc`; el multietapa de M02-04
deja fuera el compilador y la shell (327 MB → 9,57 MB).

**Dónde se rompe:** imágenes de una etapa sobre bases completas: más paquetes que parchear y más
herramientas a mano de un intruso.

**Lo usas en:** <!--usos:superficie-de-ataque-->[04-lab](../M02-construccion-de-imagenes/04-lab-build-multietapa.md) · [05-lab](../M02-construccion-de-imagenes/05-lab-imagen-base.md) · [05-lab](../M03-persistencia-redes-configuracion/05-lab-credenciales.md)<!--/usos-->

Relacionado: [distroless](02-imagenes.md#distroless), [mínimo privilegio](#minimo-privilegio)

<a id="secreto-de-construccion"></a>
### Secreto de construcción

**Qué es:** una credencial que el build necesita (descargar dependencias privadas, clonar un
repositorio) pero que la imagen no necesita para funcionar. Todo lo que entra en una capa (`COPY`, un
fichero creado en un `RUN`) o en los metadatos (`ARG`, `ENV`) viaja con la imagen para siempre.

**En el curso:** el token de M06-05: con `COPY token.txt` + `RUN rm`, se recupera de una capa de 30 B;
con `ARG TOKEN`, sale `RUN |1 TOKEN=m06-token-…` en `docker history --no-trunc`.

**Dónde se rompe:** si un secreto llega a publicarse, la única solución es revocarlo: borrar la
imagen no garantiza que nadie la haya descargado.

**Lo usas en:** <!--usos:secreto-de-construccion-->[M06](../M06-publicacion-cicd-seguridad/README.md) · [05-lab](../M06-publicacion-cicd-seguridad/05-lab-secretos-en-el-build.md)<!--/usos-->

Relacionado: [secreto de BuildKit](#secreto-de-buildkit), [whiteout](#whiteout), [secreto](03-datos-red-configuracion.md#secreto)

<a id="whiteout"></a>
### Whiteout (`.wh.`)

**Qué es:** un fichero marcador vacío que una capa añade para ocultar un fichero de las capas de
debajo. Así se «borra» en una imagen: el original sigue en su capa.

**Cómo funciona por dentro:** en M06-05, `COPY token.txt` crea una capa de 30 B con `tmp/token.txt`;
`RUN rm token.txt` crea otra de 0 B con `tmp/.wh.token.txt`. El contenedor no ve el fichero, pero
`docker save` + `tar -xOf` sacan el token de la primera capa.

**Dónde se rompe:** creer que borrar en un `RUN` posterior adelgaza la imagen o elimina un secreto.

**Lo usas en:** <!--usos:whiteout-->[05-lab](../M06-publicacion-cicd-seguridad/05-lab-secretos-en-el-build.md)<!--/usos-->

Relacionado: [capa](02-imagenes.md#capa), [`docker save`](#docker-save)

<a id="secreto-de-buildkit"></a>
### Secreto de BuildKit

**Qué es:** `RUN --mount=type=secret,id=token` en el Dockerfile y `docker build --secret
id=token,src=token.txt` al construir: la credencial se monta en `/run/secrets/token` solo durante ese
`RUN`, sin dejar capa ni metadato.

**En el curso:** M06-05, con `required=true` (falla con `secret token: not found` si no se pasa) y
`token.txt` en `.dockerignore`; `docker history --no-trunc` y `grep -r --text` no encuentran nada.

**Dónde se rompe:** la caché: con el secreto rotado, el paso sale `#6 CACHED` sin `--secret` y no usa
el token nuevo.

**Lo usas en:** <!--usos:secreto-de-buildkit-->[05-lab](../M03-persistencia-redes-configuracion/05-lab-credenciales.md) · [M06](../M06-publicacion-cicd-seguridad/README.md) · [05-lab](../M06-publicacion-cicd-seguridad/05-lab-secretos-en-el-build.md)<!--/usos-->

Relacionado: [secreto de construcción](#secreto-de-construccion), [BuildKit](02-imagenes.md#buildkit)

<a id="docker-save"></a>
### `docker save`

**Qué es:** exporta una imagen con todas sus capas, su configuración y su manifiesto a un fichero
tar en formato OCI. Es lo que tiene cualquiera que descargue la imagen.

**En el curso:** M06-05 lo usa con `tar` para encontrar la capa con `tmp/token.txt` y leer el token.

**Dónde se rompe:** demuestra que «la imagen no lo muestra» no es «la imagen no lo lleva».

**Lo usas en:** [05-lab](../M06-publicacion-cicd-seguridad/05-lab-secretos-en-el-build.md)

Relacionado: [whiteout](#whiteout), [manifiesto](#manifiesto)
