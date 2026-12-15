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

---

## Acta 08 - 30/11/2026 (Seguimiento con la profesora, auditoría de refactorización y protocolo de releases)
**Asistentes:** Todo el equipo del grupo 3C1.03 (reunión de seguimiento con la profesora de la asignatura).
**Objetivo:** Revisar el estado del proyecto con la profesora y establecer las medidas correctivas necesarias.

### Orden del día:
1. Revisión del estado actual del repositorio, la arquitectura del servidor y las pruebas desarrolladas hasta la fecha.
2. Análisis de las observaciones y medidas correctivas solicitadas por la profesora sobre *mocks*, pruebas unitarias, ramas `bugfix/`, replanificación y publicación de *releases*.
3. Definición de la estrategia de refactorización, reorganización interna del equipo y cierre ordenado de iteraciones.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- **Refactorización obligatoria previa a nuevas funcionalidades (`D-0012`):** Atendiendo a las indicaciones de la profesora, se acuerda detener temporalmente el desarrollo de nuevos casos de uso para auditar y refactorizar los casos ya implementados, sustituyendo los *mocks* con lógica de negocio por servicios reales con separación en capas (modelo, servicio y persistencia) e inyección de dependencias.
- **Uso estricto de *Mocks* solo para dependencias externas (`D-0012`):** Los dobles de prueba y *mocks* quedan restringidos exclusivamente a simular sistemas externos (como el proveedor SSO o integraciones hospitalarias), prohibiendo que contengan lógica de negocio del caso de uso.
- **Línea base previa a la refactorización:** Se congela como referencia histórica el estado de `develop` anterior a los cambios mediante el commit [`7f03df2`](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/7f03df2ff7cfac6c9a6b8d253ceb047baf4d30ca) y se formaliza el cambio arquitectónico en **`D-0012`** dentro de `DECISIONS.md`.
- **Gestión de correcciones mediante ramas `bugfix/` e Issues:** Cada caso de uso existente que requiera refactorización se tramitará abriendo su correspondiente Issue de corrección y trabajando en una rama específica `bugfix/CUxx-refactor-servicio`, actualizando los diagramas y contratos afectados.
- **Rigor en pruebas unitarias y cobertura:** Las pruebas se diseñarán y ejecutarán sobre los servicios reales aplicando las técnicas de testing vistas en teoría (clases de equivalencia, valores límite, *Each-Use*, *Pairwise* y conjetura de errores), registrando trazabilidad en `docs/pruebas/` y comprobando tanto cobertura de líneas como de ramas con JaCoCo.
- **Replanificación conservando el plan original:** Se conserva íntegra la planificación inicial en la Wiki para evidenciar desviaciones y se incorpora la replanificación justificada de las iteraciones y entregas.
- **Reorganización del equipo en tres subequipos:** Para abordar la refactorización y el posterior desarrollo de la parte cliente de forma coordinada y sin bloqueos, el equipo se organiza en **3 subequipos de 2 integrantes**.
- **Cumplimiento estricto de iteraciones, versionado SemVer y cierre de *releases*:** Se acuerda respetar el orden secuencial de las iteraciones, mantener actualizadas las versiones de los módulos Maven (`padre`, `servidor`, `cliente` y contratos) y cerrar cada iteración mediante el flujo completo de *release* (rama `release/0.X.0` desde `develop`, retirada de `-SNAPSHOT`, Pull Request a `main` con CI en verde y aprobación independiente, creación de etiqueta anotada `v0.X.0`, publicación de GitHub Release y retorno a `develop` sin borrar las ramas).
- **Revisión humana independiente obligatoria:** Ningún Pull Request podrá fusionarse sin revisión y aprobación explícita de otra integrante distinta de la autora, validando tanto el código como la salida asistida por IA.

### Compromisos y tareas (Issues asociados):
- Registrar el SHA base [`7f03df2`](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/7f03df2ff7cfac6c9a6b8d253ceb047baf4d30ca) e incorporar la decisión arquitectónica **`D-0012`** en `DECISIONS.md`.
- Auditar todos los casos de uso implementados hasta la fecha (`CU00`, `CU01`, `CU06`, `CU12`, `CU14`, `CU17`, `CU20`, etc.) y abrir los Issues y ramas `bugfix/` correspondientes para refactorizar sus servicios, tests y diagramas.
- Actualizar la página de **[Planificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación)** conservando el calendario original y detallando la replanificación por iteraciones.
- Preparar la verificación global de calidad (Surefire, JaCoCo y medición de duplicación de código) y planificar el cierre de las *releases* conforme se completen las iteraciones.

---

## Acta 09 - 07/12/2026 (Regularización y cierre de las releases `v0.1.0` a `v0.4.0` y retorno a `develop`)
**Asistentes:** Todo el equipo del grupo 3C1.03.

### Orden del día:
1. Revisión de la finalización de los casos de uso de las Iteraciones 1 a 4 (servidor y cliente Swing MVC sobre el módulo `contratos`, decisión `D-0013`).
2. Publicación ordenada en `main` de las *releases* `v0.1.0`, `v0.2.0`, `v0.3.0` y `v0.4.0`.
3. Normalización del flujo de retorno a `develop` en dos Pull Requests y medición de duplicación de código con PMD CPD.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se ratifica la arquitectura cliente-servidor multimódulo mediante el módulo compartido `contratos` (`D-0013`) y la ejecución de la suite completa en entorno *headless* (`mvn "-Djava.awt.headless=true" clean verify`).
- Se regulariza el histórico de entregas en `main` publicando secuencialmente **`v0.1.0`** (It1), **`v0.2.0`** (It2, `1.529` pruebas), **`v0.3.0`** (It3, `1.866` pruebas) y **`v0.4.0`** (It4, `2.640` pruebas, `94,01 %` líneas en cliente y `95,65 %` en servidor), conservando todas las ramas `release/*` sin borrar.
- Se adopta PMD CPD (`maven-pmd-plugin:3.26.0:cpd`) para acreditar la métrica de duplicación de código (< 3 %) en los informes de calidad (`0,62 %` global en `v0.4.0`: `0,00 %` en `contratos` y `servidor`, `1,01 %` en `cliente`).
- Se acuerda realizar el retorno hacia `develop` exclusivamente desde `release/0.4.0` en dos Pull Requests (`release/0.4.0` → `develop` y `chore/version-0.5.0-SNAPSHOT` → `develop`) para evitar conflictos retrospectivos con `v0.1.0`–`v0.3.0` y dejar `main` (`0.4.0`) y `develop` (`0.5.0-SNAPSHOT`) con versiones siempre distintas.
- Se auditan las identidades Git del equipo y se corrige la configuración local de `user.name`/`user.email` que registraba commits locales bajo `GitHub Copilot`, quedando documentada la trazabilidad en la Wiki.

### Compromisos y tareas (Issues asociados):
- Cerrar las issues de *release* de las Iteraciones 1 a 4 y actualizar las tablas de `Planificación`, `Informes de pruebas` y `Calidad` en la Wiki.
- Iniciar el desarrollo de la **Iteración 5** (`CU02`, `CU05` y `CU04`) sobre `develop` en versión `0.5.0-SNAPSHOT`.

---

## Acta 10 - 09/12/2026 (Cierre de la Iteración 5, publicación de `v0.5.0` y arranque de la Iteración 6)
**Asistentes:** Todo el equipo del grupo 3C1.03.

### Orden del día:
1. Comprobación de la integración completa en `develop` de los casos de uso de la Iteración 5 (`CU02`, `CU05` y `CU04`).
2. Ejecución del procedimiento completo de cierre de la *release* `v0.5.0` y retorno a `develop` en `0.6.0-SNAPSHOT`.
3. Revisión de la documentación en la Wiki y arranque de la Iteración 6 (`CU18`, `CU19`, `CU16`).

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se valida la rama `release/0.5.0` (creada desde `807110b`, commit de versionado `9d20e69`) con versiones definitivas sin `-SNAPSHOT` (`padre 0.5.0`, `contratos 0.8.0`, `cliente 1.16.0`, `servidor 1.8.0`) y verificación global en verde: **3.523 / 3.523** pruebas (`1.485` cliente + `2.038` servidor), cobertura JaCoCo de **94,32 %** líneas / **82,46 %** ramas en cliente y **97,22 %** líneas / **90,84 %** ramas en servidor, y duplicación PMD CPD del **0,49 %** global (`0,00 %` en `contratos` y `servidor`, `0,78 %` en `cliente`).
- Se aprueba y fusiona `release/0.5.0` en `main` mediante el [PR #151](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/151) con CI en verde y aprobación independiente, se crea la etiqueta anotada `v0.5.0` y se publica la [GitHub Release v0.5.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.5.0).
- Se ejecuta el retorno reglamentario a `develop` en dos Pull Requests: [PR #152](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/152) (`release/0.5.0` → `develop`) y [PR #153](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/153) (`chore/version-0.6.0-SNAPSHOT` → `develop`), incrementando las versiones en desarrollo a `0.6.0-SNAPSHOT` (`contratos 0.9.0-SNAPSHOT`, `cliente 1.17.0-SNAPSHOT`, `servidor 1.9.0-SNAPSHOT`).
- Se conservan sin borrar las ramas `release/0.5.0` y `chore/version-0.6.0-SNAPSHOT` conforme al procedimiento de gestión de configuración.

### Compromisos y tareas (Issues asociados):
- Cerrar la issue de *release* [#150](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/150) y mover su tarjeta a **Done** en el tablero Kanban.
- Actualizar las páginas de `Planificación`, `Requisitos y casos de uso`, `Informes de pruebas` y `Calidad` de la Wiki con las métricas y enlaces de `v0.5.0`.
- Iniciar el desarrollo de los casos de uso de la **Iteración 6** (`CU18`, `CU19`, `CU16`) partiendo de `develop` (`0.6.0-SNAPSHOT`) y completar los flecos pendientes antes de la entrega final del 15/12/2026 (autoevaluaciones individuales, informe individual de `CU02`, diagramas generales de casos de uso y consolidación del seguimiento de horas).

## Acta 11 - 15/12/2026 (Cierre del proyecto, hotfix `v1.0.1` y entrega final)
**Asistentes:** Todo el equipo del grupo 3C1.03.
**Modalidad:** Coordinación en línea a través del chat del grupo (14/12 y 15/12/2026).

### Orden del día:
1. Revisión de la entrega frente al enunciado y a los correos de los profesores.
2. Ausencia de un lanzador único en la release `v1.0.0` ([issue #106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106)).
3. Actualización final de la Wiki, autoevaluaciones y repositorios de testing.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se publica la release final [`v1.0.0`](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.0) el 14/12/2026 ([PR #196](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/196)) y se retorna a `develop` en `1.1.0-SNAPSHOT` ([PR #197](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/197)).
- Al revisar la entrega se detecta que la `v1.0.0` no se puede ejecutar como aplicación completa. Se decide corregirlo con un **hotfix** desde `main` en lugar de retrasar la entrega, fijando una hora límite: si el lanzador no funcionaba, se entregaría la `v1.0.0` con la limitación documentada.
- Se aprueba la decisión **D-0015**: nuevo módulo `aplicacion` con lanzador y JAR ejecutable. Se integra en `main` con el [PR #202](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/202), se publica la release [v1.0.1](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.1) con el JAR adjunto y se retorna a `develop` con el [PR #203](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/203).
- Se completan los modelos de análisis BCE y de secuencias pendientes (PR #191, #192, #198 y #201) y la autoevaluación del grupo con el diario del proyecto.

### Compromisos y tareas (Issues asociados):
- Probar manualmente el JAR con las cuatro cuentas de demostración y registrar el resultado en Informes de pruebas.
- Actualizar Planificación, Plan de Gestión de la Configuración, Plan de Gestión de la Calidad, Arquitectura, Mantenimiento, Manual, Entrega final y Home con la `v1.0.1`.
- Publicar `v1.0.1` en los repositorios de testing P1, P2 y P3 tras integrar las pruebas JUnit en la rama `hotfix`.
- La coordinadora envía al profesor de prácticas el correo de entrega con los componentes, sus usuarios de GitHub y los enlaces a los cuatro repositorios.

