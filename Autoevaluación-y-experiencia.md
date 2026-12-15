# Autoevaluación y experiencia en el proyecto

> 📔 **Diario del proyecto, autoevaluación del grupo (con nota propuesta), evaluación de la asignatura y consejos para el próximo curso:** [Diario y autoevaluación del grupo](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Diario-y-autoevaluación-del-grupo)

La documentación conjunta conserva los cinco bloques exigidos en dos páginas enlazadas:

1. [Diario del proyecto](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Diario-y-autoevaluación-del-grupo#1-diario-del-proyecto).
2. [Autoevaluación como grupo](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Diario-y-autoevaluación-del-grupo#2-autoevaluación-como-grupo).
3. Autoevaluación personal de cada integrante: los bloques individuales de esta página.
4. [Evaluación de la asignatura](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Diario-y-autoevaluación-del-grupo#4-evaluación-de-la-asignatura).
5. [Consejos para el próximo curso](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Diario-y-autoevaluación-del-grupo#5-consejos-para-los-alumnos-del-año-que-viene).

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
  - **CU11 — Consultar estadísticas de uso de recursos y tiempos de espera:** participación en el servicio/adaptador del servidor (PR #171) y el cliente Swing MVC (PR #172). Se registran 39 ejecuciones específicas; no deben confundirse con las métricas globales del módulo.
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

- **Nota individual propuesta:** considero que merezco una nota de **8 sobre 10**. He coordinado el equipo, configurado la estructura Maven multimódulo y la integración continua, redactado las actas 01 a 10, preparado y cerrado las releases `v0.1.0` a `v0.5.0` siguiendo Git Flow y desarrollado CU17 y CU03 tras la refactorización, además de la implementación inicial de CU00–CU04. Como aspectos que restan, varios commits quedaron atribuidos a "GitHub Copilot" por una configuración incorrecta de Git y no registré las horas al cierre de cada tarea.

## María Ramos Campaya (@Maria-2506)

- **Rol principal en el equipo:** Desarrollo Full-Stack (contratos compartidos, servicios de servidor y cliente Swing MVC), participación en la organización inicial del proyecto, refactorización del software, diseño e implementación de pruebas, evaluación de la calidad y elaboración de documentación técnica.

### Participación inicial y refactorización del proyecto

Durante las primeras etapas del proyecto participé en la organización del trabajo mediante la creación de Issues correspondientes a los diferentes casos de uso del sistema, facilitando su identificación, planificación, asignación y seguimiento a través de GitHub.

Antes de la refactorización, realicé la implementación inicial del CU06, incluyendo su contrato, la lógica de solicitud de pruebas diagnósticas y las correspondientes pruebas unitarias (PR #47).

Tras la reunión de seguimiento del 30/11/2026 con la profesora, adapté mi trabajo a las nuevas directrices arquitectónicas acordadas por el equipo, trasladando la lógica de negocio desde los mocks hacia servicios reales y utilizando los mocks exclusivamente para simular las dependencias externas.

Esta refactorización me permitió comprender mejor la separación de responsabilidades, la inyección de dependencias y la importancia de mantener una arquitectura común y coherente durante el desarrollo del software.

### Desarrollo de casos de uso

He sido responsable del desarrollo de tres casos de uso, trabajando tanto en el módulo servidor como en el módulo cliente y aplicando las distintas disciplinas del Proceso Unificado de Desarrollo (PUD).

- **CU06 — Solicitar pruebas diagnósticas justificadas indicando prioridad:** Implementación inicial y posterior refactorización del servicio de solicitudes médicas, separando la lógica de negocio de la persistencia simulada. Desarrollo de la interfaz gráfica mediante Java Swing y el patrón MVC, incorporando la validación de datos, la selección de prioridades, el tratamiento de errores y la integración con la autenticación y navegación comunes del sistema (PR #47, #70 y #87).

- **CU07 — Prescribir pruebas de seguimiento periódico:** Diseño e implementación del servicio real de prescripciones periódicas, permitiendo establecer intervalos diarios, semanales y mensuales y generar automáticamente nuevas solicitudes diagnósticas. Se incorporaron mecanismos para prevenir duplicados, recuperar emisiones fallidas y gestionar la ejecución automática de las prescripciones. También se desarrolló el cliente Swing MVC, integrándolo con los servicios existentes y manteniendo la coherencia con CU06, CU13 y CU15. Este caso de uso supuso un reto adicional por la gestión de fechas, la periodicidad y la concurrencia (PR #101 y #103).

- **CU19 — Auditar actividades y accesos a datos clínicos:** Diseño e implementación de los contratos, modelo, repositorio y servicio de auditoría, incorporando el registro de 22 operaciones correspondientes a distintos casos de uso del sistema. Se implementaron mecanismos de autorización, protección de datos sensibles, gestión de concurrencia e idempotencia. En el cliente se desarrolló una interfaz de consulta del registro de auditoría, accesible exclusivamente para administradores autorizados, con actualización asíncrona de los datos, tratamiento de errores y gestión de respuestas obsoletas. Este caso de uso presentó una especial complejidad por su carácter transversal y su relación con la seguridad del sistema (PR #158 y #160).

### Diseño de pruebas y aseguramiento de la calidad

A lo largo del desarrollo de mis casos de uso he aplicado las técnicas de diseño de pruebas estudiadas en la asignatura, tratando de verificar tanto el funcionamiento esperado como los posibles escenarios de error.

Entre las principales técnicas y herramientas utilizadas destacan:

- Particiones de equivalencia.
- Análisis de valores límite.
- Técnicas combinatorias Each-Use y Pairwise.
- Pruebas unitarias y parametrizadas mediante JUnit.
- Pruebas de integración entre cliente y servidor.
- Pruebas de concurrencia, autorización y recuperación ante fallos.
- Pruebas de regresión.
- Verificación manual de las interfaces gráficas Swing.
- Informes de ejecución mediante Maven Surefire.
- Análisis de cobertura mediante JaCoCo.
- Análisis de duplicación de código mediante PMD CPD.

Los resultados globales del proyecto registrados al finalizar el desarrollo del cliente de cada uno de mis casos de uso fueron los siguientes:

| **Indicador** | **CU06** | **CU07** | **CU19** |
| --- | ---: | ---: | ---: |
| Pruebas globales superadas | 975 | 1.866 | 4.729 |
| Fallos | 0 | 0 | 0 |
| Errores | 0 | 0 | 0 |
| Cobertura global de líneas del cliente | 96,91 % | 95,16 % | 94,18 % |
| Cobertura global de líneas del servidor | 91,78 % | 95,55 % | 97,38 % |
| Duplicación global de código (PMD CPD) | 0,00% | 0,40 % | 0,690 % |

Estos resultados corresponden a diferentes momentos del desarrollo del proyecto y reflejan el estado global del sistema en cada una de las ejecuciones, no exclusivamente las pruebas de mis casos de uso.

Como resultados específicos de mis desarrollos, cabe destacar:

- En CU06 se realizaron inicialmente 36 ejecuciones JUnit específicas del servicio refactorizado. Tras las ampliaciones posteriores se alcanzaron 130 ejecuciones asociadas al caso de uso: 40 del servicio, 12 del adaptador, 65 del cliente y 13 de integración.
- En CU07 se realizaron 106 ejecuciones JUnit específicas del servidor y 117 nuevas ejecuciones correspondientes al desarrollo del cliente y su integración.
- En CU19 se realizaron 389 invocaciones específicas del servidor y 173 correspondientes al desarrollo del cliente.
- En el cliente de CU19 se alcanzó el 100 % de cobertura de los niveles y pares factibles definidos en las matrices Each-Use y Pairwise, con 32/32 niveles y 108/108 pares cubiertos. También se superaron los cinco recorridos de demostración gráfica definidos.

Este proceso me ha permitido comprender que una cobertura elevada no garantiza por sí sola la ausencia de defectos, sino que debe estar acompañada de un diseño adecuado de los casos de prueba y de la comprobación de los resultados esperados.

### Gestión de la configuración, integración y documentación

Durante el proyecto he trabajado siguiendo el flujo de trabajo Git Flow establecido por el equipo, utilizando ramas independientes para el desarrollo de cada caso de uso y para la refactorización de funcionalidades existentes.

Mis principales aportaciones en este ámbito han sido:

- Creación de Issues para la organización y seguimiento de los casos de uso.
- Gestión de ramas `feature`, `bugfix` y `docs`.
- Sincronización de los desarrollos con la rama `develop`.
- Elaboración de nueve Pull Requests, siete correspondientes al desarrollo y refactorización de funcionalidades y dos correspondientes a la ampliación documental.
- Elaboración y validación de diagramas de análisis y diseño mediante PlantUML.
- Actualización del versionado de los módulos Maven correspondientes a mis desarrollos.
- Documentación de los casos de prueba, matrices combinatorias, resultados y limitaciones.
- Actualización de las páginas de Planificación e Informes de pruebas de la Wiki durante la refactorización de CU06.
- Registro de decisiones, dependencias y evidencias técnicas en los Issues y Pull Requests.

### Revisión y ampliación de la documentación arquitectónica

Durante la preparación de la entrega final del proyecto he revisado y completado la documentación UML de mis tres casos de uso, desarrollados en distintas iteraciones:

- CU06 — Iteración 1 (v0.1.0).
- CU07 — Iteración 3 (v0.3.0).
- CU19 — Iteración 6 (v0.6.0).

La ampliación documental ha incluido las siguientes actividades:

- Elaboración de diagramas de clases de análisis mediante el modelo BCE.
- Elaboración de diagramas de secuencia de análisis, incluyendo flujos principales, alternativos y excepcionales.
- Elaboración de los diagramas de clases y secuencias de diseño pendientes de CU06.
- Revisión, actualización y conservación de los modelos de diseño existentes de CU07 y CU19.
- Comprobación de la correspondencia entre requisitos, contratos, implementación y pruebas.
- Validación sintáctica y renderizado de los modelos PlantUML.

#### Inventario documental

| Tipo de diagrama | CU06 | CU07 | CU19 | Total |
|---|---:|---:|---:|---:|
| Clases de análisis BCE | 2 | 2 | 2 | 6 |
| Secuencias de análisis | 3 | 4 | 5 | 12 |
| Diseño estructural y estados | 4 | 3 | 3 | 10 |
| Secuencias de diseño | 7 | 4 | 8 | 19 |
| **Total** | **16** | **13** | **18** | **47** |

De los 47 diagramas del inventario final, 29 se han elaborado durante la ampliación documental y 18 corresponden a modelos de diseño existentes que se han conservado.

La ampliación ha supuesto:

- 10 archivos nuevos.
- 3 archivos modificados.
- 1.207 líneas añadidas.
- 4 líneas eliminadas.
- Ninguna modificación funcional del sistema.

Los 47 diagramas han superado la validación sintáctica y el renderizado mediante PlantUML 1.2025.10.

Las contribuciones documentales se han integrado en develop mediante las siguientes Pull Requests:

- CU06: [PR #185](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/185).
- CU07 y CU19: [PR #192](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/192).

Para realizar estas tareas he utilizado Codex como herramienta de apoyo en la elaboración y validación de los modelos, contrastando su correspondencia con la implementación existente.

Los nuevos modelos se identifican como ampliaciones documentales retrospectivas realizadas el 14/12/2026, sin alterar las iteraciones de implementación ni las releases originales.

No se han localizado mockups independientes versionados de CU07 y CU19. Se conservan las evidencias de ejecución de las interfaces gráficas documentadas en los informes de pruebas.

Esta actividad me ha permitido comprender mejor la diferencia entre el análisis funcional y el diseño técnico, así como la importancia de mantener la trazabilidad y la documentación arquitectónica actualizadas a lo largo de todas las iteraciones.

La documentación puede consultarse en [Arquitectura y diseño del sistema](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-dise%C3%B1o-del-sistema).

### Uso y revisión de herramientas de inteligencia artificial

Durante el desarrollo del proyecto he utilizado asistentes de inteligencia artificial como herramientas de apoyo en las diferentes disciplinas del PUD, especialmente en el análisis de requisitos, diseño de la arquitectura, implementación, diseño de pruebas y elaboración de documentación.

He procurado revisar las propuestas generadas, comprobar su adecuación a los requisitos funcionales y a las decisiones arquitectónicas del equipo, detectar posibles inconsistencias y verificar el funcionamiento mediante pruebas automatizadas.

La experiencia me ha permitido comprender que el uso de inteligencia artificial no consiste únicamente en solicitar la generación de código, sino en proporcionar un contexto adecuado, establecer restricciones, tomar decisiones y supervisar los resultados obtenidos.

La inteligencia artificial facilita determinadas tareas del desarrollo, pero la responsabilidad sobre la calidad, la corrección y la coherencia del producto sigue recayendo sobre el ingeniero del software.

### Valoración del trabajo en equipo

Considero que mi principal aportación al equipo ha sido el desarrollo de mis tres casos de uso, abordando tanto la lógica de negocio del servidor como las interfaces gráficas del cliente, sin descuidar las pruebas y la documentación asociada.

La refactorización del proyecto puso de manifiesto la importancia de establecer criterios comunes de desarrollo y mantener una comunicación continua entre las integrantes del equipo.

Especialmente en CU07 y CU19, debido a sus dependencias con funcionalidades desarrolladas por otras compañeras, fue necesario tener en cuenta el trabajo existente y reutilizar los contratos, servicios y componentes compartidos, evitando introducir inconsistencias en el sistema.

La coordinación entre las seis integrantes del equipo ha sido fundamental para poder desarrollar funcionalidades en paralelo y conseguir su integración dentro de una arquitectura común.

### Autocrítica y aspectos de mejora

Como valoración personal, considero que he mantenido una implicación activa en el desarrollo de los casos de uso asignados y en la verificación de su calidad. Sin embargo, también he identificado algunos aspectos que podría mejorar de cara a futuros proyectos:

- Dedicar más tiempo al análisis y diseño antes de comenzar la implementación, reduciendo la necesidad de refactorizaciones posteriores.
- Registrar de manera más sistemática las horas reales dedicadas a cada tarea.
- Mantener actualizados los diagramas y la documentación de la Wiki de forma simultánea al desarrollo.
- Mejorar la planificación temporal de las tareas, especialmente cuando existen dependencias con otros casos de uso.
- Reforzar el registro de las revisiones independientes de código.
- Consolidar las evidencias de pruebas y calidad inmediatamente después de cada ejecución.

La refactorización realizada durante el proyecto me ha ayudado a comprender que una mala separación inicial de responsabilidades puede generar trabajo adicional y que dedicar tiempo a establecer una arquitectura adecuada desde el comienzo facilita la evolución y el mantenimiento del software.

### Aprendizajes clave

Este proyecto me ha permitido aplicar de manera práctica los conocimientos adquiridos durante la asignatura, especialmente:

- El Proceso Unificado de Desarrollo y sus disciplinas.
- El desarrollo iterativo e incremental dirigido por casos de uso.
- La arquitectura cliente-servidor y el patrón Modelo-Vista-Controlador.
- La separación de responsabilidades y la inyección de dependencias.
- La gestión de la configuración mediante Git Flow.
- El versionado semántico y la integración continua.
- El diseño sistemático de casos de prueba.
- La evaluación objetiva de la calidad del producto software.
- La trazabilidad entre requisitos, diseño, implementación y pruebas.
- La utilización responsable de herramientas de inteligencia artificial.

Mi principal aprendizaje ha sido comprender la diferencia entre programar una aplicación y desarrollar un producto software desde la perspectiva de la Ingeniería del Software. No es suficiente con conseguir que una funcionalidad funcione, sino que es necesario planificarla, diseñarla, probarla, documentarla y garantizar que pueda integrarse y evolucionar junto con el resto del sistema.

### Nota individual propuesta

Considero que merezco una nota de **8 sobre 10**.

He desarrollado completos tres casos de uso (CU06, CU07 y CU19), con servidor, cliente, pruebas y documentación, integrados mediante Pull Request y publicados en sus releases. CU07 y CU19 han tenido una complejidad especial por la periodicidad, la concurrencia y la seguridad. Además, he completado 47 diagramas UML de mis casos de uso (PR #185 y #192). Como aspectos que restan, parte de los modelos se elaboraron al final y no registré las horas de forma sistemática.

## Adriana Rodríguez Delgado (@adrianarodriguez22)

### Rol principal en el equipo

Desarrollo Full-Stack (contratos compartidos, servicios de servidor y cliente Swing MVC), diseño e implementación de pruebas, aseguramiento de la calidad, integración de funcionalidades y elaboración de documentación técnica y arquitectónica.

### Desarrollo de casos de uso

He sido responsable del desarrollo de cuatro casos de uso, trabajando tanto en el módulo servidor como en el módulo cliente y aplicando las distintas disciplinas del Proceso Unificado de Desarrollo (PUD).

- **CU02 — Recibir notificaciones y recordatorios:** Desarrollo y refactorización del servicio de notificaciones del servidor, separando la lógica de negocio de las dependencias externas. Implementación del cliente Swing MVC mediante VistaNotificacionesPaciente, EstadoNotificacionesPaciente y ControladorNotificacionesPaciente. Incorporación de consultas de notificaciones, filtrado de pendientes, visualización del contenido y marcado como leído. También se implementaron mecanismos de validación, tratamiento de errores, control de sesión y actualización asíncrona de la interfaz.

- **CU15 — Gestionar listas de espera, prioridades y huecos de agenda:** Implementación del contrato GestionListasEspera, el servicio ServicioListasEspera y su correspondiente adaptador en el servidor. Desarrollo del cliente Swing MVC para consultar solicitudes pendientes, modificar prioridades, consultar huecos disponibles y realizar asignaciones. Integración con la autenticación y navegación administrativa, incorporando validaciones, gestión de errores y operaciones asíncronas.

- **CU16 — Generar informes sobre ocupación de agendas, esperas y cancelaciones:** Desarrollo del servicio de informes operativos y sus correspondientes contratos y DTO en el servidor, incorporando el control de acceso mediante el rol administrativo y el permiso funcional CU16_GENERAR_INFORMES. Implementación del cliente Swing MVC mediante VistaInformesOperativos y ControladorInformesOperativos, junto con los modelos de las tres tablas de resultados. Integración con la aplicación común, autenticación, navegación y fachada del servidor.

- **CU20 — Integrar el sistema con otros sistemas hospitalarios:** Implementación del servicio ServicioIntegracionHospitalaria, incorporando los modelos ConfiguracionIntegracion y ResultadoIntegracion, los contratos compartidos, los tipos de sistemas hospitalarios, los estándares de interoperabilidad y los estados de integración. Desarrollo del adaptador y del cliente Swing MVC para registrar, consultar, activar, verificar y deshabilitar integraciones. Integración con la navegación común y control de acceso exclusivo para administradores.

### Diseño de pruebas y aseguramiento de la calidad

A lo largo del desarrollo de mis cuatro casos de uso he aplicado diferentes técnicas de diseño de pruebas estudiadas en la asignatura, tratando de verificar tanto el comportamiento esperado como los posibles escenarios de error.

Entre las principales técnicas y herramientas utilizadas destacan:

- Particiones de equivalencia.
- Análisis de valores límite.
- Técnicas combinatorias Each-Use y Pairwise.
- Pruebas unitarias y parametrizadas mediante JUnit.
- Pruebas de integración entre cliente y servidor.
- Pruebas de autorización y control de sesiones.
- Pruebas de concurrencia y tratamiento de respuestas obsoletas.
- Pruebas de regresión.
- Verificación manual de las interfaces gráficas Swing.
- Informes de ejecución mediante Maven Surefire.
- Análisis de cobertura mediante JaCoCo.
- Análisis de duplicación de código mediante PMD CPD.

#### Resultados documentados

- **CU02:** 168 ejecuciones específicas superadas, con una cobertura de líneas del cliente del 98,50 % y de ramas del 88,99 %.
- **CU15:** 70 casos de prueba unitarios del cliente y 6 de integración. Las nuevas clases alcanzaron un 97,94 % de cobertura de líneas y un 89,58 % de ramas.
- **CU16:** Elaboración del catálogo de pruebas CPC01–CPC58 y realización de pruebas unitarias, de integración, seguridad y coherencia.
- **CU20:** 38 casos de prueba diseñados, que dieron lugar a 66 nuevas ejecuciones, incluyendo variantes parametrizadas.

### Gestión de configuración, integración y documentación

Durante el desarrollo he trabajado siguiendo el flujo de trabajo establecido por el equipo, utilizando ramas independientes para cada desarrollo y manteniendo los cambios sincronizados con develop.

Entre las principales actividades realizadas destacan:

- Creación y utilización de ramas específicas.
- Gestión de commits y resolución de incidencias durante la integración.
- Elaboración de Pull Requests para incorporar los desarrollos a develop.
- Actualización y sincronización de los módulos Maven.
- Verificación de compilación y ejecución de pruebas mediante `mvn clean verify`.
- Revisión de resultados de integración continua y comprobaciones de calidad.
- Documentación de las funcionalidades implementadas y de sus pruebas.
- Actualización de evidencias y documentación técnica en la Wiki.

### Revisión y ampliación de la documentación arquitectónica

Durante la preparación de la entrega final participé en la revisión y ampliación del catálogo de arquitectura y diseño del sistema, completando la documentación UML de mis cuatro casos de uso: CU02, CU15, CU16 y CU20.

- **CU16 y CU20:** Incorporación de diez archivos PlantUML correspondientes al análisis del cliente y del servidor, diseño del cliente y secuencias del cliente y del servidor.
- **CU02 y CU15:** Incorporación de cuatro diagramas de clases de análisis BCE, doce secuencias de análisis, dos mockups del cliente y una secuencia de diseño adicional de CU15. También se realizaron correcciones documentales en los diagramas de diseño del servidor.

Para la elaboración de estos modelos utilicé PlantUML y Codex como herramientas de apoyo, contrastando los diagramas con los requisitos funcionales, los contratos y la implementación existente.

Se validó la sintaxis de los diagramas y su renderizado, comprobando la separación entre análisis y diseño, la coherencia con el código y la conservación de los modelos anteriores.

Las ampliaciones documentales se integraron mediante Pull Requests independientes en develop, sin modificar el código Java ni las pruebas existentes. En CU02 y CU15 se realizó además una revisión independiente por parte de María.

Finalmente, actualicé el catálogo de modelos de la página «Arquitectura y diseño del sistema» de la Wiki, incorporando los enlaces a los archivos correspondientes.

Esta actividad me ha permitido reforzar mis conocimientos sobre las disciplinas de análisis y diseño del PUD y comprender la importancia de mantener la trazabilidad y la coherencia entre la documentación arquitectónica y la implementación real del sistema.

### Uso y revisión de herramientas de inteligencia artificial

Durante el desarrollo del proyecto he utilizado Codex y ChatGPT como herramientas de apoyo en distintas actividades de Ingeniería del Software.

Su utilización se ha centrado principalmente en:

- Análisis de requisitos y contratos.
- Apoyo en la implementación y refactorización.
- Elaboración y revisión de diagramas UML.
- Diseño de pruebas y revisión de posibles errores.
- Contraste de los diagramas con el código existente.
- Preparación y actualización de documentación técnica.

He procurado revisar las propuestas generadas y comprobar su adecuación a los requisitos funcionales y a las decisiones arquitectónicas del equipo.

### Valoración del trabajo en equipo

Considero que mi principal aportación al equipo ha sido el desarrollo completo de cuatro casos de uso, abordando tanto la lógica de negocio del servidor como las interfaces gráficas del cliente, además de las pruebas, la integración y la documentación asociadas.

El desarrollo de estas funcionalidades me ha exigido coordinarme con el trabajo realizado por otras integrantes, especialmente en aquellos aspectos relacionados con los contratos compartidos, la autenticación, la navegación y los servicios comunes.

También he contribuido a completar la documentación arquitectónica pendiente, incorporando los diagramas de CU16 y CU20 mediante PlantUML.

### Autocrítica y aspectos de mejora

Como valoración personal, considero que he mantenido una implicación activa en el desarrollo de mis cuatro casos de uso, tanto en la implementación como en las pruebas, la integración y la documentación.

Sin embargo, también he identificado algunos aspectos que podría mejorar:

- Registrar las horas reales dedicadas a cada tarea de manera más sistemática.
- Dedicar más tiempo al análisis y diseño antes de comenzar la implementación.
- Mantener actualizados los diagramas y la documentación de la Wiki durante el desarrollo.
- Planificar con mayor antelación las tareas de integración y revisión.
- Documentar las evidencias de pruebas inmediatamente después de cada ejecución.
- Mejorar la estimación temporal de las tareas para evitar concentrar actividades de documentación y verificación al final.

### Aprendizajes clave

Este proyecto me ha permitido aplicar de manera práctica los conocimientos adquiridos durante la asignatura, especialmente:

- El Proceso Unificado de Desarrollo y sus diferentes disciplinas.
- El desarrollo iterativo e incremental dirigido por casos de uso.
- La arquitectura cliente-servidor.
- El patrón Modelo-Vista-Controlador.
- La separación de responsabilidades y la inyección de dependencias.
- La gestión de configuración mediante Git y GitHub.
- El diseño sistemático de casos de prueba.
- La evaluación de la calidad del software.
- La trazabilidad entre requisitos, análisis, diseño, implementación y pruebas.
- La elaboración y validación de diagramas UML mediante PlantUML.
- La utilización responsable de herramientas de inteligencia artificial.

### Nota individual propuesta

Considero que merezco una nota de **8 sobre 10**.

He desarrollado completos cuatro casos de uso (CU02, CU15, CU16 y CU20), con servidor, cliente, pruebas y documentación, integrados mediante Pull Request, y he completado los diagramas PlantUML pendientes de CU16 y CU20. Como aspectos que restan, no registré las horas de forma sistemática y concentré la documentación y la verificación al final.

## Cristina Rodríguez Sánchez-Gil (@cristinarodriguez06)

- **Rol principal en el equipo:** Desarrollo Full-Stack (contratos, servicios de servidor y cliente Swing MVC), planificación y estructuración técnica de la refactorización del proyecto, diseño y ejecución de pruebas, aseguramiento de la calidad, revisión e integración de Pull Requests y mantenimiento de la documentación técnica.

### Planificación y refactorización del proyecto

Tras la reunión de seguimiento del 30/11/2026 con la profesora, participé de forma activa en la planificación y estructuración de la refactorización del proyecto, estableciendo un procedimiento de trabajo común para facilitar la transición desde las implementaciones iniciales basadas en mocks hacia una arquitectura con servicios reales, contratos compartidos y una separación clara de responsabilidades entre cliente y servidor.

Esta reorganización permitió mejorar la coordinación entre las integrantes del equipo, reducir las inconsistencias entre módulos y establecer una metodología común para abordar las disciplinas del Proceso Unificado de Desarrollo (PUD): requisitos, análisis, diseño, implementación y testing.

### Desarrollo de casos de uso

He sido responsable del desarrollo de los siguientes cuatro casos de uso, trabajando tanto en la parte del servidor como en la del cliente:

- **CU00 — Autenticación mediante SSO:** Refactorización del servicio de autenticación, separación de la lógica de negocio respecto a los sistemas externos simulados, implementación del cliente Swing y diseño de pruebas unitarias, de integración y de validación de credenciales (PR #62 y #75).

- **CU01 — Consultar y gestionar sus citas programadas:** Implementación y refactorización de los servicios de gestión de citas, desarrollo del cliente mediante el patrón MVC, validación de las operaciones y comprobación de los permisos de acceso. Posteriormente, se realizaron pruebas de regresión para garantizar su compatibilidad con los nuevos mecanismos de seguridad introducidos en CU18 (PR #94 y #96).

- **CU09 — Crear y consultar informes e imágenes médicas:** Desarrollo de los servicios de gestión de informes médicos e imágenes DICOM, implementación del cliente Swing MVC y del visor de imágenes médicas, control de permisos según el perfil profesional y tratamiento de errores. Este caso de uso supuso un reto adicional por la incorporación de bibliotecas externas y la necesidad de gestionar correctamente los formatos de imagen médica (PR #113 y #115).

- **CU18 — Gestionar roles y permisos de usuarios:** Diseño e implementación del sistema de gestión de roles y permisos, control de accesos, protección de las operaciones administrativas, revocación de sesiones y prevención de inconsistencias. Desarrollo completo de la interfaz Swing MVC, incorporando mecanismos de concurrencia, gestión de revisiones y tratamiento de respuestas obsoletas (Issue #149, Issue #155, PR #154 y PR #156).

### Diseño de pruebas y aseguramiento de la calidad

Una de mis principales aportaciones al proyecto ha sido la aplicación sistemática de técnicas de diseño de pruebas y evaluación de la calidad del software.

He utilizado:

- Particiones de equivalencia.
- Análisis de valores límite.
- Predicción de errores.
- Técnicas combinatorias Each-Use y Pairwise.
- Pruebas unitarias mediante JUnit.
- Pruebas de integración entre cliente y servidor.
- Pruebas de regresión.
- Verificación manual de interfaces Swing.
- Análisis de cobertura mediante JaCoCo.
- Análisis de duplicación de código mediante PMD CPD.
- Informes de ejecución mediante Maven Surefire.

Entre los resultados más destacados de mis casos de uso se encuentran:

| **Indicador** | **CU09** | **CU18** |
|---|---:|---:|
| Pruebas globales superadas al finalizar el cliente | 2.324 | 4.165 |
| Fallos | 0 | 0 |
| Errores | 0 | 0 |
| Cobertura global de líneas del cliente | 93,98 % | 94,10 % |
| Cobertura global de líneas del servidor | 95,38 % | 97,18 % |
| Duplicación global de código (PMD CPD) | 0,258 % | 0,5771 % |

En CU18 se alcanzó, además, una cobertura del 100 % de las combinaciones factibles contempladas en las matrices Each-Use y Pairwise del cliente, con 73/73 elementos y 240/240 pares cubiertos, respectivamente.

Estos resultados corresponden a las ejecuciones documentadas en las respectivas etapas de desarrollo, no a una única ejecución final del producto completo.

### Gestión de configuración, integración y documentación

He participado activamente en la gestión del repositorio mediante Git Flow, trabajando con ramas independientes para cada caso de uso, sincronización con develop, resolución de conflictos, revisión de cambios y preparación de Pull Requests.

También he participado en la publicación de la release v0.2.0 y en la revisión e integración de desarrollos realizados por otras compañeras.

Una parte importante de mi trabajo ha consistido en mejorar la documentación técnica del proyecto y asegurar su coherencia con el código desarrollado.

Entre las principales aportaciones documentales destacan:

- Elaboración de los informes de pruebas correspondientes a mis cuatro casos de uso.
- Revisión y organización de la página de Informes de pruebas de la Wiki.
- Recuperación de evidencias históricas de Surefire y JaCoCo.
- Revisión de la correspondencia entre commits, ramas, casos de uso y resultados de pruebas.
- Apoyo en la documentación y recuperación de evidencias de CU08 y CU14, desarrollados por otra integrante del equipo.
- Actualización del Plan de Gestión de la Calidad conforme a los contenidos docentes de ISO/IEC 25010 e ISO/IEC 25040.
- Actualización del Plan de Gestión de la Configuración tomando como referencia IEEE 828, Git Flow y Semantic Versioning.
- Identificación de desviaciones documentales y técnicas pendientes de resolver antes de la entrega final.

### Revisión y ampliación de la documentación arquitectónica

Durante la preparación de la entrega final del proyecto, he participado activamente en la revisión del catálogo de modelos UML, identificando los diagramas de análisis y diseño pendientes y comunicando a las integrantes del equipo las carencias documentales detectadas.

He completado la documentación de mis cuatro casos de uso (CU00, CU01, CU09 y CU18), diferenciando los modelos de análisis de los modelos de diseño y manteniendo la separación entre cliente y servidor.

Entre las principales actividades realizadas destacan:

- Elaboración de diagramas de clases de análisis mediante el modelo BCE (Boundary, Control y Entity).
- Elaboración de diagramas de secuencia de análisis.
- Revisión y ampliación de los diagramas de clases y secuencia de diseño.
- Documentación de la arquitectura MVC del cliente.
- Verificación de la correspondencia entre los modelos UML, los requisitos funcionales, los contratos, la implementación y los catálogos de pruebas.
- Validación de la sintaxis PlantUML y revisión de los resultados del renderizado.
- Actualización del catálogo de arquitectura y de las páginas relacionadas de la Wiki.

El conjunto documental de mis cuatro casos de uso presenta el siguiente inventario:

| Caso de uso | Diagramas UML |
|---|---:|
| CU00 | 14 |
| CU01 | 21 |
| CU09 | 26 |
| CU18 | 28 |
| **Total** | **89** |

La ampliación documental ha supuesto la incorporación de 13 archivos nuevos y la modificación de 5 archivos existentes, con un total de 1.535 líneas añadidas y 6 eliminadas, sin modificar el código fuente ni el comportamiento funcional del sistema.

Para realizar estas tareas he utilizado PlantUML y Codex como herramientas de apoyo, manteniendo la supervisión humana y contrastando los modelos generados con la documentación y la implementación existentes.

Los modelos elaborados retrospectivamente están identificados expresamente como tales, garantizando la transparencia sobre el momento de su elaboración y evitando presentarlos como evidencias anteriores a la implementación.

Esta actividad me ha permitido reforzar mis conocimientos sobre las disciplinas de análisis y diseño del PUD, así como comprender la importancia de mantener la documentación arquitectónica actualizada durante todo el ciclo de desarrollo, evitando concentrar su elaboración y revisión en los últimos días del proyecto.

La documentación detallada puede consultarse en la página [Arquitectura y diseño del sistema](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-diseño-del-sistema).

### Uso y revisión de herramientas de inteligencia artificial

Durante el desarrollo he utilizado asistentes de inteligencia artificial, especialmente Codex y ChatGPT, como herramientas de apoyo en las diferentes disciplinas del PUD.

Su utilización se ha centrado principalmente en:

- Análisis de requisitos y contratos.
- Diseño de arquitecturas y diagramas.
- Generación de propuestas de implementación.
- Diseño de catálogos y matrices de pruebas.
- Identificación de errores y posibles inconsistencias.
- Revisión y auditoría del código.
- Elaboración y actualización de documentación técnica.

No obstante, he procurado mantener un proceso de supervisión humana, revisando las propuestas generadas, contrastándolas con los requisitos y comprobando su funcionamiento mediante pruebas automatizadas y verificaciones manuales.

La experiencia me ha permitido comprender que la inteligencia artificial facilita y acelera determinadas tareas, pero no sustituye la responsabilidad del ingeniero del software sobre las decisiones adoptadas, la calidad del código y la validez de los resultados.

### Valoración del trabajo en equipo

Considero que una de mis principales aportaciones al equipo ha sido la organización técnica del trabajo tras la refactorización, intentando establecer criterios comunes de desarrollo, testing, integración y documentación.

Además del desarrollo de mis propios casos de uso, he dedicado tiempo a ayudar a otras compañeras, revisar documentación y detectar inconsistencias que podían afectar a la integración o a la entrega final del proyecto.

La coordinación entre las seis integrantes ha sido fundamental para avanzar en paralelo sin perder la coherencia de los contratos, las versiones de los módulos y las funcionalidades compartidas.

### Autocrítica y aspectos de mejora

Como valoración personal, considero que mi implicación en el proyecto ha sido elevada, tanto en el desarrollo de funcionalidades como en el aseguramiento de la calidad y la documentación.

Sin embargo, también he identificado varios aspectos que podría mejorar:

- Registrar las horas reales de trabajo de manera más sistemática desde el inicio de cada tarea.
- Documentar las evidencias de pruebas inmediatamente después de cada ejecución, evitando tener que recuperarlas posteriormente.
- Reforzar el registro formal de las revisiones independientes de Pull Requests.
- Actualizar los diagramas y la documentación al mismo tiempo que se modifica el código.
- Planificar con mayor antelación las actividades de integración y aceptación final.
- Equilibrar el tiempo dedicado a perfeccionar los casos de uso con el cumplimiento de los plazos generales del proyecto.

En determinados momentos he dedicado un esfuerzo considerable a ampliar las pruebas y revisar exhaustivamente las implementaciones. Aunque esto ha contribuido a mejorar la calidad del software, también me ha enseñado la importancia de gestionar el tiempo y priorizar las actividades según su impacto en los objetivos del proyecto.

### Aprendizajes clave

Este proyecto me ha permitido adquirir una visión mucho más completa de la Ingeniería del Software, comprendiendo que desarrollar una aplicación no consiste únicamente en implementar código que funcione.

He aprendido a aplicar de manera práctica:

- Las disciplinas del Proceso Unificado de Desarrollo.
- La arquitectura cliente-servidor.
- El patrón Modelo-Vista-Controlador.
- La separación de contratos, servicios y dependencias externas.
- La gestión de configuración mediante Git Flow.
- El versionado semántico y las entregas incrementales.
- El diseño sistemático de pruebas.
- La evaluación objetiva de la calidad del software.
- La trazabilidad entre requisitos, diseño, implementación y testing.
- La utilización responsable de agentes de inteligencia artificial.

Mi principal aprendizaje ha sido comprender que la calidad de un producto software depende tanto de su implementación como de la planificación, la organización del equipo, la documentación, las pruebas y el control de los cambios durante todo su ciclo de vida.

### Nota individual propuesta

Considero que merezco una nota de **8 sobre 10**.

He desarrollado completos cuatro casos de uso (CU00, CU01, CU09 y CU18), incluido el sistema de roles y permisos y el visor DICOM, he liderado la planificación técnica de la refactorización tras el 30/11 y he revisado e integrado trabajo de otras compañeras, además de completar 89 diagramas UML y actualizar los planes de Calidad y de Configuración. Como aspectos que restan, no registré las horas desde el inicio y dediqué en ocasiones más tiempo del necesario a perfeccionar casos de uso.

## Celia Zarcero de la Morena (@celiazarcero)

- **Rol principal en el equipo:** Desarrollo Full-Stack (contratos compartidos, servicios de servidor y cliente Swing MVC), diseño y ejecución de pruebas, aseguramiento de la calidad, gestión de la configuración y elaboración y actualización de la documentación técnica del proyecto.

### Participación en el desarrollo y refactorización del proyecto

Durante el desarrollo del proyecto he participado en la implementación de los casos de uso asignados, adaptando mi trabajo a las diferentes fases del Proceso Unificado de Desarrollo (PUD) y a las decisiones arquitectónicas establecidas por el equipo.

Tras la reunión de seguimiento del 30/11/2026 con la profesora, adapté mis desarrollos a las nuevas directrices de refactorización, basadas en la utilización de servicios reales, contratos compartidos y una separación clara de responsabilidades entre cliente y servidor.

Este proceso me ha permitido comprender la importancia de establecer una arquitectura común desde las primeras etapas del desarrollo y de mantener la coherencia entre las funcionalidades implementadas por las diferentes integrantes del equipo.

### Desarrollo de casos de uso

He sido responsable del desarrollo de cuatro casos de uso, trabajando tanto en la parte del servidor como en la del cliente y aplicando las distintas disciplinas del Proceso Unificado de Desarrollo.

- **CU04 — Registrar incidencias y encuestas de satisfacción:** Desarrollo del servidor y del cliente Swing MVC para permitir al paciente registrar incidencias y realizar encuestas de satisfacción. Incorporación de validaciones, control de sesión, tratamiento de errores y actualización asíncrona de la interfaz. Elaboración de las pruebas y documentación técnica asociadas.

- **CU08 — Consultar solicitudes y agendas:** Desarrollo de los servicios del servidor y del cliente Swing MVC para permitir al médico consultar sus solicitudes diagnósticas y los huecos disponibles de su agenda. Incorporación de validaciones de fechas, control de acceso, tratamiento de errores y actualización asíncrona de los resultados.

- **CU14 — Gestionar agendas y disponibilidad de médicos:** Implementación y revisión de los servicios de gestión de agendas, permitiendo consultar la disponibilidad diaria, habilitar nuevos huecos, bloquearlos y desbloquearlos. Desarrollo del cliente Swing MVC, incorporando validaciones de horarios, prevención de solapamientos, tratamiento de errores y actualización de la agenda tras las operaciones realizadas.

- **CU21 — Generar estadísticas globales y reportes de uso:** Diseño e implementación del servicio de estadísticas globales, los contratos compartidos y el adaptador del servidor. Desarrollo del cliente Swing MVC para consultar indicadores de solicitudes, citas, pruebas realizadas, ocupación de agendas y cancelaciones, así como agrupaciones por prioridad y tipo de prueba. Incorporación del control de acceso mediante sesión, rol de administrador y permiso funcional, actualización asíncrona de los datos y tratamiento de errores y respuestas obsoletas. Elaboración de los diagramas UML, catálogos de pruebas y evidencias gráficas correspondientes (Issues #173 y #176, PR #175 y #180).

### Diseño de pruebas y aseguramiento de la calidad

Durante el desarrollo de mis casos de uso he aplicado los conocimientos adquiridos en la asignatura sobre diseño de pruebas y evaluación de la calidad del software, comprobando tanto el funcionamiento esperado como los posibles escenarios de error.

Entre las principales técnicas y herramientas utilizadas destacan:

- Particiones de equivalencia.
- Análisis de valores límite.
- Técnicas combinatorias Each-Use y Pairwise.
- Pruebas unitarias y parametrizadas mediante JUnit.
- Pruebas de integración entre cliente y servidor.
- Pruebas de autorización y control de sesiones.
- Pruebas de regresión.
- Verificación manual de interfaces gráficas Swing.
- Informes de ejecución mediante Maven Surefire.
- Análisis de cobertura mediante JaCoCo.

Entre los resultados más recientes de mi trabajo destacan los obtenidos durante el desarrollo del CU21:

| **Indicador** | **Resultado** |
|---|---:|
| Pruebas específicas del servidor superadas | 52/52 |
| Pruebas específicas del cliente superadas | 68/68 |
| Pruebas de integración superadas | 8/8 |
| Total de ejecuciones específicas superadas | 128/128 |
| Fallos | 0 |
| Errores | 0 |
| Comprobaciones gráficas superadas | 3/3 |
| Cobertura de líneas del servicio de estadísticas globales | 98,21 % |
| Cobertura de ramas del servicio de estadísticas globales | 80,00 % |
| Cobertura de líneas de la vista de estadísticas globales | 100 % |
| Cobertura de ramas de la vista de estadísticas globales | 75,00 % |
| Cobertura de líneas del controlador de estadísticas globales | 98,39 % |
| Cobertura de ramas del controlador de estadísticas globales | 83,33 % |
| Cobertura global de líneas del módulo cliente | 94,43 % |
| Cobertura global de ramas del módulo cliente | 83,04 % |

La verificación final del desarrollo del CU21 mediante `mvn clean verify` finalizó satisfactoriamente en todos los módulos, superando los controles de cobertura establecidos mediante JaCoCo.

Además, realicé tres comprobaciones gráficas del CU21 correspondientes a escenarios con datos completos, ausencia total de datos y ausencia parcial de datos, documentando los resultados mediante capturas de pantalla.

Estos resultados me han permitido comprender que las pruebas no deben limitarse a comprobar el funcionamiento habitual de una funcionalidad, sino que también deben contemplar situaciones excepcionales, errores, restricciones de acceso y posibles problemas de integración.

También he aprendido que una cobertura elevada no garantiza por sí sola la ausencia de defectos, sino que debe estar acompañada de un diseño adecuado de los casos de prueba y de la comprobación de los resultados esperados.

### Participación en la parte de Testing

Además del proyecto principal, he participado en el desarrollo de la parte de Testing correspondiente al Problema 1 del Ejercicio Teórico 2, centrado en una calculadora de tarifas de aparcamiento.

Mi trabajo ha consistido en implementar pruebas automatizadas mediante JUnit a partir de los casos de prueba diseñados, aplicando diferentes técnicas de cobertura:

- Cobertura Each-Use.
- Cobertura Pairwise.
- Cobertura de condición y decisión modificada (MC/DC).
- Pruebas de decisiones.
- Pruebas de la interfaz de consola.

También he trabajado en la configuración de Maven, la resolución de problemas de ejecución, la generación de informes mediante Surefire y JaCoCo y la organización de las evidencias de las pruebas.

Esta actividad me ha permitido aplicar de manera práctica las técnicas de diseño de pruebas estudiadas en la asignatura y comprender mejor la diferencia entre diseñar casos de prueba e implementarlos mediante herramientas de automatización.

El trabajo se encuentra disponible en el [repositorio de Testing del Problema 1](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1).

### Gestión de configuración, integración y documentación

Durante el proyecto he trabajado siguiendo el flujo Git Flow establecido por el equipo, utilizando ramas independientes para los desarrollos y manteniendo la sincronización con `develop`.

Entre las principales actividades realizadas destacan:

- Gestión de Issues y ramas de desarrollo.
- Utilización de ramas `feature`, `bugfix` y `docs`.
- Elaboración de commits diferenciados según su finalidad (`feat`, `test`, `docs` y `chore`).
- Preparación de Pull Requests para la integración de los casos de uso.
- Revisión e integración de cambios realizados por otras compañeras.
- Resolución de incidencias durante el desarrollo y la sincronización de ramas.
- Actualización del versionado de los módulos Maven siguiendo Semantic Versioning.
- Verificación de la compilación y ejecución de pruebas mediante `mvn clean verify`.
- Elaboración de diagramas de análisis y diseño mediante PlantUML.
- Documentación de los casos de prueba y sus resultados.
- Captura y almacenamiento de evidencias gráficas.
- Actualización de la documentación técnica de la Wiki.

Estas actividades me han permitido comprender la importancia de mantener la trazabilidad entre los requisitos, el diseño, la implementación, las pruebas y las versiones del software, así como la necesidad de controlar los cambios realizados durante el desarrollo colaborativo.

### Revisión y ampliación de la documentación arquitectónica

Durante la preparación de la entrega final del proyecto he revisado y completado la documentación UML de mis cuatro casos de uso: CU04, CU08, CU14 y CU21.

La ampliación documental ha incluido las siguientes actividades:

- Elaboración de diagramas de clases de análisis mediante el modelo BCE (Boundary, Control y Entity).
- Elaboración de diagramas de secuencia de análisis, incluyendo los flujos principales, alternativos y de error.
- Elaboración de los diagramas de secuencia de diseño pendientes.
- Revisión y conservación de los modelos de diseño existentes.
- Reorganización de la documentación de CU14, separando los diagramas de clases y de secuencia del servidor.
- Contraste de los modelos UML con los contratos, servicios, controladores e interfaces gráficas existentes.
- Actualización del catálogo de arquitectura y de la trazabilidad de los casos de uso en la Wiki.

#### Inventario documental

| Tipo de archivo PlantUML | CU04 | CU08 | CU14 | CU21 | Total |
|---|---:|---:|---:|---:|---:|
| Análisis del servidor | 1 | 1 | 1 | 1 | 4 |
| Análisis del cliente | 1 | 1 | 1 | 1 | 4 |
| Diseño del servidor | 1 | 1 | 1 | 1 | 4 |
| Diseño del cliente | 1 | 1 | 1 | 1 | 4 |
| Secuencias del servidor | 1 | 1 | 1 | 1 | 4 |
| Secuencias del cliente | 1 | 1 | 1 | 1 | 4 |
| **Total** | **6** | **6** | **6** | **6** | **24** |

Cada archivo PlantUML puede contener varios diagramas, por lo que este inventario representa el número de archivos documentales y no el número total de diagramas individuales.

La ampliación documental ha supuesto:

- 12 archivos PlantUML nuevos.
- 1 archivo existente modificado.
- 24 archivos PlantUML en el inventario final de mis cuatro casos de uso.
- Ninguna modificación del código fuente ni del comportamiento funcional del sistema durante esta ampliación.

Los cambios se han gestionado mediante ramas documentales independientes:

- `docs/CU04-plantuml`.
- `docs/CU08-plantuml`.
- `docs/CU14-plantuml`.
- `docs/CU21-plantuml`.

Para realizar estas tareas he utilizado ChatGPT y PlantUML como herramientas de apoyo, contrastando los modelos con la implementación existente y revisando la coherencia de los elementos representados.

Los nuevos modelos se identifican como ampliaciones documentales retrospectivas realizadas el 14/12/2026, sin modificar las iteraciones de implementación ni las releases originales.

Esta actividad me ha permitido comprender mejor las diferencias entre los modelos de análisis y los modelos de diseño, así como la importancia de mantener la documentación arquitectónica actualizada durante todo el desarrollo, evitando concentrar su elaboración en los últimos días del proyecto.

La documentación puede consultarse en el [directorio de diagramas PlantUML](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas) y en la página [Arquitectura y diseño del sistema](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-diseño-del-sistema).

### Preparación y actualización de la entrega final

Además del desarrollo de mis casos de uso y de la ampliación de la documentación arquitectónica, he participado en la revisión y actualización de la Wiki para la entrega final del 15/12/2026.

En concreto, me he encargado de las siguientes actividades:

- **Matriz de trazabilidad:** actualización del estado de los 22 casos de uso, relacionando los requisitos funcionales con los modelos UML, la implementación, las pruebas y las releases correspondientes.

- **[Entrega final y evaluación del cumplimiento](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Entrega-final-y-evaluación-del-cumplimiento):** actualización del balance del proyecto, los resultados de las pruebas, las métricas de calidad, la matriz de cumplimiento docente y las actividades pendientes.

- **[Manual de instalación y usuario](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Manual-de-instalación-y-usuario):** actualización de las instrucciones de construcción y ejecución para la release v0.7.0, incorporación de la demostración del CU21 y comprobación del estado de la composición ejecutable final mediante la issue #106.

- **[Inicio / Home](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki):** actualización del resumen general del proyecto, los indicadores de calidad, las releases publicadas y los enlaces a la documentación.

También he actualizado las páginas de Requisitos y casos de uso, Arquitectura y diseño del sistema, Planificación, Informes de pruebas y Plan de Gestión de la Calidad para incorporar las evidencias y resultados de mis desarrollos.

Durante esta revisión he procurado diferenciar las funcionalidades implementadas y verificadas de aquellas actividades que todavía se encuentran pendientes, evitando presentar como completada la composición ejecutable definitiva del producto.

Esta actividad me ha permitido comprender la importancia de preparar una entrega coherente, mantener actualizadas las evidencias y facilitar la evaluación del trabajo realizado por todo el equipo.

### Seguimiento del esfuerzo y planificación

Durante el desarrollo del CU21 he registrado el esfuerzo real dedicado a la implementación, las pruebas y la documentación de ambas partes del caso de uso.

| **Actividad** | **Esfuerzo real** | **Coste real** |
|---|---:|---:|
| Desarrollo del servidor CU21 | 2 h | 50,00 € |
| Desarrollo del cliente CU21 | 3 h | 75,00 € |
| **Total CU21** | **5 h** | **125,00 €** |

El esfuerzo real ha sido inferior al inicialmente estimado, aunque la implementación y verificación se han realizado después de la fecha prevista en la planificación.

Los datos de la tabla corresponden exclusivamente al CU21 y no representan el esfuerzo acumulado durante todo el proyecto.

Esta experiencia me ha permitido valorar la importancia de diferenciar entre el esfuerzo efectivo dedicado a una tarea y el tiempo transcurrido hasta su finalización, así como la necesidad de actualizar las estimaciones a medida que avanza el proyecto.

Uno de los aspectos que considero necesario mejorar es el registro sistemático de las horas dedicadas a cada actividad desde el comienzo del desarrollo, incluyendo las tareas de implementación, pruebas, integración y documentación.

### Uso y revisión de herramientas de inteligencia artificial

Durante el desarrollo del proyecto he utilizado ChatGPT como herramienta de apoyo en diferentes actividades de Ingeniería del Software.

Su utilización se ha centrado principalmente en:

- Resolución de dudas sobre la arquitectura y el funcionamiento del proyecto.
- Apoyo en el análisis de requisitos y contratos.
- Apoyo en la implementación y refactorización de los casos de uso.
- Identificación y resolución de errores de compilación y ejecución.
- Diseño de pruebas unitarias y de integración.
- Elaboración y revisión de diagramas de análisis, diseño y secuencia mediante PlantUML.
- Resolución de dudas sobre Git, GitHub y Maven.
- Revisión y actualización de la documentación técnica.
- Organización de las evidencias y resultados de las pruebas.

He comprobado las propuestas obtenidas mediante su contraste con el código existente, la ejecución de pruebas automatizadas y la revisión de los resultados generados.

En determinadas ocasiones ha sido necesario modificar las propuestas de la inteligencia artificial para adaptarlas a la estructura del proyecto, a los contratos existentes o a las decisiones arquitectónicas acordadas por el equipo.

Esta experiencia me ha permitido comprender que la inteligencia artificial puede facilitar determinadas tareas y reducir el tiempo de desarrollo, pero requiere una supervisión continua para garantizar que las soluciones sean correctas y coherentes con los requisitos.

Considero que es importante proporcionar un contexto adecuado a estas herramientas, revisar críticamente sus respuestas y no aceptar automáticamente las soluciones generadas. La responsabilidad sobre la calidad y el funcionamiento del software sigue correspondiendo al ingeniero.

### Valoración del trabajo en equipo

Considero que mis principales aportaciones al equipo han sido el desarrollo de los cuatro casos de uso asignados, incluyendo tanto la implementación del servidor y del cliente como las pruebas, la integración y la documentación asociada.

Además, he participado en la ampliación de la documentación UML de mis casos de uso y en la actualización de las páginas de la Wiki necesarias para la entrega final del proyecto.

La coordinación con mis compañeras ha sido especialmente importante para mantener la compatibilidad entre los diferentes casos de uso, reutilizar los contratos y servicios existentes y evitar introducir cambios que afectasen negativamente a otras funcionalidades.

Durante el proyecto también he tenido que afrontar dificultades relacionadas con la gestión de ramas, la sincronización de los cambios, la configuración de Maven y la resolución de errores de compilación y ejecución. Estas situaciones me han permitido mejorar progresivamente mi autonomía y comprender mejor el funcionamiento de las herramientas utilizadas.

La refactorización del proyecto me ha ayudado a valorar la importancia de establecer procedimientos comunes de trabajo, mantener una comunicación continua y adaptar los desarrollos individuales a las necesidades del sistema completo.

Considero que la colaboración entre todas las integrantes ha sido fundamental para alcanzar los objetivos del proyecto y completar los desarrollos dentro de una arquitectura común.

### Autocrítica y aspectos de mejora

Como valoración personal, considero que he mantenido una participación activa en el desarrollo de mis casos de uso y en las tareas de documentación y verificación. No obstante, he identificado varios aspectos que podría mejorar de cara a futuros proyectos:

- Dedicar más tiempo al análisis y diseño antes de comenzar la implementación, evitando tener que elaborar parte de los modelos UML retrospectivamente.
- Mejorar mi autonomía en la utilización de Git y en la resolución de problemas de integración.
- Registrar las horas reales dedicadas a cada tarea de manera más sistemática.
- Mantener actualizados los diagramas y la documentación de forma simultánea al desarrollo.
- Organizar mejor los tiempos de implementación, pruebas y documentación para evitar acumular tareas al final de las iteraciones.
- Reforzar la revisión crítica de las propuestas generadas mediante herramientas de inteligencia artificial.
- Registrar las evidencias de calidad inmediatamente después de cada ejecución.
- Planificar con mayor antelación las actividades de integración y revisión final del producto.

Considero que uno de los principales aspectos que debo mejorar es la planificación personal del trabajo, especialmente cuando existen dependencias con funcionalidades desarrolladas por otras integrantes del equipo.

La refactorización y las dificultades encontradas durante el desarrollo me han permitido comprobar que establecer una arquitectura adecuada desde el principio y mantener una documentación actualizada facilita considerablemente la integración y el mantenimiento del software.

### Aprendizajes clave

Este proyecto me ha permitido aplicar de manera práctica los conocimientos adquiridos durante la asignatura, especialmente:

- Las disciplinas del Proceso Unificado de Desarrollo.
- El desarrollo iterativo e incremental dirigido por casos de uso.
- La arquitectura cliente-servidor.
- El patrón Modelo-Vista-Controlador.
- La separación de responsabilidades y la utilización de contratos compartidos.
- La gestión de configuración mediante Git Flow.
- El versionado semántico y la integración continua.
- El diseño y ejecución de pruebas de software.
- La evaluación de la calidad mediante métricas objetivas.
- La elaboración de modelos UML mediante PlantUML.
- La trazabilidad entre requisitos, análisis, diseño, implementación y pruebas.
- La planificación y el seguimiento del esfuerzo.
- La utilización responsable de herramientas de inteligencia artificial.

Mi principal aprendizaje ha sido comprender que desarrollar un producto software implica mucho más que conseguir que el código funcione. Es necesario planificar, diseñar, implementar, probar y documentar cada funcionalidad, teniendo en cuenta su integración con el resto del sistema y la coordinación entre las personas que participan en el proyecto.

A lo largo del proyecto he mejorado mis conocimientos técnicos y mi capacidad para trabajar de manera colaborativa, resolver problemas y adaptar mis desarrollos a una arquitectura común. Las dificultades encontradas también me han permitido identificar aspectos que debo mejorar y adquirir una visión más completa de las responsabilidades de un ingeniero del software.

### Nota individual propuesta

Considero que merezco una nota de **8 sobre 10**.

He desarrollado completos cuatro casos de uso (CU04, CU08, CU14 y CU21), con servidor, cliente, pruebas y documentación, he implementado las pruebas JUnit del Problema 1 de testing y he actualizado las páginas de la wiki para la entrega final. Como aspectos que restan, debo mejorar mi autonomía con Git, la planificación personal del trabajo y el registro de las horas.

## Lucía Villoldo Jiménez (@LuciaVilloldo)

- **Rol principal en el equipo:** Desarrollo Full-Stack (contratos compartidos, servicios de servidor y cliente Swing MVC), diseño e implementación de pruebas, aseguramiento de la calidad, integración mediante Pull Requests y elaboración de la documentación técnica de mis casos de uso.

### Participación inicial y refactorización del proyecto

Antes de la refactorización implementé la primera versión del servidor del CU12, con la gestión de alta, modificación y baja de pacientes y sus pruebas unitarias (Issue #19).

Tras la reunión de seguimiento del 30/11/2026 con la profesora, adapté mi trabajo a las nuevas directrices arquitectónicas acordadas por el equipo (D-0012). Rehíce el servicio de gestión de pacientes como servicio real, saqué la lógica de negocio de los mocks y adapté el servicio a los contratos compartidos antes de desarrollar el cliente (PR #65).

Esta refactorización me hizo entender que, si la arquitectura no está clara desde el principio, luego hay que rehacer trabajo, y que todas las integrantes tenemos que seguir los mismos criterios para que los módulos encajen.

### Desarrollo de casos de uso

He sido responsable del desarrollo de cuatro casos de uso, trabajando tanto en el módulo servidor como en el módulo cliente y aplicando las distintas disciplinas del Proceso Unificado de Desarrollo (PUD).

- **CU12 — Alta, modificación y baja de pacientes:** Servicio real de gestión de pacientes con validación de los datos obligatorios, rechazo de DNI duplicados, baja lógica y consulta por DNI. Cliente Swing MVC con búsqueda, formulario de alta y modificación, confirmación de la baja e integración en la navegación administrativa común (PR #65 y #81).

- **CU13 — Asignar, reprogramar y cancelar citas:** Gestión administrativa de citas reutilizando `OperacionesCitas` junto con CU01 y CU14, de modo que cada operación actualiza a la vez la cita, la solicitud y el hueco de agenda. Cliente Swing MVC para consultar las solicitudes pendientes y los huecos disponibles, con recarga automática de los listados después de cada operación (PR #91 y #93).

- **CU10 — Registrar la realización de la prueba e incidencias:** Servicio de registro de realización con identificación del médico a partir de su sesión. Comprueba que la cita está asignada al médico, que no ha cambiado desde que la consultó y que ya ha llegado la hora programada, y después marca como realizadas la cita y la solicitud. Cliente Swing MVC con consulta por fecha, confirmación del registro y tratamiento de los resultados inciertos (PR #108 y #110).

- **CU05 — Consultar información sobre pruebas de seguimiento y revisiones periódicas:** Servicio de consulta de las prescripciones de seguimiento del paciente autenticado. Muestra las ocurrencias por páginas y verifica las relaciones entre solicitud, cita y realización. Cliente Swing MVC con navegación entre páginas, salto a una ocurrencia concreta y actualización de los datos (PR #142 y #144).

### Diseño de pruebas y aseguramiento de la calidad

En mis casos de uso he aplicado las técnicas de diseño de pruebas estudiadas en la asignatura, verificando tanto el funcionamiento esperado como los escenarios de error.

Entre las principales técnicas y herramientas utilizadas destacan:

- Particiones de equivalencia.
- Análisis de valores límite.
- Técnicas combinatorias Each-Use y Pairwise.
- Pruebas unitarias y parametrizadas mediante JUnit.
- Pruebas de integración entre cliente y servidor.
- Pruebas de concurrencia y tratamiento de respuestas obsoletas.
- Pruebas de regresión.
- Demostraciones gráficas de las interfaces Swing.
- Informes de ejecución mediante Maven Surefire.
- Análisis de cobertura mediante JaCoCo.

#### Resultados documentados

| **Indicador** | **CU12** | **CU13** | **CU10** |
|---|---:|---:|---:|
| Ejecuciones superadas asociadas al caso de uso | 409 | 102 (servidor) | 264 |
| Cobertura de líneas | 99,30 % (cliente) · 100 % (servidor) | 96,72 % | 97,78 % (servidor) |
| Cobertura de ramas | 94,79 % (cliente) · 100 % (servidor) | 91,00 % | 94,23 % (servidor) |

En CU05 diseñé casos Each-Use y Pairwise para el servidor y el cliente, y superé las pruebas de concurrencia, integración y demostración gráfica con el servidor real.

Además, hice bloqueantes los umbrales de cobertura de JaCoCo (#61), de modo que la construcción falla si las líneas o las ramas bajan del 80 %. También corregí la ejecución sin entorno gráfico (headless) de las pruebas Swing de CU10, que fallaban en la integración continua.

### Gestión de la configuración, integración y documentación

Durante el proyecto he trabajado con el flujo Git Flow del equipo, usando ramas independientes para el servidor y el cliente de cada caso de uso.

Mis principales aportaciones en este ámbito han sido:

- Gestión de ramas `feature`, `bugfix` y `docs`.
- Commits diferenciados por finalidad (`feat`, `test`, `docs`, `chore`) y vinculados a su Issue.
- Elaboración de nueve Pull Requests: ocho de desarrollo y refactorización, y una de ampliación documental.
- Actualización del versionado de los módulos Maven siguiendo Semantic Versioning.
- Documentación de los casos de prueba, sus resultados y evidencias.
- Colaboración en la preparación de las versiones definitivas de la release `v0.1.0`.

### Revisión y ampliación de la documentación arquitectónica

En la preparación de la entrega final completé la documentación UML de mis cuatro casos de uso, desarrollados en distintas iteraciones:

- CU12 — Iteración 1 (v0.1.0).
- CU13 — Iteración 2 (v0.2.0).
- CU10 — Iteración 4 (v0.4.0).
- CU05 — Iteración 5 (v0.5.0).

La ampliación documental ha incluido las siguientes actividades:

- Elaboración de diagramas de clases de análisis mediante el modelo BCE para servidor y cliente.
- Elaboración de diagramas de secuencia de análisis, con flujos principales, alternativos y de error.
- Elaboración de diagramas de secuencia de diseño a partir de las clases y métodos reales.
- Conservación sin cambios de los modelos de diseño existentes.
- Comprobación de que los nombres de clases y métodos de los diagramas coinciden con el código integrado en `develop`.

#### Inventario documental

| Tipo de diagrama | CU05 | CU10 | CU12 | CU13 | Total |
|---|---:|---:|---:|---:|---:|
| Clases de análisis BCE | 2 | 2 | 2 | 2 | 8 |
| Secuencias de análisis | 3 | 3 | 5 | 4 | 15 |
| Secuencias de diseño (nuevas) | 4 | 5 | 8 | 6 | 23 |
| Diseño existente conservado | 12 | 11 | 6 | 9 | 38 |
| **Total** | **21** | **21** | **21** | **21** | **84** |

De los 84 diagramas, 46 se han elaborado en la ampliación documental y 38 corresponden a modelos de diseño existentes que se han conservado.

La ampliación ha supuesto:

- 16 archivos nuevos.
- 0 archivos modificados.
- 2.028 líneas añadidas.
- 0 líneas eliminadas.
- Ninguna modificación funcional del sistema.

La contribución se ha integrado en `develop` mediante la [PR #191](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/191).

Para elaborar los modelos he utilizado Claude como herramienta de apoyo y he revisado su correspondencia con la implementación existente. Los nuevos modelos se identifican como ampliaciones documentales retrospectivas realizadas el 14/12/2026, sin alterar las iteraciones de implementación ni las releases originales.

Al revisar los modelos detecté que los adaptadores del servidor de CU12 y CU13 no comprueban la sesión ni el rol administrativo. Ese control solo se hace en el cliente, a diferencia de CU05 y CU10. Lo he dejado anotado en los diagramas como limitación conocida.

La documentación puede consultarse en [Arquitectura y diseño del sistema](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-dise%C3%B1o-del-sistema).

### Seguimiento del esfuerzo y planificación

| **Caso de uso** | **Previsto con agente** | **Esfuerzo real** | **Coste real** | **Desviación** |
|---|---:|---:|---:|---:|
| CU12 | 40,2 h | 32,2 h | 805,00 € | −19,9 % |
| CU13 | 41,5 h | 33,2 h | 830,00 € | −20,0 % |
| CU10 | 26,4 h | 21,1 h | 527,50 € | −20,1 % |
| CU05 | 18,6 h | 14,9 h | 372,50 € | −19,9 % |
| **Total** | **126,7 h** | **101,4 h** | **2.535,00 €** | **−20,0 %** |

No fui apuntando las horas durante el desarrollo, así que son una estimación que hice al cierre del proyecto. El esfuerzo real fue menor que el previsto porque el agente redujo el tiempo de codificación. Aun así, el ahorro fue moderado porque tuve que revisar con detalle todo lo que generaba.

### Uso y revisión de herramientas de inteligencia artificial

Durante el desarrollo he utilizado GitHub Copilot para generar la implementación y las pruebas a partir de los contratos y del diseño. Para la ampliación documental final he utilizado Claude.

Su utilización se ha centrado principalmente en:

- Generación de la implementación de servicios, adaptadores y clientes Swing.
- Generación de pruebas unitarias y de integración.
- Resolución de errores de compilación y de ejecución.
- Elaboración de diagramas PlantUML a partir del código.

La IA me ha ahorrado mucho tiempo de programación, pero no podía fiarme de lo que generaba sin revisarlo. A veces añadía funcionalidades que nadie había pedido y otras veces se olvidaba de algunas que sí estaban en el caso de uso. Por eso tenía que comparar siempre lo generado con el requisito y con el diseño: quitar lo que sobraba y pedirle lo que faltaba.

Esta experiencia me ha permitido entender por qué el ingeniero diseña y la IA solo implementa: la responsabilidad de que el resultado sea correcto sigue siendo mía.

### Valoración del trabajo en equipo

Considero que mi principal aportación al equipo ha sido el desarrollo completo de cuatro casos de uso de tres perfiles distintos (paciente, médico y administrativo), con el servidor, el cliente, las pruebas y la documentación.

Lo más difícil ha sido coordinarnos para definir la arquitectura y la planificación. CU13, CU10 y CU05 comparten citas, solicitudes y agendas con casos de uso de otras compañeras (CU01, CU07, CU14 y CU15), así que cualquier cambio de una afectaba a las demás. Las reuniones, las actas y la revisión de los Pull Requests nos han ayudado a ponernos de acuerdo, aunque al principio nos costó.

### Autocrítica y aspectos de mejora

Como valoración personal, considero que he cumplido con el desarrollo de mis casos de uso y con su verificación. Aun así, hay aspectos que mejoraría:

- Cambiar cómo abordamos el inicio del proyecto, definiendo la arquitectura común antes de empezar a implementar.
- Registrar las horas reales de cada tarea en el momento, en lugar de estimarlas al final.
- Elaborar los modelos de análisis antes de implementar, como pide el PUD, y no al final.
- Repartir mejor el trabajo en el tiempo, porque concentré mi actividad entre el 1 y el 8 de diciembre.
- Comprobar en el servidor, y no solo en el cliente, los permisos de acceso de los casos de uso administrativos.

### Aprendizajes clave

Este proyecto me ha permitido aplicar de manera práctica los conocimientos adquiridos durante la asignatura, especialmente:

- El Proceso Unificado de Desarrollo y sus disciplinas.
- El desarrollo iterativo e incremental dirigido por casos de uso.
- La arquitectura cliente-servidor y el patrón Modelo-Vista-Controlador.
- La separación de contratos, servicios y dependencias externas.
- La gestión de la configuración mediante Git Flow.
- El versionado semántico y la integración continua.
- El diseño sistemático de casos de prueba.
- La trazabilidad entre requisitos, análisis, diseño, implementación y pruebas.
- La utilización responsable de herramientas de inteligencia artificial.

Creo que sí he aprendido, sobre todo porque nos hemos equivocado mucho y cada error nos ha servido para mejorar: la refactorización, la regularización de las releases o la falta de seguimiento de las horas. Mi principal aprendizaje ha sido comprender que desarrollar un producto software no consiste solo en que el código funcione. Hay que planificarlo, diseñarlo, probarlo, controlar sus versiones y documentarlo para que otras personas puedan seguirlo y hacerlo evolucionar.

### Nota individual propuesta

Considero que merezco una nota de **8 sobre 10**.

He desarrollado completos cuatro casos de uso de tres perfiles distintos, con servidor, cliente, pruebas con coberturas superiores al 90 % y documentación, y todos se han integrado mediante Pull Request y publicado en sus releases. Además, completé los modelos de análisis y secuencias que faltaban (PR #191) y preparé la rama `main` y la release `v1.0.0` del Problema 1 de testing. Como aspectos que restan, no registré las horas durante el desarrollo, elaboré los modelos de análisis al final y concentré mi actividad en pocos días.
