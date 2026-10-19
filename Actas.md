# Actas de reuniones

## Acta 01 - 05/10/2026 (Arranque del proyecto - Iteración 0)
**Asistentes:** Todo el equipo del grupo 3C1.03.

### Orden del día:
1. Creación del repositorio, configuración de Git Flow y protección de ramas (`main` y `develop`).
2. Configuración de la Wiki, plantilla de Issues y tablero Kanban.
3. Identificación inicial de Requisitos Funcionales (RF), casos de uso y priorización (Fase de Inicio).

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
* Se establece la estructura base del repositorio siguiendo Git Flow con `develop` como rama por defecto y reglas de protección activas (PR + 1 aprobación).
* Se estructura la documentación en las 7 páginas reglamentarias de la Wiki y se incorpora la plantilla de issue «Caso de uso».
* Se acuerda el inicio del inventario de Requisitos Funcionales y el diseño en borrador de los diagramas de casos de uso separados en aplicación cliente y servidor.

### Compromisos y tareas (Issues asociados):
* Ejecución y cierre de las tareas de configuración y planificación inicial de la Iteración 0 (ver Issue de la It0 en el tablero del proyecto).



## Acta 02 - 19/10/2026 (Definición de Requisitos y Planificación - Iteración 0)
**Asistentes:** Todo el equipo

### Orden del día:
1. Cierre de la lista definitiva de Requisitos Funcionales.
2. Elaboración de los diagramas UML de Casos de Uso.


### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se redactan los requisitos funcionales y se mapean 1:1 con los Casos de Uso (1 requisito será 1 caso de uso). 
- Se establece la separación de la arquitectura mediante dos diagramas de Casos de Uso, uno para la parte del Cliente y otro para la del Servidor.
- Se acuerda el uso de GitHub Copilot (VS Code) para la implementación, pensando en que el esfuerzo del equipo se centrará en el diseño de contratos e interfaces y en la auditoría de código durante los Pull Requests.

### Compromisos y tareas (Issues asociados):
- Subir la tabla de requisitos funcionales y los dos diagramas a la página de *Requisitos y casos de uso* de la Wiki.
- Subir la tabla de priorización de fases a la página de *Planificación* de la Wiki y dar por cerrada la Iteración 0.

**Acta 03 - 19/10/2026 (Configuración de Maven e Integración Continua - Práctica S.02)**

**Asistentes:** Todo el equipo del grupo 3C1.03.

**Orden del día:**

1. Creación de la estructura base del proyecto con Apache Maven.
2. Configuración de la integración continua (CI) mediante GitHub Actions.
3. Resolución de incidencias de entorno local relativas a las versiones del JDK.

**Decisiones tomadas (enlazadas a DECISIONS.md):**

* Se establece una arquitectura Maven multimódulo (Decisión D-002) con un `pom.xml` padre (`radiodiagnostico`) que centraliza la herencia de dependencias, y dos módulos independientes (`servidor` y `cliente`).
* Se fuerza el uso estricto de Java 21 (`maven.compiler.release`) en las propiedades del POM padre y en los *runners* de GitHub Actions para unificar el entorno de construcción de todo el equipo.
* Se aprueba la automatización de la integración continua desplegando el *workflow* `maven.yml`, requiriendo que la construcción y los tests (`mvn -B verify`) pasen en verde antes de aprobar cualquier Pull Request hacia `main` o `develop`.

**Compromisos y tareas (Issues asociados):**

* Ejecución y resolución del Issue #12 ("Estructura Maven del proyecto") trabajando bajo la rama `feature/estructura-maven`.
* Actualización del archivo `.gitignore` para excluir las carpetas compiladas `target/`.
* Incorporar la decisión D-002 al archivo `DECISIONS.md`, abrir el Pull Request hacia `develop` con cierre automático del Issue (`Closes #12`), y realizar el *Merge* tras la aprobación por pares y validación del servidor de CI.