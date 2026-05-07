# Configuración para {{MACHINE_LABEL}}-v{{VERSION}}

<!-- ============================================================
     TEMPLATE PARA MÁQUINAS i.MX (NXP/Freescale)
     ============================================================
     Placeholders a reemplazar antes de usar:
       {{MACHINE_LABEL}}     — nombre corto de la máquina, ej: imx95, imx8mm, imx93
       {{MACHINE}}           — identificador exacto de Yocto, ej: imx95-15x15-lpddr4x-evk
       {{DISTRO}}            — distribución Yocto, ej: fsl-imx-wayland | fsl-imx-xwayland | fsl-imx-fb
       {{CONTAINER_NAME}}    — nombre del contenedor Docker, ej: pocoyocto-imx95
       {{BSP_BRANCH}}        — rama del manifest NXP, ej: imx-linux-scarthgap
       {{BSP_MANIFEST}}      — archivo XML del manifest, ej: imx-6.6.52-2.2.2.xml
       {{BRANCH_NAME}}       — rama git del repo PocoYocto, ej: bsp/imx95-v1
       {{VERSION}}           — versión del config, ej: 1
       {{IMAGE}}             — imagen a compilar, ej: core-image-minimal | imx-image-core
     ============================================================
-->

## Introducción

Este documento describe cómo configurar y construir una imagen Yocto para la máquina **i.MX {{MACHINE_LABEL}}** (`{{MACHINE}}`).
El objetivo es generar una imagen `{{IMAGE}}` con distribución `{{DISTRO}}` para hardware NXP i.MX.

> **ℹ️ Capas BSP**: `meta-imx` y todas las capas del BSP NXP se descargan con `repo sync` directamente dentro del contenedor.
> Las capas custom del repo (`metas/` y `metas-propias/`) se montan como bind-mounts en
> `sources/metas-custom` y `sources/metas-propias` respectivamente.

---

### Fase 1: Creación de rama

<!-- Aislar la configuración de esta máquina en su propia rama git -->

- Rama base: `init`
- Nueva rama: `{{BRANCH_NAME}}`
- Comando:

```bash
git checkout -b {{BRANCH_NAME}} init
```

---

### Fase 2: Lanzamiento del contenedor de entorno

<!-- El contenedor provee un entorno Linux (Ubuntu 22.04) con todas las dependencias de Yocto.
     El directorio de trabajo principal del BSP es /home/pocoyoctouser/imx-yocto-bsp/ -->

1. Iniciar el contenedor:

```bash
docker compose up -d
```

2. El contenedor se lanza como `{{CONTAINER_NAME}}`. El entrypoint ejecuta automáticamente
   `imx-setup-release.sh` si el BSP ya fue descargado previamente.

3. Acceder al contenedor vía SSH:

```bash
ssh -p 2222 pocoyoctouser@localhost
```

   O directamente con exec (sin TTY completo):

```bash
docker exec -it {{CONTAINER_NAME}} bash
```

4. **Primera vez — descargar el BSP NXP** (solo necesario una vez, tarda ~10-20 min según la red):

```bash
cd /home/pocoyoctouser/imx-yocto-bsp

# --no-repo-verify: necesario porque la imagen no tiene gpg-agent instalado
# --no-clone-bundle: evita descargas de bundles que pueden fallar en redes lentas
repo init --no-repo-verify \
  -u https://github.com/nxp-imx/imx-manifest \
  -b {{BSP_BRANCH}} \
  -m {{BSP_MANIFEST}} \
  --no-clone-bundle

# -j4: 4 descargas paralelas (ajustar según el ancho de banda disponible)
repo sync -j4 --no-clone-bundle
```

   Para monitorear el sync en background:

```bash
# Lanzar en background
nohup repo sync -j4 --no-clone-bundle > /tmp/repo-sync.log 2>&1 &

# Seguir el log
tail -f /tmp/repo-sync.log
```

5. Inicializar el entorno de build:

```bash
cd /home/pocoyoctouser/imx-yocto-bsp

# EULA=1 es OBLIGATORIO para aceptar las licencias de paquetes binarios NXP/Freescale
# de forma no interactiva. Sin esta variable, el script lanza un prompt por cada
# componente propietario y, sin TTY real (docker exec), genera un loop infinito.
EULA=1 MACHINE={{MACHINE}} DISTRO={{DISTRO}} source ./imx-setup-release.sh -b build
```

   > Si `build/conf/` ya existe (run anterior), el script lo respeta y **no lo pisa**.
   > Si querés un build dir limpio, borrá `build/conf/` antes de ejecutar.

---

### Fase 3: Configuración de capas (`bblayers.conf`)

<!-- imx-setup-release.sh genera el bblayers.conf base con las capas del BSP NXP.
     Las capas custom del repo PocoYocto hay que agregarlas manualmente. -->

El `bblayers.conf` base lo genera `imx-setup-release.sh`. Verificar que incluya estas capas
(la lista exacta depende del manifest/release elegido):

```
# Capas base de poky
${BSPDIR}/sources/poky/meta
${BSPDIR}/sources/poky/meta-poky

# Capas i.MX específicas (del BSP NXP)
${BSPDIR}/sources/meta-imx/meta-imx-bsp
${BSPDIR}/sources/meta-imx/meta-imx-sdk

# Capas openembedded
${BSPDIR}/sources/meta-openembedded/meta-oe
${BSPDIR}/sources/meta-openembedded/meta-multimedia
${BSPDIR}/sources/meta-openembedded/meta-python

# Capas Freescale (vienen en el BSP)
${BSPDIR}/sources/meta-freescale
${BSPDIR}/sources/meta-freescale-distro

# Toolchain ARM
${BSPDIR}/sources/meta-arm/meta-arm
${BSPDIR}/sources/meta-arm/meta-arm-toolchain
```

Agregar las capas custom del repo al final de `build/conf/bblayers.conf`:

```bash
# Desde dentro del contenedor
cat >> /home/pocoyoctouser/imx-yocto-bsp/build/conf/bblayers.conf << 'EOF'

# Capas custom del repo PocoYocto (bind-mounts desde el host)
BBLAYERS += "${BSPDIR}/sources/metas-propias/meta-template"
EOF
```

Verificar que todas las rutas resuelvan antes de compilar:

```bash
python3 -c "
import os
bspdir = os.path.abspath('/home/pocoyoctouser/imx-yocto-bsp/build/conf/../../')
for path in ['sources/poky', 'sources/meta-imx', 'sources/metas-propias/meta-template']:
    exists = os.path.isdir(bspdir + '/' + path)
    print(f'  {\"OK\" if exists else \"FALTA\"}: {path}')
"
```

---

### Fase 4: Configuración de la imagen (`local.conf`)

<!-- local.conf controla los parámetros principales del build.
     El archivo es generado por imx-setup-release.sh con valores base;
     se puede editar directamente o agregar overrides al final. -->

Verificar/editar `build/conf/local.conf` con estas claves:

```conf
# Máquina target — usar el identificador exacto del BSP NXP
MACHINE = "{{MACHINE}}"

# Distribución — fsl-imx-wayland para Wayland (requiere GPU Vivante o similar)
# Alternativas: fsl-imx-xwayland (X11+Wayland), fsl-imx-fb (framebuffer, sin GPU)
DISTRO ?= "{{DISTRO}}"

# Habilitar SSH para acceso remoto al target
IMAGE_FEATURES = "ssh-server-dropbear"

# Liberar espacio en disco eliminando directorios de trabajo tras cada receta compilada
INHERIT += "rm_work"

# Evita fallos intermitentes por generación de manifests SPDX en entornos de demo
INHERIT:remove = "create-spdx"

# Directorios de cache compartidos (ya configurados por el entrypoint del contenedor)
# DL_DIR = "/home/pocoyoctouser/imx-yocto-bsp/output/downloads"
# SSTATE_DIR = "/home/pocoyoctouser/imx-yocto-bsp/output/sstate-cache"
```

> **Distros disponibles para i.MX** (según el manifest descargado):
> - `fsl-imx-wayland` — Wayland puro, sin X11. Recomendado para i.MX 8/9x.
> - `fsl-imx-xwayland` — Wayland + compatibilidad X11.
> - `fsl-imx-fb` — Framebuffer legacy, sin aceleración GPU. Para targets sin GPU Vivante.
> - `fsl-imx-core` — Imagen mínima sin display.

---

### Fase 5: Construcción de la imagen

<!-- El build se lanza con bitbake. La primera vez tarda varias horas
     (compilación desde cero de gcc, glibc, kernel, etc.).
     Con sstate-cache de una compilación previa, puede reducirse a 20-30 min. -->

Inicializar el entorno de build (si entraste al contenedor con una sesión nueva):

```bash
cd /home/pocoyoctouser/imx-yocto-bsp
EULA=1 source ./imx-setup-release.sh -b build > /dev/null 2>&1
```

Lanzar el build en background (recomendado para builds largos):

```bash
nohup bitbake {{IMAGE}} > /tmp/bitbake.log 2>&1 &
echo "PID=$!"
```

Seguir el log de BitBake en tiempo real (desde el host):

```bash
docker exec -u pocoyoctouser {{CONTAINER_NAME}} tail -f /tmp/bitbake.log
```

> `Ctrl+C` interrumpe el `tail` pero **no cancela** el build. BitBake sigue en background.

Verificar que el build sigue activo:

```bash
docker exec {{CONTAINER_NAME}} pgrep -a -f bitbake-server
```

Log detallado del cooker (mensajes de cada receta):

```bash
docker exec -u pocoyoctouser {{CONTAINER_NAME}} \
  tail -f /home/pocoyoctouser/imx-yocto-bsp/build/tmp/log/cooker/{{MACHINE}}/console-latest.log
```

---

### Fase 6: Grabado en hardware

<!-- Las imágenes se generan en build/tmp/deploy/images/{{MACHINE}}/.
     El volumen output-{{MACHINE_LABEL}} persiste el output entre recreaciones del contenedor. -->

1. **Identificar la imagen generada**:

```bash
docker exec -u pocoyoctouser {{CONTAINER_NAME}} \
  ls /home/pocoyoctouser/imx-yocto-bsp/build/tmp/deploy/images/{{MACHINE}}/ | grep -E "\.wic|\.bin"
```

2. **Copiar imagen al host**:

```bash
docker cp \
  {{CONTAINER_NAME}}:/home/pocoyoctouser/imx-yocto-bsp/build/tmp/deploy/images/{{MACHINE}}/ \
  ./out/
```

3. **Grabar en tarjeta SD** (macOS — verificar el dispositivo con `diskutil list` primero):

```bash
sudo dd \
  if=./out/{{IMAGE}}-{{MACHINE}}.wic \
  of=/dev/rdiskX \
  bs=4m conv=sync
```

> ⚠️ Reemplazar `/dev/rdiskX` con el dispositivo correcto. Un error acá es irreversible.

---

### Fase 7: Verificación y Documentación

Checklist mínimo post-boot en el hardware:

- `[ ]` Login exitoso (usuario `root` sin contraseña en imagen mínima).
- `[ ]` `uname -a` muestra el kernel correcto.
- `[ ]` `dmesg | grep -i error` sin errores críticos.
- `[ ]` `df -h` muestra el sistema de ficheros montado correctamente.
- `[ ]` `ping 8.8.8.8` funciona (si hay red disponible).
- `[ ]` Display Wayland arranca (si aplica para la distro elegida).

Actualizar `Bitacora.md` con el resultado de cada paso.

### Fase 8: Backup de volúmenes

Para preservar el trabajo, hacer backup de los volúmenes de Docker:

```bash
docker run --rm -v pocoyocto_output-{{MACHINE_LABEL}}:/output:ro -v $(pwd):/backup alpine:latest tar czf /backup/output-{{MACHINE_LABEL}}.tar.gz -C /output .
docker run --rm -v pocoyocto_build-{{MACHINE_LABEL}}:/output:ro -v $(pwd):/backup alpine:latest tar czf /backup/build-{{MACHINE_LABEL}}.tar.gz -C /output .
docker run --rm -v pocoyocto_workspace-{{MACHINE_LABEL}}:/output:ro -v $(pwd):/backup alpine:latest tar czf /backup/workspace-{{MACHINE_LABEL}}.tar.gz -C /output .
```

Para restaurarlo en el futuro:

Crear los volúmenes vacíos y utilizar un contenedor para restaurarlos:

```bash
docker run --rm -v pocoyocto_output-{{MACHINE_LABEL}}:/output -v $(pwd):/backup alpine:latest tar xzf /backup/output-{{MACHINE_LABEL}}.tar.gz -C /output
docker run --rm -v pocoyocto_build-{{MACHINE_LABEL}}:/output -v $(pwd):/backup alpine:latest tar xzf /backup/build-{{MACHINE_LABEL}}.tar.gz -C /output
docker run --rm -v pocoyocto_workspace-{{MACHINE_LABEL}}:/output -v $(pwd):/backup alpine:latest tar xzf /backup/workspace-{{MACHINE_LABEL}}.tar.gz -C /output
```

---

### Referencia rápida de comandos

<!-- Cheatsheet para operación diaria una vez el entorno está configurado -->

```bash
# Levantar el contenedor
docker compose up -d

# Ver si el build sigue corriendo
docker exec {{CONTAINER_NAME}} pgrep -a -f bitbake-server

# Ver el log del build en tiempo real
docker exec -u pocoyoctouser {{CONTAINER_NAME}} tail -f /tmp/bitbake.log

# Entrar al contenedor a mano
docker exec -it -u pocoyoctouser {{CONTAINER_NAME}} bash

# Relanzar bitbake si se cortó
docker exec -u pocoyoctouser {{CONTAINER_NAME}} bash -c '
  cd /home/pocoyoctouser/imx-yocto-bsp
  EULA=1 source ./imx-setup-release.sh -b build > /dev/null 2>&1
  nohup bitbake {{IMAGE}} > /tmp/bitbake.log 2>&1 &
  echo "PID=$!"
'

# Bajar el contenedor
docker compose down
```

