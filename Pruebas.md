# Guía de Validación y Pruebas en Yocto Project (i.MX)

Este documento detalla las estrategias para verificar compilaciones, validar recetas y emular imágenes sin necesidad de hardware físico, optimizando el ciclo de desarrollo para plataformas i.MX.

---

## 1. Validación de Compilación (Sanity Checks)

Antes de realizar una compilación completa, es vital asegurar que el entorno y las recetas son correctos.

### 1.1 Simulación (Dry Run)

Permite verificar si BitBake puede resolver todas las dependencias y tareas sin ejecutar los compiladores.

```bash
bitbake -n <image-name>
```

### 1.2 Verificación de Descargas (Fetch Check)

Ideal para entornos con restricciones de red o para asegurar que todos los repositorios externos están disponibles.

```bash
bitbake <image-name> --runall=fetch
```

### 1.3 Análisis de Capas

Verifica la prioridad y la disponibilidad de las capas configuradas en `bblayers.conf`.

```bash
bitbake-layers show-layers
```

---

## 2. Emulación Funcional con QEMU

QEMU es la herramienta estándar para ejecutar imágenes Yocto en el host. Para validación de software que no dependa de drivers específicos de NXP (GPU/VPU), es la opción más rápida.

### 2.1 Configuración para Emulación ARM64

Para emular una arquitectura similar al i.MX95/i.MX8 sin hardware, cambiá temporalmente la `MACHINE` en `local.conf` o vía línea de comandos:

```bash
# Cambiar la máquina a una genérica de QEMU
MACHINE="qemuarma64" bitbake core-image-minimal
```

### 2.2 Ejecución del Emulador

Una vez compilada la imagen, lanzala con el script `runqemu`:

**Modo Gráfico** (si el host lo soporta):

```bash
runqemu qemuarma64
```

**Modo Consola** (No Graphic):

```bash
runqemu qemuarma64 nographic
```

> **Comandos útiles dentro de QEMU:**
> - `Ctrl+A` seguido de `X`: Salir de QEMU en modo nographic.
> - `root` (sin contraseña): Login por defecto en imágenes minimal.

---

## 3. Validación de Recetas Individuales

Si has creado una aplicación propia (en `meta-custom`), no necesitás compilar toda la imagen para validar tu código.

### 3.1 Ciclo de Desarrollo de una Receta

Limpiar compilaciones previas:

```bash
bitbake -c cleanall <my-recipe>
```

Compilar solo la receta:

```bash
bitbake <my-recipe>
```

Verificar el empaquetado (comprobá que los archivos están en las carpetas correctas dentro de `tmp/work`):

```bash
bitbake -c listtasks <my-recipe>  # Lista tareas disponibles
```

---

## 4. Depuración de Errores (Debugging)

Cuando una compilación falla, Yocto genera logs detallados.

### 4.1 Localización de Logs

Los archivos de error siempre siguen este patrón:

```
build/tmp/work/<arch>/<recipe>/<version>/temp/log.do_<task>
```

Ejemplo rápido:

```bash
cat tmp/work/armv8a-poky-linux/my-app/1.0/temp/log.do_compile
```

### 4.2 Uso del DevShell

Si una compilación falla y querés entrar al entorno exacto (con los mismos compiladores y variables) para arreglar el código manualmente:

```bash
bitbake -c devshell <my-recipe>
```

Esto abrirá una nueva terminal dentro del contexto de compilación de la receta.

---

## 5. Matriz de Decisión: ¿Cuándo usar qué?

| Objetivo | Método Recomendado | Requiere Hardware |
|---|---|:---:|
| Sintaxis de Receta | `bitbake <receta>` | No |
| Lógica de App (sin HW) | `runqemu qemuarma64` | No |
| Rendimiento Multimedia | `bitbake imx-image-full` | Sí (EVK) |
| Pruebas de Kernel/DTB | `bitbake virtual/kernel` | Sí (EVK) |
| Verificación de Red/SSH | `runqemu` | No |

---

## 6. Recomendaciones para el Agente de Código

Para automatizar las pruebas, el agente debe:

- Utilizar `bitbake-layers add-layer` para integrar nuevas funciones.
- Monitorear los códigos de salida (`Exit Code`) de BitBake.
- Extraer los artefactos de `tmp/deploy/images/` tras una compilación exitosa para archivarlos.
