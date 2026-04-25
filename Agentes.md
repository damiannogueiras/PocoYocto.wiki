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

Abrí el chat de Copilot en VS Code, seleccioná el agente **Nueva Máquina Yocto** en el selector, y escribí el nombre de la máquina:

```
raspberrypi4-64
```

O simplemente invocalo sin argumentos y el agente te va a ir preguntando lo que necesita.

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

---

## Ver también

- [Paso a paso](Paso-a-paso) — flujo general del proyecto
- [Plantilla de máquina](Machine-template) — plantilla base que usa el agente
- [Entorno de desarrollo](Entorno-de-desarrollo) — configuración del entorno Docker
