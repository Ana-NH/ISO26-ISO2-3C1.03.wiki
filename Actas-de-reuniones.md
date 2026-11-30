## Acta 01 - 05/10/2026 (Arranque del proyecto - Iteración 0)
**Asistentes:** Todo el equipo del grupo 3C1.03.

### Orden del día:
1. Creación del repositorio, configuración de Git Flow y protección de ramas (`main` y `develop`).
2. Configuración de la Wiki, plantilla de Issues y tablero Kanban.
3. Identificación inicial de Requisitos Funcionales (RF), casos de uso y priorización (Fase de Inicio).

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se establece la estructura base del repositorio siguiendo Git Flow con `develop` como rama por defecto y reglas de protección activas (Pull Request + 1 aprobación).
- Se estructura la documentación en las 7 páginas reglamentarias de la Wiki y se incorpora la plantilla de issue «Caso de uso».
- Se acuerda el inicio del inventario de Requisitos Funcionales y el diseño en borrador de los diagramas de casos de uso separados en aplicación cliente y servidor.

### Compromisos y tareas (Issues asociados):
- Ejecución y cierre de las tareas de configuración y planificación inicial de la Iteración 0 (ver Issue de la It0 en el tablero del proyecto).

---

## Acta 02 - 19/10/2026 (Requisitos, Planificación, Estructura Maven e Integración Continua - Iteración 0)
**Asistentes:** Todo el equipo del grupo 3C1.03.

### Orden del día:
1. Cierre de la lista definitiva de Requisitos Funcionales y elaboración de los diagramas UML de Casos de Uso.
2. Creación de la estructura base del proyecto con Apache Maven.
3. Configuración de la integración continua (CI) mediante GitHub Actions y resolución de incidencias de entorno local relativas a las versiones del JDK.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se redactan los requisitos funcionales y se mapean 1:1 con los Casos de Uso (1 requisito será 1 caso de uso).
- Se establece la separación de la arquitectura mediante dos diagramas de Casos de Uso, uno para la parte del Cliente y otro para la del Servidor.
- Se acuerda el uso de GitHub Copilot en VS Code (**D-001**) para la implementación, centrando el esfuerzo del equipo en el diseño de contratos e interfaces y en la auditoría de código durante los Pull Requests.
- Se establece una arquitectura Maven multimódulo (**D-002**) con un `pom.xml` padre (`radiodiagnostico`) que centraliza la herencia de dependencias y dos módulos independientes (`servidor` y `cliente`).
- Se fuerza el uso estricto de Java 21 (`maven.compiler.release`) en las propiedades del POM padre y en los *runners* de GitHub Actions para unificar el entorno de construcción de todo el equipo.
- Se aprueba la automatización de la integración continua desplegando el *workflow* `maven.yml`, requiriendo que la construcción y los tests (`mvn -B verify`) pasen en verde antes de aprobar cualquier Pull Request hacia `main` o `develop`.

### Compromisos y tareas (Issues asociados):
- Subir la tabla de requisitos funcionales y los dos diagramas a la página de *Requisitos y casos de uso* de la Wiki.
- Subir la tabla de priorización de fases a la página de *Planificación* de la Wiki y dar por cerrada la Iteración 0.
- Ejecución y resolución del Issue `#5` ("Estructura Maven del proyecto") trabajando bajo la rama `feature/estructura-maven`.
- Actualización del archivo `.gitignore` para excluir las carpetas compiladas `target/`.
- Incorporar la decisión **D-002** al archivo `DECISIONS.md`, abrir el Pull Request hacia `develop` con cierre automático del Issue (`Closes #5`) y realizar el *merge* tras la aprobación por pares y la validación del servidor de CI.

---

## Acta 03 - 26/10/2026 (Despliegue de Planes de Gestión y Traslado de Casos de Uso a Issues - Iteración 0)
**Asistentes:** Todo el equipo del grupo 3C1.03.

### Orden del día:
1. Traslado operativo de la planificación y casos de uso al tablero Kanban y creación de los *Issues* en GitHub.
2. Definición y publicación en la Wiki del Plan de Gestión de la Configuración.
3. Definición y publicación en la Wiki del Plan de Gestión de la Calidad (ISO 25010).

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se formaliza la creación de los *Issues* individuales para cada Caso de Uso en el tablero de GitHub Projects, estructurados con la plantilla oficial y asignados a sus respectivos responsables.
- Se aprueba el **Plan de Gestión de la Configuración**, ratificando las reglas de la estrategia Git Flow (`main`, `develop`, `feature/`), la prohibición de auto-aprobación en Pull Requests y el esquema de versionado semántico (*Semantic Versioning*) para los módulos Maven (`padre`, `servidor`, `cliente`).
- Se aprueba el **Plan de Gestión de la Calidad**, seleccionando las características clave de la norma ISO 25010 adaptadas al sistema médico del SESCAM (Seguridad, Interoperabilidad, Adecuación Funcional y Fiabilidad) y estableciendo el uso de herramientas de verificación (JUnit, JaCoCo, análisis estático).

### Compromisos y tareas (Issues asociados):
- Vincular cada *Issue* de Caso de Uso en GitHub con su correspondiente acta de la Wiki para garantizar trazabilidad completa.
- Modificar y subir la nueva planificación según la calidad del software.

---

## Acta 04 - 09/11/2026 (Auditoría técnica del servidor, refactorización y gestión de pruebas)
**Asistentes:** Todo el equipo del grupo 3C1.03.

### Orden del día:
1. Revisión técnica del módulo `servidor` y auditoría de las clases y contratos existentes (`AutenticacionSSO.java`, `Cita.java` y `GestionCitasPaciente.java`).
2. Planificación de la refactorización estructural del dominio, validaciones y documentación Javadoc.
3. Definición de la estrategia de diseño y ejecución de pruebas unitarias con JUnit 6, Maven y GitHub Copilot.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se acuerda priorizar la refactorización estructural del módulo `servidor` antes de continuar con nuevos casos de uso, incorporando tipos seguros (`LocalDateTime` para la gestión de fechas y el enumerado `EstadoCita` para los estados de las citas), validaciones de entrada más estrictas y documentación Javadoc detallada en las interfaces para guiar la implementación asistida por IA (**D-004** y **D-005**).
- Se consolida el uso de implementaciones *mock* en memoria bajo la arquitectura definida en **D-006**, asegurando la separación respecto al código de dominio y la trazabilidad del proyecto.
- Se establece el uso de JUnit 6 para desarrollar las pruebas unitarias en `src/test/java`, diseñando los casos mediante técnicas como clases de equivalencia, valores límite y conjetura de errores.
- Se ratifica la verificación obligatoria mediante compilación, ejecución de tests e integración continua antes de integrar cualquier cambio en `develop`.

### Compromisos y tareas (Issues asociados):
- Revisión, refinación y consolidación del contrato y *mock* del **CU00** (`#7` — `AutenticacionSSO.java` y su implementación *mock*).
- Actualización de contratos y refactorización de `Cita.java` y `GestionCitasPaciente.java` incorporando `LocalDateTime`, `EstadoCita`, validaciones de negocio y Javadoc completo para el **CU01** (`#8`).
- Desarrollo y ejecución de las pruebas unitarias JUnit 6 para los casos de uso asignados, corrigiendo los errores detectados antes de abrir los Pull Requests hacia `develop`.
- Preparar la incorporación de informes de pruebas y cobertura para documentar los resultados en la Wiki del proyecto.

---

## Acta 05 - 16/11/2026 (Automatización de informes de pruebas y cobertura)
**Asistentes:** Todo el equipo del grupo 3C1.03.

### Orden del día:
1. Configuración de plugins en el `pom.xml` padre para la generación automática de informes de pruebas y cobertura.
2. Integración de Surefire, JaCoCo y Maven Site para generar un sitio conjunto de los módulos `servidor` y `cliente`.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se centraliza la configuración de informes en el `pom.xml` padre (**D-002**) incorporando `maven-surefire-plugin`, `maven-site-plugin` y `jacoco-maven-plugin` (`prepare-agent`, `report`, `check`), así como la sección `reporting`.
- Se establece un umbral mínimo del 75 % de cobertura de líneas en JaCoCo con `haltOnFailure` desactivado (`false`) durante el desarrollo iterativo para no bloquear la construcción mientras se completan los casos de uso.

### Compromisos y tareas (Issues asociados):
- Implementación de la configuración de informes en la rama `feature/informes-pruebas`, validación con `mvn clean install site site:stage` e integración en `develop` mediante Pull Request aprobado y CI en verde.
- Documentación de la configuración y primeros resultados en la página *Informes de pruebas* de la Wiki.

---

## Acta 06 - 22/11/2026 (Guía de casos de uso y avance de CU00–CU03)
**Asistentes:** Todo el equipo del grupo 3C1.03.

### Orden del día:
1. Presentación de la guía paso a paso para facilitar el desarrollo de los casos de uso al equipo.
2. Revisión de las mejoras realizadas en CU00 y CU01, cierre de CU02 y estado de CU03.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se adopta como protocolo oficial la *Guía Completa Paso a Paso para Resolver un Caso de Uso (ISO2)* elaborada por Ana para estandarizar el flujo de trabajo en todo el equipo (ramas `feature/`, diseño humano de contratos, mocks en memoria según **D-006**, uso controlado de Copilot según **D-005**, tabla de pruebas para la Wiki, tests en JUnit 6 y actualización de `DECISIONS.md`).

### Compromisos y tareas (Issues asociados):
- Validación de las mejoras aplicadas en **CU00** (`#7`) y **CU01** (`#8`), así como la implementación y pruebas de **CU02** (`#9`).
- Finalización del desarrollo, pruebas unitarias y Pull Request de **CU03** (`#10`).

---

## Acta 07 - 23/11/2026 (Reparto CU04–CU21 y mejoras en la Wiki)
**Asistentes:** Todo el equipo del grupo 3C1.03.

### Orden del día:
1. Reparto de los casos de uso restantes (del CU04 al CU21) entre las 6 integrantes del equipo.
2. Revisión y actualización del apartado de pruebas de la Wiki.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se acuerda repartir de forma equitativa los 18 casos de uso pendientes (del CU04 al CU21) entre las 6 integrantes del equipo (3 casos de uso por persona) para avanzar en paralelo manteniendo la trazabilidad en el tablero Kanban y los Pull Requests hacia `develop`.
- Se acuerda incorporar en la página *Informes de pruebas* de la Wiki un apartado desplegable por cada Caso de Uso para documentar las tablas de diseño de pruebas de la Fase 5.1.

### Compromisos y tareas (Issues asociados):
- Asignación y desarrollo en paralelo de los casos de uso **CU04 al CU21** (Issues `#11` en adelante) entre las 6 integrantes siguiendo la guía del proyecto.
- Actualización de la página *Informes de pruebas* de la Wiki con las tablas de casos de prueba y los resultados actualizados de Surefire y JaCoCo.

## Acta 08 – 30/11/2026 (Reunión de seguimiento y refactorización).
- **Asistentes:** Todo el equipo del grupo 3C1.03.
- **Objetivo:** Revisar el estado del proyecto con la profesora y establecer las medidas correctivas necesarias.

### Temas tratados

- Separación de la lógica de negocio y las dependencias externas.
- Uso de Mocks únicamente cuando sea necesario simular dependencias, especialmente servicios externos.
- Diseño y ejecución de pruebas unitarias sobre los servicios reales.
- Refactorización de los casos de uso existentes antes de continuar con nuevas funcionalidades.
- Replanificación del proyecto y gestión de versiones y releases.

### Acuerdos adoptados

1. Registrar el estado del repositorio anterior a la refactorización mediante el SHA de develop.
2. Documentar la decisión arquitectónica D-012 en DECISIONS.md.
3. Auditar los casos de uso existentes, revisando sus servicios, interfaces, Mocks y tests.
4. Realizar las correcciones necesarias mediante issues y ramas `bugfix`.
5. Revisar los diagramas y contratos afectados.
6. Aplicar las técnicas de testing estudiadas en teoría y comprobar la cobertura de líneas y ramas.
7. Conservar la planificación inicial y justificar las desviaciones mediante la replanificación.
8. Organizar el equipo en tres subequipos de dos integrantes.
9. Respetar el orden de las iteraciones, actualizar las versiones de los módulos y publicar las releases correspondientes.
10. Garantizar que cada PR sea revisado por otra integrante del equipo.

### Documentación asociada

- **Decisión:** [D-012](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/DECISIONS.md).
- **SHA previo a la refactorización:** [`7f03df2`](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/7f03df2ff7cfac6c9a6b8d253ceb047baf4d30ca).
- **Replanificación:** [Planificación del proyecto](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación).
