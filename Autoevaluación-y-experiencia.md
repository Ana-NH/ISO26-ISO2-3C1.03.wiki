# Autoevaluación y experiencia en el proyecto

Espacio reservado para la valoración personal y autocrítica constructiva de cada miembro del equipo sobre el aprendizaje y desempeño como Ingenieros del Software a lo largo del curso:

## Ana Navamuel Hazas (`@Ana-NH`)

- **Rol principal en el equipo:** Encargada de la gestión de configuración y publicación de *releases* (SCM / Release Manager), redacción de las actas de reuniones, actualización de la documentación en la Wiki y desarrollo Full-Stack (contratos, servidor y cliente Swing).
- **Trabajo realizado antes de la refactorización (hasta el 30/11/2026):**
  - Arranque del repositorio y elaboración de la *Guía paso a paso para resolver un caso de uso* con el objetivo de estandarizar el flujo de ramas, pruebas y documentación del equipo.
  - Implementación inicial (contratos, *mocks* en memoria y pruebas unitarias) de los casos de uso **CU00 a CU04** (`CU00`, `CU01`, `CU02`, `CU03` y `CU04`) en la primera fase del desarrollo.
- **Trabajo realizado tras la refactorización y cierre de iteraciones:**
  - **CU17 (Configurar parámetros del sistema):** Refactorización del servicio real en el servidor (`bugfix/CU17-refactor-servicio`, Issue `#68`, PR `#69`) e implementación completa del cliente Swing MVC, adaptador y pruebas unitarias e integración cliente-servidor (`feature/CU17-cliente`, Issue `#84`, PR `#86`).
  - **CU02 (Notificaciones del paciente):** Implementación del servicio real (`GestionNotificacionesPacienteService`), contratos compartidos (`NotificacionesPaciente`), adaptador, interfaz gráfica Swing MVC (`VistaNotificacionesPaciente`), diagramas PlantUML y pruebas unitarias y de integración dentro de la Iteración 5 (`v0.5.0`).
  - **Gestión de configuración, calidad y publicación de *releases*:** Preparación y cierre de las *releases* **`v0.3.0`**, **`v0.4.0`** y **`v0.5.0`** (Issue `#150`, PR `#151` a `main` y PRs `#152` y `#153` de retorno a `develop`), gestionando la retirada y posterior incremento de `-SNAPSHOT` en los cuatro `pom.xml`, el etiquetado anotado en `main`, la publicación en GitHub Releases, la verificación completa en modo *headless* (`mvn "-Djava.awt.headless=true" clean verify`) y el cálculo de métricas de cobertura JaCoCo y duplicación de código con PMD CPD (`0,49 %` global en `v0.5.0`).
  - **Actas de reuniones y documentación en la Wiki:** Redacción y mantenimiento de las **Actas de reuniones** a lo largo del curso —incluyendo los acuerdos de la reunión de seguimiento del 30/11/2026 y los cierres de iteraciones—, actualización de `Planificación`, `Informes de pruebas` y tablas de calidad ISO/IEC 25010, así como revisión e integración de Pull Requests del equipo.
- **Organización del equipo y valoración de la refactorización:**
  - Tras la reunión de seguimiento del 30/11/2026 con la profesora, **Cristina Rodríguez Sánchez-Gil** asumió el papel principal en la planificación y estructuración técnica de la refactorización; el resto del equipo seguimos sus indicaciones y criterios para migrar de forma coherente los servicios, contratos y pruebas, lo que resultó clave para unificar la arquitectura y elevar la calidad del proyecto sin perder la cohesión entre módulos.
- **Uso y revisión de herramientas de IA:**
  - He utilizado GitHub Copilot y asistentes de IA como apoyo para generar borradores de código, pruebas base, documentación técnica y comandos de Maven/Git. Toda la salida asistida ha sido revisada manualmente comprobando el `git diff`, la coherencia del versionado SemVer en los cuatro módulos y el paso en verde de la suite completa de regresión (`3.523` pruebas en `v0.5.0`) tanto en local como en GitHub Actions.
- **Aclaración de identidad en Git y autocrítica:**
  - Al auditar el repositorio detecté que mis primeros commits aparecían bajo el alias `Ana-NH` y que, por una configuración incorrecta en mi `.gitconfig` local (`user.name`/`user.email`), varios commits ejecutados y verificados localmente por mí —en especial la evolución de `CU17` y la preparación de `v0.3.0` y `v0.4.0`— quedaron firmados como `GitHub Copilot`. Corregí inmediatamente la configuración a `Ana Navamuel Hazas <ana.navamuel1@alu.uclm.es>` (ya reflejada en `v0.5.0`) y dejo constancia explícita aquí para garantizar la transparencia respecto a GitHub Insights.
  - Como aspecto de mejora personal, destaco la necesidad de registrar desde el primer día el seguimiento exacto de horas dedicadas por tarea y revisar la configuración de identidad local de Git antes del primer commit.
- **Aprendizajes clave:**
  - Este proyecto me ha permitido comprender el valor real de la Ingeniería del Software más allá de programar funcionalidades aisladas: trabajar bajo el PUD, respetar Git Flow con disciplina (ramas `release/*` y `chore/*`, sin mezclar versiones entre `main` y `develop`), diseñar pruebas reales sin ocultar lógica en *mocks*, medir objetivamente la calidad (JaCoCo y PMD CPD) y coordinar entregas incrementales reales en un equipo de seis personas.

## María Ramos Campaya
*(Se completará al finalizar el desarrollo del proyecto)*

## Adriana Rodríguez Delgado
*(Se completará al finalizar el desarrollo del proyecto)*

## Cristina Rodríguez Sánchez-Gil
*(Se completará al finalizar el desarrollo del proyecto)*

## Lucía Villoldo Jiménez
*(Se completará al finalizar el desarrollo del proyecto)*

## Celia Zarcero de la Morena
*(Se completará al finalizar el desarrollo del proyecto)*