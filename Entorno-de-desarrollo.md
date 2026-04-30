# Entorno de desarrollo con Docker

Este documento describe cómo configurar el entorno de compilación para Yocto Project usando Docker, tanto en modo automatizado (GitHub Actions) como en modo local.

**Requisito único**: tener Docker instalado y en ejecución en el host. El resto del toolchain vive dentro del contenedor.

---

## Parte 1: Imagen del entorno vía GitHub Actions (recomendado)

La imagen del entorno Docker se construye y publica automáticamente en Docker Hub mediante un workflow de GitHub Actions en el repositorio `PocoYocto-env`:

```
PocoYocto-env/.github/workflows/docker-publish.yml
```

### Qué hace el workflow

- Se dispara al hacer push de una etiqueta que empiece con `img` (ej: `img1.0`, `img2.3`).
- Corre en `ubuntu-latest`.
- Configura QEMU y Docker Buildx para construir imágenes **multi-arquitectura**: `linux/amd64` y `linux/arm64`.
- Publica la imagen en Docker Hub con dos tags:
  - `<usuario>/pocoyocto-env:latest`
  - `<usuario>/pocoyocto-env:<nombre-del-tag>` (ej: `pocoyocto-env:img1.0`)

### Configuración de secretos en GitHub

Antes de disparar el workflow, configurar los siguientes **Repository Secrets** en el repo `PocoYocto-env` (`Settings > Secrets and variables > Actions`):

| Secret | Descripción |
|---|---|
| `DOCKER_HUB_USERNAME` | Nombre de usuario de Docker Hub |
| `DOCKER_HUB_TOKEN` | Access Token de Docker Hub (no la contraseña real) |
| `YOCTO_PASS` | Contraseña del usuario `pocoyoctouser` dentro del contenedor |

> Para generar un Access Token en Docker Hub: `Account Settings > Security > New Access Token`.

### Cómo disparar la publicación

Desde el repositorio `PocoYocto-env`, crear y pushear un tag que empiece con `img`:

```bash
git tag img1.0
git push origin img1.0
```

El workflow se activa automáticamente. Se puede seguir el progreso en la pestaña **Actions** del repo en GitHub.

### Usar la imagen publicada

Una vez terminado, la imagen queda disponible en Docker Hub. El `docker-compose.yaml` del proyecto la usa directamente:

```yaml
image: damiannogueiras/pocoyocto-env:latest
```

Para forzar la descarga de la versión más reciente:

```bash
docker compose pull
docker compose up -d
```

---

## Parte 2: Configuración local (sin Actions)

Si no se quiere usar GitHub Actions, o se necesita modificar el Dockerfile y probar localmente, se puede construir y usar la imagen directamente desde el host.

### Requisitos

- Docker instalado y en ejecución (Docker Desktop en macOS/Windows, o Docker Engine en Linux).
- Git para clonar el repositorio.

> **Nota para macOS**: el filesystem por defecto (APFS/HFS+) es **case-insensitive**. Yocto/BitBake requiere case-sensitive. Por eso el entorno usa **volúmenes Docker** para el directorio de build en lugar de bind-mounts al host.

### Paso 1: Clonar el repositorio

```bash
git clone --recurse-submodules https://github.com/damiannogueiras/PocoYocto.git
cd PocoYocto
```

El flag `--recurse-submodules` descarga automáticamente todos los submódulos registrados:

| Submódulo | URL | Branch |
|---|---|---|
| `PocoYocto-env` | https://github.com/damiannogueiras/PocoYocto-env.git | main |
| `Wiki` | https://github.com/damiannogueiras/PocoYocto.wiki.git | master |
| `metas/meta-openembedded` | https://git.openembedded.org/meta-openembedded | scarthgap |
| `metas/meta-freescale` | https://git.yoctoproject.org/meta-freescale | scarthgap |
| `metas/meta-freescale-distro` | https://github.com/Freescale/meta-freescale-distro.git | scarthgap |
| `metas/meta-raspberrypi` | https://github.com/agherzan/meta-raspberrypi.git | scarthgap |

Si ya clonaste sin el flag, podés inicializarlos después:

```bash
git submodule update --init --recursive
```

### Paso 2: Construir la imagen localmente

```bash
cd PocoYocto-env
docker build -t damiannogueiras/pocoyocto-env:latest .
```

Si el Dockerfile acepta `HOST_UID` como build arg (recomendado para evitar problemas de permisos en bind-mounts):

```bash
docker build --build-arg HOST_UID=$(id -u) -t damiannogueiras/pocoyocto-env:latest .
```

### Paso 3: Levantar el contenedor

Desde la raíz del repositorio:

```bash
docker compose up -d
```

### Paso 4: Acceder al contenedor

```bash
# Reemplazá [machine] por el nombre de la máquina (ej: qemuarm64)
docker exec -it pocoyocto-[machine] bash
```

---

## Estructura de volúmenes y bind-mounts

El compose usa dos volúmenes Docker por máquina y dos bind-mounts:

| Tipo | Origen | Montaje en contenedor | Contenido |
|---|---|---|---|
| Volumen Docker | `build-[machine]` | `/home/pocoyoctouser/build` | workdir de BitBake, `tmp/`, `conf/` |
| Volumen Docker | `output-[machine]` | `/home/pocoyoctouser/output` | `sstate-cache`, `downloads` |
| Bind-mount | `./metas` | `/home/pocoyoctouser/build/metas` | Capas de terceros (submodules) |
| Bind-mount | `./metas-propias` | `/home/pocoyoctouser/build/metas-propias` | Capas propias del proyecto |

Los volúmenes se crean automáticamente en el primer `docker compose up`. Las variables de entorno del contenedor ya apuntan a las rutas correctas:

```bash
SSTATE_DIR=/home/pocoyoctouser/output/sstate-cache
DL_DIR=/home/pocoyoctouser/output/downloads
TMPDIR=/home/pocoyoctouser/build/tmp
```

> Se usan volúmenes Docker (y no bind-mounts al host) para el directorio de build porque macOS usa APFS/HFS+ en modo case-insensitive, lo que puede provocar errores sutiles en Yocto/BitBake. En Linux esto no es un problema, pero el mismo compose funciona en ambos casos.

---

## Recuperar artefactos de la build

Los artefactos quedan en el volumen `build-[machine]`, bajo:

```
/home/pocoyoctouser/build/tmp/deploy/images/<MACHINE>/
```

**Desde el contenedor en ejecución:**

```bash
docker exec pocoyocto-[machine] ls /home/pocoyoctouser/build/tmp/deploy/images/<MACHINE>/
```

**Copiar al host con `docker cp`:**

```bash
mkdir -p out
docker cp pocoyocto-[machine]:/home/pocoyoctouser/build/tmp/deploy/images/<MACHINE>/imagen.wic ./out/
```

**Con contenedor temporal (si el contenedor está parado):**

```bash
mkdir -p out
docker run --rm \
  -v build-[machine]:/mnt \
  -v "$(pwd)/out":/host/out \
  busybox sh -c "cp -r /mnt/tmp/deploy/images /host/out/"
```

---

## Archivos relevantes

- `PocoYocto-env/Dockerfile`: definición de la imagen del entorno.
- `PocoYocto-env/.github/workflows/docker-publish.yml`: workflow de publicación automática.
- `docker-compose.yaml`: definición del servicio, volúmenes y bind-mounts.
