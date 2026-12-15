## Qué se mantiene y cómo se controla

El mantenimiento abarca defectos de comportamiento, compatibilidad del entorno, evolución de contratos y capacidad de repetir pruebas. La evidencia procede de cambios durante el desarrollo académico. No se dispone de historial de explotación clínica.

| Tipo | Criterio de clasificación | Ejemplo |
|---|---|---|
| Correctivo | El comportamiento observado incumple el esperado | Mensaje residual de CU00 o caducidad de CU01 |
| Adaptativo | El cambio permite trabajar en un entorno distinto | Configuración de pruebas Swing para ejecución sin pantalla en CU10 |
| Perfectivo | Se mejora la estructura o facilidad de evolución | Separación de responsabilidades en D-0012 |
| Preventivo | El control evita que un defecto o regresión avance sin detectarse | Umbrales JaCoCo bloqueantes y regresión de permisos CU18 sobre CU01 |

La clasificación es documental. Los RF nuevos siguen el procedimiento de cambio de alcance y no se contabilizan automáticamente como mantenimiento.

### Ciclo de una incidencia

1. Identificar síntoma, RF, CU, versión y resultado esperado. Registrar una issue y pasos reproducibles con datos sintéticos.
2. Reproducir el fallo, aislar causa y evaluar impacto sobre otros perfiles, contratos, persistencia, configuración y release. Priorizar la pérdida de integridad, acceso indebido y bloqueos.
3. Decidir corrección o aplazamiento, asignar responsable y abrir rama desde el estado afectado. Si cambia un requisito, aplicar [Configuración § 5](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración).
4. Diseñar una prueba que detecte el defecto, implementar la corrección mínima y ejecutar el caso dirigido y la regresión del reactor. Comparar resultados con [Calidad §§ 5 y 9](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Calidad).
5. Inspeccionar el diff, abrir PR, exigir CI y aprobación independiente, integrar y comprobar la versión que incorpora el cambio. Actualizar catálogo, informe, tablero y decisión cuando proceda. Cerrar solo si se verifica el criterio de resolución.

## Registro de cambios comprobados

Los identificadores M son locales a esta revisión. La versión indica inclusión del cambio en la etiqueta, no la fecha de cierre de la issue. Una incidencia puede seguir abierta con la corrección ya integrada.

| ID | CU | Problema | Tipo | Issue | Rama | Corrección | PR | Regresión | Release | Estado |
|---|---|---|---|---|---|---|---|---|---|---|
| M01 | 00 | Lógica de autenticación en dobles | Perfectivo | [#60](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/60) | bugfix/CU00-refactor-servicio | [Servicio SSO real](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/d55eee2) | [#62](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/62) | [Pruebas del servicio](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/dfcabf3) | v0.1.0 | Integrado, issue abierta |
| M02 | 00 | Mensaje de autenticación residual al volver | Correctivo | [#74](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/74) | feature/CU00-cliente | [Limpiar mensaje](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/a85fe71) | [#75](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/75) | [ControladorAutenticacionTest](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/cliente/src/test/java/es/uclm/esi/iso2/cliente/controlador/ControladorAutenticacionTest.java) | v0.1.0 | Integrado, issue abierta |
| M03 | 01 | Caducidad de sesión dependiente del reloj | Correctivo | [#82](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/82) | bugfix/CU01-refactor-servicio | [Expiración monotónica](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/6dbc478) | [#94](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/94) | [ServicioSesionesTest](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/test/java/es/uclm/esi/iso2/servicio/ServicioSesionesTest.java) | v0.2.0 | Issue cerrada |
| M04 | Transversal | Cobertura sin bloqueo efectivo | Preventivo | [#61](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/61) | bugfix/61-controles-calidad-jacoco | [Activar límites](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/ad6bc74) | [#104](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/104) | JaCoCo check en verify | v0.4.0 | Issue cerrada |
| M05 | 10 | Pruebas Swing dependientes de pantalla | Adaptativo | [#118](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/118) | bugfix/CU10-pruebas-headless | [Ajuste de Surefire](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/5638451) | [#119](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/119) | [Catálogo cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU10-casos-prueba-cliente.md) | v0.4.0 | Integrado, issue abierta |
| M06 | 05 | Avisos de vigencia y recuperación ERR03/04 | Correctivo | [#143](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/143) | feature/CU05-cliente | [Estado y controlador](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/e08157a) | [#144](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/144) | [Informe 7.6](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#76-cu05--consultar-información-sobre-pruebas-de-seguimiento-y-revisiones-periódicas) | v0.5.0 | Issue cerrada |
| M07 | 18 y 01 | Riesgo de operar tras retirar permisos | Preventivo | [#155](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/155) | feature/CU18-cliente | [Pruebas de cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/4a1c031) | [#156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156) | [Matriz de regresión](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-casos-prueba-regresion-cliente-CU01.md) | v0.6.0 | Integrado, issue abierta |
| M08 | 19 y 09 | Metadatos opcionales e idempotencia de informes | Correctivo | [#157](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/157) | feature/CU19-servidor | [Adaptadores y persistencia](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/a5fbcc7) | [#158](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/158) | [Auditoría de informes](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/test/java/es/uclm/esi/iso2/configuracion/AuditoriaInformesCu19IntegracionTest.java) | v0.6.0 | Integrado, issue abierta |
| M09 | Versión | Primera fusión con SNAPSHOT | Correctivo de configuración | [#161](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/161) | release/0.6.0 | [Versiones definitivas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/f3cb1a3) | [#163](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/163) | [CI](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48874167953) y contraste de POM | v0.6.0 | Publicada, retorno por verificar |
| M10 | Transversal | La v1.0.0 no tenía un lanzador único del producto completo | Correctivo | [#106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106) | hotfix/1.0.1-lanzador | [Módulo aplicacion y JAR ejecutable](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/202/files) | [#202](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/202) y [#203](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/203) | 5.016 pruebas superadas (8 nuevas del módulo `aplicacion`) | [v1.0.1](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.1) | Integrado en `main` y `develop` |

La [PR #111](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/111) de bugfix/CU01-correcciones-integracion documenta además el tratamiento de System.in en la demo. Su [cambio](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/4f4f68c) se limita al lanzador de prueba. No supone una nueva función de citas.

## Refactorización del 30/11

El [acta 08](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Actas-de-reuniones) y [D-0012](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/DECISIONS.md) explican el riesgo de validar reglas de negocio alojadas en mocks. Frente a continuar añadiendo CU sobre esa base, se congeló [7f03df2](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/7f03df2) y se priorizó separar modelo, servicios y persistencia. Los dobles quedaron destinados a dependencias externas. En CU00 se inyecta el proveedor SSO y se verifica el servicio. En CU01 se revisaron las sesiones y la concurrencia. D-0013 extendió el trabajo a interfaces compartidas y MVC.

El cambio obligó a revisar diseños, catálogos y planificación antes de continuar los incrementos. La meta de la refactorización fue conservar funciones observables. La introducción de permisos o de nuevos flujos exige sus propios requisitos y pruebas. Los cambios estructurales no demuestran por sí mismos equivalencia completa ni transporte real entre procesos.

## Regresión y resultados

Mantener cada prueba junto al módulo y su identificador de catálogo. Tras modificar un contrato, repetir las pruebas de productores y consumidores. Tras corregir una vista, combinar pruebas sin pantalla con el guion manual. El [workflow](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/.github/workflows/maven.yml) ejecuta `mvn -B verify`. Surefire registra resultados y JaCoCo comprueba los mínimos configurados.

| Ejecución | Alcance y resultados observados |
|---|---|
| [CU18, 10/12](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Histórico-de-resultados-de-pruebas#542-evidencias-globales-del-10122026--cu18-cliente), checkout temporal 3c8b34a | 1633 de cliente y 2532 de servidor, 4165 superadas. La cabecera bf7ffb4 es otra referencia |
| [CU16, 13/12](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Histórico-de-resultados-de-pruebas#546-evidencias-globales-del-13122026--cu16-servidor), checkout temporal 768fab0 | 1801 de cliente y 2963 de servidor, 4764 superadas |
| [Develop, 14/12](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49248602097/job/151512697896), a4301d4 | 1884 de cliente y 2993 de servidor, 4877 superadas. Incluye una ejecución de Cu18Cu01SwingIntegracionTest, nueve de integración Swing de CU16 y cuatro de CU11 |

Cada fila corresponde a una regresión completa en su contexto. Las cantidades no se suman entre versiones. La evolución del número de pruebas no mide por sí sola el número de defectos corregidos.

## Riesgos, deuda y evaluación

| Elemento | Problema | Impacto | Prioridad | Evidencia | Estado |
|---|---|---|---|---|---|
| Integración | Composición final pendiente | No se acredita arranque conjunto | Crítica | [#106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106) | Abierta |
| Seguridad | Aplicación transversal y cifrado sin acreditación completa | Acceso y confidencialidad | Crítica | Calidad §§ 7 y 10 | Riesgo pendiente |
| Sesiones | Ratificación de D-0014 | Criterios de sesión divergentes | Alta | DECISIONS.md | Propuesta |
| Control de cambios | Falta APPROVED en tres PR de la muestra | Inspección formal incompleta | Alta | Configuración § 8 | Desviación confirmada |
| Estado documental | Issues abiertas con cambios integrados y notas provisionales | Dificulta reproducir la entrega | Alta | M01–M09 | Conciliar evidencias |
| Entorno | Dependencias simuladas y datos en memoria | Sin persistencia hospitalaria acreditada | Según alcance | [README](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/README.md) | Limitación académica |

El equipo declara que otra integrante revisa los cambios. La fusión independiente identifica quién integró el cambio. La ausencia de APPROVED previo incumple el registro formal exigido, pero no demuestra que faltara revisión humana. Existe evidencia de mantenimiento en servidor, cliente, pruebas y configuración. El cierre requiere revisar las incidencias abiertas con sus responsables y repetir la regresión de la candidata final.
