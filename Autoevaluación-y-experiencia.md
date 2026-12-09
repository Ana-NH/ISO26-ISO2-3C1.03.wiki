# Autoevaluación y experiencia en el proyecto

Espacio reservado para la valoración personal y autocrítica constructiva de cada miembro del equipo sobre el aprendizaje y desempeño como Ingenieros del Software a lo largo del curso:

## Ana Navamuel Hazas (`@Ana-NH`)

- **Rol principal en el equipo:** Encargada de la configuración inicial del repositorio y Maven/CI, gestión de configuración y publicación de *releases* (SCM / Release Manager), redacción de las actas de reuniones, mantenimiento de la Wiki y desarrollo Full-Stack (contratos, servidor y cliente Swing).
- **Infraestructura inicial y fase previa a la refactorización (octubre – 25/11/2026):**
  - Configuración de la estructura Maven multimódulo (`radiodiagnostico`, `servidor` y `cliente`) y del flujo de integración continua en GitHub Actions (`Issue #5`, `PR #6`), mejora de la plantilla de Issues con estimación de horas y criterios de aceptación (`PR #30`, `PR #32`) y documentación de decisiones arquitectónicas en `DECISIONS.md` (`PR #31`, `#39`, `#40`, `#46`).
  - Elaboración de la *Guía paso a paso para resolver un caso de uso* y unificación de Java 21 junto con la creación de la estructura de paquetes por capas (`PR #50`).
  - Implementación inicial (contratos, *mocks* en memoria y pruebas unitarias) de los casos de uso **CU00 a CU04**: **CU00** (`PR #29`, `#35`), **CU01** (`PR #33`, `#37`), **CU02** (`PR #38`), **CU03** (`PR #41`, `#42`) y **CU04** (`PR #43`).
- **Desarrollo tras la refactorización (diciembre 2026):**
  - **CU17 (Configurar parámetros del sistema):** Refactorización del servicio real en el servidor (`bugfix/CU17-refactor-servicio`, `PR #69`) e implementación completa del cliente Swing MVC, adaptador y pruebas (`feature/CU17-cliente`, `PR #86`).
  - **CU03 (Consultar historial de pruebas realizadas):** Implementación del servicio real y adaptador en el servidor (`feature/CU03-servidor`, `PR #124`) y del cliente Swing MVC de historial de pruebas (`feature/CU03-cliente`, `PR #125`).
- **Gestión de releases, integración y documentación:**
  - Preparación, verificación y cierre de las *releases* siguiendo estrictamente el flujo Git Flow: integración de **`v0.1.0`** (`PR #128`), preparación y cierre de **`v0.3.0`** y **`v0.4.0`** (con retorno a `develop` mediante `PR #136` y `PR #137`), y cierre completo de **`v0.5.0`** (`Issue #150`, `PR #151` a `main`, etiqueta anotada y retorno a `develop` en `0.6.0-SNAPSHOT` mediante `PR #152` y `PR #153`), verificando la regresión global (`3.523` pruebas en verde), JaCoCo y PMD CPD (`0,49 %` de duplicación global).
  - Revisión e integración de Pull Requests del equipo en `develop` (`PR #57`, `#59`, `#62`, `#75`, `#77`, `#108`, `#111`, `#113`, `#115`, `#120`, `#121`) y redacción continuada de las **Actas de reuniones** (Actas 01 a 10) y actualizaciones de la Wiki (`Planificación`, `Informes de pruebas` y `Calidad`).
- **Valoración del trabajo en equipo y de la refactorización:**
  - Tras la reunión de seguimiento del 30/11/2026 con la profesora, **Cristina Rodríguez Sánchez-Gil** lideró la planificación y estructuración técnica de la refactorización; el resto del equipo seguimos sus directrices para migrar los servicios reales, los contratos compartidos y el rigor en las pruebas. Esa coordinación evitó divergencias entre módulos y permitió alcanzar una cobertura superior al 94 % en todo el sistema.
- **Uso y revisión de herramientas de IA:**
  - He empleado GitHub Copilot y asistentes de IA como apoyo para generar borradores de código, pruebas, comandos de Maven/Git y documentación técnica. Todas las propuestas han sido revisadas y validadas manualmente comprobando el `git diff`, la coherencia del versionado SemVer en los cuatro `pom.xml` y la superación completa de la batería de pruebas tanto en local como en GitHub Actions.
- **Aclaración de autoría en Git y autocrítica:**
  - Durante el desarrollo detecté que mi archivo local `.gitconfig` estaba configurado con `user.name=GitHub Copilot`, provocando que varios commits ejecutados y verificados localmente por mí (entre ellos parte de `CU17` y la preparación de `v0.3.0` y `v0.4.0`) quedasen atribuidos a Copilot en el historial de Git en lugar de a mi cuenta, aunque los Pull Requests y ejecuciones de CI sí constan bajo `@Ana-NH`. Corregí la configuración a `Ana Navamuel Hazas <ana.navamuel1@alu.uclm.es>` antes de `v0.5.0` y lo documento aquí por transparencia.
  - Como punto de mejora personal, destaco la importancia de verificar la configuración de identidad de Git desde el primer día y anotar las horas invertidas al cierre de cada tarea en lugar de reconstruirlas al final de la iteración.
- **Esfuerzo acumulado estimado (hasta el cierre de la Iteración 5):** ~44 horas de trabajo efectivo (entre infraestructura Maven/CI, implementación inicial CU00–CU04, desarrollo post-refactorización de CU17 y CU03, gestión de releases, revisiones de PRs, actas y documentación en la Wiki).
- **Aprendizajes clave:**
  - El proyecto me ha enseñado a trabajar con disciplina de Ingeniería del Software real: mantener `main` y `develop` siempre sincronizadas y con versiones coherentes sin borrar ramas de release, separar contratos y servicios reales frente a *mocks* de dependencias externas, apoyarme en métricas objetivas (Surefire, JaCoCo y PMD CPD) y coordinar entregas incrementales en un equipo de seis personas.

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