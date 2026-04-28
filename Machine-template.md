# Plantilla de Configuración para [nombre_del_sistema]

## Introducción

Este documento contiene los pasos esquemáticos para configurar, construir y desplegar una imagen de Yocto para el
sistema **[nombre_del_sistema]**. Está diseñado para ser interpretado por una IA.

---

### Fase 1: Creación de Rama

El propósito es aislar la configuración de la nueva máquina.

- **rama_base**: `[tag init en main | bsp/nombre_maquina-version]`
- **nueva_rama**: `bsp/[nombre_maquina]-[nueva_version]`
- **comando**: `git checkout -b [nueva_rama] [rama_base]`

---

### Fase 2: Lanzamiento del Entorno

Asegura que el entorno de construcción esté operativo.

1. **Configurar e Iniciar Contenedor**:
  
- Copiar `docker-compose-template.yml` al directorio principal como `docker-compose.yaml`
  
- Personalizarlo

  - **nombre_contenedor**: `pocoyocto-[machine]`
  - **volumenes**:
      - Volumen de build: `build-[machine]:/home/pocoyoctouser/build`
      - Volumen de output: `output-[machine]:/home/pocoyoctouser/output`
      - Bind-mounts: `./metas:/home/pocoyoctouser/build/metas` y `./metas-propias:/home/pocoyoctouser/build/metas-propias`
      - Al final del archivo actualizar los nombres bajo `volumes:` (reemplazar `[machine]`)
  - **comando**: `docker compose up -d`

2. **Acceder al Contenedor**:
    - **Opción A (recomendada, necesaria para Toaster)** — SSH directo desde el host:
      ```bash
      ssh -p 22 pocoyoctouser@localhost
      ```

    - **Opción B** - Plugin **Dev Containers** de VSCode (requiere configuración previa del plugin para conectar al contenedor por SSH).
    
    - **Opción C** — shell directo (sin Toaster):
      ```bash
      docker exec -it pocoyocto-[nombre_contenedor] bash
      ```

3. **Inicializar Entorno Yocto**:
    - **directorio_poky**: `/home/pocoyoctouser/poky`
    - **comando**: `source /home/pocoyoctouser/poky/oe-init-build-env /home/pocoyoctouser/build`
    - **directorio_build_resultante**: `/home/pocoyoctouser/build`

4. **Iniciar Toaster** (desde el mismo shell SSH, antes del primer `bitbake`):
    ```bash
    source toaster start webport=0.0.0.0:8000
    ```
    - Toaster queda escuchando en `http://localhost:8000`.
    - **Crítico**: el `bitbake` debe lanzarse desde **ese mismo shell**. Si lo lanzás desde otro terminal o con `docker exec`, Toaster no lo intercepta y no aparecen logs en vivo.

---

### Fase 3: Configuración de Capas (`bblayers.conf`)

Define qué capas (layers) se usarán para la construcción.

- **archivo**: `conf/bblayers.conf`
- **capas_requeridas**:
    - `/home/pocoyoctouser/poky/meta`
    - `/home/pocoyoctouser/poky/meta-poky`
    - `/home/pocoyoctouser/poky/meta-yocto-bsp`
    - `/home/pocoyoctouser/build/metas/[capa-extra]`
    - `/home/pocoyoctouser/build/metas-propias/[meta-propia]`

---

### Fase 4: Configuración de la Imagen (`local.conf`)

Define la máquina, distribución y características de la imagen.

- **archivo**: `conf/local.conf`
- **configuracion**:
    - `MACHINE`: `"[nombre_maquina]"` (ej: "raspberrypi4-64")
    - `DISTRO`: `"[nombre_distro]"` (ej: "poky")
    - `IMAGE_FEATURES`: `"[feature1 feature2]"` (ej: "ssh-server-dropbear")
    - `IMAGE_INSTALL:append`: ` " [paquete1 paquete2]"`
    - `INHERIT +=`: `"[rm_work]"`

---

### Fase 5: Construcción de la Imagen

Genera el artefacto final (.sdimg).

> Asegurate de haber ejecutado los pasos 3 y 4 de la Fase 2 (entorno + Toaster) en el mismo shell antes de continuar.

- **imagen_objetivo**: `[core-image-minimal]`
- **comando**: `bitbake [imagen_objetivo]`

Con Toaster activo, podés seguir el progreso del build en tiempo real desde `http://localhost:8000`.
Si solo querés ver el log directo sin Toaster:
```bash
docker logs -f [nombre_contenedor]
```

---

#### Si es Hardware:

1. **Copiar imagen al host**:
    - **imagen_origen**: `/home/pocoyoctouser/build/tmp/deploy/images/<MACHINE>/`
    - **destino_host**: `./out/`
    - **comando**: `docker cp pocoyocto-[machine]:/home/pocoyoctouser/build/tmp/deploy/images/<MACHINE>/imagen.wic ./out/`
2. **Grabar en tarjeta SD**:
    - **dispositivo**: `[/dev/rdiskX]`
    - **imagen**: `[nombre_de_la_imagen]`
    - **comando**: `sudo dd if=[imagen] of=[dispositivo] bs=4m conv=sync`

---

### Fase 7: Documentación y Verificación

Reporte de los resultados y pruebas. Crear un archivo Biacora.md con:

- **Checklist de Verificación Manual**:
    - `[ ]` Login exitoso.
    - `[ ]` `dmesg` sin errores críticos.
    - `[ ]` `df -h` muestra sistema de ficheros correcto.
    - `[ ]` `ping [ip_externa]` funciona.
- **Resultados de Pruebas Automatizadas (si aplica)**:
    - **comando**: `ptest-runner`
    - **fallos**: `[lista_de_tests_fallidos]`
- **Incidencias**:
    - `[ID_incidencia]`: [Descripción breve del problema].

---