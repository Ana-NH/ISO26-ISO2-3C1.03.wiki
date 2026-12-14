**Evaluación provisional previa a la entrega del 15/12/2026.** El sistema académico de radiodiagnóstico del SESCAM gestiona el circuito de solicitudes, citas, pruebas, imágenes e informes de cuatro perfiles. El cliente Swing y los servicios comparten contratos Java. Hay 21 CU con servidor y cliente integrados en develop. El CU21 dispone de servidor integrado y cliente implementado y verificado, pendiente de confirmar su integración definitiva. La última release publicada es [v0.6.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.6.0). La integración de componentes en pruebas no acredita la aceptación del producto completo.

**Corte del 14/12/2026.** [Develop a4301d4](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/a4301d450dbaf66deb1c3ad7ae290849b9aa325b) · [main f363534](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/f363534005be3a34609452bcdf16fbdb2ecc359d) · Wiki de referencia `dd6b6bc44ab3d4fbbd2ee1d72e6c1459c41eb7a2`. Se han contrastado los extractos docentes de enunciadoPracticaESPv1.15.3 facilitados al equipo, el historial y los registros de GitHub. No se acredita certificación externa ni despliegue sanitario.

## 1. Estado de los casos de uso

[Equipos y roles](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Equipos-y-roles) identifica a las seis responsables y a Ana Navamuel Hazas como coordinadora. Cada fila remite a la [matriz funcional](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso) y al [inventario de diseños](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-diseño-del-sistema). En análisis, **RF/CU** indica que existen actor y descripción funcional, sin que se haya localizado un modelo individual de análisis separado. **BCE y secuencias S/C** identifica los modelos de análisis del servidor y del cliente. En diseño, **S** y **C** indican ficheros PlantUML de servidor y cliente. Un guion indica que no se localizó el fichero individual. La ampliación documental de CU00, CU01, CU09 y CU18 se recoge por separado del corte técnico original.

En testing, los enlaces S y C abren los catálogos con casos y resultados. Para CU00–CU21 hay pruebas automatizadas documentadas en ambas partes. Las PR se muestran en orden servidor y cliente cuando están disponibles. Se conserva la comprobación de las 42 fusiones del corte original en develop y, para los CU publicados, su presencia en la etiqueta indicada. El servidor de CU21 se ha integrado posteriormente mediante el PR #175. La publicación no equivale a aceptación final ni acredita todos los recorridos manuales.

| RF | CU | Actor | Responsable | Análisis | Diseño | Servidor | Cliente | Testing | PR | Release | Estado |
|---|---|---|---|---|---|---|---|---|---|---|---|
| RF00 | CU00 | Todos | Cristina | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU00-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU00-casos-prueba-cliente.md) | [#62](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/62) · [#75](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/75) | v0.1.0 | Publicado, informe por CU |
| RF01 | CU01 | Paciente | Cristina | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU01-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU01-casos-prueba-cliente.md) | [#94](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/94) · [#96](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/96) | v0.2.0 | Publicado, informe por CU |
| RF02 | CU02 | Paciente | Adriana | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU02-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU02-casos-prueba-cliente.md) | [#138](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/138) · [#140](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/140) | v0.5.0 | Publicado, informe por CU |
| RF03 | CU03 | Paciente | Ana | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU03-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU03-casos-prueba-cliente.md) | [#124](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/124) · [#125](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/125) | v0.4.0 | Publicado, informe por CU |
| RF04 | CU04 | Paciente | Celia | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU04-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU04-casos-prueba-cliente.md) | [#147](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/147) · [#148](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/148) | v0.5.0 | Publicado, informe por CU |
| RF05 | CU05 | Paciente | Lucía | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU05-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU05-casos-prueba-cliente.md) | [#142](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/142) · [#144](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/144) | v0.5.0 | Publicado, informe por CU |
| RF06 | CU06 | Médico | María | RF/CU | — | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU06-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU06-casos-prueba-cliente.md) | [#70](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/70) · [#87](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/87) | v0.1.0 | Publicado, informe por CU |
| RF07 | CU07 | Médico | María | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU07-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU07-casos-prueba-cliente.md) | [#101](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/101) · [#103](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/103) | v0.3.0 | Publicado, informe por CU |
| RF08 | CU08 | Médico | Celia | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU08-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU08-casos-prueba-cliente.md) | [#120](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/120) · [#121](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/121) | v0.4.0 | Publicado, informe por CU |
| RF09 | CU09 | Médico | Cristina | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU09-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU09-casos-prueba-cliente.md) | [#113](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/113) · [#115](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/115) | v0.4.0 | Publicado, informe por CU |
| RF10 | CU10 | Médico | Lucía | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU10-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU10-casos-prueba-cliente.md) | [#108](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/108) · [#110](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/110) | v0.4.0 | Publicado, informe por CU |
| RF11 | CU11 | Médico | Ana | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/docs/pruebas/CU11-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/docs/pruebas/CU11-casos-prueba-cliente.md) · [7.21](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#721-cu11--consultar-estadísticas-de-uso-de-recursos-y-tiempos-de-espera-para-sus-solicitudes) | [#171](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/171) · [#172](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/172); sin registros APPROVED | v0.7.0 prevista | Implementado e integrado; 39/39 pruebas automatizadas superadas; revisión independiente y evidencia manual pendientes |
| RF12 | CU12 | Administrativo | Lucía | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU12-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU12-casos-prueba-cliente.md) | [#65](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/65) · [#81](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/81) | v0.1.0 | Publicado, informe por CU |
| RF13 | CU13 | Administrativo | Lucía | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU13-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU13-casos-prueba-cliente.md) | [#91](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/91) · [#93](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/93) | v0.2.0 | Publicado, informe por CU |
| RF14 | CU14 | Administrativo | Celia | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU14-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU14-casos-prueba-cliente.md) | [#73](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/73) · [#89](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/89) | v0.1.0 | Publicado, informe por CU |
| RF15 | CU15 | Administrativo | Adriana | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU15-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU15-casos-prueba-cliente.md) | [#97](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/97) · [#100](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/100) | v0.3.0 | Publicado, informe por CU |
| RF16 | CU16 | Administrativo | Adriana | BCE y secuencias S/C | S y C | Integrado | Integrado | [[S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU16-casos-prueba.md)](https://github.com/Ana-NH/ISO26-ISO2-3[C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU16-casos-prueba-cliente.md)1.03/blob/develop/docs/pruebas/CU16-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU16-casos-prueba-cliente.md) | [[#165](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/165)](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/165) · [[#168](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/168)](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/168) | v0.7.0 prevista | Finalizado, documentación UML completada |
| RF17 | CU17 | Administrador | Ana | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU17-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU17-casos-prueba-cliente.md) | [#69](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/69) · [#86](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/86) | v0.1.0 | Publicado, informe por CU |
| RF18 | CU18 | Administrador | Cristina | BCE y secuencias S/C | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-casos-prueba-cliente.md) | [#154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154) · [#156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156) | v0.6.0 | Publicado, informe por CU |
| RF19 | CU19 | Administrador | María | RF/CU | S y C | Integrado | Integrado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU19-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU19-casos-prueba-cliente.md) | [#158](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/158) · [#160](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/160) | v0.6.0 | Publicado, informe por CU |
| RF20 | CU20 | Administrador | Adriana | BCE y secuencias S/C | S y C | Integrado | Integrado | [[S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU20-casos-prueba.md)](https://github.com/Ana-NH/ISO26-ISO2-3[C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU20-casos-prueba-cliente.md)1.03/blob/develop/docs/pruebas/CU20-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU20-casos-prueba-cliente.md) | [[#71](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/71)](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/71) · [[#88](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/88)](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/88) | v0.1.0 | Publicado, documentación UML completada |
| RF21 | CU21 | Administrador | Celia | RF/CU | S y C | Integrado | Implementado y verificado | [S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU21-casos-prueba.md) · [C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/feature/CU21-cliente/docs/pruebas/CU21-casos-prueba-cliente.md) · [7.22](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#722-cu21--generar-estadísticas-globales-y-reportes-de-uso) | [#175](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/175) · [Issue cliente #176](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/176) | v0.7.0 prevista | 128/128 pruebas automatizadas y 3/3 comprobaciones manuales superadas; pendiente de confirmar integración del cliente |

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

### Iteración 7 y documentación

| CU | Implementación e integración | Pruebas | Cierre y documentación |
|---|---|---|---|
| 16 | **Finalizado según el equipo.** Servidor [a9cd393](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/a9cd393) y cliente [22b2d98](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/22b2d98) en develop | CI verde en [#165](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49154648225) y [#168](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49179633678). Nueve pruebas de integración Swing en el último job | Catálogos presentes. Informes §§ 5.46 y 7.16 recogen servidor. Falta consolidar cliente y verificación visual. [#164](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/164) y [#166](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/166) siguen abiertas |
| 11 | **En finalización.** Servidor [debb9f6](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/debb9f6) y cliente [a4301d4](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/a4301d4) ya incorporados | [CI servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49194665885) y [cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49247903652) satisfactorias. Cuatro pruebas de integración en el último job | [#169](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/169) y [#170](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/170) cerradas. Falta informe individual y confirmar cierre del CU con el equipo |
| 21 | **Servidor integrado y cliente implementado y verificado.** Responsable: Celia Zarcero de la Morena. Servidor integrado en [042cf25](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/042cf25) mediante [#175](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/175). Cliente desarrollado en feature/CU21-cliente | 52/52 pruebas del servidor, 68/68 del cliente y 8/8 de integración. Tres escenarios gráficos superados. Maven BUILD SUCCESS | Diagramas de diseño, catálogos de pruebas y evidencias incorporados. Informes §§ 5.48 y 7.22 actualizados. Esfuerzo real: 5 h; coste: 125,00 €. Pendiente de confirmar integración definitiva del cliente y publicación de v0.7.0 |

## 2. Resultados de pruebas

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

Los totales incluyen [integración CU11](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/test/java/es/uclm/esi/iso2/integracion/cu11/EstadisticasMedicoClienteIntegracionTest.java), [CU16](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/test/java/es/uclm/esi/iso2/integracion/cu16/Cu16InformesOperativosSwingIntegracionTest.java) y [CU18–CU01](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/test/java/es/uclm/esi/iso2/cliente/configuracion/Cu18Cu01SwingIntegracionTest.java). No se vuelven a sumar. JaCoCo confirmó los controles en 167 clases de cliente y 153 de servidor. El [POM](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/pom.xml) exige líneas ≥ 75 % y ramas ≥ 65 % por módulo evaluado. El criterio docente permite líneas o instrucciones ≥ 75 %. El registro consultado no da los porcentajes exactos de líneas, instrucciones ni ramas de este build. No permite certificar el objetivo interno > 80 % de líneas.

| Evidencia separada | Resultado y alcance |
|---|---|
| [CU16 cliente, § 14](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU16-casos-prueba-cliente.md), 13/12, 23:15:09 Madrid, Java 21 local, base a9cd393 con cambios de rama | 4838 pruebas. Líneas cliente 7415/7870 y servidor 3485/3577. Ramas 2586/3117 y 1651/1820. Ponderación de esa ejecución únicamente, 10 900/11 447 líneas (95,22 %) y 4237/4937 ramas (85,82 %) |
| [CU11 cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU11-casos-prueba-cliente.md), resultados registrados en [fc6a0ee](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/fc6a0ee), 14/12, Maven local | El catálogo declara 2981 pruebas del reactor. Confirmar el SHA ejecutado y su desglose antes de compararlo con la CI posterior. No se atribuye esa cifra a develop |
| [CU18 cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#542-evidencias-globales-del-10122026--cu18-cliente), 10/12, etapa bf7ffb4 | El [resumen](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-resumen-testing-cliente.md) acredita 73/73 niveles Each-Use, 240/240 pares factibles, PMD CPD 3.26.0 local 136/23 568 líneas (0,5771 %) y 12/12 verificaciones manuales por confirmación humana |
| [CU21 servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU21-casos-prueba.md), 14/12/2026 | 52/52 pruebas específicas superadas. Servicio: 98,21 % de líneas y 80 % de ramas. Adaptador: 100 % de líneas. Servidor integrado mediante PR #175 |
| [CU21 cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/feature/CU21-cliente/docs/pruebas/CU21-casos-prueba-cliente.md), 14/12/2026 | 68/68 pruebas del cliente y 8/8 de integración superadas. Cobertura global del cliente: 94,43 % de líneas, 83,04 % de ramas y 95,33 % de instrucciones. Vista: 100 % de líneas. Controlador: 98,39 % de líneas |
| [CU21, verificación manual y resultados](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#722-cu21--generar-estadísticas-globales-y-reportes-de-uso), 14/12/2026 | Tres escenarios gráficos superados: estadísticas pobladas, vacías y parcialmente pobladas. Verificación final mediante mvn clean verify con BUILD SUCCESS en los cuatro módulos |

**Actualización de la verificación del CU21 (14/12/2026).**

La implementación del CU21 ha superado 128 ejecuciones automatizadas específicas, distribuidas en 52 pruebas del servidor, 68 del cliente y 8 de integración cliente-servidor, sin fallos, errores ni omisiones.

La verificación final mediante `mvn clean verify` ha finalizado con BUILD SUCCESS y todos los controles JaCoCo superados.

| Módulo | Versión verificada | Resultado |
|---|---|---|
| radiodiagnostico | 0.6.0-SNAPSHOT | SUCCESS |
| contratos | 0.12.0-SNAPSHOT | SUCCESS |
| cliente | 1.20.0-SNAPSHOT | SUCCESS |
| servidor | 1.12.0-SNAPSHOT | SUCCESS |

Los resultados específicos del CU21 no se suman directamente al total histórico de pruebas del reactor, puesto que parte de las ejecuciones del servidor ya están incluidas en las verificaciones anteriores.

La duplicación, el análisis SonarQube, las vulnerabilidades, las pruebas manuales y la accesibilidad de la candidata final quedan pendientes de evidencia específica. CPD y SonarQube son mediciones diferentes.

## 3. Entregas y auditorías documentales

Se contrastaron las [seis releases](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases) y sus [líneas base y versiones de módulos](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración#6-versiones-y-líneas-base). v0.6.0 sigue en main. No aparecen v0.7.0 ni v1.0.0 publicadas. El POM de develop conserva 0.6.0-SNAPSHOT. Confirmar el retorno y el próximo versionado antes del cierre.

| Auditoría | Elementos y método | Resultado | Desviación y estado |
|---|---|---|---|
| FCA funcional | RF00–21, PR, catálogos, resultados y [Calidad](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Calidad) | 22 CU con implementación de servidor y cliente documentada. CU21 con 128 pruebas automatizadas y tres comprobaciones gráficas superadas | Pendientes la confirmación de integración definitiva del cliente CU21, la cobertura funcional completa, los permisos transversales y la aceptación del producto. **Parcial** |
| PCA física | Árboles Git, POM, contratos, etiquetas, diagramas, notas y lanzadores | Versiones de v0.6.0 identificadas, tres módulos en develop y demostraciones de prueba | Sin manifiesto completo que vincule código, Wiki y paquete final. Falta reproducir instalación y arranque. **Parcial** |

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

### Implementación y documentación del CU21 (14/12/2026)

Se ha implementado el caso de uso CU21, correspondiente al requisito RF21: Generar estadísticas globales y reportes de uso.

La funcionalidad permite al administrador consultar indicadores de solicitudes, citas, pruebas realizadas y ocupación de agendas, así como agrupaciones por prioridad y tipo de prueba.

Se ha mantenido la arquitectura MVC, la separación entre cliente y servidor mediante contratos compartidos y la autorización mediante sesión, rol y permiso funcional.

Se han incorporado los siguientes elementos documentales:

- [Diagrama de diseño del servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU21-diseno-servidor.puml).
- [Diagrama de diseño del cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/feature/CU21-cliente/docs/diagramas/CU21-diseno-cliente.puml).
- [Catálogo de pruebas del servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU21-casos-prueba.md).
- [Catálogo de pruebas del cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/feature/CU21-cliente/docs/pruebas/CU21-casos-prueba-cliente.md).
- [Resultados y evidencias gráficas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#722-cu21--generar-estadísticas-globales-y-reportes-de-uso).

El esfuerzo real ha sido de 5 horas, distribuidas en 2 horas para el servidor y 3 horas para el cliente, con un coste total de 125,00 €.

La implementación del servidor se encuentra integrada en develop y el cliente ha superado la verificación local. Quedan pendientes la confirmación de su integración definitiva y la publicación de la release v0.7.0.

## 4. Matriz de cumplimiento docente

CUMPLE se limita al objeto verificado. CUMPLE PARCIALMENTE indica alcance incompleto. PENDIENTE DE VERIFICACIÓN requiere más evidencia. NO CUMPLE identifica una desviación demostrada. NO APLICA exigiría una exclusión justificada.

| Criterio | Evidencia | Página o archivo | Estado | Acción pendiente |
|---|---|---|---|---|
| 1. Planificación PUD | Replanificación y seguimiento parcial | [Planificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación) | CUMPLE PARCIALMENTE | Consolidar esfuerzo y cierres |
| 2. RF y CU | 22 RF con actor y CU | [Requisitos](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso) | CUMPLE en identificación | Conciliar el calendario de CU14 |
| 3. Análisis y diseño | Catálogo de arquitectura actualizado con los diseños de servidor y cliente del CU21 y los modelos de análisis BCE y secuencias de CU00, CU01, CU09, CU16, CU18 y CU20 | [Catálogo](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-diseño-del-sistema) | CUMPLE PARCIALMENTE | Localizar o completar los modelos pendientes de los restantes CU y revisar la documentación global |
| 4. Arquitectura | Tres módulos, interfaces y MVC | [Código](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b) | CUMPLE en separación lógica | Acreditar composición de entrega |
| 5. Implementación | CU11 servidor/cliente integrados por #171/#172; CU21 servidor integrado por #175 y cliente implementado y verificado | § 1 y §§ 7.21 y 7.22 de Informes | CUMPLE PARCIALMENTE | Confirmar integración definitiva del cliente CU21, acreditar revisión independiente y completar aceptación y release |
| 6. Gestión de configuración | Inventario, POM, tags y procedimientos documentados. Retorno y aceptación pendientes | [Plan de Configuración](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración) | CUMPLE PARCIALMENTE | Conciliar el retorno y verificar la línea base final |
| 6a. Integración independiente | En 4/4 PR fusionó una integrante distinta de la autora | Configuración § 8 | CUMPLE en la muestra | Mantener la separación de responsabilidades |
| 6b. Aprobación formal independiente previa | APPROVED en 1/4 (#168). Sin registro en #156, #165 y #171 | [Configuración § 8](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración) | NO CUMPLE la política en la muestra | Registrar las desviaciones y exigir aprobación previa |
| 7. Git Flow y versionado | Seis tags y versiones contrastadas | § 3 | CUMPLE PARCIALMENTE | Verificar retorno y candidato |
| 8. Calidad | Seis características y criterios medibles. CU21 con cobertura de líneas del servicio del 98,21 %, vista del 100 % y controlador del 98,39 % | [Calidad](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Calidad) | CUMPLE PARCIALMENTE | Medir los objetivos de la versión final, duplicación y SonarQube |
| 9. Testing | 4931/4931 en la verificación local anterior; CU21 con 128/128 pruebas específicas y 3/3 comprobaciones manuales superadas; JaCoCo supera los controles configurados | § 2 y §§ 7.21 y 7.22 de Informes | CUMPLE PARCIALMENTE | Consolidar los resultados de la candidata final y las evidencias pendientes |
| 10. Mantenimiento | Correcciones, refactorización y regresiones | [Registro](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Gestión-del-mantenimiento) | CUMPLE en ejemplos verificados | Conciliar issues abiertas |
| 11. Uso responsable de IA | D-005, contratos y testimonios | [Metodología](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Metodología-de-desarrollo-y-utilización-de-IA) | CUMPLE PARCIALMENTE | Localizar instrucciones históricas y preservar las nuevas |
| 12. Trazabilidad | Actas, tareas, PR, etiquetas y Wiki | [Actas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Actas-de-reuniones) y Configuración § 12 | CUMPLE PARCIALMENTE | Vincular tarjetas, PC-01 y revisiones documentales |
| 13. Integración | Pruebas Swing en una JVM, incluyendo ocho pruebas de integración cliente-servidor del CU21 superadas | [#106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106) y § 7.22 de Informes | CUMPLE PARCIALMENTE | Probar el arranque conjunto y verificar la candidata final |
| 14. Manual | Procedimientos de demostración por perfil | [Manual](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Manual-de-instalación-y-usuario) | CUMPLE PARCIALMENTE | Validar desde una instalación limpia |
| 15. Entrega y aceptación | FCA y PCA documentales | § 3 | PENDIENTE DE VERIFICACIÓN | Aprobar candidata y entregables |
| 16. Autoevaluación | Contenido individual de Ana, María y Cristina | [Autoevaluaciones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Autoevaluación-y-experiencia) | CUMPLE PARCIALMENTE | Pendientes Adriana, Lucía y Celia |

## 5. Inventario y cierre

- **Código y diseño:** [repositorio](https://github.com/Ana-NH/ISO26-ISO2-3C1.03), [fuentes del corte](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b), [diagramas del corte](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/diagramas), [diagramas actualizados en develop](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas), [Visual Paradigm](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/diagramas/diagramaServidpr.vpp), [decisiones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/DECISIONS.md) y [última publicación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.6.0).
- **Organización:** [Wiki](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Home), [actas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Actas-de-reuniones), [planificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación), [imputaciones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación#40-resumen-global-por-iteración) y [autoevaluaciones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Autoevaluación-y-experiencia). No se ha localizado un Excel de imputaciones accesible en los repositorios ni en los registros de GitHub consultados.
- **Verificación:** [Calidad](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Calidad), [Configuración](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración), [pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas), [mantenimiento](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Gestión-del-mantenimiento) y [manual provisional](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Manual-de-instalación-y-usuario).

### Lista priorizada

- [ ] **Crítico.** Confirmar la integración definitiva del cliente CU21, consolidar el cierre de CU11 y resolver el arranque conjunto de #106. Identificar la candidata y sus versiones.
- [ ] **Crítico.** Probar de extremo a extremo los perfiles y controles de acceso, comprobar instalación y conservar el dictamen FCA/PCA y la aprobación.
- [ ] **Alta prioridad.** Archivar Surefire, JaCoCo y análisis de calidad, revisar CI y aprobaciones, cerrar regresiones y justificar limitaciones.
- [ ] **Documental.** Completar informes de It7, actas, horas, autoevaluaciones pendientes, modelos UML restantes y manual de la versión entregada.
- [ ] **Mejora no bloqueante.** Homogeneizar nombres y vistas previas de modelos ya verificados, conservando el historial.