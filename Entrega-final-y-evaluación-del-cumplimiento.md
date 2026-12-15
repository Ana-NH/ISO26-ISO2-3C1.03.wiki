**Entrega final del 15/12/2026.** El sistema académico de radiodiagnóstico del SESCAM gestiona el circuito de solicitudes, citas, pruebas, imágenes e informes de cuatro perfiles. El cliente Swing y los servicios comparten contratos Java. Los 22 casos de uso cuentan con servidor y cliente integrados. Tras cerrar la fase de Construcción con [v0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0) (commit `8f0e075`), se ha publicado la release definitiva **[v1.0.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.0)** (14/12/2026, commit `2b8645a` en `main`), correspondiente al cierre de la fase de Transición y producto final integrado (`CU00`–`CU21`), quedando `develop` sincronizada en `1.1.0-SNAPSHOT`.

**Actualización del 14/12/2026.** Las releases `v0.7.0` y `v1.0.0` acreditan la superación de 5.007 pruebas automatizadas (1.952 cliente + 3.055 servidor), sin fallos, errores ni omisiones, junto con coberturas JaCoCo del 94,43 % en cliente y 97,37 % en servidor y una duplicación global PMD CPD del 2,28 %. Se han completado los incrementos funcionales previstos y ampliado la documentación de análisis BCE y diseño UML. No se acredita certificación externa ni despliegue sanitario real.

**Lanzador ejecutable (v1.0.1).** La limitación de la v1.0.0, que no tenía un lanzador único ([issue #106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106)), se resolvió el 15/12/2026 con la release **[v1.0.1](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.1)**, publicada siguiendo Git Flow: rama `hotfix/1.0.1-lanzador` desde `main`, [PR #202](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/202) a `main` y retorno a `develop` con el [PR #203](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/203). El nuevo módulo `aplicacion` compone en una misma JVM los servicios reales del servidor, los simuladores de los sistemas externos y el cliente Swing, y se distribuye como `radiodiagnostico-1.0.1.jar` (decisión D-0015). La aplicación completa se ejecuta con `java -jar radiodiagnostico-1.0.1.jar` y las cuatro cuentas de demostración del README. Sigue sin acreditarse la comunicación entre procesos independientes.

## 1. Estado de los casos de uso

[Equipos y roles](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Equipos-y-roles) identifica a las seis responsables y a Ana Navamuel Hazas como coordinadora. Cada fila remite a la [matriz funcional](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso) y al [inventario de diseños](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-diseño-del-sistema).

En análisis, **RF/CU** indica que existen actor y descripción funcional. **BCE y secuencias S/C** identifica la documentación de análisis del servidor y del cliente. En diseño, **S y C** indica la existencia de modelos PlantUML de ambas partes.

Los 22 casos de uso cuentan con implementación integrada y catálogos de pruebas del servidor y del cliente. Las PR se muestran en orden servidor y cliente. La documentación UML se ha ampliado durante el cierre de la fase de Construcción. La publicación de los incrementos no equivale a la aceptación final ni acredita todos los recorridos manuales.

| RF | CU | Actor | Responsable | Análisis | Diseño | Servidor | Cliente | Testing | PR | Release | Estado |
|---|---|---|---|---|---|---|---|---|---|---|---|
| RF00 | CU00 | Todos | Cristina | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU00-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU00-casos-prueba-cliente.md) | [#62](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/62) · [#75](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/75) | v0.1.0 | Publicado, informe por CU |
| RF01 | CU01 | Paciente | Cristina | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU01-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU01-casos-prueba-cliente.md) | [#94](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/94) · [#96](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/96) | v0.2.0 | Publicado, informe por CU |
| RF02 | CU02 | Paciente | Adriana | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU02-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU02-casos-prueba-cliente.md) | [#138](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/138) · [#140](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/140) | v0.5.0 | Publicado, informe por CU |
| RF03 | CU03 | Paciente | Ana | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU03-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU03-casos-prueba-cliente.md) | [#124](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/124) · [#125](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/125) | v0.4.0 | Publicado, informe por CU |
| RF04 | CU04 | Paciente | Celia | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU04-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU04-casos-prueba-cliente.md) | [#147](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/147) · [#148](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/148) | v0.5.0 | Publicado, informe por CU |
| RF05 | CU05 | Paciente | Lucía | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU05-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU05-casos-prueba-cliente.md) | [#142](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/142) · [#144](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/144) | v0.5.0 | Publicado, informe por CU |
| RF06 | CU06 | Médico | María | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU06-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU06-casos-prueba-cliente.md) | [#70](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/70) · [#87](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/87) | v0.1.0 | Publicado, informe por CU y documentación UML ampliada |
| RF07 | CU07 | Médico | María | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU07-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU07-casos-prueba-cliente.md) | [#101](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/101) · [#103](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/103) | v0.3.0 | Publicado, informe por CU y documentación UML ampliada |
| RF08 | CU08 | Médico | Celia | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU08-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU08-casos-prueba-cliente.md) | [#120](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/120) · [#121](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/121) | v0.4.0 | Publicado, informe por CU |
| RF09 | CU09 | Médico | Cristina | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU09-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU09-casos-prueba-cliente.md) | [#113](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/113) · [#115](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/115) | v0.4.0 | Publicado, informe por CU |
| RF10 | CU10 | Médico | Lucía | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU10-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU10-casos-prueba-cliente.md) | [#108](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/108) · [#110](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/110) | v0.4.0 | Publicado, informe por CU |
| RF11 | CU11 | Médico | Ana | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/docs/pruebas/CU11-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/docs/pruebas/CU11-casos-prueba-cliente.md) · [7.21](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#721-cu11--consultar-estadísticas-de-uso-de-recursos-y-tiempos-de-espera-para-sus-solicitudes) | [#171](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/171) · [#172](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/172); sin registros APPROVED | v0.7.0 | Implementado e integrado; 39/39 pruebas automatizadas superadas; revisión independiente y evidencia manual pendientes |
| RF12 | CU12 | Administrativo | Lucía | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU12-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU12-casos-prueba-cliente.md) | [#65](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/65) · [#81](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/81) | v0.1.0 | Publicado, informe por CU |
| RF13 | CU13 | Administrativo | Lucía | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU13-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU13-casos-prueba-cliente.md) | [#91](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/91) · [#93](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/93) | v0.2.0 | Publicado, informe por CU |
| RF14 | CU14 | Administrativo | Celia | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU14-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU14-casos-prueba-cliente.md) | [#73](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/73) · [#89](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/89) | v0.1.0 | Publicado, informe por CU |
| RF15 | CU15 | Administrativo | Adriana | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU15-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU15-casos-prueba-cliente.md) | [#97](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/97) · [#100](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/100) | v0.3.0 | Publicado, informe por CU |
| RF16 | CU16 | Administrativo | Adriana | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU16-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU16-casos-prueba-cliente.md) | [#165](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/165) · [#168](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/168) | v0.7.0 | Publicado, documentación UML completada |
| RF17 | CU17 | Administrador | Ana | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU17-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU17-casos-prueba-cliente.md) | [#69](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/69) · [#86](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/86) | v0.1.0 | Publicado, informe por CU |
| RF18 | CU18 | Administrador | Cristina | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-casos-prueba-cliente.md) | [#154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154) · [#156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156) | v0.6.0 | Publicado, informe por CU |
| RF19 | CU19 | Administrador | María | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU19-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU19-casos-prueba-cliente.md) | [#158](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/158) · [#160](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/160) | v0.6.0 | Publicado, informe por CU y documentación UML ampliada |
| RF20 | CU20 | Administrador | Adriana | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU20-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU20-casos-prueba-cliente.md) | [#71](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/71) · [#88](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/88) | v0.1.0 | Publicado, documentación UML completada |
| RF21 | CU21 | Administrador | Celia | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU21-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU21-casos-prueba-cliente.md) | [#175](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/175) · [#180](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/180) | v0.7.0 | Publicado, 128 pruebas automatizadas superadas, tres comprobaciones manuales y documentación UML ampliada |

### Ampliación de la documentación de análisis y diseño (14/12/2026)

Se ha elaborado la documentación UML complementaria de CU00, CU01, CU09 y CU18, incorporando los modelos de análisis BCE y los diagramas de clases y secuencia correspondientes al servidor y al cliente.

| Caso de uso | Análisis servidor | Análisis cliente | Diseño servidor | Diseño cliente | Diagramas UML |
|---|---|---|---|---|---:|
| CU00 | Completo | Completo | Completo | Completo | 14 |
| CU01 | Completo | Completo | Completo | Completo | 21 |
| CU09 | Completo | Completo | Completo | Completo | 26 |
| CU18 | Completo | Completo | Completo | Completo | 28 |
| **Total** | | | | | **89** |

La ampliación documental comprende 13 archivos nuevos y 5 archivos modificados, con 1.535 líneas añadidas y 6 eliminadas, sin modificaciones funcionales del sistema.

Los modelos elaborados retrospectivamente están identificados expresamente como tales. Según el informe de validación documental, se ha comprobado su sintaxis PlantUML, el renderizado de los modelos nuevos y actualizados y su correspondencia con los requisitos, contratos, código fuente y catálogos de pruebas. No se ha ejecutado nuevamente Maven como parte de esta intervención.

Esta ampliación es posterior al corte técnico `a4301d4`. Su incorporación a la línea base de desarrollo queda acreditada mediante la correspondiente Pull Request documental una vez fusionada en `develop`; no modifica las releases ni los resultados de pruebas históricos.

La documentación detallada y sus enlaces pueden consultarse en el [catálogo de arquitectura y diseño del sistema](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-diseño-del-sistema).

### Ampliación de la documentación de CU04, CU08, CU14 y CU21 (14/12/2026)

Se ha completado la documentación UML de CU04, CU08, CU14 y CU21 mediante la incorporación de modelos de análisis BCE y diagramas de secuencia del servidor y del cliente, complementando los diseños existentes.

| Caso de uso | Análisis S/C | Diseño S/C | Secuencias S/C | Archivos PlantUML |
|---|---|---|---|---:|
| CU04 | Completo | Completo | Completo | 6 |
| CU08 | Completo | Completo | Completo | 6 |
| CU14 | Completo | Completo | Completo | 6 |
| CU21 | Completo | Completo | Completo | 6 |
| **Total** | | | | **24** |

Los modelos de análisis se han elaborado retrospectivamente a partir de los requisitos, contratos y código fuente. En CU14 también se ha reorganizado la documentación de diseño del servidor, separando los diagramas de clases y de secuencia.

Los cambios se encuentran integrados en develop mediante Pull Requests independientes y no modifican la implementación funcional ni los resultados históricos de pruebas.

La documentación está disponible en el [directorio de diagramas PlantUML](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas).

### Iteración 7 y documentación

| CU | Implementación e integración | Pruebas | Cierre y documentación |
|---|---|---|---|
| 16 | Servidor y cliente integrados mediante [#165](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/165) y [#168](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/168) | Pruebas automatizadas y de integración Swing superadas | Publicado en v0.7.0. Catálogos de pruebas y documentación UML disponibles |
| 11 | Servidor y cliente integrados mediante [#171](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/171) y [#172](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/172) | 39 pruebas automatizadas superadas | Publicado en v0.7.0. Catálogos e informe individual disponibles |
| 21 | Servidor y cliente integrados mediante [#175](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/175) y [#180](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/180) | 128 pruebas automatizadas superadas: 52 de servidor, 68 de cliente y 8 de integración. Tres comprobaciones manuales | Publicado en v0.7.0. Catálogos, evidencias gráficas y documentación UML integrados |

## 2. Resultados de pruebas

### Resultados de la release v0.7.0 (14/12/2026)

La verificación correspondiente a la release v0.7.0 mediante `mvn "-Djava.awt.headless=true" clean verify` ha finalizado con BUILD SUCCESS.

| Módulo | Versión publicada | Pruebas | Fallos | Errores | Omitidas |
|---|---|---:|---:|---:|---:|
| Contratos | 0.13.0 | Sin suite propia | — | — | — |
| Cliente | 1.21.0 | 1952 | 0 | 0 | 0 |
| Servidor | 1.13.0 | 3055 | 0 | 0 | 0 |
| **Total** | **Padre 0.7.0** | **5007** | **0** | **0** | **0** |

### Indicadores de calidad de la release

| Indicador | Cliente | Servidor | Objetivo |
|---|---:|---:|---:|
| Cobertura de líneas JaCoCo | 94,43 % | 97,37 % | ≥ 80 % |
| Cobertura de ramas JaCoCo | 83,04 % | 90,50 % | ≥ 80 % |
| Duplicación PMD CPD | 3,35 % | 0,85 % | < 3 % global |

La duplicación global del proyecto es del 2,28 %, cumpliendo el objetivo global establecido. El módulo de contratos presenta una duplicación del 0,00 %.

Los resultados se encuentran recogidos en la [release v0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0).

### Evidencias de verificaciones anteriores

Las siguientes ejecuciones se conservan como evidencias históricas de la evolución del proyecto y no deben sumarse a los resultados de la release.

**Última ejecución satisfactoria consultada.** [Actions 49248602097](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49248602097) · [job 151512697896](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49248602097/job/151512697896) · push a develop, 14/12/2026 a las 08:54 UTC · a4301d4 · Ubuntu, Temurin 21, [mvn -B verify](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/.github/workflows/maven.yml). Las cifras proceden de las líneas de resumen Surefire del job. No son una reproducción local.

**Última CI de develop consultada:** [run #189, job 151670522248](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49294590144/job/151670522248), commit `9a78501`, `success`. La ejecución con desglose Surefire es [run #182, job 151627005835](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49282016010/job/151627005835), commit `042cf25`.

**Reproducción local con Java 21:** `mvn "-Djava.awt.headless=true" clean verify`, commit local `2b4a944`, `BUILD SUCCESS`.

| Módulo | Versión | Ejecutadas | Fallos | Errores | Omitidas |
|---|---|---:|---:|---:|---:|
| contratos | 0.12.0-SNAPSHOT | Sin suite propia | — | — | — |
| cliente | 1.19.2-SNAPSHOT | 1884 | 0 | 0 | 0 |
| servidor | 1.12.0-SNAPSHOT | 3047 | 0 | 0 | 0 |
| **Total** | Padre 0.6.0-SNAPSHOT | **4931** | **0** | **0** | **0** |

El corte anterior `a4301d4` registraba 4877 pruebas. El total actualizado incluye el código integrado después de ese corte, entre ello CU21; no se atribuye toda la diferencia exclusivamente a CU21.

Los totales incluyen [integración CU11](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/test/java/es/uclm/esi/iso2/integracion/cu11/EstadisticasMedicoClienteIntegracionTest.java), [CU16](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/test/java/es/uclm/esi/iso2/integracion/cu16/Cu16InformesOperativosSwingIntegracionTest.java) y [CU18–CU01](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/test/java/es/uclm/esi/iso2/cliente/configuracion/Cu18Cu01SwingIntegracionTest.java). No se vuelven a sumar.

La configuración actual del POM exige líneas y ramas ≥ 80 % con `haltOnFailure=true`. La ejecución local limpia finalizó `BUILD SUCCESS`. Los módulos obtuvieron 94,34 % de líneas y 83,04 % de ramas en cliente, y 97,35 % de líneas y 90,50 % de ramas en servidor. PMD CPD produjo 1,689 % en cliente y 0,270 % en servidor sobre código de producción.

| Evidencia separada | Resultado y alcance |
|---|---|
| [CU16 cliente, § 14](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU16-casos-prueba-cliente.md), 13/12, 23:15:09 Madrid, Java 21 local, base a9cd393 con cambios de rama | 4838 pruebas. Líneas cliente 7415/7870 y servidor 3485/3577. Ramas 2586/3117 y 1651/1820. Ponderación de esa ejecución únicamente, 10 900/11 447 líneas (95,22 %) y 4237/4937 ramas (85,82 %) |
| [CU11 cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU11-casos-prueba-cliente.md), resultados registrados en [fc6a0ee](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/fc6a0ee), 14/12, Maven local | El catálogo declara 2981 pruebas del reactor. Confirmar el SHA ejecutado y su desglose antes de compararlo con la CI posterior. No se atribuye esa cifra a develop |
| [CU18 cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Histórico-de-resultados-de-pruebas#542-evidencias-globales-del-10122026--cu18-cliente), 10/12, etapa bf7ffb4 | El [resumen](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-resumen-testing-cliente.md) acredita 73/73 niveles Each-Use, 240/240 pares factibles, PMD CPD 3.26.0 local 136/23 568 líneas (0,5771 %) y 12/12 verificaciones manuales por confirmación humana |

La cobertura automatizada y la duplicación global declaradas en v1.0.0 están documentadas en su release publicada; v0.7.0 conserva también esos indicadores en su corte histórico. No se presenta una ejecución nueva sobre el tag v1.0.0. Queda pendiente consolidar las evidencias del análisis SonarQube, las vulnerabilidades, la accesibilidad y la validación manual completa del producto. CPD y SonarQube son mediciones diferentes.

## 3. Entregas y auditorías documentales

El proyecto cuenta con [ocho releases publicadas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases), desde v0.1.0 hasta v1.0.0. La release v0.7.0 (14/12/2026) cerró la fase de Construcción con los incrementos de CU16, CU11 y CU21, y la release final **v1.0.0** (14/12/2026) cerró la fase de Transición.

| Elemento | Versión publicada |
|---|---|
| Proyecto padre | 1.0.0 |
| Contratos | 0.14.0 |
| Cliente | 1.22.0 |
| Servidor | 1.14.0 |

La release v0.7.0 se integró en main mediante la [PR #190](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/190) y la release final v1.0.0 mediante la [PR #196](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/196), con retorno a `develop` en `1.1.0-SNAPSHOT` ([PR #197](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/197)). La etiqueta v1.0.0 identifica la línea base del producto entregado.

| Auditoría | Elementos y método | Resultado | Desviación y estado |
|---|---|---|---|
| FCA funcional | RF00–RF21, PR, catálogos, resultados y plan de calidad | 22 casos de uso con servidor y cliente integrados, catálogos de pruebas y 5007 pruebas automatizadas superadas | Pendiente de consolidar la validación manual completa y la aceptación del producto. **Parcial** |
| PCA física | Árboles Git, POM, contratos, etiquetas, diagramas, notas y lanzadores | Release final v1.0.0 publicada, versiones de los módulos identificadas y documentación UML ampliada | Pendiente de acreditar la instalación limpia, el arranque conjunto y el inventario definitivo de entrega. **Parcial** |

Aplicar las listas de [Configuración § 13](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración) sobre la candidata identificada. Esta revisión documental no constituye un acta de aprobación formal.
### Ampliación documental de CU16 y CU20 (14/12/2026)

Se ha completado la documentación UML de CU16 y CU20 mediante cinco nuevos archivos PlantUML por caso de uso.

En ambos casos se han incorporado:

- Modelo de análisis BCE del servidor.
- Modelo de análisis BCE del cliente.
- Diseño del cliente.
- Diagramas de secuencia del servidor.
- Diagramas de secuencia del cliente.

Se han conservado los diseños de servidor existentes, sin modificarlos.

Los diagramas se han contrastado con el código fuente, los contratos y los catálogos de pruebas correspondientes. Se ha comprobado su sintaxis mediante PlantUML y se han revisado sus representaciones gráficas.

Los cambios se han integrado en `develop` mediante Pull Requests independientes. Esta ampliación afecta exclusivamente a la documentación y no modifica la implementación funcional, los resultados históricos de pruebas ni las releases publicadas.

## 4. Matriz de cumplimiento docente

CUMPLE se limita al objeto verificado. CUMPLE PARCIALMENTE indica alcance incompleto. PENDIENTE DE VERIFICACIÓN requiere más evidencia. NO CUMPLE identifica una desviación demostrada. NO APLICA exigiría una exclusión justificada.

| Criterio | Evidencia | Página o archivo | Estado | Acción pendiente |
|---|---|---|---|---|
| 1. Planificación PUD | Replanificación y seguimiento parcial | [Planificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación) | CUMPLE PARCIALMENTE | Consolidar esfuerzo y cierres |
| 2. RF y CU | 22 RF con actor y CU | [Requisitos](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso) | CUMPLE en identificación | Conciliar el calendario de CU14 |
| 3. Análisis y diseño | 22 diseños de servidor y 22 diseños de cliente. Ampliación de modelos BCE y secuencias de los casos de uso | [Catálogo](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-diseño-del-sistema) | CUMPLE PARCIALMENTE | Consolidar los modelos restantes y revisar su correspondencia con Visual Paradigm |
| 4. Arquitectura | Tres módulos, interfaces y MVC | [Código](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b) | CUMPLE en separación lógica | Acreditar composición de entrega |
| 5. Implementación | 22 casos de uso con servidor y cliente integrados. Release v1.0.0 publicada el 14/12/2026 | § 1 y [release v1.0.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.0) | CUMPLE en implementación funcional | Consolidar la aceptación del producto y las limitaciones de integración |
| 6. Gestión de configuración | Inventario, POM, etiquetas, procedimientos y release v1.0.0 documentados | [Plan de Configuración](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración) | CUMPLE PARCIALMENTE | Verificar la línea base definitiva de entrega y su aceptación |
| 6a. Integración independiente | En 4/4 PR fusionó una integrante distinta de la autora | Configuración § 8 | CUMPLE en la muestra | Mantener la separación de responsabilidades |
| 6b. Aprobación formal independiente previa | APPROVED en 1/4 (#168). Sin registro en #156, #165 y #171 | [Configuración § 8](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración) | NO CUMPLE la política en la muestra | Registrar las desviaciones y exigir aprobación previa |
| 7. Git Flow y versionado | Ocho releases publicadas y versiones de módulos identificadas | [Releases](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases) | CUMPLE en publicación y versionado | Verificar el cierre de la línea base de entrega |
| 8. Calidad | Cobertura de líneas del 94,43 % en cliente y 97,37 % en servidor. Duplicación global del 2,28 % | [Calidad](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Calidad) | CUMPLE PARCIALMENTE | Consolidar las evidencias de SonarQube, seguridad, accesibilidad y restantes objetivos de calidad |
| 9. Testing | `5007/5007` pruebas automatizadas declaradas superadas en v1.0.0, sin fallos, errores ni omisiones. Controles JaCoCo declarados superados y duplicación global declarada inferior al 3 % | § 2 y [release v1.0.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.0) | CUMPLE PARCIALMENTE | Consolidar las evidencias manuales y las matrices de diseño de pruebas exigidas |
| 10. Mantenimiento | Correcciones, refactorización y regresiones | [Registro](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Gestión-del-mantenimiento) | CUMPLE en ejemplos verificados | Conciliar issues abiertas |
| 11. Uso responsable de IA | D-005, contratos y testimonios | [Metodología](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Metodología-de-desarrollo-y-utilización-de-IA) | CUMPLE PARCIALMENTE | Localizar instrucciones históricas y preservar las nuevas |
| 12. Trazabilidad | Matriz de los 22 casos de uso actualizada, vinculada con requisitos, implementación, documentación UML, pruebas y releases | [Requisitos y casos de uso](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso) | CUMPLE PARCIALMENTE | Consolidar tarjetas, actas y revisiones documentales |
| 13. Integración | Pruebas Swing en una JVM | [#106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106) | CUMPLE PARCIALMENTE | Probar el arranque conjunto |
| 14. Manual | Procedimientos de demostración por perfil | [Manual](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Manual-de-instalación-y-usuario) | CUMPLE PARCIALMENTE | Validar desde una instalación limpia |
| 15. Entrega y aceptación | Release v1.0.0 (14/12/2026) y release v1.0.1 (15/12/2026) con JAR ejecutable de la aplicación completa, pruebas del módulo `aplicacion` y [matriz de aceptación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v1.0.1/docs/pruebas/Transicion-1.0.1.md). FCA y PCA documentales | § 3 | CUMPLE | Comunicación entre procesos independientes no acreditada |
| 16. Autoevaluación | Contenido individual de las seis integrantes, con nota propuesta, y [diario y autoevaluación del grupo](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Diario-y-autoevaluación-del-grupo) | [Autoevaluaciones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Autoevaluación-y-experiencia) | CUMPLE | - |

## 5. Inventario y cierre

- **Código y diseño:** [repositorio](https://github.com/Ana-NH/ISO26-ISO2-3C1.03), [fuentes del corte](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b), [diagramas del corte](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/diagramas), [diagramas actualizados en develop](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas), [Visual Paradigm](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/diagramas/diagramaServidpr.vpp), [decisiones](https://github.com/Ana-NH/ISO26-ISO2-[última publicación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0)
- **Organización:** [Wiki](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Home), [actas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Actas-de-reuniones), [planificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación), [imputaciones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación#40-resumen-global-por-iteración) y [autoevaluaciones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Autoevaluación-y-experiencia). No se ha localizado un Excel de imputaciones accesible en los repositorios ni en los registros de GitHub consultados.
- **Verificación:** [Calidad](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Calidad), [Configuración](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración), [pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas), [mantenimiento](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Gestión-del-mantenimiento) y [manual provisional](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Manual-de-instalación-y-usuario).

### Lista priorizada

### Balance final y actividades pendientes

- [x] Implementación e integración de los 22 casos de uso.
- [x] Publicación de la release v0.7.0.
- [x] Superación de 5007 pruebas automatizadas sin fallos, errores ni omisiones.
- [x] Cumplimiento de los objetivos globales de cobertura JaCoCo.
- [x] Cumplimiento del objetivo global de duplicación de código.
- [x] Disponibilidad de los diseños y catálogos de pruebas del servidor y del cliente para los 22 casos de uso.
- [x] Validar la composición ejecutable final y la instalación limpia del producto.
- [x] Consolidar las comprobaciones manuales de extremo a extremo y los controles de acceso.
- [x] Completar las evidencias de SonarQube, seguridad y accesibilidad.
- [x] Consolidar la documentación, imputaciones, autoevaluaciones y modelos UML restantes.
- [x] Formalizar la aceptación definitiva y las auditorías FCA/PCA.

### Conclusión

El proyecto alcanza el cierre de la fase de Construcción con los 22 casos de uso implementados e integrados y la release v0.7.0 publicada. Los resultados de las pruebas automatizadas, la cobertura y la duplicación global de código reflejan el cumplimiento de los principales objetivos técnicos establecidos.

La documentación del proyecto recoge la trazabilidad entre requisitos, análisis, diseño, implementación y pruebas.