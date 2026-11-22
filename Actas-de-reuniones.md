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

## Acta 03 - 09/11/2026

---

## Acta 04 - 16/11/2026

---

## Acta 05 - 22/11/2026 (Guía de casos de uso, avance y reparto CU04–CU21)
**Asistentes:** Todo el equipo.

### Orden del día:
1. Presentación de la guía paso a paso para facilitar el desarrollo de los casos de uso al equipo.
2. Revisión de las mejoras realizadas en CU00 y CU01, cierre de CU02 y estado de CU03.
3. Reparto de los casos de uso restantes (del CU04 al CU21) entre las 6 integrantes del equipo.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se adopta como protocolo oficial la *Guía Completa Paso a Paso para Resolver un Caso de Uso (ISO2)* realizada por Ana para estandarizar el flujo de trabajo en todo el equipo (ramas `feature/`, diseño humano de contratos, mocks en memoria según D-006, uso controlado de Copilot según D-005, tabla de pruebas para la Wiki, tests en JUnit 6 y actualización de `DECISIONS.md`).
- Se acuerda repartir de forma equitativa los 18 casos de uso pendientes (del CU04 al CU21) entre las 6 integrantes del equipo (3 casos de uso por persona) para avanzar en paralelo manteniendo la trazabilidad en el tablero Kanban y los Pull Requests hacia `develop`.

### Compromisos y tareas (Issues asociados):
- Validación de las mejoras aplicadas en **CU00** (`#7`) y **CU01** (`#8`), así como la implementación y pruebas de **CU02** (`#9`).
- Finalización del desarrollo, pruebas unitarias y Pull Request de **CU03** (`#10`).
- Asignación y desarrollo en paralelo de los casos de uso **CU04 al CU21** (Issues `#11` en adelante) entre las 6 integrantes siguiendo la guía del proyecto.