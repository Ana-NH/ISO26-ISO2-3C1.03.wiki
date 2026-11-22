## Acta 01 - 05/10/2026 (Arranque del proyecto - Iteración 0)
**Asistentes:** Todo el equipo.

### Orden del día:
1. Creación del repositorio, configuración de Git Flow y protección de ramas (main y develop).
2. Configuración de la Wiki, plantilla de Issues y tablero.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se establece la estructura base del repositorio siguiendo Git Flow con develop como rama por defecto y con las reglas de protección activas (Pull Request y una aprobación).
- Para estructurar, la documentación se va a ir creando en las 7 páginas de la Wiki.
- Se incorpora la plantilla de issue llamada Caso de uso que vamos a usar para el resto de issues.


### Compromisos y tareas (Issues asociados):
- Ejecución y cierre de las tareas de configuración y planificación inicial de la Iteración 0 (ver Issue de la It0 en el tablero del proyecto).

---

## Acta 02 - 19/10/2026 (Definición de Requisitos y Planificación - Iteración 0)
**Asistentes:** Todo el equipo.

### Orden del día:
1. Cierre de la lista definitiva de Requisitos Funcionales.
2. Elaboración de los diagramas UML de Casos de Uso.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se redactan los RF y se mapean 1:1 con los Casos de Uso (1 requisito es 1 caso de uso). 
- Se establece la separación de la arquitectura mediante dos diagramas de Casos de Uso, uno para la parte del Cliente y otro para la del Servidor.
- Se decide que vamos a hacer uso de GitHub Copilot (VS Code) para la implementación técnica, el equipo se centrará en el diseño de contratos e interfaces y también en la comprobación del código durante los Pull Requests.

### Compromisos y tareas (Issues asociados):
- Subir la tabla con los requisitos funcionales y los dos diagramas a la página de *Requisitos y casos de uso* de la Wiki.
- Subir la tabla de priorización de fases a la página de *Planificación*.

---

## Acta 03 - 09/11/2026 (Auditoría técnica del servidor, refactorización y preparación de pruebas CU00 y CU01)
**Asistentes:** Todo el equipo.

### Orden del día:
1. Revisión técnica del módulo `servidor` y auditoría de las clases y contratos existentes (`AutenticacionSSO.java`, `Cita.java` y `GestionCitasPaciente.java`).
2. Identificación de carencias estructurales en el dominio, validaciones y documentación Javadoc.
3. Planificación de la refactorización estructural y preparación del entorno de pruebas unitarias con JUnit antes de avanzar a los siguientes casos de uso.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se acuerda priorizar la refactorización estructural del módulo `servidor` antes de continuar con nuevos casos de uso, incorporando tipos seguros (`LocalDateTime` para la gestión de fechas y el enumerado `EstadoCita` para los estados de las citas), validaciones de entrada más estrictas y documentación Javadoc detallada en las interfaces para guiar la implementación asistida por IA (en línea con **D-004** y **D-005**).
- Se consolida el uso de implementaciones *mock* en memoria bajo la arquitectura definida en **D-006**, asegurando la separación respecto al código de dominio y la trazabilidad del proyecto.
- Se establece la preparación del entorno de pruebas y el diseño sistemático de tests unitarios en JUnit para verificar los contratos y garantizar la calidad del código antes de integrar cambios en `develop`.

### Compromisos y tareas (Issues asociados):
- Revisión, refinación y consolidación del contrato y *mock* del **CU00** (`#7` — `AutenticacionSSO.java` y su implementación *mock*).
- Actualización de contratos y refactorización de `Cita.java` y `GestionCitasPaciente.java` incorporando `LocalDateTime`, `EstadoCita`, validaciones de negocio y Javadoc completo para el **CU01** (`#8`).
- Consolidación de la implementación *mock* y puesta en marcha del proceso guiado de diseño y preparación de pruebas unitarias JUnit para el **CU01** (`#8`).

---

## Acta 04 - 16/11/2026

---

## Acta 05 - 22/11/2026 (Guía de casos de uso, avance y reparto CU04–CU21)
**Asistentes:** Todo el equipo.

### Orden del día:
1. Presentación de la guía paso a paso para facilitar el desarrollo de los casos de uso al equipo.
2. Revisión de las mejoras realizadas en CU00 y CU01, cierre de CU02 y estado de CU03.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se adopta como protocolo oficial la *Guía Completa Paso a Paso para Resolver un Caso de Uso (ISO2)* realizada por Ana para estandarizar el flujo de trabajo en todo el equipo (ramas `feature/`, diseño humano de contratos, mocks en memoria según D-006, uso controlado de Copilot según D-005, tabla de pruebas para la Wiki, tests en JUnit 6 y actualización de `DECISIONS.md`).

### Compromisos y tareas (Issues asociados):
- Validación de las mejoras aplicadas en **CU00** (`#7`) y **CU01** (`#8`), así como la implementación y pruebas de **CU02** (`#9`).
- Finalización del desarrollo, pruebas unitarias y Pull Request de **CU03** (`#10`).

---

## Acta 06 - 23/11/2026 (Reparto CU04–CU21 y mejoras en la wiki)
**Asistentes:** Todo el equipo.

### Orden del día:
1. Reparto de los casos de uso restantes (del CU04 al CU21) entre las 6 integrantes del equipo.
2. Revisión y actualización del apartado de pruebas de la wiki.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se acuerda repartir de forma equitativa los 18 casos de uso pendientes (del CU04 al CU21) entre las 6 integrantes del equipo (3 casos de uso por persona) para avanzar en paralelo manteniendo la trazabilidad en el tablero Kanban y los Pull Requests hacia `develop`.

### Compromisos y tareas (Issues asociados):
- Asignación y desarrollo en paralelo de los casos de uso **CU04 al CU21** (Issues `#11` en adelante) entre las 6 integrantes siguiendo la guía del proyecto.