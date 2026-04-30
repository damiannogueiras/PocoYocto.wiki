# Agentes de IA en PocoYocto

Este repositorio incluye agentes de Copilot personalizados para automatizar tareas repetitivas del flujo de trabajo con Yocto. Los agentes viven en `.github/agents/` y se invocan desde el chat de GitHub Copilot en VS Code.

---

## Agente: Nueva Máquina Yocto

**Archivo**: `.github/agents/nueva-maquina.agent.md`

### Qué hace

Automatiza el arranque de soporte para una nueva máquina o BSP. En una sola sesión de chat:

1. Recopila los datos necesarios (nombre de máquina, versión, distro, imagen objetivo, capas extra)
2. Crea la rama `bsp/[maquina]-[version]` desde el punto de origen correcto
3. Genera el `README-machine.md` en la raíz de la rama, con todos los pasos de configuración y construcción ya completados
4. Genera el `docker-compose.yaml` personalizado para esa máquina, listo para `docker-compose up -d`
5. Hace el commit inicial con ambos archivos

### Cómo invocarlo

Abrí el chat de Copilot en VS Code y seleccioná el agente **Nueva Máquina Yocto** en el selector de agentes.

**Con `@` y todos los datos:**

*@Nueva Máquina Yocto raspberrypi4-64, versión v1, imagen core-image-minimal, sin entorno gráfico, SSH only, usuario admin contraseña pinux*

**Con `@` y solo el nombre de máquina:**

*@Nueva Máquina Yocto raspberrypi4-64*

**Sin datos (el agente pregunta lo que necesita):**

*@Nueva Máquina Yocto*

O directamente desde el chat sin `@`, seleccionando el agente en el selector antes de enviar.

### Datos que puede pedir

| Dato | Descripción | Default |
|------|-------------|---------|
| **Nombre de máquina** | Variable `MACHINE` de Yocto | — (obligatorio) |
| **Versión** | Sufijo de la rama | `v1` |
| **Rama base** | Desde dónde bifurcar | tag `init` (o `main` si no existe) |
| **Distribución** | Variable `DISTRO` de Yocto | `poky` |
| **Imagen objetivo** | Target de `bitbake` | `core-image-minimal` |
| **Capas extra** | Metas adicionales requeridas | ninguna |

### Qué archivos genera

- **`README-machine.md`** en la raíz de la nueva rama: contiene todas las fases de configuración (bblayers.conf, local.conf, bitbake) con los valores reales de la máquina ya reemplazados. Es el documento de referencia de esa BSP y está pensado para ser ejecutado por IA en el futuro.

- **`docker-compose.yaml`** en la raíz de la nueva rama: derivado de `PocoYocto-env/docker-compose-template.yml`, con los nombres de contenedor y volúmenes específicos de la máquina (`pocoyocto-[maquina]`, `build-[maquina]`, `output-[maquina]`). El `context` del bloque `build:` ya está ajustado a `./PocoYocto-env` para que funcione correctamente desde la raíz del repo.

- **`Plan.md`** en la raíz de la nueva rama: checklist de progreso con las tareas del proceso completo (rama, archivos, contenedor, bitbake, grabado, verificación SSH). Se actualiza a mano o con IA a medida que avanza el trabajo.

### Lo que NO hace el agente

- No ejecuta `bitbake` ni ningún comando que requiera el contenedor corriendo
- No toca `main` ni ninguna otra rama
- No inventa valores: si no los tiene, deja los placeholders de la plantilla intactos

### Próximo paso después del agente

Con la rama y los archivos creados, el flujo continúa manualmente:

```bash
docker-compose up -d
docker exec -it pocoyocto-[maquina] bash
```

Y seguir las fases del `README-machine.md` generado.

### Toaster: seguimiento del build

Toaster es la interfaz web de Yocto para monitorear builds. Corre en **http://localhost:8000** dentro del contenedor.

#### ⚠️ Importante: modo observación vs. modo managed

Toaster tiene dos modos de operación:

| Modo | Cómo se usa | Qué muestra |
|------|-------------|-------------|
| **Observación** | `bitbake` lanzado desde terminal con Toaster activo | El build aparece automáticamente en "All builds" |
| **Managed** | Build lanzado desde la UI de Toaster | Control total desde la web |

**Si lanzaste `bitbake` por terminal** (como hace el flujo estándar de este repo), Toaster actúa en modo observación. Para que el build aparezca en Toaster hay que asegurarse de que las variables de entorno estén correctamente seteadas en la misma sesión donde corre bitbake:

```bash
# Dentro del contenedor
cd /home/pocoyoctouser/poky
source oe-init-build-env ../build  # esto setea BUILDDIR
export TOASTER_DIR=/home/pocoyoctouser/build/toaster_logs
source toaster start webport=0.0.0.0:8000 "$TOASTER_DIR"
bitbake core-image-minimal
```

Si bitbake se lanzó desde un `docker exec` separado (sin `source oe-init-build-env`), **Toaster no va a mostrar ese build**. En ese caso usá los logs directamente:

#### Ver progreso en tiempo real por log

```bash
# Progreso: tarea N de M
docker exec pocoyocto-[maquina] grep "Running task" /home/pocoyoctouser/output/bitbake.log | tail -1

# Log completo en vivo
docker exec pocoyocto-[maquina] tail -f /home/pocoyoctouser/output/bitbake.log

# Solo errores
docker exec pocoyocto-[maquina] grep "ERROR" /home/pocoyoctouser/output/bitbake.log
```

#### No crear proyectos manuales en Toaster cuando hay un build en curso

Los proyectos creados desde la UI de Toaster son para el modo managed. Si hay un build corriendo por terminal, ignoralos — no se conectan al build en curso y solo generan confusión.

---

---

## Agente: Nueva Máquina i.MX

**Archivo**: `.github/agents/nueva-imx.agent.md`

### Qué hace

Variante especializada del agente **Nueva Máquina Yocto** enfocada exclusivamente en targets i.MX de NXP. Usa `Wiki/Readme-machine-template-imx.md` como plantilla base en lugar de la genérica, lo que garantiza que el `README-machine.md` generado incluya los pasos específicos del BSP NXP: `repo init`, `repo sync`, `imx-setup-release.sh` con `EULA=1`, y la configuración de `fsl-imx-wayland`.

### Cómo invocarlo

```
@nueva-imx imx95-15x15-lpddr4x-evk
@nueva-imx imx8mmevk
@nueva-imx   ← el agente pregunta lo que necesita
```

### Diferencias respecto a Nueva Máquina Yocto

| Aspecto | Nueva Máquina Yocto | Nueva Máquina i.MX |
|---|---|---|
| Plantilla README | `Wiki/Machine-template.md` | `Wiki/Readme-machine-template-imx.md` |
| BSP setup | genérico | `repo init` + `imx-setup-release.sh` |
| EULA | no aplica | `EULA=1` obligatorio |
| Distro default | `poky` | `fsl-imx-wayland` |

---

## Agente: Seguir README-machine

**Archivo**: `.github/agents/seguir-readme-machine.agent.md`

### Qué hace

Ejecuta y verifica los pasos del `README-machine.md` activo, documentando cada incidencia en `Bitacora.md`. Es el agente que "hace el trabajo sucio": levanta el contenedor, corre los comandos, detecta errores y deja trazabilidad.

### Cómo invocarlo

```
@seguir-readme-machine    ← ejecuta desde el primer paso pendiente
@seguir-readme-machine Fase 3 — configurar bblayers.conf
@seguir-readme-machine verificar que el contenedor está corriendo
```

### Lo que documenta en `Bitacora.md`

- Fecha y hora de cada intervención
- Paso del README que ejecutó
- Resultado (OK / falla / parcialmente completado)
- Observaciones y próximos pasos

### Lo que NO hace

- No cambia la lógica de los pasos del README (solo corrige errores evidentes)
- No lanza `bitbake` por cuenta propia sin que el README lo indique

---

## Agente: Tester

**Archivo**: `.github/agents/tester.agent.md`

### Qué hace

Una vez compilada la imagen, ejecuta las pruebas definidas en `Wiki/Pruebas.md`: simulaciones dry-run, verificación de fetch, emulación con QEMU, compilación de recetas individuales y debugging de logs. Genera un informe completo en `Tester.md` en la raíz del repositorio.

### Cómo invocarlo

```
@tester core-image-minimal
@tester hello-pocoyocto   ← prueba solo esa receta
@tester                   ← el agente pregunta qué probar
```

### Informe que genera (`Tester.md`)

- Qué pruebas se realizaron (comandos exactos usados)
- Resultados obtenidos
- Problemas o bloqueos encontrados
- Sugerencias para resolverlos

---

## Agente: Creador C++

**Archivo**: `.github/agents/creador-cpp.agent.md`

### Qué hace

Genera el scaffold completo de una aplicación C++ lista para Yocto: receta `.bb`, `CMakeLists.txt`, código fuente `main.cpp` y `LICENSE`. Todo dentro de `metas-propias/meta-template/recipes-support/`. Soporta tanto utilidades de línea de comandos como daemons con servicio systemd.

### Cómo invocarlo

```
@Creador C++ mi-gpio-daemon, un daemon que lee un pin GPIO cada segundo
@Creador C++ hello-imx, utilidad que imprime info del SoC
@Creador C++   ← el agente pregunta nombre, descripción y tipo
```

### Archivos que genera

```
metas-propias/meta-template/recipes-support/<nombre>/
├── <nombre>_<version>.bb       # Receta Yocto con inherit cmake [systemd]
└── files/
    ├── CMakeLists.txt
    ├── src/main.cpp
    ├── <nombre>.service         # Solo si es daemon
    └── LICENSE                  # MIT
```

### Lo que NO hace

- No toca capas de terceros (`metas/`, `meta-openembedded/`)
- No usa URLs externas en `SRC_URI` (siempre `file://`)
- No compila el proyecto completo — solo valida la receta con `bitbake -e`

### Compilar la receta después de crearla

```bash
docker exec -u pocoyoctouser pocoyocto-imx95 bash -c \
  "source /home/pocoyoctouser/imx-yocto-bsp/build/oe-init-build-env > /dev/null 2>&1 && \
   bitbake <nombre>"
```

---

## Ver también

- [Paso a paso](Paso-a-paso) — flujo general del proyecto
- [Plantilla de máquina](Machine-template) — plantilla base que usa el agente
- [Entorno de desarrollo](Entorno-de-desarrollo) — configuración del entorno Docker
