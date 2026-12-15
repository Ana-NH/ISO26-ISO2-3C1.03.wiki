**Resumen ejecutivo**

El equipo gestiona el código y la Wiki en dos repositorios Git independientes. El proyecto dispone de los 22 casos de uso integrados en cliente y servidor.

Se han contrastado las seis primeras releases, sus etiquetas anotadas y los cuatro POM de cada versión. La integración de la release v0.7.0 en main se ha realizado mediante la PR #190, completando la fase de construcción.

Los resultados recogidos en el Plan de Gestión de la Calidad para v0.7.0 son:

- 5.007 pruebas superadas.
- 0 fallos, errores y pruebas omitidas.
- Cobertura de líneas del cliente: 94,43 %.
- Cobertura de ramas del cliente: 83,04 %.
- Cobertura de líneas del servidor: 97,37 %.
- Cobertura de ramas del servidor: 90,50 %.
- Duplicación global mediante PMD CPD: 2,28 %.
- Cumplimiento de los umbrales obligatorios de cobertura del 80 %.
- Cumplimiento del objetivo de duplicación inferior al 3 %.

La versión v1.0.0 corresponde a la transición y entrega final académica del producto. El hotfix [v1.0.1](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.1) (15/12/2026) añade el lanzador ejecutable de la aplicación completa sin modificar el comportamiento de los casos de uso.

En las cuatro PR examinadas inicialmente por el Plan de Calidad se confirman CI satisfactoria y fusión por otra integrante. Una de ellas registra aprobación independiente formal previa. El equipo mantiene la revisión humana como parte de su procedimiento de trabajo.

## 1. Objetivo y alcance

Este plan identifica qué se cambia, quién lo decide y cómo reconstruir y verificar cada incremento del Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM.

Abarca software, pruebas, documentación, dependencias y entregas del grupo 3C1.03 de ISO II, UCLM 2026/2027.

La relación con SSO, HCE, admisión y RIS/PACS se limita a contratos y simuladores académicos. No se acredita un despliegue asistencial ni dependencia de otro proyecto productivo.

**Corte documental del 14/12/2026.**

- [Repositorio del proyecto](https://github.com/Ana-NH/ISO26-ISO2-3C1.03).
- [Referencia histórica de develop — 645cc83](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/645cc83e6b18271f0d249073e2ebea8ca4bc8c0e).
- [Referencia de integración de v0.7.0 — 8f0e075](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/8f0e075e1e5f8059480743100215470f82541706).
- [Integración de release/0.7.0 — PR #190](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/190).
- [Releases del proyecto](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases).
- [Wiki del proyecto](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki).

Las verificaciones de este plan son documentales y de historial. Los resultados de compilación y pruebas proceden de las evidencias registradas en GitHub Actions, las notas de publicación y los informes de pruebas.

No se han repetido los builds como parte de esta actualización documental.

## 2. Referencias y conceptos

Se aplican los extractos facilitados de *T.2.01.v.1.15(2).pdf*, pp. 7–13, 21–25 y 35–36, y los criterios conocidos de la entrega del 15/12/2026.

IEEE 828 orienta la organización del plan. No se acredita una evaluación formal contra la norma.

### Documentación relacionada

- [Inicio](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Inicio).
- [Equipos y roles](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Equipos-y-roles).
- [Actas de reuniones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Actas-de-reuniones).
- [Autoevaluación y experiencia](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Autoevaluación-y-experiencia).
- [Requisitos y casos de uso](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso).
- [Planificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación).
- [Decisiones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Decisiones).
- [Registro de decisiones DECISIONS.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/DECISIONS.md).
- [Plan de Gestión de la Calidad](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Calidad).
- [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas).
- [Arquitectura y diseño del sistema](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-diseño-del-sistema).
- [Entrega final y evaluación del cumplimiento](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Entrega-final-y-evaluación-del-cumplimiento).
- [README](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/README.md).

| Concepto | Aplicación al proyecto |
|---|---|
| Elemento de configuración (Configuration Item) | Unidad que se identifica, versiona, revisa y recupera individualmente o dentro de una configuración. |
| Codeline e incremento | El historial de una rama muestra la evolución de sus componentes. Cada iteración incorpora o modifica código, modelos, pruebas y documentación. |
| Línea base (baseline) y petición (Change Request) | Conjunto de versiones revisado y aprobado como referencia. Modificarlo requiere una solicitud trazable y una decisión. Un tag identifica una revisión concreta. |
| Autoridad de configuración y CCB | La primera planifica y supervisa el proceso. El consejo de control evalúa cambios. El apartado 4 distingue funciones observadas y mandatos pendientes. |
| Build, release y Release Plan | Maven ensambla una revisión. GitHub publica una versión identificada. Planificación y el apartado 11 relacionan contenido, calendario, impactos y comunicaciones. |
| Registro de configuración | Git, GitHub y Wiki distribuyen la información de estado. No se ha identificado una CMDB específica. |

## 3. Inventario de elementos de configuración

Se controla todo elemento cuya modificación pueda alterar el comportamiento, la construcción, la aceptación o la reproducción de una entrega.

Los códigos EC son índices documentales. **P** designa el proyecto, **W** la Wiki independiente, **G** los registros de GitHub y **E** los recursos externos.

Los responsables indican funciones operativas, sin conferir permisos administrativos.

| ID | Elemento de configuración | Ubicación | Responsable | Identificación de versión | Método de control | Estado |
|---|---|---|---|---|---|---|
| EC01 | Cliente Swing MVC | P [cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/cliente/src/main/java) | Autora del CU | SHA y versión cliente | PR y pruebas de vista y controlador | Versionado. 22 CU integrados |
| EC02 | Servicios, dominio y persistencia | P [servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/servidor/src/main/java) | Autora del CU | SHA y versión servidor | PR, unitarias e integración | Versionado. 22 CU integrados |
| EC03 | Interfaces, DTO y tipos públicos | P [contratos](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/contratos/src/main/java) | Autora y consumidoras | SHA y versión contratos | Revisar compatibilidad de ambos lados | Versionado |
| EC04 | Agregación, compilación y dependencias comunes | P [pom.xml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/pom.xml) | Equipo de integración | SHA y versión padre | Revisar reactor y verify | Versionado |
| EC05 | Configuración de módulos | P [cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/cliente/pom.xml), [servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/pom.xml), [contratos](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/pom.xml) | Autoras de módulos | Coordenadas Maven y SHA | Contrastar padre, versiones y ámbitos | Versionados |
| EC06 | Bibliotecas, JDK y entorno de ejecución | P POM, README y CI; E repositorios Maven | Desarrollo | Coordenadas y entorno del build | Registrar JDK, Maven y árbol resuelto | Declaraciones versionadas, binarios externos |
| EC07 | Automatización | P [maven.yml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/.github/workflows/maven.yml) | Equipo de integración | SHA y ejecución | Revisar eventos, pasos y resultado | Versionado |
| EC08 | RF, matriz RF–CU y diagramas de casos de uso | W Requisitos y casos de uso | Análisis | SHA W y RF | Conciliar con alcance y actas | Versionado |
| EC09 | RNF y objetivos | W Calidad y Planificación | Equipo y coordinación | SHA W, PC-01 y PGC | Comparar umbrales y origen | Actualizado |
| EC10 | Análisis, diseños y modelos | P [diagramas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas), PlantUML y Visual Paradigm | Análisis y diseño | SHA y CU | Revisar contra contratos y código | Modelos de diseño disponibles para los 22 CU. Revisión final de análisis, secuencias y mockups |
| EC11 | Catálogos y matrices | P [pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/pruebas), [Each-Use y Pairwise CU18](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/pruebas/CU18-matrices-cliente) | Autora del CU | SHA, CU y caso | Trazar entradas y resultados | Versionados |
| EC12 | Pruebas y dobles | P [cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/cliente/src/test/java), [servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/servidor/src/test/java) y [mock](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/servidor/src/mock/java) | Desarrollo y revisión | SHA y clase | JUnit y CI | Versionados |
| EC13 | Surefire, JaCoCo y análisis estático | W Informes y evidencias; G Actions | Responsable de pruebas | SHA probado, job y SHA W | Conservar alcance, cifras y enlaces | Informes disponibles. JaCoCo 80/80 y PMD CPD automatizado |
| EC14 | Guía técnica y decisiones | P README.md y DECISIONS.md | Equipo | SHA y código D | Revisar cambios por PR | Versionados y actualizados |
| EC15 | Planificación, actas, organización y ambos planes | W páginas del apartado 2 | Equipo y coordinación | SHA W por cambio | Historial, revisión y acuerdo | Versionados independientemente |
| EC16 | Peticiones, PR, revisiones y reglas | G Issues, Pull Requests y Rulesets | Autora, revisora y coordinación | Número, SHA, estado y fecha | Conciliar registros al cierre | Disponibles con límites de acceso |
| EC17 | Documentación de uso | P README y W Manual de instalación y de usuario | Equipo | SHA y alcance | Reproducir recorridos | Documentación disponible. Validación integral pendiente |
| EC18 | Entrega | G [releases](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases), [tags](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tags) y notas | Responsable de publicación | Tag, SHA y fecha | Verificar inventario y origen | Releases históricas, cierre de construcción v0.7.0 y transición v1.0.0 |

Los directorios `target/`, los JAR locales y los informes regenerables no forman parte del inventario versionado por el mero hecho de producirse.

Para conservarlos como entregables se propone adjuntarlos con versión, procedencia y suma de comprobación.

## 4. Organización, autoridad y control colectivo

### Responsabilidades existentes

Ana Navamuel Hazas coordina el proyecto y participa en ingeniería y revisión. Las seis integrantes comparten el trabajo técnico.

El acta 07 recoge el reparto de CU, actualizado posteriormente para asignar el CU21 a Celia Zarcero de la Morena.

| Integrante | Casos de uso asignados | Responsabilidad |
|---|---|---|
| Ana Navamuel Hazas | CU03, CU11, CU17 | Coordinación, análisis, diseño, implementación y pruebas |
| María Ramos Campaya | CU06, CU07, CU19 | Análisis, diseño, implementación y pruebas |
| Adriana Rodríguez Delgado | CU02, CU15, CU16, CU20 | Análisis, diseño, implementación y pruebas |
| Cristina Rodríguez Sánchez-Gil | CU00, CU01, CU09, CU18 | Análisis, diseño, implementación y pruebas |
| Lucía Villoldo Jiménez | CU05, CU10, CU12, CU13 | Análisis, diseño, implementación y pruebas |
| Celia Zarcero de la Morena | CU04, CU08, CU14, CU21 | Análisis, diseño, implementación y pruebas |

El [CU21 — Generar estadísticas globales y reportes de uso](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/28), asignado a Celia Zarcero de la Morena, dispone de implementación integrada tanto en cliente como en servidor.

Con su incorporación se completa la integración funcional de los 22 casos de uso previstos.

Cada autora mantiene el código, los modelos, el catálogo de pruebas y el informe de sus casos de uso.

La revisión e integración de los cambios se realiza siguiendo el procedimiento de revisión por pares establecido por el equipo.

Las publicaciones históricas corresponden a LuciaVilloldo (v0.1.0), cristinarodriguez06 (v0.2.0) y Ana-NH (v0.3.0–v0.6.0).

### Funciones colectivas de control de configuración

Las decisiones recogidas en las actas 08–10 sobre arquitectura, replanificación y entregas cubren funciones de CCB.

El equipo evalúa conjuntamente los cambios que afectan a:

- Arquitectura y contratos compartidos.
- Alcance funcional.
- Requisitos no funcionales.
- Planificación y distribución de responsabilidades.
- Controles de calidad.
- Versionado y publicaciones.
- Documentación de entrega.

No se acredita un consejo constituido ni una autoridad de configuración nombrada por separado.

### Propuesta de formalización del CCB

Se propone que el equipo reunido acepte, aplace o rechace cambios de línea base. Coordinación convoca las reuniones y supervisa el registro.

Para cada entrega se designaría una responsable de publicación y una verificadora independiente de la línea base.

El acta debería identificar a ambas y recoger el resultado.

## 5. Gestión de cambios

### Procedimiento de control

1. **Solicitud.** Identificar necesidad y beneficio. Abrir una [issue](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues) con tipo, solicitante, referencia de partida, elementos de configuración, RF y CU afectados y criterio de cierre.

2. **Impacto y decisión.** Evaluar contratos, datos, seguridad, pruebas, regresión, documentación y compatibilidad. Estimar esfuerzo, coste según Planificación, riesgo de actuar o aplazar y efecto en iteración y release. Elevar cambios de alcance al equipo. Registrar decisión, motivos, fecha y versión prevista en acta y DECISIONS.md cuando corresponda.

3. **Preparación.** Para RF nuevos o modificados, enlazar petición, acta, decisión, requisitos, matriz y replanificación antes de asumir el alcance. Asignar responsable, crear rama desde la referencia acordada y diseñar pruebas.

4. **Ejecución.** Implementar y documentar, ejecutar pruebas y abrir PR enlazada. Resolver observaciones, repetir CI y obtener aprobación independiente antes de integrar. Conservar SHA de cabecera y de fusión.

5. **Cierre.** Verificar incorporación en la release, actualizar tablero, informe y documentación, enlazar tag y SHA W, comunicar el resultado y cerrar la petición con evidencia. Si se rechaza o aplaza, conservar justificación y fecha de revisión.

| Tipo | Tratamiento específico |
|---|---|
| Funcionalidad nueva | Distinguir ampliación del alcance de la implementación de un RF ya acordado. |
| Modificación de requisitos | Comparar criterios anteriores y nuevos, consumidores y trazabilidad. |
| Error | Reproducir, corregir y conservar prueba de regresión. |
| Refactorización | Justificar la equivalencia funcional y revisar modelos y dependencias. |
| Planificación | Mantener el calendario anterior y explicar desviaciones, esfuerzo y fechas. |
| Configuración | Contrastar POM, CI, reglas o versiones antes y después y preparar reversión. |
| Documentación | Identificar repositorio, revisar diferencias y registrar el SHA propio de la Wiki cuando proceda. |

### Registro de cambios y variaciones

| Petición | Descripción | Issue | Acta | Decisión | Elementos afectados | Impacto | Estado | Evidencia |
|---|---|---|---|---|---|---|---|---|
| PC-01 | Seguridad, interoperabilidad y continuidad | Sin vínculo único acreditado | 03 aprueba el plan, sin ratificación específica localizada | D-0011 cita PC-01 | EC01–03, 09, 11 | Añade controles y regresión | Trazabilidad parcial | Planificación y Calidad |
| Cambio arquitectónico | Sustituir lógica en mocks por servicios reales | Varias correcciones por CU | 08 | D-0012 | EC01–03, 10–12 | Pausa funcional y refactorización | Acuerdo documentado | [Ejemplo CU00](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/62) |
| Control de cobertura | Hacer bloqueantes los umbrales | [#61](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/61) | 05 y 08 como contexto | Sin decisión específica localizada | EC04 y 13 | Fallo del build bajo mínimos | Issue cerrada | [ad6bc74](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/ad6bc74), [PR #104](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/104) |
| Replanificación | Agrupar las iteraciones y regularizar publicaciones | Sin petición única localizada | 08 y 09 | Acuerdo en actas | EC15 y 18 | Ajuste de calendario y retorno | Aplicada | Planificación |
| Sesiones CU01 | Centralizar admisión y revocación | [#106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106) relacionada con integración | Ratificación no localizada | D-0014 propuesta | EC01–03 y 12 | Cambia la composición de seguridad | Pendiente de ratificar | DECISIONS.md y Calidad |
| Refuerzo de calidad | Elevar cobertura mínima de líneas y ramas al 80 % | — | — | Cambio técnico documentado | EC04, EC07 y EC13 | Refuerzo del control automático | Incorporado | [PR #186](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/186) |
| Análisis de duplicaciones | Incorporar PMD CPD a verify | — | — | Cambio técnico documentado | EC04 y EC13 | Generación automática del informe CPD | Incorporado | [POM raíz](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/pom.xml) |
| Consolidación UML | Completar y actualizar análisis, diseños y secuencias | Varias tareas documentales | — | Adecuación documental | EC10 y EC15 | Mejora de trazabilidad y coherencia | Incorporaciones realizadas y revisión final | [PR #174](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/174), [PR #185](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/185), [PR #186](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/186) |
| Cierre de construcción | Incorporación de CU16, CU11 y CU21 | Issues correspondientes | — | Planificación It7 | EC01–05, EC10–13 y EC18 | Completa los 22 CU | Integrado | [PR #190](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/190) |

D-0011 documenta el adelanto de CU00–CU04 y el retorno al PUD.

D-0013 fija la arquitectura compartida.

Las tareas de implementación no se contabilizan automáticamente como cambios de requisitos.

## 6. Versiones y líneas base

El acta 08 congela la referencia previa a la refactorización.

En las seis primeras releases se ha resuelto la etiqueta anotada hasta su commit y se han leído allí los cuatro POM. Las fechas son de publicación en GitHub.

Los CU representan el incremento de la iteración, no el inventario acumulado. La columna de aprobación identifica el registro disponible.

| Línea base o referencia candidata | Fase | It | Release | Tag | Commit | Fecha | Padre | Cliente | Servidor | Contratos | CU | Evidencia de aprobación | Estado |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Antes de D-0012 | Replanificación | Previa | — | — | [7f03df2](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/7f03df2) | 30/11/26 | 0.1.0-SNAPSHOT | 1.0.0-SNAPSHOT | 1.0.0-SNAPSHOT | Sin módulo | Estado previo | Acta 08 | Congelación acordada |
| Ref. 1 | Elaboración | 1 | [0.1.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.1.0) | v0.1.0 | [cb58b73](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/cb58b73) | 07/12/26 | 0.1.0 | 1.6.0 | 1.0.0 | 0.1.0 | 00, 12, 17, 06, 20, 14 | [#128](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/128) fusionada | Publicada |
| Ref. 2 | Construcción | 2 | [0.2.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.2.0) | v0.2.0 | [2fc0199](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/2fc0199) | 07/12/26 | 0.2.0 | 1.8.0 | 1.2.0 | 0.2.0 | 13, 01 | [#130](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/130) fusionada | Publicada |
| Ref. 3 | Construcción | 3 | [0.3.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.3.0) | v0.3.0 | [cfd7939](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/cfd7939) | 07/12/26 | 0.3.0 | 1.10.0 | 1.4.0 | 0.4.0 | 15, 07 | [#132](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/132) fusionada | Publicada |
| Ref. 4 | Construcción | 4 | [0.4.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.4.0) | v0.4.0 | [ca9cc44](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/ca9cc44) | 07/12/26 | 0.4.0 | 1.12.0 | 1.6.0 | 0.6.0 | 10, 09, 08, 03 | [#134](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/134) fusionada | Publicada |
| Ref. 5 | Construcción | 5 | [0.5.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.5.0) | v0.5.0 | [fb72308](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/fb72308) | 09/12/26 | 0.5.0 | 1.16.0 | 1.8.0 | 0.8.0 | 02, 05, 04 | [#151](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/151) y acta 10 | Publicada |
| Ref. 6 | Construcción | 6 | [0.6.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.6.0) | v0.6.0 | [f363534](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/f363534) | 12/12/26 | 0.6.0 | 1.18.0 | 1.10.0 | 0.10.0 | 18, 19 | [#163](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/163) fusionada | Publicada |
| Ref. 7 | Construcción | 7 | [0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0) | v0.7.0 | [8f0e075](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/8f0e075), referencia de integración | 14/12/26 | 0.7.0 | 1.21.0 | 1.13.0 | 0.13.0 | 16, 11, 21 | [#190](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/190) fusionada | Publicada según información del equipo |
| Ref. 8 | Transición | 8 | [1.0.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.0) | v1.0.0 | [2b8645a](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/2b8645a) | 14/12/26 | 1.0.0 | 1.22.0 | 1.14.0 | 0.14.0 | Producto completo: 22 CU | [#196](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/196) y [#197](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/197) | Publicada |
| Ref. 9 | Transición (hotfix) | — | [1.0.1](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.1) | v1.0.1 | [eb4d16d](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/eb4d16d) | 15/12/26 | 1.0.1 | 1.22.1 | 1.14.1 | 0.14.0 | Lanzador ejecutable; módulo `aplicacion` 1.22.1 | [#202](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/202) y [#203](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/203) | Publicada |

En las seis primeras etiquetas, la referencia al padre en los hijos coincide con la versión raíz, la propiedad de contratos con su módulo y la dependencia de pruebas del servidor con el cliente.

Para v0.7.0 se han coordinado las versiones de los cuatro POM durante la resolución de conflictos de la PR #190.

Una línea base formal requiere alcance, versiones, resultado de revisión y acuerdo de aceptación.

No se localizó un manifiesto que vincule un SHA de Wiki a cada tag. No se asigna retrospectivamente el commit documental más próximo por fecha.

### Reproducción desde un clon independiente

Ejemplo de reproducción de la versión v0.7.0:

```powershell
git fetch --all --tags
git rev-parse "v0.7.0^{commit}"
git show v0.7.0:pom.xml
git show v0.7.0:cliente/pom.xml
git show v0.7.0:servidor/pom.xml
git show v0.7.0:contratos/pom.xml
git switch --detach v0.7.0
mvn -version
mvn clean verify -B
```

El mismo procedimiento se aplica a v1.0.0 y al resto de las versiones publicadas.

Se deben comparar los commits con la tabla, revisar los POM, dependencias, notas, requisitos e informes del mismo alcance y registrar las versiones del entorno y los resultados.

## 7. Git Flow y protección de ramas

| Línea | Procedimiento y evidencia |
|---|---|
| main | Conserva las entregas académicas. Incluye la integración de release/0.7.0 mediante #190. Cada merge no equivale necesariamente a una publicación. |
| develop | Rama predeterminada e integración de incrementos. Contiene los 22 CU integrados. Crear ramas desde una revisión sincronizada e identificar la issue. |
| feature/ | Aislar el trabajo funcional y volver por PR, por ejemplo `feature/CU11-cliente` [#172](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/172). |
| bugfix/ | Corregir errores o refactorizar sobre develop. Ejemplo `bugfix/61-controles-calidad-jacoco` #104. |
| docs/ | Incorporar documentación, diagramas, evidencias y mejoras de trazabilidad mediante PR. Ejemplo [#174](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/174). |
| release/ | Preparar desde el commit elegido, estabilizar POM, probar y abrir PR a main. Incluye las versiones 0.1.0–0.7.0 y la transición a 1.0.0. |
| hotfix/ | Procedimiento previsto para urgencias desde la versión publicada. Corregir, probar, revisar, publicar una nueva versión y propagar a develop. Sin ejemplo observado en la muestra histórica del proyecto principal. |

### Flujo de integración

```mermaid
flowchart TD
    A[Issue y planificación] --> B[develop]
    B --> C[feature o bugfix o docs]
    C --> D[Implementación y pruebas]
    D --> E[Pull Request]
    E --> F[Revisión humana y CI]
    F --> G{Controles superados}
    G -->|No| D
    G -->|Sí| H[Integración en develop]
    H --> I[release]
    I --> J[Versionado y verificación]
    J --> K[Pull Request a main]
    K --> L[main]
    L --> M[Tag y publicación]
    M --> N[Retorno a develop]
```

### Resolución de conflictos

Para resolver conflictos, actualizar la rama de trabajo, conciliar código, contratos, pruebas y versiones, documentar la resolución y volver a verificar la cabecera.

Ejemplos:

- Conciliación histórica con main en [71330cb](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/71330cb).
- Resolución de conflictos de versiones Maven durante la integración de [release/0.7.0 — PR #190](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/190).

En esta última se mantuvieron las versiones correspondientes al nuevo incremento:

| Archivo | Campo | Versión |
|---|---|---|
| pom.xml | Versión padre | 0.7.0 |
| pom.xml | contratos.version | 0.13.0 |
| contratos/pom.xml | Versión propia | 0.13.0 |
| cliente/pom.xml | Versión propia | 1.21.0 |
| servidor/pom.xml | Versión propia | 1.13.0 |
| servidor/pom.xml | Dependencia cliente de pruebas | 1.21.0 |

Los tres módulos mantienen la referencia al padre 0.7.0.

La resolución conserva los controles de calidad y las dependencias del incremento.

La comprobación de la integración corresponde a las ejecuciones de GitHub Actions.

### Política y configuración efectiva

Consulta histórica de:

- [Reglas de main](https://api.github.com/repos/Ana-NH/ISO26-ISO2-3C1.03/rules/branches/main).
- [Reglas de develop](https://api.github.com/repos/Ana-NH/ISO26-ISO2-3C1.03/rules/branches/develop).
- [Ruleset activo 24513862](https://api.github.com/repos/Ana-NH/ISO26-ISO2-3C1.03/rulesets/24513862).

| Control | Política | Configuración observada en la auditoría |
|---|---|---|
| Push directo y PR | Integración mediante PR | Regla pull_request activa para cambios ordinarios, sin acreditar todas las excepciones |
| Force push y borrado | Prohibidos | Reglas non_fast_forward y deletion activas |
| Aprobación | Al menos una humana independiente | required_approving_review_count = 0. Desviación respecto de la política |
| CI | Build satisfactorio antes de fusionar | Sin regla de checks requeridos visible en la consulta realizada |
| Excepciones | Documentar cualquier excepción | Sin acceso autorizado al detalle de protección clásica y actores con bypass |

La política del equipo establece revisión independiente y CI satisfactoria.

Se recomienda reforzar su aplicación mediante controles obligatorios de GitHub.

## 8. Gobernanza de PR y revisión independiente

La autora debe enlazar issue, alcance, pruebas, documentación y riesgos.

Otra integrante inspecciona el cambio, registra observaciones y emite APPROVED antes del merge.

Se exige además CI verde sobre la revisión integrada. Ante cambios posteriores se debe volver a contrastar la cabecera.

No se admite autoaprobación.

### Muestra de PR analizadas

| PR | Autora | Responsable del merge | CI de la PR | Integración independiente | Revisión humana independiente |
|---|---|---|---|---|---|
| [#156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156) | cristinarodriguez06 | Maria-2506 | [Verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48430647537) | CUMPLE | Declarada por el equipo, sin APPROVED registrado |
| [#165](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/165) | adrianarodriguez22 | cristinarodriguez06 | [Verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49154648225) | CUMPLE | Declarada por el equipo, sin APPROVED registrado |
| [#168](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/168) | adrianarodriguez22 | Ana-NH | [Verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49179633678) | CUMPLE | CUMPLE, aprobación formal registrada |
| [#171](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/171) | Ana-NH | LuciaVilloldo | [Verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49194665885) | CUMPLE | Declarada por el equipo, sin APPROVED registrado |

### Resultado de la muestra analizada

| Indicador | Resultado |
|---|---|
| Integración continua satisfactoria | 4/4 (100 %) |
| Integración por una integrante distinta de la autora | 4/4 (100 %) |
| Revisión humana independiente declarada | 4/4 (100 %) |
| Aprobación formal previa registrada en GitHub | 1/4 (25 %) |

El equipo aplica un procedimiento de revisión por pares en el que una integrante distinta de la autora revisa los cambios antes de proceder a su integración.

Como medida de mejora continua, se propone reforzar la trazabilidad de las revisiones mediante el registro explícito de las aprobaciones con APPROVED en GitHub.

La profundidad de una revisión humana no puede deducirse únicamente del merge.

En tres casos de la muestra falta el registro formal exigido, sin poder descartar revisión informal.

Las comprobaciones posteriores deben registrarse con su fecha real y no sustituyen a una aprobación previa.

### Revisión de aportaciones de inteligencia artificial

Las aportaciones generadas mediante herramientas de inteligencia artificial están sujetas a los mismos controles que el resto del código:

- Revisión humana del resultado.
- Coherencia con requisitos, contratos y diseño.
- Validación de pruebas.
- Comprobación de regresiones.
- Revisión de seguridad y mantenibilidad.
- Registro de la contribución cuando corresponda.

La responsabilidad final de la implementación y de su integración corresponde a las integrantes del equipo.

## 9. Construcción con Maven e integración continua

El padre `es.uclm.esi.iso2:radiodiagnostico` agrega tres módulos con empaquetado raíz pom, Java 21 y UTF-8.

Cliente Swing MVC y servidor consumen interfaces y DTO de contratos.

El servidor contiene servicios, dominio, persistencia y adaptadores. Solo depende del cliente en ámbito test.

El cliente usa dcm4che-imageio y el servidor dcm4che-core, ambos 5.34.3.

La resolución requiere acceso a las dependencias, incluido el repositorio de dcm4che.

### Herramientas y versiones

| Herramienta | Versión o configuración | Finalidad |
|---|---|---|
| Java | 21 | Compilación y ejecución |
| Maven | Proyecto multimódulo | Construcción y dependencias |
| JUnit Jupiter | 6.1.3 | Pruebas automatizadas |
| Maven Surefire | 3.5.6 | Ejecución de pruebas |
| JaCoCo | 0.8.16 | Cobertura y control de mínimos |
| Maven PMD Plugin | 3.26.0 | Detección de duplicaciones mediante CPD |
| Maven Site | 3.22.0 | Generación de documentación |
| Maven Project Info Reports | 3.9.0 | Información del proyecto |
| Maven Surefire Report | 3.5.6 | Informes de pruebas |
| Build Helper | 3.6.1 | Incorporación de src/mock/java como fuente de prueba |
| dcm4che | 5.34.3 | Tratamiento de información DICOM |
| GitHub Actions | Ubuntu y Temurin 21 | Integración continua |
| PlantUML y Visual Paradigm | Modelado UML | Análisis y diseño |

Surefire del cliente configura modo headless.

### Integración continua

El flujo Build con Maven ejecuta checkout v7 y setup-java v6 con Temurin 21 en Ubuntu, seguido de:

```powershell
mvn -B verify
```

El flujo se activa en pushes y Pull Requests según la configuración del repositorio.

- [Configuración del workflow](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/.github/workflows/maven.yml).
- [Historial de GitHub Actions](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions).
- [Ejemplo de integración continua del cierre funcional](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49318310385).

Una ejecución satisfactoria solo cubre las comprobaciones activas para el commit correspondiente.

### Controles automáticos de calidad

| Indicador | Configuración histórica | Configuración actual |
|---|---|---|
| Cobertura mínima de líneas | 75 % | 80 % |
| Cobertura mínima de ramas | 65 % | 80 % |
| Incumplimiento de JaCoCo | Bloqueante tras la corrección #61 | Bloqueante |
| Duplicación de código | Objetivo inferior al 3 % | Objetivo inferior al 3 % |
| PMD CPD | Ejecución local | Informe automático en verify |
| Tamaño mínimo de duplicación | Según configuración histórica | 100 tokens |
| Inclusión de tests en CPD | Según medición histórica | Excluidos |
| SonarQube | Previsto | Pendiente de acreditación |

JaCoCo aplica las reglas LINE y BRANCH por BUNDLE evaluado, con `haltOnFailure` activado.

PMD CPD genera el informe de duplicaciones automáticamente durante la fase verify.

El objetivo de duplicación inferior al 3 % debe comprobarse mediante sus resultados, puesto que la ejecución del objetivo `cpd` no constituye por sí misma una regla porcentual bloqueante.

### Resultados de calidad de v0.7.0

| Indicador | Resultado | Umbral | Estado |
|---|---:|---:|---|
| Pruebas superadas | 5.007 | Todas las ejecutadas | CUMPLE |
| Fallos | 0 | 0 | CUMPLE |
| Errores | 0 | 0 | CUMPLE |
| Pruebas omitidas | 0 | 0 | CUMPLE |
| Cobertura de líneas del cliente | 94,43 % | ≥ 80 % | CUMPLE |
| Cobertura de ramas del cliente | 83,04 % | ≥ 80 % | CUMPLE |
| Cobertura de líneas del servidor | 97,37 % | ≥ 80 % | CUMPLE |
| Cobertura de ramas del servidor | 90,50 % | ≥ 80 % | CUMPLE |
| Duplicación global mediante PMD CPD | 2,28 % | < 3 % | CUMPLE |

Fuente: resultados recogidos en el Plan de Gestión de la Calidad y las notas de publicación de v0.7.0.

Estos resultados corresponden al alcance declarado de v0.7.0 y no se atribuyen automáticamente a v1.0.0.

### Construcción y comprobación local

```powershell
mvn -version
mvn clean verify -B
```

Alternativa para ejecución sin interfaz gráfica:

```powershell
mvn "-Djava.awt.headless=true" clean verify
```

Generación específica del informe CPD:

```powershell
mvn org.apache.maven.plugins:maven-pmd-plugin:3.26.0:cpd
```

### Generación de informes para la entrega

El procedimiento solicitado por el profesorado consiste en ejecutar desde la raíz:

```powershell
mvn clean install site site:stage
```

Este comando permite construir e instalar los módulos en el repositorio local de Maven, generar el sitio y reunir los informes.

Los principales resultados se consultan en:

- `cliente/target/surefire-reports/`
- `servidor/target/surefire-reports/`
- `cliente/target/site/jacoco/index.html`
- `servidor/target/site/jacoco/index.html`
- Informes CPD generados por Maven.
- Sitio generado y documentación de los módulos.

Las ejecuciones históricas de CI y los informes de Surefire y JaCoCo se encuentran documentados en la Wiki.

La ejecución completa de `mvn clean install site site:stage` debe quedar acreditada para la candidata final mediante su registro y la comprobación del sitio generado.

### Límites de la construcción

Los JAR locales no acreditan por sí mismos un ejecutable autónomo.

El README y el Manual de instalación y de usuario documentan el procedimiento de construcción y demostración del sistema.

El proyecto utiliza simulaciones académicas y datos en memoria.

La integración de los 22 CU no equivale automáticamente a una aceptación extremo a extremo del producto completo.

La [issue #106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106) recoge aspectos relacionados con la composición y el arranque integrado.

## 10. Versionado semántico

El producto usa MAJOR.MINOR.PATCH en el padre y el prefijo v en etiquetas. Cada módulo tiene versión propia.

La API que debe revisarse comprende interfaces, DTO, tipos y comportamiento observable de contratos y servicios consumidos.

Antes de decidir el incremento se deben comparar firmas, datos, errores y compatibilidad con los consumidores.

| Cambio | Regla para API estable | Aplicación |
|---|---|---|
| MAJOR | Incompatibilidad pública, reiniciar MINOR y PATCH a cero | v1.0.0 identifica la primera entrega estable académica del producto |
| MINOR | Funcionalidad compatible, reiniciar PATCH a cero | Incorporación progresiva de los casos de uso en las iteraciones |
| PATCH | Corrección compatible sin nueva funcionalidad | Correcciones, ajustes y estabilización de módulos |

Las versiones 0.Y.Z identifican el desarrollo inicial del producto.

La convención inicial de arrancar cliente y servidor en 1.0.0-SNAPSHOT no fija el número de contratos.

El equipo incrementa MINOR al incorporar CU y PATCH al corregir, sujeto a comprobar compatibilidad.

El sufijo Maven `-SNAPSHOT` identifica desarrollo mutable y requiere SHA para reproducirlo.

SemVer permite preversiones como `-rc.1` y metadatos `+build.1`, sin efecto de estos últimos en la precedencia.

Una versión publicada se conserva inmutable. Cualquier corrección posterior se entrega mediante una nueva versión.

## 11. Releases y entregables

### Procedimiento de publicación

1. Seleccionar CU e incidencias comprometidos.
2. Identificar la candidata y crear release/X.Y.Z desde el SHA acordado.
3. Coordinar las cuatro versiones y retirar SNAPSHOT.
4. Construir en limpio y revisar pruebas, cobertura, duplicaciones y riesgos.
5. Completar las comprobaciones FCA y PCA correspondientes.
6. Abrir PR a main y registrar la revisión.
7. Resolver los conflictos y repetir las comprobaciones afectadas.
8. Comprobar el árbol realmente fusionado.
9. Etiquetar el commit y publicar notas, inventario, instrucciones y limitaciones.
10. Comunicar la versión al equipo.
11. Reintegrar los ajustes en develop.
12. Preparar el siguiente SNAPSHOT cuando proceda.
13. Actualizar actas, issues, planificación y Wiki.

### Histórico de entregas

Las cifras siguientes corresponden a resultados históricos declarados en notas o actas, sin atribuirlos a una nueva ejecución del tag.

| Entrega | Evidencia y limitaciones | Retorno y control de aprobación |
|---|---|---|
| v0.1.0 | Notas indican 100 % de pruebas superadas. Arquitectura y primeras operaciones. | #128 sin revisión formal registrada. Retorno conjunto según acta 09. |
| v0.2.0 | Acta 09 registra 1529 pruebas. Las notas separan la acreditación manual pendiente. | #130 sin revisión formal registrada. Retorno conjunto. |
| v0.3.0 | 1866 pruebas en notas y acta 09. La regularización posterior de cobertura #61 aún no está en este tag. | #132 sin revisión formal registrada. Retorno conjunto. |
| v0.4.0 | 2640 pruebas. Incluye la corrección #61. Verificación manual del visor CU09 parcial. | #134 sin revisión formal registrada. [#136](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/136) y [#137](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/137) devuelven el trabajo y preparan 0.5.0-SNAPSHOT. |
| v0.5.0 | [#150](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/150) cerrada. Acta 10 registra 3523/3523 y CPD 0,49 %. | El acta declara aprobación independiente de #151. GitHub devuelve cero revisiones formales. Retorno [#152](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/152) y [#153](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/153) a 0.6.0-SNAPSHOT. |
| v0.6.0 | [#161](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/161). Las notas históricas indican 2928 pruebas de servidor y contienen campos provisionales. | [#162](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/162) integró fe9c216 con SNAPSHOT. #163 incorporó versiones definitivas, [CI verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48874167953). Ambas sin revisión formal registrada. |
| v0.7.0 | Cierre funcional de los 22 CU. Incorporación de CU16, CU11 y CU21. 5.007 pruebas superadas, cobertura superior al 80 % y duplicación global del 2,28 %. | [#190](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/190) fusionada en main. Publicación según información del equipo. Verificar retorno y correspondencia del tag. |
| v1.0.0 | Entrega final del producto, documentación, pruebas, modelos UML, manual y evaluación del cumplimiento. | Versión de transición. Conservar PR, tag, resultados y aceptación definitiva. |
| v1.0.1 | Hotfix: módulo `aplicacion`, lanzador y JAR ejecutable `radiodiagnostico-1.0.1.jar` (#106). | PATCH sobre v1.0.0. Rama `hotfix/1.0.1-lanzador` desde `main`, PR #202 a `main` y PR #203 a `develop`. |

El acta 09 explica la publicación retrospectiva de las primeras cuatro versiones el 07/12 y el retorno único desde release/0.4.0.

En v0.6.0 la diferencia entre las dos fusiones afecta a los cuatro POM. La comprobación histórica de ascendencia dejó abierta una posible conciliación equivalente por otros commits.

La integración de v0.7.0 en main incorpora la resolución de conflictos de versiones Maven y completa el incremento correspondiente a la iteración 7.

### Resumen del Release Plan

| Iteración | Versión | Contenido | Estado |
|---|---|---|---|
| It1 | v0.1.0 | CU00, CU12, CU17, CU06, CU20, CU14 | Publicada |
| It2 | v0.2.0 | CU13, CU01 | Publicada |
| It3 | v0.3.0 | CU15, CU07 | Publicada |
| It4 | v0.4.0 | CU10, CU09, CU08, CU03 | Publicada |
| It5 | v0.5.0 | CU02, CU05, CU04 | Publicada |
| It6 | v0.6.0 | CU18, CU19 | Publicada |
| It7 | v0.7.0 | CU16, CU11, CU21 | Publicada según información del equipo. Cierre de construcción |
| It8 | v1.0.0 | Transición y entrega del producto completo | Versión de entrega final |
| Hotfix | v1.0.1 | Lanzador ejecutable del producto completo | Corrección de la versión de entrega |

### Contenido de la entrega final

La entrega académica comprende:

- Código fuente del cliente, servidor y contratos.
- Configuración Maven y GitHub Actions.
- Requisitos funcionales y no funcionales.
- Modelos de análisis y diseño.
- Diagramas de casos de uso, clases y secuencias.
- Mockups y documentación de interfaz.
- Catálogos de pruebas y matrices de combinaciones.
- Pruebas automatizadas JUnit.
- Informes Surefire, JaCoCo y PMD CPD.
- Planificación y seguimiento.
- Plan de Gestión de la Calidad.
- Plan de Gestión de la Configuración.
- Matriz de trazabilidad.
- Manual de instalación y de usuario.
- Actas y decisiones.
- Autoevaluaciones individuales.
- Evaluación final del cumplimiento.

Las seis primeras releases no contienen archivos adjuntos propios según la comprobación histórica.

El código se puede recuperar mediante los tags y los archivos fuente generados por GitHub.

La publicación de código fuente no acredita por sí misma la existencia de un instalador autónomo ni una aceptación hospitalaria.

### Enlaces a las entregas

- [Release v0.1.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.1.0).
- [Release v0.2.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.2.0).
- [Release v0.3.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.3.0).
- [Release v0.4.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.4.0).
- [Release v0.5.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.5.0).
- [Release v0.6.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.6.0).
- [Release v0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0).
- [Historial completo de releases y entrega final](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases).

## 12. Registro y estado de configuración

El historial y [las PR](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pulls) identifican cambios e integración.

Las issues conservan solicitudes y tareas. El tablero Kanban aparece en las actas 01, 03 y 10.

Los hitos utilizados proceden de Planificación y Releases.

El estado actual del tablero y de los milestones debe contrastarse durante el cierre.

### Trazabilidad de una selección de cambios de cliente

Las decisiones dan contexto técnico. No se presupone una resolución individual del CCB por cada tarea.

Los SHA antes y después de la flecha son la cabecera de la PR y su fusión en develop.

En la auditoría histórica se verificó la ascendencia de cada fusión respecto del tag indicado mediante `git merge-base --is-ancestor`.

| RF y evidencia | Issue y decisión relacionada | Rama, SHA e integración | Revisión y CI | Entrega |
|---|---|---|---|---|
| [RF00 · CU00](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#71-cu00--autenticación-sso) | [#7](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/7), [#74](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/74) relacionada, D-003 | feature/CU00-cliente · 2df4787 → 813314f · [#75](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/75) | Ana-NH aprobó a las 18:11 UTC del 02/12 antes del merge a las 18:13. [CI verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/46931517346) | v0.1.0 |
| [RF01 · CU01](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#72-cu01--consultar-y-gestionar-sus-citas-programadas) | [#8](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/8), [#95](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/95), D-006 y propuesta D-0014 | feature/CU01-cliente · 6cc7778 → 553f1d7 · [#96](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/96) | Sin APPROVED. Informes § 5.17 acredita verify local. La CI citada corresponde a a63a629, no se verificó CI de 6cc7778 | v0.2.0 |
| [RF09 · CU09](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#710-cu09--crear-y-consultar-informes-e-imágenes-médicas) | [#16](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/16), [#114](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/114), D-0013 | feature/CU09-cliente · 0c3a715 → 1ac80fd · [#115](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/115) | Sin APPROVED, [CI verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47656442352) | v0.4.0 |
| [RF18 · CU18](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#718-cu18--gestionar-roles-y-permisos-de-usuarios) | [#25](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/25), [#155](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/155), D-0013 y PC-01 | feature/CU18-cliente · bf7ffb4 → 8fe585a · [#156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156) | Sin APPROVED, CI verde en apartado 8 | v0.6.0 |

### Integración de los últimos casos de uso

| Caso de uso | Servidor | Cliente | Incremento | Estado |
|---|---|---|---|---|
| CU16 | [PR #165](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/165) | [PR #168](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/168) | v0.7.0 | Integrado |
| CU11 | [PR #171](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/171) | [PR #172](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/172) | v0.7.0 | Integrado |
| CU21 | [PR #175](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/175) | [PR #180](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/180) | v0.7.0 | Integrado |

### Estado global

| Elemento | Estado |
|---|---|
| Casos de uso previstos | 22 |
| Casos de uso integrados en servidor | 22/22 |
| Casos de uso integrados en cliente | 22/22 |
| Integración funcional de los CU | 100 % |
| Modelos de diseño cliente y servidor | Disponibles para los 22 CU |
| Modelos de análisis, secuencias y mockups | Revisión y consolidación final |
| Controles automáticos de calidad | Configurados |
| Pruebas superadas en v0.7.0 | 5.007 |
| Cobertura de líneas y ramas | Superior al 80 % en ambos módulos |
| Duplicación global | 2,28 % en v0.7.0 |
| Documentación del proyecto | Disponible y actualizada para el cierre |
| Iteración 7 | Integración funcional completada |
| Iteración 8 | Transición y entrega final |
| Aceptación formal del producto completo | Pendiente de acreditación definitiva |

Las issues #74, #114 y #155 figuraban abiertas en la auditoría histórica pese a las PR relacionadas.

Se deben verificar sus criterios de cierre antes de cambiar su estado.

Los apartados 5, 6, 8, 11 y 12 constituyen un informe distribuido de estado.

Para cada nueva entrega se propone registrar también la revisión W, el inventario de archivos y las excepciones aceptadas.

## 13. Auditorías de configuración

La verificación funcional (FCA) determina si el incremento satisface el alcance acordado.

La verificación física (PCA) determina qué se entrega y si se puede reconstruir.

Se deben aplicar ambas listas a la candidata y repetir los puntos afectados tras cualquier cambio.

Registrar versión, responsable, fecha, evidencia, discrepancia, acción y decisión de cierre.

### FCA · lista de aceptación

- [ ] Conciliar matriz RF–CU, RNF y alcance de release con implementación del cliente, servidor y contratos.
- [ ] Comparar resultados esperados con pruebas unitarias, integración y regresión de la misma revisión. Justificar omisiones.
- [ ] Reproducir recorridos manuales por perfil, incluidos errores, permisos y recuperación. Separar simulación y entorno real.
- [ ] Conciliar incidencias, correcciones, limitaciones y riesgos residuales con Calidad e Informes.
- [ ] Registrar aceptación o rechazo del alcance, persona responsable y condiciones para repetir la auditoría.

### Resultado de la comprobación documental FCA

| Criterio | Resultado | Estado |
|---|---|---|
| Implementación de RF | 22 CU integrados en servidor y cliente | CUMPLE |
| Trazabilidad RF–CU | Matriz y documentación por caso de uso | CUMPLE PARCIALMENTE hasta conciliación final |
| Pruebas unitarias y de integración | Evidencias disponibles en repositorio y Wiki | ACREDITADO DOCUMENTALMENTE |
| Regresión | 5.007 pruebas superadas en v0.7.0 | CUMPLE en el alcance declarado |
| Cobertura de líneas del cliente | 94,43 % | CUMPLE |
| Cobertura de ramas del cliente | 83,04 % | CUMPLE |
| Cobertura de líneas del servidor | 97,37 % | CUMPLE |
| Cobertura de ramas del servidor | 90,50 % | CUMPLE |
| Duplicación de código | 2,28 % | CUMPLE en v0.7.0 |
| Pruebas manuales | Evidencias por CU | Revisar recorrido integrado |
| Seguridad y permisos | Controles y pruebas específicas | Verificar alcance final |
| Aceptación formal | Requiere registro de cierre | Pendiente de acreditación |

**FCA parcialmente acreditada.**

La integración de los 22 casos de uso, los resultados automatizados y sus evidencias permiten acreditar el avance funcional y el cumplimiento de los objetivos cuantitativos de v0.7.0.

La aceptación formal requiere evaluar la versión final como producto integrado.

### PCA · lista de aceptación

- [ ] Identificar todos los EC comprometidos mediante tag, SHA P, SHA W y versiones de dependencias y herramientas.
- [ ] Verificar padre, módulos, dependencias cruzadas, configuración de CI y ausencia de SNAPSHOT en la entrega estable.
- [ ] Comparar código, diagramas, requisitos, informes y notas con la revisión publicada.
- [ ] Reconstruir en limpio siguiendo instrucciones, comprobar arranque y contrastar contenido, origen y sumas de los entregables.
- [ ] Documentar desviaciones y archivos ausentes, comprobar el retorno a develop y registrar la resolución independiente.

### Resultado de la comprobación documental PCA

| Criterio | Resultado | Estado |
|---|---|---|
| Código fuente | Versionado en Git | CUMPLE |
| Configuración Maven | Cuatro POM coordinados | CUMPLE para las referencias comprobadas |
| Versiones históricas | Seis tags y 24 POM contrastados | CUMPLE para la muestra |
| Integración de v0.7.0 | PR #190 fusionada | CUMPLE para integración |
| Documentación | Wiki y documentación técnica disponibles | Actualizada para el cierre |
| Modelos UML | Repositorio y catálogo de diagramas | Conciliación final |
| Automatización | Workflow Maven versionado | CUMPLE |
| Controles de calidad | JaCoCo 80/80 y PMD CPD | CUMPLE en configuración |
| Reproducción de la entrega | Procedimiento documentado | Verificación final |
| Manifiesto de entrega | Asociación completa de tag, SHA P y SHA W | Pendiente de acreditación |

**PCA parcialmente acreditada.**

Se han contrastado los elementos de configuración históricos y la integración del incremento 7.

La auditoría formal final requiere completar el inventario, comprobar la versión de entrega y registrar su aceptación.

No se ha localizado un informe firmado de FCA o PCA formal concluida.

## 14. Planificación, agenda y recursos

Se conserva la distinción entre las 22 iteraciones funcionales iniciales y la replanificación recogida en Planificación.

Las fechas, estimaciones e imputaciones se consultan en dicha página.

No se asignan horas nuevas a controles sin estimación aprobada.

| Fase o iteración | Actividad | Responsable | Recursos | Producto de trabajo | Momento | Estado |
|---|---|---|---|---|---|---|
| Inicio · It0 | Acordar repositorio, roles, reglas y planes | Equipo y coordinación | GitHub, Wiki | Actas 01–03 | Arranque | Documentado |
| Elaboración · It1 | Estabilizar arquitectura y contratos | Autoras y revisoras | Git, Maven, Java 21 | v0.1.0 | Cierre de elaboración | Publicada |
| Construcción · It2–6 | Integrar CU, comprobar dependencias, versionar y liberar | Equipo y responsable de release | PR, Actions y Wiki | v0.2.0–v0.6.0 | Cierre de incremento | Publicadas |
| Construcción · It7 | Conciliar CU16, CU11 y CU21 | Autoras y coordinación | Issues, modelos y pruebas | v0.7.0 | Antes de transición | Integración completada |
| Cada iteración | Fijar referencia, asignar tareas, revisar riesgos e impacto | Equipo | Planificación y tablero | Alcance e issues | Inicio | Evidencia disponible |
| Cada CU | Aislar cambios y actualizar modelos, código y catálogo | Autora y revisora | VS Code, Git, PlantUML, Visual Paradigm | Rama e incremento | Durante desarrollo | 22 CU integrados |
| Integración | Revisar, probar y registrar aprobación | Otra integrante | Maven, JUnit, Surefire, JaCoCo, PMD CPD y CI | PR, SHA e informe | Antes del merge | Controles aplicados con desviaciones de registro formal |
| Cada release | Ejecutar FCA y PCA, aprobar, publicar, comunicar y reintegrar | Equipo y responsable designada | Tags, releases y actas | Expediente de versión | Cierre | Evidencia parcial |
| Transición · It8 | Probar producto conjunto, instrucciones y entrega | Equipo y verificación independiente | Candidata y listas del apartado 13 | v1.0.0 y aceptación | Entrega final | Documentación de cierre y evaluación final |

D-001 recoge Visual Studio Code y GitHub Copilot Chat.

D-005 establece la intervención humana en RADIT.

La integrante responsable debe inspeccionar las aportaciones de IA y sus pruebas.

No se presume que toda contribución haya sido revisada por existir un merge.

## 15. Limitaciones y mantenimiento

### Seguimiento y mantenimiento del plan

Coordinación mantiene el plan con las responsables de los elementos.

Se propone revisarlo:

- Al cerrar cada iteración.
- Tras cada publicación.
- Al cambiar la arquitectura.
- Al modificar las políticas de integración.
- Al incorporar herramientas o dependencias.
- Al cambiar responsabilidades o alcance.
- Al detectar desviaciones en auditorías.

Registrar la propuesta en issue, revisar impacto, acordar cambios en reunión y guardar acta y decisión cuando proceda.

Contrastar la última Wiki antes de editar.

Registrar fecha, autora, motivo, SHA anterior y nuevo y actualizar los enlaces de entrega.

Conservar las versiones históricas.

### Conciliaciones realizadas durante el cierre

| Actuación | Estado |
|---|---|
| Actualización del README | Realizada |
| Actualización de planificación | Actualizada para el cierre |
| Incorporación de CU16, CU11 y CU21 | Realizada |
| Integración de los 22 CU | Realizada |
| Elevación de cobertura mínima al 80 % de líneas y ramas | Realizada |
| Automatización del informe PMD CPD | Realizada |
| Incorporación de nuevos diagramas UML | Realizada mediante PR documentales |
| Resolución de conflictos de versiones v0.7.0 | Realizada mediante PR #190 |
| Objetivo de cobertura | Alcanzado en v0.7.0 |
| Objetivo de duplicación | Alcanzado en v0.7.0 |
| Actualización de los planes de calidad y configuración | Realizada en la revisión documental |

### Conciliaciones y verificaciones finales

1. Reforzar la aprobación formal y CI requerida en ambas ramas. Revisar excepciones con administración.

2. Verificar el retorno de las releases, las versiones de desarrollo siguientes y el cierre de las incidencias de publicación.

3. Mantener la correspondencia de CU14 con v0.1.0 y CU16 con It7, conservando el histórico de la replanificación.

4. Conciliar los informes de pruebas de CU16, CU11 y CU21 con las evidencias finales.

5. Completar la revisión de modelos UML, secuencias y mockups de todos los casos de uso.

6. Confirmar la trazabilidad de PC-01 y la ratificación de D-0014.

7. Verificar la composición integrada recogida en #106.

8. Contrastar el tag y SHA de v0.7.0 con su publicación y registrar los tags, SHA, notas y resultados definitivos de v1.0.0.

9. Registrar el manifiesto y las comprobaciones FCA y PCA correspondientes a la entrega final.

10. Mantener diferenciadas la integración funcional, la publicación de una versión y la aceptación formal del producto.

## 16. Matriz de cumplimiento docente

### Criterios de evaluación

- **CUMPLE:** existe evidencia suficiente para el criterio indicado.
- **CUMPLE PARCIALMENTE:** existe evidencia, pero el alcance está incompleto.
- **PENDIENTE DE VERIFICACIÓN:** la evidencia disponible no permite concluir.
- **NO CUMPLE:** existe una desviación demostrada.
- **NO APLICA:** el criterio no resulta aplicable a la situación examinada.

Describir un procedimiento no acredita que se haya ejecutado.

### Cumplimiento documental del plan

| Criterio | Apartado | Evidencia | Estado | Acción pendiente |
|---|---|---|---|---|
| Plan 1 · Introducción | 1–2 | Alcance, organización, entorno y términos | CUMPLE | — |
| Plan 2 · Identificación | 3 | Criterios e inventario EC01–18 | CUMPLE | — |
| Plan 3 · Límites y supuestos | 1, 7, 15 | Simuladores y accesos delimitados | CUMPLE | — |
| Plan 4 · Autoridad | 4 | Coordinación y acuerdos | CUMPLE PARCIALMENTE | Ratificar mandato formal |
| Plan 5 · Organización | 4 | Equipo y autoría por CU | CUMPLE | — |
| Plan 6 · Responsabilidades | 3–4 | Funciones y ejemplos de publicación | CUMPLE PARCIALMENTE | Designar verificación por versión |
| Plan 7 · Políticas y procedimientos | 5–13 | Flujos, controles y excepciones identificados | CUMPLE | — |
| Plan 8 · Agenda y recursos | 14 | Fases, herramientas y referencia de esfuerzo | CUMPLE | — |
| Plan 9 · Mantenimiento | 15 | Procedimiento propuesto | CUMPLE PARCIALMENTE | Ratificar responsable y revisión |

### Cumplimiento efectivo de los procedimientos y productos de trabajo

| Criterio | Apartado | Evidencia | Estado | Acción pendiente |
|---|---|---|---|---|
| Actividad 1 · Cambios | 5 | Acta 08, D-0012, #61 y refuerzo de calidad | CUMPLE PARCIALMENTE | Completar impacto y decisión de PC-01 |
| Actividad 2 · Versiones | 6–7, 10 | Tags, POM, historial y PR #190 | CUMPLE PARCIALMENTE | Verificar compatibilidad y retorno final |
| Actividad 3 · Construcción | 9 | Flujo Maven, CI y controles automáticos | CUMPLE PARCIALMENTE | Probar ejecutable integrado |
| Actividad 4 · Liberaciones | 11 | Releases históricas y cierre de construcción | CUMPLE PARCIALMENTE | Completar expediente final |
| RP1 · Elementos gestionados | 3 | Fuentes y documentos identificados | CUMPLE PARCIALMENTE | Controlar entradas externas y entregables |
| RP2 · Líneas base | 6 | Congelación 7f03df2, tags y referencias | CUMPLE PARCIALMENTE | Asociar SHA W y aceptación a cada versión |
| RP3 · Control de cambios | 5, 8 | Issues y PR con desviaciones | CUMPLE PARCIALMENTE | Exigir aprobación formal |
| RP4 · Estado disponible | 11–12 | Git, informes, issues y notas | CUMPLE PARCIALMENTE | Conciliar estados y tablero |
| RP5 · Auditorías | 13 | Contraste documental FCA y PCA | CUMPLE PARCIALMENTE | Registrar auditorías formales |
| RP6 · Control y aprobación de entregas | 6, 11 | PR a main y releases | CUMPLE PARCIALMENTE | Acreditar autorización y contenido final |
| Producto 1 · Plan | 1–17 | Página e historial de Wiki | CUMPLE | Mantener actualizado |
| Producto 2 · Procedimientos | 5–11 | Política existente y actas | CUMPLE | Ratificar ampliaciones propuestas |
| Producto 3 · Registro de configuración | 3, 12 | Historial distribuido Git y GitHub | CUMPLE | Mantener vínculos |
| Producto 4 · Líneas base | 6 | Acta 08 y referencias históricas | CUMPLE PARCIALMENTE | Registrar aceptación completa |
| Producto 5 · Peticiones de cambio | 5 | PC-01, issues y decisiones | CUMPLE PARCIALMENTE | Enlazar registros incompletos |
| Producto 6 · Informe de estado | 6, 11–12 | Versiones, PR, 22 CU y desviaciones | CUMPLE PARCIALMENTE | Completar expediente de transición |
| Producto 7 · Informe de evaluación | 13 | Resultados documentales y listas | CUMPLE PARCIALMENTE | Emitir dictamen formal |
| Producto 8 · Informe de entrega | 11 | Notas de releases y documentación | CUMPLE PARCIALMENTE | Completar expediente de entrega final |
| Git Flow y retorno | 7, 11 | Ramas, PR de retorno y release/0.7.0 | CUMPLE PARCIALMENTE | Verificar retorno final |
| Uso de hotfix en la muestra | 7 | Sin rama o incidente urgente identificado en la muestra | NO APLICA | Reevaluar si se produce |
| SemVer y API | 6, 10 | Versionado de producto y módulos | CUMPLE PARCIALMENTE | Comparar API entre revisiones |
| Integración continua de las PR analizadas | 8 | CI satisfactoria en 4/4 PR de la muestra | CUMPLE | Mantener el control |
| Integración por una integrante distinta de la autora | 8 | 4/4 fusiones independientes | CUMPLE | Conservar el registro |
| Aprobación formal independiente previa | 8 | APPROVED previo en 1/4 de la muestra | NO CUMPLE EN LA MUESTRA | Reforzar registro formal |
| Configuración automática de aprobación obligatoria | 7 | Mínimo configurado en 0 en auditoría histórica | NO CUMPLE EN LA CONFIGURACIÓN AUDITADA | Exigir al menos una aprobación |
| Configuración automática de checks obligatorios de CI | 7 | Sin checks obligatorios visibles en la auditoría | NO CUMPLE EN LA CONFIGURACIÓN AUDITADA | Exigir CI satisfactoria |
| Build automatizado y pruebas | 8–9 | Workflow y ejecuciones satisfactorias | CUMPLE | Mantener el control |
| Cobertura automática de líneas | 9 | Umbral bloqueante del 80 % | CUMPLE EN CONFIGURACIÓN | Conservar resultados finales |
| Cobertura automática de ramas | 9 | Umbral bloqueante del 80 % | CUMPLE EN CONFIGURACIÓN | Conservar resultados finales |
| Análisis de duplicaciones | 9 | PMD CPD 3.26.0 en verify; 2,28 % en v0.7.0 | CUMPLE EN v0.7.0 | Contrastar resultados de v1.0.0 |
| Ejecutable, documentación y almacenamiento | 9, 11 | JAR de módulos y manual | CUMPLE PARCIALMENTE | Comprobar arranque integral |
| FCA | 13 | Trazas por CU y resultados de Calidad | CUMPLE PARCIALMENTE | Validar versión final |
| PCA | 6, 13 | 24 POM históricos contrastados e integración v0.7.0 | CUMPLE PARCIALMENTE | Verificar documentación e integridad final |
| Entrega · Implementación funcional | 12 | 22/22 CU en cliente y servidor | CUMPLE | Mantener regresión |
| Entrega · RF, RNF y cambios | 5, 12 | Matriz, Calidad y PC-01 | CUMPLE PARCIALMENTE | Completar cadena de decisión |
| Entrega · Equivalencia, límites, errores y combinaciones | 3, 13 | Catálogos y matrices de pruebas | CUMPLE PARCIALMENTE | Conciliar todos los CU |
| Entrega · JUnit 6, Surefire, JaCoCo y mínimo docente | 9, 13 | POM, controles 80/80 y 5.007 pruebas superadas | CUMPLE EN v0.7.0 | Conservar mediciones de v1.0.0 |
| Entrega · CI verde en cada PR y evidencias | 8, 12 | Muestra satisfactoria | CUMPLE PARCIALMENTE | Contrastar historial completo |
| Entrega · Modelos de análisis y diseño | 3, 12 | PlantUML, Visual Paradigm y catálogo UML | CUMPLE PARCIALMENTE | Conciliar documentación final |
| Entrega · Aceptación final | 11, 13 | Versiones v1.0.0 y v1.0.1, JAR ejecutable y [matriz de aceptación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v1.0.1/docs/pruebas/Transicion-1.0.1.md) | CUMPLE | Aceptación manual del JAR con las cuentas de demostración el 15/12/2026 |

### Resumen del cumplimiento

| Área | Resultado |
|---|---|
| Identificación de elementos de configuración | EC01–EC18 identificados |
| Control de versiones | Git, tags y releases |
| Gestión de cambios | Issues, PR, actas y decisiones |
| Estrategia de ramas | Git Flow |
| Construcción automatizada | Maven multimódulo |
| Integración continua | GitHub Actions |
| Implementación funcional | 22/22 CU en cliente y servidor |
| Regresión automatizada | 5.007 pruebas superadas en v0.7.0 |
| Cobertura | Objetivos alcanzados en v0.7.0 |
| Duplicación | Objetivo alcanzado en v0.7.0 |
| Documentación | Repositorio y Wiki actualizados para el cierre |
| Auditorías de configuración | Acreditación documental parcial |
| Aceptación final | Requiere evidencia de la versión integrada |

## 17. Conclusiones

El Plan de Gestión de la Configuración establece un procedimiento común para identificar, versionar, controlar, revisar y reproducir los elementos que componen el Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica.

Durante el desarrollo se ha consolidado una arquitectura Maven multimódulo, una estrategia Git Flow, un sistema de integración continua y un conjunto de controles de calidad automatizados.

El equipo ha completado la integración de los 22 casos de uso previstos, tanto en cliente como en servidor, y ha reforzado los controles de cobertura y duplicación.

La gestión de versiones permite conservar el historial de los incrementos, relacionar las modificaciones con sus correspondientes Pull Requests y recuperar las referencias publicadas.

La documentación de requisitos, análisis, diseño, implementación, pruebas y planificación se mantiene distribuida entre el repositorio y la Wiki, permitiendo la trazabilidad de los productos de trabajo.

Como resultado del cierre de construcción, la versión v0.7.0 incorpora los últimos casos de uso y constituye la referencia previa a la transición.

Los resultados recogidos en el Plan de Calidad acreditan, para el alcance declarado de v0.7.0:

- 22 casos de uso integrados en cliente y servidor.
- 5.007 pruebas automatizadas superadas.
- Ausencia de fallos, errores y omisiones.
- Cobertura de líneas y ramas superior al 80 %.
- Duplicación global del 2,28 %, inferior al límite interno del 3 %.

La versión v1.0.0 corresponde a la entrega final académica del producto, cuyo expediente recoge el código, los modelos, las pruebas, los informes, la documentación y las limitaciones conocidas.

Los resultados de v0.7.0 deben mantenerse diferenciados de las mediciones específicas de v1.0.0.

Las principales oportunidades de mejora se centran en formalizar las aprobaciones independientes, reforzar las reglas automáticas de protección, consolidar la trazabilidad documental y registrar las auditorías de aceptación final.

La gestión de la configuración constituye así un elemento transversal del proyecto que facilita el mantenimiento, la evolución y la reproducibilidad del sistema.

## Hotfix v1.0.1 (15/12/2026)

La v1.0.0 se publicó sin un lanzador único del producto completo ([issue #106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106)). Como la corrección afectaba a una versión ya publicada en `main`, se aplicó el flujo de **hotfix** de Git Flow:

1. Rama `hotfix/1.0.1-lanzador` creada desde `main` (v1.0.0).
2. Cambios: nueva fábrica `AplicacionCliente.completa(...)` en el cliente, nuevo módulo Maven `aplicacion` con `Lanzador`, `Entorno`, `Datos` y `SesionEscritorio`, y empaquetado con maven-shade en `radiodiagnostico-1.0.1.jar` (decisión D-0015).
3. Versiones (PATCH, Semantic Versioning): padre 1.0.1, servidor 1.14.1, cliente 1.22.1, aplicacion 1.22.1; contratos se mantiene en 0.14.0 porque no cambia.
4. Integración en `main` mediante el [PR #202](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/202) con la integración continua en verde, y etiqueta y release [v1.0.1](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.1) con el JAR adjunto.
5. Retorno a `develop` mediante el [PR #203](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/203), conservando las versiones `-SNAPSHOT` de `develop` e incorporando el módulo `aplicacion`.

La línea base de configuración entregada queda identificada por la etiqueta `v1.0.1` (commit `eb4d16d` en `main`).
