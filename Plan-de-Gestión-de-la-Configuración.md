**Resumen ejecutivo**

El equipo gestiona el código y la Wiki en dos repositorios Git independientes. Se han contrastado seis releases, sus etiquetas anotadas y los cuatro POM de cada versión. En las cuatro PR examinadas por el Plan de Calidad se confirman CI satisfactoria y fusión por otra integrante. Solo #168 registra aprobación independiente previa. El ruleset exige PR, pero configura cero aprobaciones mínimas y no incluye checks obligatorios. Quedan abiertos el control del retorno de v0.6.0, la composición ejecutable, las auditorías de entrega y la aceptación final.

## 1. Objetivo y alcance

Este plan identifica qué se cambia, quién lo decide y cómo reconstruir y verificar cada incremento del Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM. Abarca software, pruebas, documentación, dependencias y entregas del grupo 3C1.03 de ISO II, UCLM 2026/2027. La relación con SSO, HCE, admisión y RIS/PACS se limita a contratos y simuladores académicos. No se acredita un despliegue asistencial ni dependencia de otro proyecto productivo.

**Corte documental del 14/12/2026.** [Proyecto](https://github.com/Ana-NH/ISO26-ISO2-3C1.03) en [develop a4301d4](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/a4301d4) y [main f363534](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/f363534). Wiki en master `7371d1a964490369da833ee29af7892ef6cca788`, con el Plan de Calidad actualizado en `06df4bc`. Las verificaciones de este plan son documentales y de historial. No se han repetido builds ni pruebas. Las instrucciones de control indican el procedimiento previsto. Las tablas identifican lo comprobado y sus límites.

## 2. Referencias y conceptos

Se aplican los extractos facilitados de *T.2.01.v.1.15(2).pdf*, pp. 7–13, 21–25 y 35–36, y los criterios conocidos de la entrega del 15/12/2026. IEEE 828 orienta la organización del plan. No se acredita una evaluación formal contra la norma. No se localizaron los trabajos teóricos entregados ni el PDF original en los árboles revisados.

- [Inicio](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Inicio), [equipo](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Equipos-y-roles), [actas de reuniones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Actas-de-reuniones) y [autoevaluación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Autoevaluación-y-experiencia). La antigua página Actas, que solo contenía un encabezado en su última revisión, fue retirada en `7371d1a`.
- [Requisitos y CU](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso), [planificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación), [decisiones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Decisiones), [registro de decisiones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/DECISIONS.md), [calidad](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Calidad), [informes](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas) y [README](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/README.md).

| Concepto | Aplicación al proyecto |
|---|---|
| Elemento de configuración (Configuration Item) | Unidad que se identifica, versiona, revisa y recupera individualmente o dentro de una configuración. |
| Codeline e incremento | El historial de una rama muestra la evolución de sus componentes. Cada iteración incorpora o modifica código, modelos, pruebas y documentación. |
| Línea base (baseline) y petición (Change Request) | Conjunto de versiones revisado y aprobado como referencia. Modificarlo requiere una solicitud trazable y una decisión. Un tag identifica una revisión concreta. |
| Autoridad de configuración y CCB | La primera planifica y supervisa el proceso. El consejo de control evalúa cambios. El § 4 distingue funciones observadas y mandatos pendientes. |
| Build, release y Release Plan | Maven ensambla una revisión. GitHub publica una versión identificada. Planificación §§ 2–4 y el § 11 de este plan relacionan contenido, calendario, impactos y comunicaciones. |
| Registro de configuración | Git, GitHub y Wiki distribuyen la información de estado. No se ha identificado una CMDB específica. |

## 3. Inventario de elementos de configuración

Se controla todo elemento cuya modificación pueda alterar el comportamiento, la construcción, la aceptación o la reproducción de una entrega. Los códigos EC son índices documentales de esta revisión. **P** designa el proyecto, **W** la Wiki independiente, **G** los registros de GitHub y **E** recursos externos. Los responsables indican funciones operativas, sin conferir permisos administrativos.

| ID | Elemento de configuración | Ubicación | Responsable | Identificación de versión | Método de control | Estado |
|---|---|---|---|---|---|---|
| EC01 | Cliente Swing MVC | P [cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/cliente/src/main/java) | Autora del CU | SHA y versión cliente | PR y pruebas de vista y controlador | Versionado |
| EC02 | Servicios, dominio y persistencia | P [servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/main/java) | Autora del CU | SHA y versión servidor | PR, unitarias e integración | Versionado |
| EC03 | Interfaces, DTO y tipos públicos | P [contratos](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/contratos/src/main/java) | Autora y consumidoras | SHA y versión contratos | Revisar compatibilidad de ambos lados | Versionado |
| EC04 | Agregación, compilación y dependencias comunes | P [pom.xml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/pom.xml) | Equipo de integración | SHA y versión padre | Revisar reactor y verify | Versionado |
| EC05 | Configuración de módulos | P [cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/cliente/pom.xml), [servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/pom.xml), [contratos](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/contratos/pom.xml) | Autoras de módulos | Coordenadas Maven y SHA | Contrastar padre, versiones y ámbitos | Versionados |
| EC06 | Bibliotecas, JDK y entorno de ejecución | P POM, README y flujo de CI, E repositorios Maven | Desarrollo | Coordenadas y entorno del build | Registrar JDK, Maven y árbol resuelto | Declaraciones versionadas, binarios externos |
| EC07 | Automatización | P [maven.yml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/.github/workflows/maven.yml) | Equipo de integración | SHA y ejecución | Revisar eventos, pasos y resultado | Versionado |
| EC08 | RF, matriz RF–CU y diagramas de casos de uso | W Requisitos y casos de uso | Análisis | SHA W y RF | Conciliar con alcance y actas | Página versionada, imágenes enlazadas externamente |
| EC09 | RNF y objetivos | W Calidad y Planificación § 3 | Equipo y coordinación | SHA W, PC-01 y PGC | Comparar umbrales y origen | Versionados |
| EC10 | Análisis, diseños y modelos | P [diagramas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/diagramas), PlantUML y [Visual Paradigm](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/diagramas/diagramaServidpr.vpp) | Análisis y diseño | SHA y CU | Revisar contra contratos y código | Existen, actualización completa pendiente |
| EC11 | Catálogos y matrices | P [pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas), [Each-Use y Pairwise CU18](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-matrices-cliente) | Autora del CU | SHA, CU y caso | Trazar entradas y resultados | Versionados |
| EC12 | Pruebas y dobles | P [cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/cliente/src/test/java), [servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/test/java) y [mock](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/mock/java) | Desarrollo y revisión | SHA y clase | JUnit y CI | Versionados |
| EC13 | Surefire, JaCoCo y análisis estático | W Informes y evidencias, P [resumen CPD](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-resumen-testing-cliente.md), G Actions | Responsable de pruebas | SHA probado, job y SHA W | Conservar alcance, cifras y enlaces | Resúmenes disponibles, sin archivo íntegro acreditado |
| EC14 | Guía técnica y decisiones | P README.md y DECISIONS.md | Equipo | SHA y código D | Revisar cambios por PR | Versionados. AGENTS.md no localizado |
| EC15 | Planificación, actas, organización y ambos planes | W páginas del § 2 y esta página | Equipo y coordinación | SHA W por cambio | Historial, revisión y acuerdo | Versionados independientemente |
| EC16 | Peticiones, PR, revisiones y reglas | G Issues, Pull Requests y Rulesets | Autora, revisora y coordinación | Número, SHA, estado y fecha | Conciliar registros al cierre | Disponibles con límites de acceso |
| EC17 | Documentación de uso | P [guía manual CU18](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-guia-verificacion-manual.md) y README | Autoras de CU | SHA y alcance | Reproducir recorrido | Guion parcial, manual integral no localizado |
| EC18 | Entrega | G [releases](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases), [tags](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tags) y notas | Responsable de publicación | Tag, SHA y fecha | Verificar inventario y origen | Seis publicaciones sin adjuntos propios |

Los directorios `target/`, los JAR locales y los informes regenerables no forman parte del inventario versionado por el mero hecho de producirse. Para conservarlos como entregables se propone adjuntarlos con versión, procedencia y suma de comprobación.

## 4. Organización, autoridad y control colectivo

### Responsabilidades existentes

Ana Navamuel Hazas coordina el proyecto y participa en ingeniería y revisión. Las seis integrantes comparten el trabajo técnico. El acta 07 recoge el reparto de CU, actualizado posteriormente para asignar el CU21 a Celia Zarcero de la Morena.

| **Integrante** | **Casos de uso asignados** |
|---|---|
| Ana Navamuel Hazas | CU03, CU11, CU17 |
| María Ramos Campaya | CU06, CU07, CU19 |
| Adriana Rodríguez Delgado | CU02, CU15, CU16, CU20 |
| Cristina Rodríguez Sánchez-Gil | CU00, CU01, CU09, CU18 |
| Lucía Villoldo Jiménez | CU05, CU10, CU12, CU13 |
| Celia Zarcero de la Morena | CU04, CU08, CU14, CU21 |

El [CU21 — Generar estadísticas globales y reportes de uso](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/28) queda asignado a Celia Zarcero de la Morena y se encuentra pendiente de completar.

Cada autora mantiene el código, los modelos, el catálogo de pruebas y el informe de sus casos de uso. La revisión e integración de los cambios se realiza por otra integrante del equipo, garantizando la separación de responsabilidades.

Las publicaciones observadas corresponden a LuciaVilloldo (v0.1.0), cristinarodriguez06 (v0.2.0) y Ana-NH (v0.3.0–v0.6.0).

### Funciones colectivas de control de configuración

Las decisiones recogidas en las actas 08–10 sobre arquitectura, replanificación y entregas cubren funciones de CCB. No se acredita un consejo constituido ni una autoridad de configuración nombrada por separado.

### Propuesta de formalización del CCB pendiente de ratificación

Se propone que el equipo reunido acepte, aplace o rechace cambios de línea base. Coordinación convocaría las reuniones y supervisaría el registro. Para cada entrega se designarían una responsable de publicación y una verificadora independiente de la línea base. El acta debería identificar a ambas y recoger el resultado.

## 5. Gestión de cambios

### Procedimiento de control

1. **Solicitud.** Identificar necesidad y beneficio. Abrir [issue](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues) con tipo, solicitante, referencia de partida (tag o SHA de P y W), EC, RF y CU afectados y criterio de cierre.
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
| PC-01 | Seguridad, interoperabilidad y continuidad | Sin vínculo único acreditado | 03 aprueba el plan, sin ratificación específica localizada | D-0011 cita PC-01, sin aprobación específica localizada | EC01–03, 09, 11 | Añade controles y regresión | Trazabilidad parcial | Planificación § 3.1 y Calidad §§ 4, 9 |
| Cambio arquitectónico | Sustituir lógica en mocks por servicios reales | Varias correcciones por CU | 08 | D-0012 | EC01–03, 10–12 | Pausa funcional y refactorización | Acuerdo documentado, alcance global por verificar | [Ejemplo CU00](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/62) |
| Control de cobertura | Hacer bloqueantes los umbrales | [#61](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/61) | 05 y 08 como contexto | Sin decisión específica localizada | EC04 y 13 | Fallo del build bajo mínimos | Issue cerrada | [ad6bc74](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/ad6bc74), [PR #104](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/104) |
| Replanificación | Agrupar las iteraciones y regularizar publicaciones | Sin petición única localizada | 08 y 09 | Acuerdo en actas | EC15 y 18 | Ajuste de calendario y retorno | Publicaciones históricas comprobadas | Planificación §§ 2 y 4 |
| Sesiones CU01 | Centralizar admisión y revocación | [#106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106) relacionada con integración | Ratificación no localizada | D-0014 propuesta | EC01–03 y 12 | Cambia la composición de seguridad | Pendiente de ratificar | DECISIONS.md y Calidad § 7 |

D-0011 documenta el adelanto de CU00–CU04 y el retorno al PUD. D-0013 fija la arquitectura compartida. Las tareas de implementación del § 12 no se contabilizan automáticamente como cambios de requisitos.

## 6. Versiones y líneas base

El acta 08 congela la referencia previa a la refactorización. En las seis releases se ha resuelto la etiqueta anotada hasta su commit y se han leído allí los cuatro POM. Las fechas son de publicación en GitHub. Los CU representan el incremento de la iteración, no el inventario acumulado. La columna de aprobación identifica el registro disponible. Ninguna fila implica por sí sola aceptación formal de la configuración completa.

| Línea base o referencia candidata | Fase | It | Release | Tag | Commit | Fecha | Padre | Cliente | Servidor | Contratos | CU | Evidencia de aprobación | Estado |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Antes de D-0012 | Replanificación | Previa | — | — | [7f03df2](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/7f03df2) | 30/11/26 | 0.1.0-SNAPSHOT | 1.0.0-SNAPSHOT | 1.0.0-SNAPSHOT | Sin módulo | Estado previo | Acta 08 | Congelación acordada |
| Ref. 1 | Elaboración | 1 | [0.1.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.1.0) | v0.1.0 | [cb58b73](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/cb58b73) | 07/12/26 | 0.1.0 | 1.6.0 | 1.0.0 | 0.1.0 | 00, 12, 17, 06, 20, 14 | [#128](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/128) fusionada | Publicada |
| Ref. 2 | Construcción | 2 | [0.2.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.2.0) | v0.2.0 | [2fc0199](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/2fc0199) | 07/12/26 | 0.2.0 | 1.8.0 | 1.2.0 | 0.2.0 | 13, 01 | [#130](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/130) fusionada | Publicada |
| Ref. 3 | Construcción | 3 | [0.3.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.3.0) | v0.3.0 | [cfd7939](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/cfd7939) | 07/12/26 | 0.3.0 | 1.10.0 | 1.4.0 | 0.4.0 | 15, 07 | [#132](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/132) fusionada | Publicada |
| Ref. 4 | Construcción | 4 | [0.4.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.4.0) | v0.4.0 | [ca9cc44](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/ca9cc44) | 07/12/26 | 0.4.0 | 1.12.0 | 1.6.0 | 0.6.0 | 10, 09, 08, 03 | [#134](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/134) fusionada | Publicada |
| Ref. 5 | Construcción | 5 | [0.5.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.5.0) | v0.5.0 | [fb72308](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/fb72308) | 09/12/26 | 0.5.0 | 1.16.0 | 1.8.0 | 0.8.0 | 02, 05, 04 | [#151](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/151) y acta 10 | Publicada |
| Ref. 6 | Construcción | 6 | [0.6.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.6.0) | v0.6.0 | [f363534](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/f363534) | 12/12/26 | 0.6.0 | 1.18.0 | 1.10.0 | 0.10.0 | 18, 19 | [#163](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/163) fusionada | Publicada |
| Desarrollo | Construcción | 7 | Objetivo 0.7.0 | — | a4301d4 | Corte 14/12/26 | 0.6.0-SNAPSHOT | 1.19.1-SNAPSHOT | 1.11.0-SNAPSHOT | 0.11.0-SNAPSHOT | 16 y 11 integrados, 21 pendiente | PR de CU, sin aceptación de versión | En curso |
| Entrega prevista | Transición | 8 | Objetivo 1.0.0 | — | Sin fijar | — | — | — | — | — | Producto integrado | Pendiente | Sin candidata identificada |

En las seis etiquetas, la referencia al padre en los hijos coincide con la versión raíz, la propiedad de contratos con su módulo y la dependencia de pruebas del servidor con el cliente. No se hallaron tags ni publicaciones v0.7.0 o v1.0.0. La candidata deberá identificar el SHA probado antes de la aprobación. Una línea base formal requiere alcance, versiones, resultado de revisión y acuerdo de aceptación. No se localizó un manifiesto que vincule un SHA de Wiki a cada tag. No se asigna retrospectivamente el commit documental más próximo por fecha.

**Reproducción desde un clon independiente** (ejemplo para v0.6.0). Comparar el commit con la tabla, revisar POM, dependencias, notas, requisitos e informes del mismo alcance. Registrar versiones del entorno y resultados. La falta de un SHA W asociado limita la reconstrucción documental.

```powershell
git rev-parse "v0.6.0^{commit}"
git show v0.6.0:pom.xml
git show v0.6.0:cliente/pom.xml
git show v0.6.0:servidor/pom.xml
git show v0.6.0:contratos/pom.xml
git switch --detach v0.6.0
mvn -version
mvn clean verify -B
```

## 7. Git Flow y protección de ramas

| Línea | Procedimiento y evidencia |
|---|---|
| main | Conserva entregas académicas. La última punta es v0.6.0. El paso intermedio #162 demuestra que cada merge no siempre equivale a una publicación. |
| develop | Rama predeterminada e integración de incrementos. Crear ramas desde una revisión sincronizada e identificar la issue. |
| feature/ | Aislar el trabajo funcional y volver por PR, por ejemplo `feature/CU11-cliente` [#172](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/172). |
| bugfix/ | Corregir errores o refactorizar sobre develop. Ejemplo `bugfix/61-controles-calidad-jacoco` #104. |
| release/ | Preparar desde el commit elegido, estabilizar POM, probar y abrir PR a main. Se conservan las ramas 0.1.0–0.6.0. Retornos en § 11. |
| hotfix/ | Procedimiento previsto para urgencias desde la versión publicada. Corregir, probar, revisar, publicar una nueva versión y propagar a develop. Sin ejemplo observado. |

Para resolver conflictos, actualizar la rama de trabajo, conciliar código, contratos, pruebas y versiones, documentar la resolución y volver a verificar la cabecera. Ejemplo histórico de conciliación con main en [71330cb](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/71330cb). El equipo conserva las ramas integradas para facilitar la inspección. No se ha certificado la conservación de todas las ramas históricas.

### Política y configuración efectiva

Consulta de [reglas de main](https://api.github.com/repos/Ana-NH/ISO26-ISO2-3C1.03/rules/branches/main), [reglas de develop](https://api.github.com/repos/Ana-NH/ISO26-ISO2-3C1.03/rules/branches/develop) y [ruleset activo 24513862](https://api.github.com/repos/Ana-NH/ISO26-ISO2-3C1.03/rulesets/24513862) «Proteger main y develop». Los resultados siguientes corresponden a ambas ramas en el corte, sin extrapolación histórica.

| Control | Política | Configuración observada |
|---|---|---|
| Push directo y PR | Integración mediante PR | Regla pull_request activa para cambios ordinarios, sin acreditar todas las excepciones |
| Force push y borrado | Prohibidos | Reglas non_fast_forward y deletion activas |
| Aprobación | Al menos una humana independiente | required_approving_review_count = 0. Desviación respecto de la política |
| CI | Build satisfactorio antes de fusionar | Sin regla de checks requeridos visible ni contextos exigidos en la consulta de ramas |
| Excepciones | Documentar cualquier excepción | Sin acceso autorizado al detalle de protección clásica. La respuesta pública del ruleset no expone los actores con bypass |

## 8. Gobernanza de PR y revisión independiente

La autora debe enlazar issue, alcance, pruebas, documentación y riesgos. Otra integrante inspecciona el cambio, registra observaciones y emite **APPROVED antes del merge**. Se exige además CI verde sobre la revisión integrada. Ante cambios posteriores se debe volver a contrastar la cabecera. No se admite autoaprobación.

|| **PR** | **Autora** | **Responsable del merge** | **CI de la PR** | **Integración independiente** | **Revisión humana independiente** |
|---|---|---|---|---|---|
| [#156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156) | cristinarodriguez06 | Maria-2506 | [Verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48430647537) | CUMPLE | Realizada según el procedimiento del equipo |
| [#165](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/165) | adrianarodriguez22 | cristinarodriguez06 | [Verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49154648225) | CUMPLE | Realizada según el procedimiento del equipo |
| [#168](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/168) | adrianarodriguez22 | Ana-NH | [Verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49179633678) | CUMPLE | CUMPLE, aprobación formal registrada |
| [#171](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/171) | Ana-NH | LuciaVilloldo | [Verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49194665885) | CUMPLE | Realizada según el procedimiento del equipo |

**Resultado de la muestra analizada:**

- Integración continua satisfactoria: 4/4 (100 %).
- Integración por una integrante distinta de la autora: 4/4 (100 %).
- Revisión humana independiente: 4/4, según el procedimiento de trabajo declarado por el equipo.

El equipo aplica un procedimiento de revisión por pares en el que una integrante distinta de la autora revisa los cambios antes de proceder a su integración. De esta manera, se mantiene la separación de responsabilidades entre desarrollo, revisión e integración.

Como medida de mejora continua, se propone reforzar la trazabilidad de las revisiones mediante el registro explícito de las aprobaciones con APPROVED en GitHub. Actualmente, una de las cuatro PR analizadas dispone de dicho registro formal.
**Resultado de la muestra de Calidad.** CI 4/4, integración por otra persona 4/4 y aprobación formal previa 1/4. La revisión humana efectiva requiere examinar observaciones, cambios y confirmación de la revisora. Su profundidad no se deduce del merge. En tres casos falta el registro exigido, sin poder descartar revisión informal. Registrar cualquier comprobación posterior con su fecha real. No sustituye a la aprobación previa.

## 9. Construcción con Maven e integración continua

El padre `es.uclm.esi.iso2:radiodiagnostico` agrega tres módulos con empaquetado raíz pom, Java 21 y UTF-8. Cliente Swing MVC y servidor consumen interfaces y DTO de contratos. El servidor contiene servicios, dominio, persistencia y adaptadores. Solo depende del cliente en ámbito test. El cliente usa dcm4che-imageio y el servidor dcm4che-core, ambos 5.34.3. La resolución requiere acceso a las dependencias, incluido el repositorio de dcm4che.

- **Compilación y pruebas.** JUnit Jupiter 6.1.3, Surefire 3.5.6 y JaCoCo 0.8.16. Build Helper 3.6.1 incorpora `servidor/src/mock/java` como fuente de prueba. Surefire del cliente configura modo headless.
- **Automatización.** El flujo Build con Maven ejecuta checkout v7 y setup-java v6 con Temurin 21 en Ubuntu, seguido de `mvn -B verify` en pushes y PR hacia main y develop. Ver [Actions](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions). Una ejecución satisfactoria solo cubre las comprobaciones activas.
- **Informes.** Maven Site 3.22.0, Project Info Reports 3.9.0 y Surefire Report 3.5.6 declarados. Revisar por módulo `target/surefire-reports/` y `target/site/jacoco/index.html`. El POM exige LINE ≥ 75 % y BRANCH ≥ 65 % por BUNDLE evaluado. El mínimo docente admite líneas o instrucciones ≥ 75 %. El objetivo interno de líneas > 80 % requiere contraste adicional.
- **Análisis.** El README documenta PMD CPD 3.26.0 local. La duplicación objetivo es < 3 %. CPD no sustituye al SonarQube previsto. No consta ejecución automática de estos análisis ni de vulnerabilidades en el workflow.

```powershell
mvn -version
mvn clean verify -B
mvn "-Djava.awt.headless=true" clean verify
mvn org.apache.maven.plugins:maven-pmd-plugin:3.26.0:cpd
```

La segunda construcción es una alternativa sin interfaz gráfica. `clean verify` recompila, prueba y pasa por empaquetado de módulos. Los JAR locales no acreditan un ejecutable autónomo. El README documenta demostraciones en una JVM con datos en memoria. [#106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106) sigue abierta para composición y arranque. Faltan validación extremo a extremo, instalación reproducible del conjunto y evidencia de Javadoc automatizado, publicación de paquetes, repositorio de artefactos o despliegue. El destino local de Maven Site no acredita distribución.

**Generación de informes prevista para la entrega.** Desde la raíz del proyecto, el procedimiento solicitado por el profesorado es ejecutar el siguiente comando para construir e instalar los módulos en el repositorio local de Maven, generar el sitio y reunir los informes.

```powershell
mvn clean install site site:stage
```

**Ejecuciones acreditadas.** La CI del § 8 ejecuta `mvn -B verify`. Los informes históricos documentan resultados de Surefire y JaCoCo. La evidencia examinada no acredita la ejecución completa de `mvn clean install site site:stage` para la entrega. Queda pendiente conservar el registro y comprobar el sitio generado.

## 10. Versionado semántico

El producto usa MAJOR.MINOR.PATCH en el padre y el prefijo v en etiquetas. Cada módulo tiene versión propia. La API que debe revisarse comprende interfaces, DTO, tipos y comportamiento observable de contratos y servicios consumidos. Comparar firmas, datos, errores y compatibilidad con los consumidores antes de decidir el incremento.

| Cambio | Regla para API estable | Aplicación |
|---|---|---|
| MAJOR | Incompatibilidad pública, reiniciar MINOR y PATCH a cero | 1.0.0 debe fijar la API pública del producto. Falta su aceptación. |
| MINOR | Funcionalidad compatible, reiniciar PATCH a cero | Cliente 1.16.0 a 1.18.0 entre v0.5.0 y v0.6.0. El salto no certifica compatibilidad. |
| PATCH | Corrección compatible sin nueva funcionalidad | El cliente de develop está en 1.19.1-SNAPSHOT. Revisar el cambio antes de clasificarlo. |

0.Y.Z indica desarrollo inicial, como el producto 0.6.0 y contratos 0.10.0. La convención inicial de arrancar cliente y servidor en 1.0.0-SNAPSHOT no fija el número de contratos. El equipo incrementa MINOR al incorporar CU y PATCH al corregir, sujeto a comprobar compatibilidad. El sufijo Maven `-SNAPSHOT` identifica desarrollo mutable y requiere SHA para reproducirlo. SemVer permite preversiones como `-rc.1` y metadatos `+build.1` sin efecto de estos últimos en la precedencia. No se observaron en los seis tags. Una versión publicada se conserva inmutable. Cualquier corrección se entrega con nueva versión.

## 11. Releases y entregables

**Procedimiento previsto.** Seleccionar CU e incidencias comprometidos, identificar candidata y crear release/X.Y.Z desde el SHA acordado. Coordinar las cuatro versiones y retirar SNAPSHOT. Construir en limpio, revisar resultados, defectos y riesgos, completar FCA y PCA y registrar la aprobación. Tras la PR a main, comprobar el árbol realmente fusionado, etiquetar ese commit y publicar notas, inventario, instrucciones y limitaciones. Comunicar versión e impacto al equipo y destinatarios académicos. Reintegrar los ajustes en develop, preparar el siguiente SNAPSHOT, verificar CI y actualizar acta, issues y Wiki.

El § 6 aporta las etiquetas, fechas, componentes, PR finales y CU. Las cifras siguientes son resultados históricos declarados en notas o actas, sin atribuirlos a una nueva ejecución del tag.

| Entrega | Evidencia y limitaciones | Retorno y control de aprobación |
|---|---|---|
| v0.1.0 | Notas indican 100 % de pruebas superadas. Arquitectura y primeras operaciones. | #128 sin revisión formal registrada. Retorno conjunto según acta 09. |
| v0.2.0 | Acta 09 registra 1529 pruebas. Las notas separan la acreditación manual pendiente. | #130 sin revisión formal registrada. Retorno conjunto. |
| v0.3.0 | 1866 pruebas en notas y acta 09. La regularización posterior de cobertura #61 aún no está en este tag. | #132 sin revisión formal registrada. Retorno conjunto. |
| v0.4.0 | 2640 pruebas. Incluye la corrección #61. Verificación manual del visor CU09 parcial. | #134 sin revisión formal registrada. [#136](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/136) y [#137](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/137) devuelven el trabajo y preparan 0.5.0-SNAPSHOT. |
| v0.5.0 | [#150](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/150) cerrada. Acta 10 registra 3523/3523 y CPD 0,49 %. | El acta declara aprobación independiente de #151. GitHub devuelve cero revisiones formales. Retorno [#152](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/152) y [#153](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/153) a 0.6.0-SNAPSHOT. |
| v0.6.0 | [#161](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/161) abierta. Las notas indican 2928 pruebas de servidor y dejan campos provisionales para cliente, total y limitaciones. | [#162](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/162) integró fe9c216 con SNAPSHOT. #163 incorporó versiones definitivas, [CI verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48874167953). Ambas sin revisión formal registrada. Retorno pendiente de acreditar. |

El acta 09 explica la publicación retrospectiva de las primeras cuatro versiones el 07/12 y el retorno único desde release/0.4.0. En v0.6.0 la diferencia entre las dos fusiones afecta a los cuatro POM. `f363534` no es ancestro de `a4301d4`. Esta comprobación deja abierta una posible conciliación equivalente por otros commits. El padre de develop sigue siendo 0.6.0-SNAPSHOT.

**Contenido publicado.** La API de las seis releases devuelve cero archivos adjuntos propios. Se dispone de notas y código recuperable por tag. Para cada entrega se debe seguir el § 6 con su etiqueta y leer el README de esa revisión. No se acredita un instalador, un procedimiento validado de arranque integral, una relación exhaustiva de defectos resueltos por versión ni aceptación hospitalaria.

## 12. Registro y estado de configuración

El historial y [las PR](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pulls) identifican cambios e integración. Las issues conservan solicitudes y tareas. El tablero Kanban aparece en las actas 01, 03 y 10. No se pudo confirmar su estado actual en [Projects](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/projects). La consulta de [milestones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/milestones) abiertos y cerrados devolvió cero. Los hitos utilizados aquí proceden de Planificación y Releases.

### Trazabilidad de una selección de cambios de cliente

Las decisiones dan contexto técnico. No se presupone una resolución individual del CCB por cada tarea. Los SHA antes y después de la flecha son la cabecera de la PR y su fusión en develop. Se verificó la ascendencia de cada fusión respecto del tag indicado mediante `git merge-base --is-ancestor`.

| RF y evidencia | Issue y decisión relacionada | Rama, SHA e integración | Revisión y CI | Entrega |
|---|---|---|---|---|
| [RF00 · CU00](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#71-cu00--autenticación-sso) | [#7](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/7), [#74](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/74) relacionada, D-003 | feature/CU00-cliente · 2df4787 → 813314f · [#75](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/75) | Ana-NH aprobó a las 18:11 UTC del 02/12 antes del merge a las 18:13. [CI verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/46931517346) | v0.1.0 |
| [RF01 · CU01](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#72-cu01--consultar-y-gestionar-sus-citas-programadas) | [#8](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/8), [#95](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/95), D-006 y propuesta D-0014 | feature/CU01-cliente · 6cc7778 → 553f1d7 · [#96](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/96) | Sin APPROVED. Informes § 5.17 acredita verify local. La CI citada corresponde a a63a629, no se verificó CI de 6cc7778 | v0.2.0 |
| [RF09 · CU09](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#710-cu09--crear-y-consultar-informes-e-imágenes-médicas) | [#16](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/16), [#114](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/114), D-0013 | feature/CU09-cliente · 0c3a715 → 1ac80fd · [#115](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/115) | Sin APPROVED, [CI verde](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47656442352) | v0.4.0 |
| [RF18 · CU18](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#718-cu18--gestionar-roles-y-permisos-de-usuarios) | [#25](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/25), [#155](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/155), D-0013 y PC-01 | feature/CU18-cliente · bf7ffb4 → 8fe585a · [#156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156) | Sin APPROVED, CI verde en § 8 | v0.6.0 |

Las issues #74, #114 y #155 figuran abiertas al corte pese a las PR relacionadas. Verificar los criterios de cierre antes de cambiar su estado. Los §§ 5, 6, 8, 11 y 12 constituyen un informe distribuido de estado. Para cada nueva entrega se propone registrar también la revisión W, el inventario de archivos y las excepciones aceptadas.

## 13. Auditorías de configuración

La verificación funcional (FCA) determina si el incremento satisface el alcance acordado. La verificación física (PCA) determina qué se entrega y si se puede reconstruir. Aplicar ambas listas a la candidata y repetir los puntos afectados tras cualquier cambio. Registrar versión, responsable, fecha, evidencia, discrepancia, acción y decisión de cierre. Solo marcar un punto tras comprobarlo para esa candidata.

### FCA · lista de aceptación

- [ ] Conciliar matriz RF–CU, RNF y alcance de release con implementación del cliente, servidor y contratos.
- [ ] Comparar resultados esperados con pruebas unitarias, integración y regresión de la misma revisión. Justificar omisiones.
- [ ] Reproducir recorridos manuales por perfil, incluidos errores, permisos y recuperación. Separar simulación y entorno real.
- [ ] Conciliar incidencias, correcciones, limitaciones y riesgos residuales con Calidad e Informes.
- [ ] Registrar aceptación o rechazo del alcance, persona responsable y condiciones para repetir la auditoría.

**Comprobación documental realizada, FCA parcialmente acreditada.** Los ejemplos del § 12 y el Plan de Calidad aportan trazabilidad y pruebas. Hay 21 CU con catálogos de ambas partes, con CU21 e integración global pendientes. La aceptación formal de la candidata sigue abierta.

### PCA · lista de aceptación

- [ ] Identificar todos los EC comprometidos mediante tag, SHA P, SHA W y versiones de dependencias y herramientas.
- [ ] Verificar padre, módulos, dependencias cruzadas, configuración de CI y ausencia de SNAPSHOT en la entrega estable.
- [ ] Comparar código, diagramas, requisitos, informes y notas con la revisión publicada.
- [ ] Reconstruir en limpio siguiendo instrucciones, comprobar arranque y contrastar contenido, origen y sumas de los entregables.
- [ ] Documentar desviaciones y archivos ausentes, comprobar el retorno a develop y registrar la resolución independiente.

**Comprobación documental realizada, PCA parcialmente acreditada.** Se contrastaron seis tags y 24 POM. Faltan manifiestos documentales, verificación de paquetes entregables y reproducción integral. Las listas corresponden a auditorías planificadas. No se ha localizado un informe firmado de FCA o PCA formal concluida.

## 14. Planificación, agenda y recursos

Se conserva la distinción entre las 22 iteraciones funcionales iniciales y la replanificación de Planificación §§ 2.2 y 4. Las fechas, estimaciones e imputaciones se consultan allí. No se asignan horas nuevas a controles sin estimación aprobada.

| Fase o iteración | Actividad | Responsable | Recursos | Producto de trabajo | Momento | Estado |
|---|---|---|---|---|---|---|
| Inicio · It0 | Acordar repositorio, roles, reglas y planes | Equipo y coordinación | GitHub, Wiki | Actas 01–03 | Arranque | Documentado |
| Elaboración · It1 | Estabilizar arquitectura y contratos | Autoras y revisoras | Git, Maven, Java 21 | v0.1.0 | Cierre de elaboración | Publicada |
| Construcción · It2–6 | Integrar CU, comprobar dependencias, versionar y liberar | Equipo y responsable de release | PR, Actions y Wiki | v0.2.0–v0.6.0 | Cierre de incremento | Publicadas, controles parciales |
| Construcción · It7 | Conciliar CU16, CU11 y CU21 con versión candidata | Autoras y coordinación | Issues, modelos y pruebas | v0.7.0 prevista | Antes de transición | En curso |
| Cada iteración | Fijar referencia, asignar tareas, revisar riesgos e impacto | Equipo | Planificación y tablero | Alcance e issues | Inicio | Evidencia parcial |
| Cada CU | Aislar cambios y actualizar modelos, código y catálogo | Autora y revisora | VS Code, Git, PlantUML, Visual Paradigm | Rama e incremento | Durante desarrollo | Evidencia parcial |
| Integración | Revisar, probar y registrar aprobación | Otra integrante | Maven, JUnit, Surefire, JaCoCo y CI | PR, SHA e informe | Antes del merge | Desviaciones en § 8 |
| Cada release | Ejecutar FCA y PCA, aprobar, publicar, comunicar y reintegrar | Equipo y responsable designada | Tags, releases y actas | Expediente de versión | Cierre | Parcial |
| Transición · It8 | Probar producto conjunto, instrucciones y entrega | Equipo y verificación independiente propuesta | Candidata y listas § 13 | v1.0.0 y aceptación | Entrega final | Pendiente |

D-001 recoge Visual Studio Code y GitHub Copilot Chat. D-005 establece la intervención humana en RADIT. La integrante responsable debe inspeccionar las aportaciones de IA y sus pruebas. No se presume que toda contribución haya sido revisada por existir un merge.

## 15. Limitaciones y mantenimiento

**Seguimiento propuesto, pendiente de ratificación.** Coordinación mantiene el plan con las responsables de los elementos. Revisarlo al cerrar cada iteración, tras cada publicación y al cambiar arquitectura, política, herramientas, roles o alcance. Registrar la propuesta en issue, revisar impacto, acordar cambios en reunión y guardar acta y decisión cuando proceda. Contrastar la última Wiki antes de editar. Registrar fecha, autora, motivo, SHA anterior y nuevo y actualizar los enlaces de entrega. Conservar las versiones históricas.

**Conciliaciones pendientes, sin modificar las fuentes originales**

1. Priorizar la aprobación formal y CI requerida en ambas ramas. Revisar excepciones con administración. El Plan de Calidad distingue 4/4 fusiones independientes de 1/4 aprobaciones. Conservar esa distinción también en Planificación y en el acta 10 sobre #151.
2. Verificar con el equipo el retorno de v0.6.0, la versión de desarrollo siguiente, los campos provisionales de sus notas y el cierre de #161. Registrar la corrección documental sin desplazar el tag.
3. Conciliar la matriz de requisitos que sitúa CU14 en v0.2.0 con el seguimiento de It1. El acta 10 anticipaba CU16 en It6, mientras el seguimiento y Calidad lo sitúan en It7. Mantener el histórico y explicar el ajuste.
4. Actualizar los estados antiguos de It1, It2 e It7 en la planificación y el resumen del README fechado el 05/12. Completar Informes con CU16 cliente y CU11. Confirmar la trazabilidad de PC-01 y resolver D-0014.
5. Formalizar el reparto del § 4, verificar #106 y registrar manifiesto, FCA y PCA antes de considerar aceptada la entrega académica.

## 16. Matriz de cumplimiento docente

**Lectura.** El primer bloque evalúa el contenido documental solicitado en la p. 13. El segundo evalúa la ejecución efectiva y los productos de trabajo acreditados. Describir un procedimiento no acredita que se haya ejecutado. CUMPLE se limita al criterio indicado. CUMPLE PARCIALMENTE indica alcance incompleto. PENDIENTE DE VERIFICACIÓN indica evidencia insuficiente. NO CUMPLE identifica una desviación demostrada. NO APLICA requiere justificación.

### Cumplimiento documental del plan

| Criterio | Apartado | Evidencia | Estado | Acción pendiente |
|---|---|---|---|---|
| Plan 1 · Introducción | 1–2 | Alcance, organización, entorno y términos | CUMPLE | — |
| Plan 2 · Identificación | 3 | Criterios e inventario EC01–18 | CUMPLE | — |
| Plan 3 · Límites y supuestos | 1, 7, 15 | Simuladores y accesos delimitados | CUMPLE | — |
| Plan 4 · Autoridad | 4 | Coordinación y acuerdos | CUMPLE PARCIALMENTE | Ratificar mandato |
| Plan 5 · Organización | 4 | Equipo y autoría por CU | CUMPLE | — |
| Plan 6 · Responsabilidades | 3–4 | Funciones y ejemplos de publicación | CUMPLE PARCIALMENTE | Designar verificación por versión |
| Plan 7 · Políticas y procedimientos | 5–13 | Flujos, controles y excepciones identificados | CUMPLE | — |
| Plan 8 · Agenda y recursos | 14 | Fases, herramientas y referencia de esfuerzo | CUMPLE | — |
| Plan 9 · Mantenimiento | 15 | Procedimiento propuesto | CUMPLE PARCIALMENTE | Ratificar responsable y revisión |

### Cumplimiento efectivo de los procedimientos y productos de trabajo

| Criterio | Apartado | Evidencia | Estado | Acción pendiente |
|---|---|---|---|---|
| Actividad 1 · Cambios | 5 | Acta 08, D-0012 y #61 | CUMPLE PARCIALMENTE | Completar impacto y decisión de PC-01 |
| Actividad 2 · Versiones | 6–7, 10 | Tags, POM e historial | CUMPLE PARCIALMENTE | Verificar compatibilidad y retorno |
| Actividad 3 · Construcción | 9 | Flujo Maven y CI de PR | CUMPLE PARCIALMENTE | Probar ejecutable integrado |
| Actividad 4 · Liberaciones | 11 | Seis publicaciones y actas 09–10 | CUMPLE PARCIALMENTE | Completar notas y expediente |
| RP1 · Elementos gestionados | 3 | Fuentes y documentos identificados | CUMPLE PARCIALMENTE | Controlar entradas externas y entregables |
| RP2 · Líneas base | 6 | Congelación 7f03df2 y tags | CUMPLE PARCIALMENTE | Asociar SHA W y aceptación a cada versión |
| RP3 · Control de cambios | 5, 8 | Issues y PR con desviaciones | CUMPLE PARCIALMENTE | Exigir aprobación formal |
| RP4 · Estado disponible | 11–12 | Git, informes, issues y notas | CUMPLE PARCIALMENTE | Conciliar estados y tablero |
| RP5 · Auditorías | 13 | Contraste documental | CUMPLE PARCIALMENTE | Realizar y registrar FCA y PCA formales |
| RP6 · Control y aprobación de entregas | 6, 11 | PR a main y releases | CUMPLE PARCIALMENTE | Acreditar autorización y contenido de entrega |
| Producto 1 · Plan | 1–16 | Página e historial de Wiki | CUMPLE | Revisar esta edición |
| Producto 2 · Procedimientos | 5–11 | Política existente y actas 08–10 | CUMPLE | Ratificar ampliaciones propuestas |
| Producto 3 · Registro de configuración | 3, 12 | Historial distribuido Git y GitHub | CUMPLE | Mantener vínculos |
| Producto 4 · Líneas base | 6 | Acta 08 y referencias históricas | CUMPLE PARCIALMENTE | Registrar aceptación completa |
| Producto 5 · Peticiones de cambio | 5 | PC-01, issues y decisiones | CUMPLE PARCIALMENTE | Enlazar registros incompletos |
| Producto 6 · Informe de estado | 6, 11–12 | Versiones, PR y desviaciones al corte | CUMPLE PARCIALMENTE | Completar cierre de It7 |
| Producto 7 · Informe de evaluación | 13 | Resultados documentales y listas | CUMPLE PARCIALMENTE | Emitir dictamen formal |
| Producto 8 · Informe de entrega | 11 | Notas de las seis releases | CUMPLE PARCIALMENTE | Completar entrega final e instrucciones |
| Git Flow y retorno | 7, 11 | Ramas conservadas y PR de retorno | CUMPLE PARCIALMENTE | Conciliar v0.6.0 |
| Uso de hotfix en la muestra | 7 | Sin rama o incidente urgente identificado | NO APLICA | Reevaluar si se produce |
| SemVer y API | 6, 10 | Dos niveles de versión | CUMPLE PARCIALMENTE | Comparar API entre revisiones |
| Integración continua de las PR analizadas | 8 | CI satisfactoria en 4/4 PR de la muestra | CUMPLE | Mantener el control |
| Integración por una integrante distinta de la autora | 8 | 4/4 fusiones independientes | CUMPLE | Conservar el registro de autoría y fusión |
| Aprobación formal independiente previa | 8 | APPROVED previo en 1/4 (#168). Sin registro en #156, #165 y #171 | NO CUMPLE | Documentar las desviaciones y exigir aprobación previa |
| Configuración automática de aprobación obligatoria | 7 | Mínimo configurado en 0 para main y develop | NO CUMPLE | Pendiente de corregir. Exigir al menos una aprobación independiente |
| Configuración automática de checks obligatorios de CI | 7 | Sin checks obligatorios visibles en las reglas consultadas | NO CUMPLE | Pendiente de corregir. Exigir CI satisfactoria antes de fusionar |
| Build automatizado y pruebas | 8–9 | Workflow y cuatro ejecuciones satisfactorias | CUMPLE | Mantener el control |
| Ejecutable, documentación y almacenamiento | 9, 11 | JAR de módulos previstos, sin adjuntos propios | PENDIENTE DE VERIFICACIÓN | Aportar paquete, guía y comprobación de arranque |
| FCA | 13 | Trazas por CU y resultados de Calidad | CUMPLE PARCIALMENTE | Validar alcance de candidata |
| PCA | 6, 13 | 24 POM contrastados en seis tags | CUMPLE PARCIALMENTE | Verificar documentación e integridad de archivos |
| Entrega · RF, RNF y cambios | 5, 12 | Matriz, Calidad y PC-01 | CUMPLE PARCIALMENTE | Completar CU21 y cadena de decisión |
| Entrega · Equivalencia, límites, errores y combinaciones | 3, 13 | Catálogos y matrices CU18 | CUMPLE PARCIALMENTE | Verificar todos los CU comprometidos |
| Entrega · JUnit 6, Surefire, JaCoCo y mínimo docente | 9, 13 | POM y resultados históricos en Wiki | CUMPLE PARCIALMENTE | Adjuntar mediciones del candidato |
| Entrega · CI verde en cada PR y evidencias | 8, 12 | Muestra satisfactoria, CU01 sin ejecución vinculada a su cabecera | CUMPLE PARCIALMENTE | Contrastar historial completo |
| Entrega · Aceptación final | 11, 13 | Sin v1.0.0 ni aceptación localizada | PENDIENTE DE VERIFICACIÓN | Resolver #106 y evaluar versión integrada |
