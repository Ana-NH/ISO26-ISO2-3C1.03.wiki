**Resumen ejecutivo**

El Plan de Aseguramiento de la Calidad evalúa la seguridad, adecuación funcional, compatibilidad, fiabilidad, mantenibilidad y capacidad de uso del Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM.

A fecha de 14/12/2026, los 22 casos de uso previstos se encuentran implementados e integrados tanto en cliente como en servidor.

La release v0.7.0 recoge los siguientes resultados:

- 5.007 pruebas superadas.
- 0 fallos, errores y pruebas omitidas.
- Cobertura de líneas del cliente: 94,43 %.
- Cobertura de ramas del cliente: 83,04 %.
- Cobertura de líneas del servidor: 97,37 %.
- Cobertura de ramas del servidor: 90,50 %.
- Duplicación global mediante PMD CPD: 2,28 %.
- Cumplimiento del mínimo obligatorio del 80 % de cobertura de líneas y ramas.
- Cumplimiento del objetivo interno de duplicación inferior al 3 %.

El proyecto dispone de pruebas JUnit 6, informes Surefire y JaCoCo, análisis de duplicación mediante PMD CPD y ejecuciones satisfactorias de integración continua.

Quedan pendientes de acreditación la aceptación integrada final, los controles transversales de acceso y auditoría, el cifrado, la recuperación, la accesibilidad y los análisis de seguridad y SonarQube.

Tres de las cuatro PR de la muestra analizada carecen de aprobación formal registrada, aunque todas presentan integración continua satisfactoria e integración por una integrante distinta de la autora.

## 1. Objetivo y alcance

Este plan establece cómo evaluar el Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM.

La unidad de aceptación es una versión identificada del producto y el conjunto de casos de uso comprometidos para ella. Una prueba de servicio, una demostración Swing y una validación de extremo a extremo responden a preguntas distintas.

**Corte documental del 14/12/2026.**

El proyecto dispone de los 22 casos de uso integrados en cliente y servidor. La release v0.7.0 completa la fase de construcción y la versión v1.0.0 corresponde a la transición y entrega final.

Esta revisión documental utiliza ejecuciones registradas y resultados publicados, sin repetir las pruebas.

Los resultados cuantitativos de v0.7.0 no se atribuyen automáticamente a v1.0.0, cuya evaluación debe realizarse sobre su revisión correspondiente.

**Resultados de la versión entregada (v1.0.1, 15/12/2026)**, según el [informe de transición](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v1.0.1/docs/Informe-1.0.1.md):

| Módulo | Pruebas | Fallos y errores | Cobertura de líneas | Cobertura de ramas | Duplicación (PMD CPD) |
|---|---:|---:|---:|---:|---:|
| contratos | 0 | 0 | — | — | 0,00 % |
| cliente | 1.953 | 0 | 93,70 % | 82,92 % | 2,94 % |
| servidor | 3.055 | 0 | 97,43 % | 90,50 % | 0,84 % |
| aplicacion | 8 | 0 | 92,13 % | 95,83 % | 0,00 % |
| **Global** | **5.016** | **0** | **94,81 %** | **85,80 %** | **2,01 %** |

Todos los módulos superan el umbral bloqueante de JaCoCo (80 % de líneas y ramas) y la duplicación global es inferior al objetivo del 3 %. La duplicación bajó del 2,47 % de la v1.0.0 al 2,01 % gracias a la refactorización de tablas y componentes Swing compartidos. Además, la aplicación se ejecutó manualmente con el JAR y las cuatro cuentas de demostración, comprobando la **usabilidad** y la **portabilidad** (ISO/IEC 25010) del producto distribuido.

No se acredita certificación ISO, cumplimiento integral del RGPD ni aptitud para explotación clínica.

Referencias:

- [Repositorio del proyecto](https://github.com/Ana-NH/ISO26-ISO2-3C1.03).
- [Releases publicadas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases).
- [Release v0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0).
- [Integración continua](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions).
- [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas).

## 2. Bases y referencias

Los criterios docentes de ISO/IEC 25010, ISO/IEC 25040 y de la entrega del 15/12/2026 se han facilitado mediante extractos de los documentos originales revisados, T.03.01.v.1.15-CalidadProducto.pdf y Qué tiene que tener vuestro proyecto el 15/12/2026, de ISO II, UCLM 2026/2027.

Se aplica la terminología de esos extractos. No se dispuso del enunciado específico de P.01.03 ni del Trabajo de Teoría 1 entregado. No se les atribuyen requisitos adicionales.

El acta 03 recoge la aprobación del plan y destaca cuatro aspectos. Se mantienen las seis características del documento publicado.

Planificación, §§ 3.1–3.4, recoge PC-01, prioriza seguridad, compatibilidad y fiabilidad y concreta criterios por versión. La existencia de la propuesta no demuestra su tramitación completa.

La matriz de requisitos fija RF, actores y CU. Para el calendario prevalece el seguimiento replanificado.

Para comprobar publicaciones se utilizan las releases y sus correspondientes referencias Git, diferenciando los resultados históricos de las mediciones de cierre.

## 3. Características seleccionadas según ISO/IEC 25010

| Característica | Subcaracterísticas | Qué se protege y por qué |
|---|---|---|
| Seguridad | Autenticidad, confidencialidad, integridad y responsabilidad | Identificar al usuario, limitar lecturas y cambios y atribuirlos a su autor evita que un informe quede expuesto o alterado sin rastro. |
| Adecuación funcional | Completitud y corrección funcional | Cubrir el circuito asistencial y producir el resultado esperado evita citas incoherentes, pruebas mal asociadas y estadísticas erróneas. |
| Compatibilidad | Interoperabilidad | Intercambiar e interpretar datos e imágenes preservando su significado evita presentar un estudio ajeno o ilegible. |
| Fiabilidad | Tolerancia a fallos y capacidad de recuperación | Contener errores y recuperar la operación protege las citas y los informes ante fallos de persistencia o de un sistema externo. |
| Mantenibilidad | Modularidad y capacidad para ser probado | Aislar contratos, lógica y presentación permite cambiar una regla clínica y comprobar sus efectos sobre los demás módulos. |
| Capacidad de uso | Capacidad para ser usado, protección contra errores de usuario y accesibilidad técnica | Permitir que pacientes y profesionales reconozcan errores, naveguen y confirmen operaciones reduce cancelaciones accidentales y errores de selección. |

## 4. Catálogo de requisitos de calidad

Los RF conservan su numeración y se desglosan en el apartado 8.

Los códigos PGC son referencias documentales de esta revisión. Las filas RF agrupan funciones existentes. Las filas RNF distinguen objetivos del plan y de PC-01 de los criterios de prueba propuestos para hacerlos medibles.

Ninguna fila aprueba una función nueva. Los números de la columna CU corresponden a CU00–CU21.

En las columnas de origen, Original identifica los RF de la matriz o compromisos del plan inicial. PC-01 remite a la petición documentada en Planificación § 3.1. Los §§ 3.3 y 3.4 concretan actividades y criterios posteriores.

Maven identifica reglas del POM. Toda propuesta queda pendiente de ratificación, incluso cuando cuantifica un compromiso existente.

| ID | Característica | Subcaracterística | Tipo RF/RNF | Requisito | CU relacionados | Métrica | Umbral | Método de verificación | Momento | Evidencia | Estado | Origen del requisito | Origen del umbral |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RF00, RF18, RF19 | Seguridad | Autenticidad y responsabilidad | RF | Autenticar, gestionar permisos y consultar actividad autorizada | 00, 01, 18, 19 | Casos de acceso superados / definidos | 100 % | Probar sesión válida, caducada y revocada por perfil en servidor | Cada cambio de acceso | Informes CU00, CU18 y CU19 | Parcial | Original y PC-01 | Planificación § 3.4 y propuesta |
| PGC-S1 | Seguridad | Confidencialidad e integridad | RNF | Impedir lectura y modificación ajenas | 01–21 | Operaciones indebidas aceptadas | 0 | Cruzar rol, permiso, titular y operación en adaptadores | PR y regresión | RutaProtegida y pruebas específicas | Parcial | Original y PC-01 | Propuesta |
| PGC-S2 | Seguridad | Confidencialidad | RNF | Cifrar datos sensibles en tránsito y reposo | 00–21 | Ámbitos con cifrado demostrado | 2/2 | Inspeccionar canal y almacenamiento con datos sintéticos | Integración y transición | PC-01 | Pendiente | Original y PC-01 | Propuesta |
| PGC-S3 | Seguridad | Responsabilidad | RNF | Registrar operación crítica, identidad, fecha y hora | 19 y operaciones clínicas | Eventos completos / esperados | 100 % | Conciliar acciones con registros en servidor | Cada integración | CU19 y #106 | Parcial | Original y PC-01 | Propuesta |
| RF00–RF21 | Adecuación funcional | Completitud | RF | Resolver las operaciones de cada actor | 00–21 | CU validados / comprometidos | 100 % | Recorrer flujos principales y alternativos cliente-servidor | Cierre de versión | Matriz § 8 | 22/22 integrados. Aceptación final pendiente | Original | Planificación § 3.4 |
| PGC-A1 | Adecuación funcional | Corrección funcional | RNF | Conservar resultados esperados en regresión | 00–21 | Diferencias con el catálogo | 0, propuesto | Contrastar salidas y estado final con datos conocidos | Cada PR | Surefire: 5.007 pruebas superadas en v0.7.0 | Cumple en la ejecución registrada | Planificación § 3.3 | Propuesta |
| RF09, RF20 | Compatibilidad | Interoperabilidad | RF | Consultar imágenes y configurar y comprobar integraciones | 09, 20 | Escenarios correctos / definidos | 100 % | Abrir estudio y sincronizar con conector simulado | It1, It4 y transición | Informes 7.10 y 7.20 | Parcial | Original y PC-01 | Original y Planificación |
| PGC-C1 | Compatibilidad | Interoperabilidad | RNF | Aceptar el perfil declarado y rechazar datos incompatibles | 09, 20 | Intercambios con respuesta prevista | 100 % | Comparar DTO, metadatos y errores de formato | Cambio de contrato | Decodificador y CP-07/10 de CU20 | Parcial | PC-01 | Original y Planificación |
| RF09, RF13, RF20 | Fiabilidad | Tolerancia a fallos | RF | Preservar informes y citas y comunicar fallos de conexión | 09, 13, 20 | Caídas en escenarios definidos | 0 | Inyectar error y repetir consulta independiente | Integración | Informes 7.10, 7.13 y 7.20 | Parcial | Original y PC-01 | Planificación § 3.4 |
| PGC-F1 | Fiabilidad | Capacidad de recuperación | RNF | Recuperar el servicio sin bloqueo | 09, 13, 18, 20 | Tiempo máximo en segundos | < 5 s | Cronometrar recuperación según § 7 | Antes de release | Planificación § 3.4 | Pendiente | PC-01 | Planificación § 3.4 |
| RF01, RF18 | Mantenibilidad | Modularidad | RF | Mantener operativa la gestión de citas al cambiar permisos | 01, 18 | Regresiones de citas superadas | 100 %, propuesto | Ejecutar pruebas de CU01 con la nueva política | Cambio de roles | Regresión | Parcial | Original | Propuesta |
| PGC-M1a | Mantenibilidad | Capacidad para ser probado | RNF | Cubrir líneas de código | 00–21 | Líneas cubiertas / totales | ≥ 80 %, bloqueante | JaCoCo LINE por módulo | PR y cierre | Cliente 94,43 %; servidor 97,37 % | CUMPLE en v0.7.0 | Maven y cierre docente | 80 % |
| PGC-M1b | Mantenibilidad | Capacidad para ser probado | RNF | Cubrir ramas de decisión | 00–21 | Ramas cubiertas / totales | ≥ 80 %, bloqueante | JaCoCo BRANCH por módulo | PR y cierre | Cliente 83,04 %; servidor 90,50 % | CUMPLE en v0.7.0 | Maven y cierre docente | 80 % |
| PGC-M1c | Mantenibilidad | Modularidad | RNF | Limitar duplicación | 00–21 | Líneas duplicadas / analizadas | < 3 % | PMD CPD integrado en Maven. SonarQube previsto | Cierre de versión | Duplicación global 2,28 % | CUMPLE mediante CPD. SonarQube pendiente | Original y Planificación | Original |
| RF01, RF09, RF18 | Capacidad de uso | Protección contra errores de usuario | RF | Confirmar acciones de citas, visualizar estudios y gestionar roles | 01, 09, 18 | Recorridos satisfactorios / previstos | 100 %, propuesto | Ensayar confirmación, cancelación y entradas inválidas en Swing | Tras cambios de vista | Guía CU18 e informes | Parcial | Original | Propuesta |
| PGC-U1 | Capacidad de uso | Accesibilidad técnica | RNF | Completar el recorrido por teclado con foco visible y errores identificables | 01, 09, 18 | Pasos inaccesibles | 0, propuesto | Ejecutar guion sin ratón y registrar bloqueos | Aceptación | Sin acta específica | Pendiente | Propuesta | Propuesta |

## 5. Herramientas, medidas y umbrales

El POM raíz declara JUnit Jupiter 6.1.3, Surefire 3.5.6, JaCoCo 0.8.16 y Maven PMD Plugin 3.26.0.

El workflow Build con Maven ejecuta `mvn -B verify` en Ubuntu con Temurin 21, según los eventos configurados para main y develop.

JaCoCo aplica check con interrupción por incumplimiento por BUNDLE con datos de ejecución.

PMD CPD se encuentra integrado en la fase verify de Maven, con un mínimo de 100 tokens y exclusión del código de pruebas.

### Herramientas empleadas

| Herramienta | Versión | Finalidad |
|---|---|---|
| Java | 21 | Entorno de compilación y ejecución |
| Maven | Proyecto multimódulo | Construcción, dependencias y automatización |
| JUnit Jupiter | 6.1.3 | Pruebas automatizadas |
| Maven Surefire | 3.5.6 | Ejecución y registro de pruebas |
| JaCoCo | 0.8.16 | Medición de cobertura |
| Maven PMD Plugin | 3.26.0 | Detección de duplicaciones mediante CPD |
| GitHub Actions | Workflow Maven | Integración continua |
| PlantUML y Visual Paradigm | Según entorno de trabajo | Verificación de modelos de análisis y diseño |
| SonarQube | Previsto | Análisis de calidad y seguridad pendiente de acreditación |

### Medidas y criterios de aceptación

| Medida y unidad | Criterio y origen | Qué se comprueba |
|---|---|---|
| Líneas cubiertas / totales (%) | Requisito final ≥ 80 % | Maven exige LINE ≥ 80 % con haltOnFailure=true. |
| Ramas cubiertas / totales (%) | Requisito final ≥ 80 % | Maven exige BRANCH ≥ 80 % con haltOnFailure=true. |
| Fallos, errores y omitidas (número) | 0 fallos y errores, justificar cada omisión | Surefire por módulo. Registrar también ejecutadas. Una invocación parametrizada no equivale a un RF. |
| Líneas duplicadas / analizadas (%) | Objetivo interno < 3 % | PMD CPD genera el informe automáticamente en verify. SonarQube permanece pendiente. |
| Vulnerabilidades abiertas por gravedad | 0 críticas según plan original y 0 pendientes según Planificación § 3.4 | Adjuntar análisis fechado de código y dependencias con versión y hallazgos. Pendiente de acreditación. |
| PR con CI satisfactoria | 100 % | Revisar GitHub Actions y la revisión probada. |
| PR con aprobación independiente | 100 %, al menos un APPROVED ajeno a la autora | Revisar historial de aprobaciones anterior al merge. |
| Trazabilidad y gestión | 100 % de RF con CU y pruebas y tareas con responsable y estimación | Cruzar issues, fichas, catálogo y resultados al cierre. |

Calcular porcentajes con los contadores sin redondear. Para agregar módulos de una misma ejecución, dividir la suma de cubiertos por la suma de totales.

No promediar porcentajes ni sumar pruebas de regresiones sucesivas.

### Evolución de los controles de calidad

| Indicador | Configuración histórica | Configuración de cierre |
|---|---|---|
| Cobertura mínima de líneas | 75 % | 80 % |
| Cobertura mínima de ramas | 65 % | 80 % |
| Incumplimiento de JaCoCo | Bloqueante tras la corrección #61 | Bloqueante |
| Duplicación de código | Objetivo < 3 % | Objetivo < 3 % |
| PMD CPD | Mediciones locales | Informe automático en verify |
| SonarQube | Previsto | Pendiente de acreditación |

El objetivo `cpd` genera el informe de duplicación, pero no impone automáticamente un umbral porcentual bloqueante del 3 %.

La evaluación de dicho objetivo se realiza mediante los resultados del informe.

### Resultados de la release v0.7.0

| Indicador | Resultado | Umbral | Evaluación |
|---|---:|---:|---|
| Pruebas superadas | 5.007 | Todas las ejecutadas | CUMPLE |
| Fallos | 0 | 0 | CUMPLE |
| Errores | 0 | 0 | CUMPLE |
| Pruebas omitidas | 0 | 0 | CUMPLE |
| Cobertura de líneas del cliente | 94,43 % | ≥ 80 % | CUMPLE |
| Cobertura de ramas del cliente | 83,04 % | ≥ 80 % | CUMPLE |
| Cobertura de líneas del servidor | 97,37 % | ≥ 80 % | CUMPLE |
| Cobertura de ramas del servidor | 90,50 % | ≥ 80 % | CUMPLE |
| Duplicación global | 2,28 % | < 3 % | CUMPLE |

Fuente: [notas de publicación de v0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0).

Los resultados acreditan el cumplimiento de los objetivos cuantitativos de cobertura y duplicación para el alcance declarado en esta release.

## 6. Planificación de la calidad en el PUD

El plan inicial distribuía el trabajo en 22 iteraciones funcionales.

La replanificación del 30/11 agrupa los CU por versión. En particular, CU14 figura en v0.2.0 en la matriz inicial y en It1 en el seguimiento real.

La columna It del apartado 8 sigue este último criterio.

| Fase e iteración | Alcance y punto de control | Situación observada |
|---|---|---|
| Inicio · It0 | Fijar RF, arquitectura Maven, responsabilidades, CI y plan de pruebas | Actas 01–03 y línea base documental |
| Elaboración · It1 | CU00, 12, 17, 06, 20 y 14. Revisar interfaces, autenticación e integración inicial | v0.1.0 publicada |
| Construcción · It2 | CU13 y 01. Comprobar citas, permisos y recuperación ante cambios fallidos | v0.2.0 publicada |
| Construcción · It3 | CU15 y 07. Validar prioridades y periodicidad | v0.3.0 publicada |
| Construcción · It4 | CU10, 09, 08 y 03. Verificar el vínculo solicitud, prueba, imagen e historial | v0.4.0 publicada |
| Construcción · It5 | CU02, 05 y 04. Revisar recordatorios, seguimiento e incidencias | v0.5.0 publicada, acta 10 |
| Construcción · It6 | CU18 y 19. Contrastar permisos y eventos de auditoría | v0.6.0 publicada |
| Construcción · It7 | CU16, 11 y 21. Conciliar tiempos, filtros, totales y restricciones por perfil | v0.7.0 publicada. 22/22 CU integrados |
| Transición · It8 | Arranque conjunto, regresión, aceptación manual y evaluación de objetivos globales | v1.0.0 como entrega final y [v1.0.1](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.1) con el lanzador ejecutable. Evaluación integrada acreditada en el informe de transición |

### PDCA en cada iteración

Las actividades siguientes constituyen el procedimiento de trabajo. Los ejemplos acreditan solo el alcance indicado.

**Planificar (Plan).** Análisis y coordinación seleccionan RF, riesgos y responsables. Antes de implementar, reservan esfuerzo de diseño, pruebas y revisión en las disciplinas RADIT. En It6 el cambio de roles obliga a incluir regresión de CU01.

**Hacer (Do).** Desarrollo prepara contratos, simuladores y conjuntos de datos, implementa en rama de funcionalidad y mantiene las pruebas junto al cambio. En It7, CU11 incorpora servicio, adaptador y pruebas según #169.

**Comprobar (Check).** Desarrollo ejecuta pruebas locales y CI. Otra integrante revisa código, resultados, permisos y trazabilidad antes del merge. En It7 la PR #168 permite comprobar ambos controles.

**Actuar (Act).** Corregir, repetir la regresión y documentar desviaciones y esfuerzo real antes de cerrar. En It5, Informes § 7.6 registra las correcciones ERR03 y ERR04 de CU05. Al preparar la siguiente versión se incorporan los riesgos abiertos y se verifica el retorno a develop.

La planificación aporta recursos de desarrollo, revisión y pruebas, el entorno Java 21 y los simuladores.

Una desviación obliga a estimar de nuevo la corrección y su regresión antes de decidir el cierre.

Los costes y horas pendientes de consolidar en Planificación deben mantenerse diferenciados de las estimaciones iniciales.

Una etiqueta publicada por sí sola no acredita aceptación.

## 7. Verificación y validación según ISO/IEC 25040

### 7.1. Establecer los requisitos de evaluación

Coordinación delimita versión, actores, CU y riesgos de acceso indebido, pérdida de datos y errores de interpretación.

La base está en los apartados 3 y 4.

Para la entrega se debe fijar el commit candidato y declarar exclusiones.

### 7.2. Especificar la evaluación

Análisis asocia cada RF a entradas, estados previos, resultado esperado, unidad y límite.

Se aplican los criterios de los apartados 4 y 5.

Un caso sin ejecutar queda pendiente. Si falta el denominador, no se asigna un porcentaje.

### 7.3. Diseñar la evaluación

Preparar datos sintéticos, entorno, simuladores y guion reproducible.

Separar clases válidas e inválidas, probar límites y usar conjetura de errores.

Ejemplos documentados son los identificadores vacíos y el conector nulo en CU20 y los intervalos invertidos en CU11.

Para combinaciones:

- Each-Use exige cada nivel al menos una vez.
- Pairwise exige cada par factible.
- Las exclusiones deben justificarse.
- Las filas de las matrices deben enlazarse con pruebas ejecutables.

### 7.4. Llevar a cabo la evaluación

Desarrollo ejecuta desde la raíz:

    mvn -B clean verify

Se utiliza un entorno limpio y se comparan los resultados con la CI de la misma revisión.

Para generar los informes de entrega:

    mvn clean install site site:stage

Se recogen por módulo:

- target/surefire-reports/TEST-*.xml.
- target/site/jacoco/index.html.
- target/site/jacoco/jacoco.xml.
- Informes de PMD CPD.
- Registro de ejecución de GitHub Actions.

Se conserva commit, fecha, entorno, contadores y enlace al job.

La persona responsable del CU valida las pantallas con el guion y registra pasos, resultado y evidencia.

Las ejecuciones ya registradas figuran en el apartado 8.

### 7.5. Finalizar la evaluación

Una revisora independiente contrasta evidencia y umbrales, identifica desviaciones y comunica el resultado a coordinación.

Para publicar, se deben resolver los incumplimientos o documentar expresamente la decisión y el riesgo residual, enlazar informe, PR y versión y revisar la regresión.

Los resultados de v0.7.0 permiten acreditar los objetivos cuantitativos de cobertura, duplicación y ejecución de pruebas.

La evaluación integrada final debe quedar asociada a la revisión correspondiente de v1.0.0.

### Alcance técnico y comprobaciones pendientes

**Accesos.**

CU00 simula el SSO corporativo. ServicioSesiones gestiona sesiones en memoria, caducidad y revocación.

En CU18 se documentaron 4 permisos aplicados de 26 y 22 pendientes.

En la auditoría histórica de debb9f6, PermisoFuncional contenía 28 valores y RutaProtegida referenciaba seis distintos de CU01, CU18, CU19 y CU16.

Este recuento estático no mide autorizaciones efectivas.

CU09 añade su política propia y CU11 prueba roles en su adaptador.

Se debe contrastar cada ruta con cada perfil, incluida la denegación tras retirar un permiso.

ServicioAuditoria cubre eventos instrumentados. Queda por comprobar el registro duradero de todas las consultas críticas y el cifrado en ambos ámbitos.

**Intercambio.**

En CU09 el decodificador comprueba DICOM Secondary Capture, Explicit VR Little Endian, MONOCHROME2, una muestra por píxel y 8 bits sin signo, una imagen de hasta 2048 × 2048 píxeles.

Se debe contrastar el DTO con la imagen abierta en el visor Swing y ensayar ficheros inválidos con VisorImagenDicomTest.

CU20 usa conectores simulados para SSO, HCE, admisión y RIS/PACS.

Las opciones OIDC/SAML, FHIR, HL7 y DICOM del catálogo no acreditan protocolos completos, archivo PACS real ni compatibilidad universal.

**Fallos.**

CU09 ensaya fallos externos y de persistencia sin publicación.

CU18 comprueba conservación del estado y una nueva operación tras fallo.

CU20 comprueba errores de verificación y sincronización.

Una segunda llamada de prueba no acredita reintentos automáticos.

Para PGC-F1 se propone interrumpir el simulador, verificar que una operación independiente responde, restablecerlo y medir con reloj monotónico hasta la primera respuesta válida, comprobando sesión y datos.

Registrar cada tiempo y el máximo.

Falta demostrar recuperación inferior a 5 segundos. No hay porcentaje de disponibilidad acreditado.

**Arquitectura y uso.**

Maven separa contratos con interfaces y DTO, servidor con servicios y persistencia y cliente con MVC Swing.

Se revisan dependencias en cada cambio de contrato.

En VistaCitasPaciente se debe comprobar confirmación y cancelación, navegación y mensajes ante datos inválidos.

En CU18 se sigue la guía manual.

Registrar por separado teclado, foco y legibilidad.

## 8. Matriz de trazabilidad y evidencias

### Criterios de evaluación

- **CUMPLE:** existe evidencia suficiente del alcance indicado.
- **CUMPLE PARCIALMENTE:** implementación o verificación incompleta.
- **PENDIENTE DE VERIFICACIÓN:** evidencia insuficiente.
- **NO CUMPLE:** desviación demostrada.
- **NO APLICA:** exclusión justificada.

### RF, implementación y pruebas por CU

Los catálogos de servidor y cliente contienen los casos y resultados esperados que deben contrastarse con el código de pruebas.

Las columnas 5 y 7 remiten al histórico y al informe individual de la Wiki.

Se conservan las evidencias anteriores de debb9f6 y a4301d4.

La incorporación de CU21 mediante las PR #175 y #180 completa la integración de los 22 casos de uso.

Integrado indica implementación incorporada a develop. Superadas se refiere a las ejecuciones documentadas de cada etapa.

La aceptación final se evalúa por separado en v1.0.0.

| RF y CU | Función que debe completar el actor | It | Catálogos | Histórico § 5 | Individual § 7 | Servidor | Cliente | Pruebas automatizadas | Aceptación integrada final |
|---|---|---|---|---|---|---|---|---|---|
| RF00 · CU00 | Iniciar sesión en el sistema | 1 | S · C | 5.1, 5.7 | 7.1 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF01 · CU01 | Consultar y gestionar sus citas programadas | 2 | S · C | 5.16, 5.17 | 7.2 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF02 · CU02 | Recibir notificaciones y recordatorios para las citas, informes y preparación previa | 5 | S · C | 5.34, 5.35 | 7.3 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF03 · CU03 | Consultar su historial de pruebas realizadas | 4 | S · C | 5.31, 5.33 | 7.4 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF04 · CU04 | Comunicar incidencias y completar encuestas | 5 | S · C | 5.38, 5.39 | 7.5 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF05 · CU05 | Consultar información sobre pruebas de seguimiento y revisiones | 5 | S · C | 5.36, 5.37 | 7.6 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF06 · CU06 | Solicitar pruebas diagnósticas justificadas indicando prioridad | 1 | S · C | 5.5, 5.10 | 7.7 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF07 · CU07 | Prescribir pruebas de seguimiento periódico | 3 | S · C | 5.19, 5.20, 5.21 | 7.8 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF08 · CU08 | Consultar estado de solicitudes y agendas disponibles | 4 | S · C | 5.28, 5.29, 5.30 | 7.9 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF09 · CU09 | Crear y consultar informes e imágenes médicas | 4 | S · C | 5.26, 5.27 | 7.10 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF10 · CU10 | Registrar la realización de la prueba e incidencias | 4 | S · C | 5.18, 5.25 | 7.11 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF11 · CU11 | Consultar estadísticas de uso de recursos y tiempos de espera para sus solicitudes | 7 | S · C | PR #171 y #172 | Catálogos CU11 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF12 · CU12 | Gestionar la modificación, alta y baja de los pacientes | 1 | S · C | 5.2, 5.8, 5.9 | 7.12 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF13 · CU13 | Asignar, reprogramar y cancelar citas | 2 | S · C | 5.14, 5.15 | 7.13 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF14 · CU14 | Gestionar las agendas diarias de los médicos | 1 | S · C | 5.3, 5.13 | 7.14 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF15 · CU15 | Gestionar listas de espera, prioridades y huecos de agenda | 3 | S · C | 5.22, 5.23, 5.24 | 7.15 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF16 · CU16 | Generar informes sobre la ocupación de las agendas, esperas y cancelaciones | 7 | S · C | 5.46 y PR #168 | 7.16 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF17 · CU17 | Configurar parámetros del sistema | 1 | S · C | 5.4, 5.12 | 7.17 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF18 · CU18 | Gestionar roles y permisos de usuarios | 6 | S · C | 5.41, 5.42 | 7.18 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF19 · CU19 | Auditar actividades y accesos a datos clínicos | 6 | S · C | 5.43, 5.44, 5.45 | 7.19 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF20 · CU20 | Integrar el sistema con otros sistemas hospitalarios | 1 | S · C | 5.6, 5.11 | 7.20 | Integrado | Integrado | Superadas en S y C | Pendiente |
| RF21 · CU21 | Generar estadísticas globales y reportes de uso | 7 | S · C | PR #175 y #180 | Catálogos CU21 | Integrado | Integrado | Evidencias de implementación y pruebas | Pendiente |

S: servidor. C: cliente.

Los catálogos se encuentran en [docs/pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/pruebas).

Los modelos de análisis y diseño se encuentran en [docs/diagramas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas).

### Integración de los últimos casos de uso

| Caso de uso | Servidor | Cliente | Estado |
|---|---|---|---|
| CU16 | [PR #165](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/165) | [PR #168](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/168) | Integrado |
| CU11 | [PR #171](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/171) | [PR #172](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/172) | Integrado |
| CU21 | [PR #175](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/175) | [PR #180](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/180) | Integrado |

Catálogos CU21:

- [Pruebas de servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU21-casos-prueba.md).
- [Pruebas de cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU21-casos-prueba-cliente.md).

### Estado global de implementación

| Indicador | Resultado |
|---|---|
| Requisitos funcionales previstos | 22 |
| Casos de uso previstos | 22 |
| Casos de uso integrados en servidor | 22/22 |
| Casos de uso integrados en cliente | 22/22 |
| Integración de implementación | 100 % |
| Catálogos de pruebas de servidor y cliente | Disponibles para los 22 CU |
| Aceptación integrada final | Pendiente de acreditación |

### Resultados acotados por versión y ejecución

| Fuente | Medición o comprobación | Evaluación y límite |
|---|---|---|
| CU07 cliente, § 7.8 | JaCoCo del MVC: 1296/1331 instrucciones (97,37 %), 281/294 líneas (95,58 %) y 66/74 ramas (89,19 %) | CUMPLE los umbrales en estas clases. No representa todo el producto. |
| CU18 cliente, § 5.42 y CI, checkout 3c8b34a | Surefire: 1633 de cliente y 2532 de servidor, 4165 en total, 0 fallos, errores u omisiones | CUMPLE en esa ejecución. |
| CU18, resumen de la etapa y § 5.42, cabecera bf7ffb4 | Líneas y ramas respectivamente: cliente 94,10 % y 82,55 %, servidor 97,18 % y 90,04 %. PMD CPD 3.26.0: 136/23568 líneas (0,5771 %) | CUMPLE los valores numéricos de la etapa. SonarQube pendiente. No se atribuyen al checkout temporal de CI. |
| CU18 § 7.18, Each-Use y Pairwise | 73/73 niveles y 240/240 pares factibles. MAN-01 a MAN-12, 12/12 verificaciones manuales confirmadas el 10/12 | CUMPLE en ese conjunto por confirmación humana, sin capturas de los pasos MAN. Accesibilidad técnica pendiente. |
| CU05 § 7.6 y CU09 § 7.10 | CU05 registra nueve recorridos confirmados el 08/12. CU09 acredita parcialmente la comprobación manual del visor | CUMPLE para los nueve recorridos de CU05. PARCIAL para CU09. |
| CU16 servidor, § 5.46 y CI, checkout 768fab0 | Surefire: 1801 de cliente y 2963 de servidor, 4764 en total, 0 fallos, errores u omisiones | CUMPLE en el job. No se le asigna la cobertura acumulada del catálogo. |
| It7, CU16 cliente y CU11 servidor | PR #168 y #171 integradas. El catálogo CU11 declara PASA para CP-CU11-01 a 12 e identifica las clases de servicio y adaptador | Evidencia de las etapas correspondientes. |
| CU11 cliente | PR #172 y catálogo de pruebas, incluidas cuatro pruebas de integración | Pruebas superadas según catálogo. |
| Push de develop en debb9f6 | Build con Maven satisfactorio | CUMPLE las verificaciones automatizadas de esa revisión. |
| CU21 servidor y cliente | PR #175 y #180, catálogos y pruebas incorporados | Integración completada. |
| Release v0.7.0 | 5.007 pruebas superadas, sin fallos, errores ni omisiones | CUMPLE según las notas de publicación. |
| Release v0.7.0, JaCoCo | Cliente: 94,43 % de líneas y 83,04 % de ramas. Servidor: 97,37 % de líneas y 90,50 % de ramas | CUMPLE el mínimo obligatorio del 80 %. |
| Release v0.7.0, PMD CPD | Duplicación global del 2,28 % | CUMPLE el objetivo interno inferior al 3 %. |

En CU18 se conservan las referencias de su resumen de testing, QA01 (Surefire), QA04 (JaCoCo MVC), QA05 (CPD) y QA06 (CI).

El enlace al job de #156 permite contrastar la ejecución que figuraba pendiente de vincular en aquel resumen.

### Evaluación de los resultados de cobertura

| Módulo | Indicador | Resultado | Mínimo | Margen sobre el mínimo |
|---|---|---:|---:|---:|
| Cliente | Líneas | 94,43 % | 80 % | +14,43 puntos porcentuales |
| Cliente | Ramas | 83,04 % | 80 % | +3,04 puntos porcentuales |
| Servidor | Líneas | 97,37 % | 80 % | +17,37 puntos porcentuales |
| Servidor | Ramas | 90,50 % | 80 % | +10,50 puntos porcentuales |

Todos los indicadores de cobertura de cliente y servidor superan los mínimos obligatorios establecidos en el POM.

La duplicación global del 2,28 % se encuentra 0,72 puntos porcentuales por debajo del límite interno del 3 %.

Estos resultados corresponden a v0.7.0 y no deben mezclarse con los de ejecuciones históricas.

### Control de integración y revisión independiente

Como parte del procedimiento de aseguramiento de la calidad, las Pull Requests se someten a los controles automatizados de integración continua y a un proceso de integración realizado por una integrante del equipo distinta de la autora de los cambios.

Este procedimiento permite mantener una separación de responsabilidades entre el desarrollo y la integración del código en la rama compartida.

| PR fusionada | Cabecera | CI de la PR | Autora de la PR | Responsable del merge | Integración independiente |
|---|---|---|---|---|---|
| [#156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156) | bf7ffb4 | CUMPLE | cristinarodriguez06 | Maria-2506 | CUMPLE |
| [#165](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/165) | 6e9dc0c | CUMPLE | adrianarodriguez22 | cristinarodriguez06 | CUMPLE |
| [#168](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/168) | dc64c1d | CUMPLE | adrianarodriguez22 | Ana-NH | CUMPLE |
| [#171](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/171) | 17985ad | CUMPLE | Ana-NH | LuciaVilloldo | CUMPLE |

Los resultados de la muestra analizada son:

- Integración continua satisfactoria: 4/4 (100 %).
- Integración por una integrante distinta de la autora: 4/4 (100 %).
- Aprobación formal registrada mediante APPROVED: 1/4 (25 %).

La muestra acredita el cumplimiento de los controles automatizados y la separación de responsabilidades durante la integración del código.

Según el procedimiento de trabajo del equipo, la revisión humana se realiza antes de integrar los cambios.

Como medida de mejora continua, se establece la necesidad de reforzar su trazabilidad mediante el registro explícito de las aprobaciones en GitHub.

La ausencia de una aprobación formal registrada no implica necesariamente la ausencia de revisión humana, aunque limita su acreditación documental.

### Evidencias de integración continua

- [CI de PR #156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48430647537).
- [CI de PR #165](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49154648225).
- [CI de PR #168](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49179633678).
- [CI de PR #171](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49194665885).
- [Historial de GitHub Actions](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions).

## 9. Incumplimientos, incidencias y cambios

Hay conformidad cuando se satisface el requisito evaluado y no conformidad cuando se demuestra un incumplimiento.

La ausencia de una medición deja el resultado pendiente, salvo que el propio requisito sea registrar esa evidencia.

### Procedimiento de gestión de incidencias

1. Detectar la desviación y conservar entrada, resultado esperado, resultado real, entorno, versión y prueba reproducible sin datos clínicos reales.

2. Registrar una issue en GitHub con responsable y prioridad.

3. Enlazar RF, CU, control de calidad, PR y evidencia.

4. Analizar causa, riesgo asistencial, módulos, esfuerzo, calendario y versiones afectadas.

5. Aplicar la corrección al defecto observado y definir la acción correctiva sobre su causa. Por ejemplo, corregir una validación y centralizar la regla que se aplicaba de forma desigual.

6. Repetir el caso fallido y la regresión del alcance afectado.

7. Obtener revisión independiente y CI satisfactoria en la PR.

8. Cerrar la incidencia con resultados y versión corregida tras comprobar la eficacia.

9. Actualizar informe, trazabilidad y planificación cuando proceda.

Como acción preventiva, incluir escenarios de pérdida de conexión antes de integrar un nuevo conector.

Si cambia el alcance funcional, abrir petición de cambio en una issue, analizar impacto y alternativas, acordarla en reunión, dejar constancia en acta y DECISIONS.md y actualizar planificación, matriz y pruebas antes de darla por aprobada.

Para PC-01 queda por acreditar la cadena completa.

Esta revisión no crea RF.

### Mejoras de calidad incorporadas

| Mejora | Actuación | Estado |
|---|---|---|
| Cobertura bloqueante | Corrección de la configuración de JaCoCo | Incorporada |
| Refuerzo de cobertura | Elevación de líneas y ramas al 80 % | Incorporada |
| Análisis de duplicaciones | Automatización de PMD CPD en Maven verify | Incorporada |
| Regresión | Ampliación progresiva de pruebas JUnit | Incorporada |
| Trazabilidad | Catálogos, matrices y documentación por CU | Incorporada |
| Modelado | Consolidación de diagramas de análisis y diseño | Incorporaciones realizadas y revisión final |
| Integración funcional | Incorporación de CU16, CU11 y CU21 | Completada |
| Aprobación independiente formal | Registro explícito de APPROVED | Mejora pendiente |
| Seguridad y vulnerabilidades | Análisis específico de código y dependencias | Pendiente de acreditación |

El registro detallado de defectos y sus correspondientes correcciones se conserva en [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas).

## 10. Limitaciones y acciones prioritarias

### Aceptación integrada

Los 22 casos de uso se encuentran implementados e integrados en cliente y servidor.

Se debe acreditar el arranque conjunto y la composición integrada recogida en la [issue #106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106), así como revisar permisos, auditoría y cifrado.

Los resultados parciales con simuladores no acreditan el despliegue hospitalario.

### Revisión independiente

Registrar las desviaciones de #156, #165 y #171, solicitar revisión posterior identificada como tal y comprobar que la protección de ramas exige aprobación independiente.

Una revisión posterior no subsana retroactivamente la ausencia de aprobación previa.

### Evaluación de la versión final

Sobre la revisión correspondiente a v1.0.0:

- Ejecutar la regresión completa.
- Conservar los informes Surefire y JaCoCo.
- Contrastar los resultados de PMD CPD.
- Medir recuperación.
- Revisar accesibilidad.
- Completar los recorridos de CU09.
- Adjuntar análisis de vulnerabilidades y SonarQube.
- Verificar el historial de CI y revisiones.
- Comprobar la coherencia de requisitos, diagramas, código y pruebas.

### Cierre documental

Conciliar avances y esfuerzo real de It6–It8, actualizar las evidencias de It7 y enlazar PC-01 con las decisiones que procedan.

Mantener las mediciones históricas diferenciadas de los resultados de cierre.

### Propuestas para deliberación

- Ratificar o revisar D-0014 sobre sesiones CU01.
- Documentar en DECISIONS.md la sustitución del visor web previsto por Swing.
- Documentar el perfil DICOM comprobado y el alcance simulado de CU20.
- Mantener el cifrado y la auditoría transversal como compromisos abiertos mientras no exista evidencia suficiente.
- Asignar responsable y esfuerzo a las verificaciones pendientes.
- Mantener SonarQube como control pendiente mientras no se apruebe un cambio de herramienta.

### Resumen de verificaciones

| Aspecto | Estado |
|---|---|
| Implementación de los 22 CU | Completada |
| Integración cliente y servidor | Completada |
| Cobertura de líneas y ramas | Objetivos alcanzados en v0.7.0 |
| Duplicación de código | Objetivo alcanzado mediante CPD en v0.7.0 |
| Regresión automatizada | 5.007 pruebas superadas en v0.7.0 |
| Aceptación integrada final | Pendiente de acreditación |
| Cifrado en tránsito y reposo | Pendiente de acreditación |
| Auditoría transversal | Parcial |
| Recuperación inferior a 5 segundos | Pendiente de medición |
| Accesibilidad técnica | Pendiente de acreditación |
| Análisis de vulnerabilidades | Pendiente de acreditación |
| SonarQube | Pendiente de acreditación |
| Aprobaciones formales | Desviación identificada en la muestra |

## 11. Evaluación del estado del proyecto

### Cumplimiento documental del plan

**CUMPLE** los criterios docentes conocidos de elaboración.

Se identifican características, requisitos, métricas, responsables, verificación e impacto en el PUD.

El alcance se limita a los extractos indicados en el apartado 2.

### Cumplimiento de la implementación funcional

**CUMPLE** respecto a la incorporación de los 22 requisitos funcionales y sus correspondientes casos de uso en cliente y servidor.

Los 22 CU disponen de implementación y catálogos de pruebas.

Este resultado no equivale a una aceptación integrada completa.

### Cumplimiento de los objetivos cuantitativos de calidad

**CUMPLE** en el alcance declarado por v0.7.0.

| Indicador | Objetivo | Resultado | Estado |
|---|---:|---:|---|
| Cobertura de líneas cliente | ≥ 80 % | 94,43 % | CUMPLE |
| Cobertura de ramas cliente | ≥ 80 % | 83,04 % | CUMPLE |
| Cobertura de líneas servidor | ≥ 80 % | 97,37 % | CUMPLE |
| Cobertura de ramas servidor | ≥ 80 % | 90,50 % | CUMPLE |
| Duplicación global | < 3 % | 2,28 % | CUMPLE |
| Fallos de pruebas | 0 | 0 | CUMPLE |
| Errores de pruebas | 0 | 0 | CUMPLE |
| Pruebas omitidas | 0 | 0 | CUMPLE |

### Cumplimiento técnico global

**CUMPLE PARCIALMENTE.**

Aunque se han alcanzado los objetivos cuantitativos de cobertura y duplicación y se ha completado la implementación de los 22 CU, persisten verificaciones abiertas de seguridad, fiabilidad, accesibilidad y revisión formal.

### Evaluación final integrada

**PENDIENTE DE VERIFICACIÓN.**

La aceptación final requiere validar los flujos de la versión candidata en conjunto y contrastar sus resultados con todos los umbrales aplicables.

### Matriz de cumplimiento docente

La tabla distingue la documentación del plan de la ejecución efectiva de los controles de entrega.

| Criterio docente facilitado | Apartado | Evidencia | Estado | Acción pendiente |
|---|---|---|---|---|
| Al menos tres características con subcaracterísticas y justificación sanitaria | 3 | Seis características justificadas | CUMPLE | Mantener alcance |
| RF y RNF cuantificables por característica | 4 y 8 | Catálogo y matriz RF00–RF21 | CUMPLE documentalmente | Ratificar criterios propuestos |
| Medida, unidad, aceptación, dónde, cómo y cuándo | 4–7 | Límites, módulos, roles y procedimiento | CUMPLE documentalmente | Ejecutar controles pendientes |
| Impacto sobre planificación y mejora continua | 6 y 9 | It0–It8, PDCA y tratamiento de defectos | CUMPLE documentalmente | Consolidar esfuerzo real |
| Cambio de RF mediante issue, acta, decisión y planificación | 2 y 9 | Esta revisión conserva todos los RF | NO APLICA a esta edición | Verificar antecedentes de PC-01 |
| Evaluación en cinco etapas | 7 y 8 | Procedimiento y mediciones registradas | PARCIAL | Cerrar evaluación integrada final |
| Implementación de los requisitos funcionales | 8 | 22/22 CU integrados en cliente y servidor | CUMPLE | Mantener regresión |
| JaCoCo ≥ 75 % de líneas o instrucciones | 5 y 8 | Resultados de v0.7.0 superiores al mínimo | CUMPLE en v0.7.0 | Conservar informes de v1.0.0 |
| Cobertura mínima de líneas del 80 % | 5 y 8 | Cliente 94,43 % y servidor 97,37 % | CUMPLE en v0.7.0 | Mantener control |
| Cobertura mínima de ramas del 80 % | 5 y 8 | Cliente 83,04 % y servidor 90,50 % | CUMPLE en v0.7.0 | Mantener control |
| Duplicación inferior al 3 % | 5 y 8 | PMD CPD: 2,28 % | CUMPLE en v0.7.0 | Mantener control |
| Equivalencia, límites y conjetura de errores | 7 y 8 | Catálogos por CU | PARCIAL | Conciliar técnicas por RF |
| Each-Use o Pairwise | 7 y 8 | Matrices y resultados CU18 | CUMPLE en CU18 | Revisar resto del alcance |
| JUnit 6 y resultados Surefire y JaCoCo | 5, 7 y 8 | POM, CI y 5.007 pruebas superadas | CUMPLE para el alcance de v0.7.0 | Conservar informes de la versión final |
| Integración continua | 8 | 4/4 PR de la muestra con CI satisfactoria | CUMPLE en la muestra | Mantener control |
| Integración independiente | 8 | 4/4 PR fusionadas por otra integrante | CUMPLE en la muestra | Mantener registro |
| Aprobación formal independiente | 8 | 1/4 PR con APPROVED previo | NO CUMPLE en la muestra | Reforzar registro formal |
| Evidencias en la Wiki | 8 | Histórico, informes y catálogos de pruebas | PARCIAL | Consolidar It7 y transición |
| Análisis y diseño | 8 | Modelos UML y documentación del repositorio | PARCIAL | Conciliar modelos y código |
| Aceptación integrada del producto | 7, 10 y 11 | Resultados parciales y automatizados | PENDIENTE DE VERIFICACIÓN | Registrar aceptación final |

La planificación fija objetivos, actividades y recursos.

El control compara cada medición con su límite.

El aseguramiento se apoya en trazabilidad, revisión independiente y CI reproducible.

La mejora incorpora las lecciones y las pruebas de regresión a las siguientes iteraciones.

### Conclusiones de la evaluación

El proyecto ha completado la integración de los 22 casos de uso previstos, tanto en cliente como en servidor, manteniendo una arquitectura modular basada en contratos, servicios y MVC Swing.

La utilización de JUnit 6, Surefire, JaCoCo, PMD CPD y GitHub Actions ha permitido automatizar la comprobación de los incrementos y detectar regresiones durante el desarrollo.

Los resultados publicados en v0.7.0, con 5.007 pruebas superadas, coberturas superiores al 80 % y duplicación global del 2,28 %, acreditan el cumplimiento de los objetivos cuantitativos establecidos para dicho incremento.

La documentación de requisitos, modelos, catálogos y pruebas facilita la trazabilidad y el mantenimiento del sistema.

Las principales oportunidades de mejora se centran en reforzar la acreditación de las revisiones independientes, completar las verificaciones transversales de seguridad y fiabilidad y registrar la aceptación integrada de la versión final.

La calidad del producto se evalúa, por tanto, mediante evidencias verificables y diferenciando los objetivos alcanzados de aquellos que requieren comprobaciones adicionales.

## 12. Referencias y enlaces

### Documentación de la Wiki

- [Inicio](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Inicio).
- [Equipos y roles](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Equipos-y-roles).
- [Actas de reuniones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Actas-de-reuniones).
- [Autoevaluación y experiencia](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Autoevaluación-y-experiencia).
- [Planificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación).
- [Decisiones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Decisiones).
- [Requisitos y casos de uso](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso).
- [Arquitectura y diseño del sistema](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-diseño-del-sistema).
- [Plan de Gestión de la Configuración](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración).
- [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas).
- [Entrega final y evaluación del cumplimiento](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Entrega-final-y-evaluación-del-cumplimiento).
- [Parte Testing](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Parte-Testing).

### Documentación del repositorio

- [README.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/README.md).
- [DECISIONS.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/DECISIONS.md).
- [POM raíz](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/pom.xml).
- [Catálogos de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/pruebas).
- [Diagramas UML](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas).
- [Pruebas de cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/cliente/src/test/java).
- [Pruebas de servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/servidor/src/test/java).
- [Workflow Maven](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/.github/workflows/maven.yml).
- [GitHub Actions](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions).
- [Issues](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues).
- [Pull Requests](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pulls).

### Versiones del producto

- [Release v0.1.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.1.0).
- [Release v0.2.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.2.0).
- [Release v0.3.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.3.0).
- [Release v0.4.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.4.0).
- [Release v0.5.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.5.0).
- [Release v0.6.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.6.0).
- [Release v0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0).
- [Historial completo de releases](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases).

### Referencias metodológicas

- ISO/IEC 25010. Modelo de calidad del producto software.
- ISO/IEC 25040. Proceso de evaluación de la calidad del producto software.
- T.03.01.v.1.15-CalidadProducto.pdf. Material docente de ISO II.
- Qué tiene que tener vuestro proyecto el 15/12/2026. Material docente de ISO II.
- [Documentación de JUnit](https://junit.org/).
- [Documentación de JaCoCo](https://www.jacoco.org/jacoco/).
- [Documentación de Maven Surefire](https://maven.apache.org/surefire/).
- [Documentación de Maven PMD Plugin](https://maven.apache.org/plugins/maven-pmd-plugin/).

Los enlaces de la Wiki siguen su edición publicada. Los enlaces a ramas pueden evolucionar, mientras que los commits y tags identifican las referencias históricas correspondientes.

Los resultados de calidad deben conservar su asociación con la versión, ejecución y alcance evaluados.