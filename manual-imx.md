
---

# i.MX Yocto Project User's Guide (UG10164)
**Revision:** LF6.18.2_1.0.0 — 26 March 2026

## 1. Overview
Este documento describe cómo construir una imagen para placas i.MX utilizando el entorno del **Yocto Project**. Cubre las capas de lanzamiento de i.MX y el uso específico de hardware NXP[cite: 3].

### 1.1 Capas de i.MX BSP (meta-imx)
La capa principal `meta-imx` se sitúa sobre las capas de la comunidad y proporciona recetas validadas y configuraciones de placas[cite: 3]:
*   **meta-imx-bsp:** Capa primaria (Kernel, U-Boot, GPU, VPU)[cite: 3].
*   **meta-imx-sdk:** Modificaciones para distros NXP y generación de SDK[cite: 3].
*   **meta-imx-ml:** Frameworks de Machine Learning y aceleradores[cite: 3].
*   **meta-imx-cockpit:** Componentes HMI para i.MX 8QuadMax[cite: 3].

### 1.2 Familias Soportadas
*   **i.MX 6/7:** Incluyendo 6UltraLite, 7Dual, 7ULP[cite: 3].
*   **i.MX 8:** 8QuadMax, 8M Plus, 8M Nano, 8X[cite: 3].
*   **i.MX 9:** i.MX 91, 93, 95, 943[cite: 3].

---

## 2. Host Setup
### Requisitos de Hardware
*   **SO Recomendado:** Ubuntu 22.04 o posterior[cite: 3].
*   **Espacio en Disco:** Mínimo 120 GB (250 GB recomendado para Machine Learning)[cite: 3].

### Paquetes Esenciales
```bash
sudo apt-get install build-essential chrpath cpio debianutils diffstat file gawk gcc git iputils-ping libacll liblz4-tool locales python3 python3-git python3-jinja2 python3-pexpect python3-pip python3-subunit socat texinfo unzip wget xz-utils zstd efitools
```

### Instalación de la Utilidad Repo
```bash
mkdir ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
export PATH=~/bin:$PATH
```

---

## 3. Yocto Project Setup
Para inicializar el entorno y descargar las capas necesarias:

```bash
mkdir imx-yocto-bsp
cd imx-yocto-bsp
repo init -u https://github.com/nxp-imx/imx-manifest -b imx-linux-whinlatter -m imx-6.18.2-1.0.0.xml
repo sync
```

---

## 4. Image Build
### 4.1 Configuraciones de Distro
| Distro | Descripción |
| :--- | :--- |
| `fsl-imx-wayland` | Gráficos Wayland puros[cite: 3]. |
| `fsl-imx-xwayland` | Wayland con soporte X11 (Default)[cite: 3]. |
| `fsl-imx-fb` | Frame Buffer (Solo i.MX 6/7; no soportado en i.MX 8/9)[cite: 3]. |

### 4.2 Script de Configuración
El script `imx-setup-release.sh` prepara el directorio de compilación:
```bash
DISTRO=<distro_name> MACHINE=<machine_name> source imx-setup-release.sh -b <build_dir>
```

### 4.3 Imágenes Principales
*   `imx-image-multimedia`: Imagen con soporte multimedia y GUI, sin contenido Qt[cite: 3].
*   `imx-image-full`: Imagen completa con Qt 6 y Machine Learning[cite: 3].
*   `core-image-minimal`: Imagen mínima solo para arranque[cite: 3].

### 4.4 Comando de Compilación
```bash
bitbake imx-image-multimedia
```

---

## 5. U-Boot Configuration
Para configurar U-Boot para un medio específico (ej. SD, FSPI), añada lo siguiente a `local.conf`:
```python
# Ejemplo para una sola configuración
UBOOT_CONFIG = "sd"

# Ejemplo para múltiples configuraciones
UBOOT_CONFIG = "sd fspi"
```
Luego ejecute: `bitbake -c deploy u-boot-imx`[cite: 3].

---

## 6. Image Deployment
Las imágenes se despliegan en `<build_dir>/tmp/deploy/images/<machine>`.

### Flasheo de imagen SD (.wic)
```bash
zstdcat <image_name>.wic.zst | sudo dd of=/dev/sdX bs=1M conv=fsync
```

---

## 7. Customización y Seguridad
### 7.1 Monitoreo de Vulnerabilidades (CVE)
Existen dos métodos integrados para rastrear vulnerabilidades de seguridad:
1.  **Vigiles (Timesys):** Herramienta de análisis en tiempo de compilación. Requiere añadir `meta-timesys` a `bblayers.conf` e `INHERIT += "vigiles"` a `local.conf`[cite: 3].
2.  **Yocto CVE Check:** Herramienta nativa de bitbake. Añada `INHERIT += "cve-check"` a `local.conf`[cite: 3].

### 7.2 Jailhouse Hypervisor
Soportado en i.MX 8M y i.MX 9. Para habilitarlo:
```python
DISTRO_FEATURES:append = " jailhouse"
```

---

## 8. FAQ y Tips Pro
*   **Reiniciar entorno:** Si cierra la terminal, use `source setup-environment <build-dir>` para volver al contexto de bitbake[cite: 3].
*   **Optimización de espacio:** Use `DL_DIR` y `SSTATE_DIR` en `local.conf` para compartir descargas y cache entre diferentes proyectos[cite: 3].
*   **Chromium:** Para añadir el navegador en Wayland, use `CORE_IMAGE_EXTRA_INSTALL += "chromium-ozone-wayland"`[cite: 3].

---
