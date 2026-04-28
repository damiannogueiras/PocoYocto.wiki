# Paso a paso

## Introducción

Este documento describe el plan crear sistema embebido generado con el Proyecto Yocto. 

El objetivo es proporcionar una guía estructurada para verificar la estabilidad, funcionalidad y rendimiento de la imagen del sistema antes de su despliegue.

Describe el procedimiento a llevar para la creación de ramas y actualización de ficheros con el fin de mantener varios sistemas embebidos en el mismo repositorio.

## Ramas y Submódulos

### Ramas
La rama `main` se mantiene como la rama principal del repositorio, que contiene la configuración base y los archivos comunes para todos los sistemas embebidos.

Para cada sistema embebido se creará una rama específica a partir de `main`.
Cada rama sigue la nomenclatura `bsp/machine-version`, donde `machine` es el nombre del sistema embebido y `version` es la versión específica del mismo.

El objetivo es tener una rama dedicada para cada sistema embebido, lo que facilita la gestión de configuraciones y construcciones específicas para cada uno.

### Submódulos
El repositorio incluye submódulos para gestionar dependencias externas. Esto permite mantener el entorno actualizado y consistente para todos los sistemas embebidos:
- `PocoYocto-env`: Contiene la configuración y scripts necesarios para lanzar el entorno de desarrollo de Yocto.
- `meta-openembedded`: Contiene capas adicionales de Yocto que pueden ser necesarias para la construcción de imágenes.


## Fases

El proceso se divide en las siguientes fases:

1. **Configuracion de la rama**: Creación de la rama específica para el sistema deseado
2. **Lanzamiento del contenedor del Entorno**: Verificación del contenedor Docker y la estructura de Yocto.
3. **Construcción de Capas**: Generación de las capas necesarias, ya sean las publicas (`metas`) o las personalizadas (`metas-propias`)
4. **Construcción de Imagen**: Construcción de la imágen
5. **Documentación de Resultados**: Reporte de los hallazgos.

---
### Fase 1: Creación de rama

Desde el commit etiquetado con ´init´, creamos una nueva rama.

Nombre: `bsp/machine-version`

En esta rama haremos toda la configuración y construiremos la imágen.

**Crear/modificar** un `README-machine.md` con las instrucciones de configuración y proceso

Preferiblemente que este fichero pueda ser ejecutado por IA

Para nuevos sistemas, volvemos a crear una rama nueva desde `init`

Si queremos hacer una versión diferente de un sistema ya creado, la nueva rama la podemos hacer desde la rama del sistema ya creado, asi mantenemos los ficheros.

---
### Fase 2: Lanzamiento del contenedor Entorno

**Objetivo**: Asegurar que el entorno de desarrollo y construcción esté operativo.

**Contexto**: El entorno está en el repositorio [PocoYocto-env](https://github.com/damiannogueiras/PocoYocto-env.git).

**Pasos**:

2.0 **Configurar Volumenes** `docker-compose.yaml`:

  - Volumen de configuracion: `build-machine:/home/yoctouser/yocto_projects/poky/meta-poky/build`
  - Volumen de salida: `yocto-output-machine:/home/yoctouser/yocto_output`

2.1 **Iniciar el Contenedor Docker**:

Tenemos el `docker-copmpose-template.yaml` en el directorio del repositorio (está como un submódulo de git)

Lo copiamos en el directo base como `docker-compose.yaml` y lo personalizamos

Lo lanzamos con: `docker-compose up -d`

2.2 **Acceder al contenedor**:

Hay tres opciones. Las dos primeras permiten usar Toaster con logs en vivo; la tercera no.

**Opción A — SSH directo** (recomendada para builds con Toaster):
```bash
ssh -p 2222 pocoyoctouser@localhost
```

**Opción B — Dev Container en VS Code**:

Instalar la extensión [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) y hacer clic en el icono `><` (esquina inferior izquierda de VS Code) → *Attach to Running Container* → seleccionar `pocoyocto-[machine]`.

Esto abre un VS Code completo dentro del contenedor con terminal integrada. La terminal abierta en VS Code es equivalente al SSH: Toaster intercepta los `bitbake` lanzados desde ella.

**Opción C — docker exec** (solo para comandos puntuales, sin Toaster):
```bash
docker exec -it pocoyocto-[machine] bash
```

2.3 **Inicializar el entorno de construcción de Yocto**:
    *   Navega al directorio poky (ya está en clonado en la imagen Docker)
    *   Ejecuta `source oe-init-build-env`
    *   Esto creará un directorio `build` en el que se realizará la construcción de la imagen.

2.4 **Chequeear layers**:
    *   Ejecuta `yocto-check-layer-wrapper` para verificar que todos los layers estén correctamente configurados.

2.5 **Arrancar Toaster**:
```bash
source toaster start webport=0.0.0.0:8000
```
Toaster queda escuchando en `http://localhost:8000`. **Crítico**: el `bitbake` debe lanzarse desde ese mismo shell.

### Fase 3: Construcción de Imagen

**Objetivo**: Generar una imagen del sistema operativo que incluya los paquetes de prueba.

**Pasos**:

1.  **Configurar la Build**:
    *   Copiar el fichero /home/yoctouser/yocto_projects/poky/meta-poky/conf/local.conf.sample a build/conf/local.conf
    *   Edita el fichero `conf/local.conf` de tu directorio de build.
    *   Asegúrate de que la variable `TMPDIR` esté configurada correctamente para evitar problemas de permisos y distinción de may y min de MacOS:
        ```
        TMPDIR = "${HOME}/tmp"
        ```

2.  **Lanzar la Construcción (Build)**:
    *   Desde el directorio de build, ejecuta el comando `bitbake` para construir tu imagen deseada. Se recomienda empezar con una imagen base como `core-image-minimal` o `core-image-base`.
        ```
        bitbake core-image-minimal
        ```
    *   Este proceso puede tardar un tiempo considerable dependiendo de los recursos de tu máquina.

---
### Fase 4: Prueba en Emulador (QEMU)

**Objetivo**: Verificar que la imagen construida arranca y funciona correctamente sin necesidad de hardware físico.

> ⚠️ Esta fase aplica únicamente a imágenes construidas para máquinas QEMU (`qemux86-64`, `qemuarm64`, `qemuarm`, etc.). Para hardware real como `raspberrypi4-64`, hay que grabar la imagen en SD y verificar en el equipo.

#### Máquinas QEMU disponibles en Poky

| Máquina | Arquitectura |
|---------|-------------|
| `qemux86-64` | x86 de 64 bits |
| `qemuarm64` | ARM 64 bits (AArch64) |
| `qemuarm` | ARM 32 bits |
| `qemuriscv64` | RISC-V 64 bits |

Para usar una de estas, configurar en `local.conf`:
```
MACHINE = "qemux86-64"
```

#### Lanzar QEMU desde dentro del contenedor

Una vez terminado el build, desde el mismo entorno de Yocto:

```bash
# Modo sin pantalla (serie por terminal) — recomendado en Docker
runqemu qemux86-64 core-image-minimal nographic slirp

# Para salir: Ctrl+A, luego X
```

La opción `nographic` evita que QEMU intente abrir una ventana gráfica (que no funciona dentro de Docker en macOS). `slirp` configura la red sin necesidad de permisos de root.

#### Con acceso SSH al emulador

Con `slirp`, QEMU redirige el puerto 22 del guest al 2222 del host del contenedor. Para conectarse por SSH:

```bash
# Desde otra terminal en el host macOS
ssh -p 2222 admin@localhost
```

> Si la imagen tiene usuario `admin` y contraseña `pinux` (como en este repo), esos son los datos a usar.

#### Logs y salida del emulador

```bash
# Ver la consola serie en vivo (si ya está corriendo con nographic)
# La salida aparece directamente en la terminal donde lanzaste runqemu

# Para logs del kernel al arranque, buscar en la salida líneas como:
# [    0.000000] Booting Linux on...
```

#### Detener el emulador

```bash
# Dentro de la sesión serie: Ctrl+A, luego X
# O desde otra terminal:
pkill -f qemu-system
```
