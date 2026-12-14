## Cómo se organiza el desarrollo

El [PUD del proyecto](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación) se dirige por casos de uso. Por ejemplo, RF11 da lugar a CU11, al contrato GestionEstadisticasMedico, a un adaptador en el servidor y a una pantalla Swing. Cada iteración añade un incremento verificable y vuelve a comprobar el anterior. La arquitectura guía el trabajo mediante interfaces comunes, MVC y pruebas entre módulos. [DECISIONS.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/DECISIONS.md) mantiene las razones de las decisiones.

| Fase | Calendario aplicado | Evidencia y cambio |
|---|---|---|
| Inicio | It0 | [Actas 01–03](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Actas-de-reuniones), requisitos, asignación, Git y CI |
| Elaboración | It1, v0.1.0 | Línea arquitectónica con CU00, 12, 17, 06, 20 y 14. D-0011 documenta el adelanto inicial de CU00–04 para probar el protocolo |
| Construcción | It2–6, v0.2.0–v0.6.0 | Citas, seguimiento, pruebas, informes, atención al paciente y seguridad. Actas 09 y 10 sobre regularización y retorno |
| Construcción en curso | It7, objetivo v0.7.0 | CU16 finalizado, CU11 en cierre y CU21 asignado. [Estado contrastado](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Entrega-final-y-evaluación-del-cumplimiento) |
| Transición prevista | It8, objetivo v1.0.0 | Arranque conjunto, integración, pruebas, empaquetado, instrucciones, despliegue y aceptación por acreditar |

El [plan inicial](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación) distribuía 22 CU en otras tantas iteraciones funcionales. El [ajuste del 30/11](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación#13-replanificación-del-proyecto-30112026) conserva ese calendario como referencia y agrupa el trabajo por entregas. La revisión docente motivó una pausa para sustituir lógica alojada en mocks por servicios comprobables. D-0012 y D-0013 explican el cambio. Las cuatro primeras releases se publicaron el 07/12. La fecha de publicación difiere de la realización de cada CU.

## Recorrido de un CU

Este procedimiento sintetiza lo acordado. Para comprobar un CU concreto se contrastan la issue, sus cambios y la evidencia de la revisión.

1. Identificar RF y actor, concretar CU, prioridad y criterio de aceptación. Relacionar la tarea con iteración y tablero.
2. Analizar responsabilidades, diseñar modelo y pantallas, definir interfaces, DTO y errores. Diseñar clases de equivalencia, límites, escenarios de fallo y combinaciones.
3. Implementar y probar el servidor en su rama. Revisar la regla de negocio con dobles de dependencias externas. Conservar diseño, catálogo y resultado.
4. Implementar y probar el cliente MVC. Componerlo con los servicios, ejecutar integración y documentar los recorridos manuales por separado.
5. Inspeccionar el diff, abrir PR por etapa, solicitar revisión a otra integrante, comprobar CI, corregir observaciones, registrar aprobación e integrar en develop.
6. Actualizar informe, esfuerzo, decisiones, estado de issue y tablero. Incorporar el incremento a la release y verificar su presencia en la etiqueta.

## Trabajo humano y apoyo de IA

D-005 reserva requisitos, análisis y diseño al equipo, incluido el diseño de pruebas. [Equipos y roles](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Equipos-y-roles) recoge las responsabilidades. La siguiente matriz describe el reparto previsto y las fuentes con las que se puede comprobar el producto de trabajo.

| RADIT | Actividades humanas | Apoyo de IA | Artefactos | Evidencias |
|---|---|---|---|---|
| R | Interpretar, priorizar y acordar requisitos | Sin delegación de decisiones | RF, actores y CU | [Matriz](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso) |
| A | Delimitar dominio, flujos y restricciones | Sin delegación del análisis | Entidades y relaciones | [Modelos disponibles](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/diagramas). Faltan vínculos individuales de análisis |
| D | Definir API, MVC, diagramas, casos de prueba y resultados esperados | El equipo evalúa cualquier alternativa y aprueba el diseño | Interfaces, PlantUML y matrices | [CU18](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-matrices-cliente) |
| I | Acotar cambios, revisar código y corregir desviaciones | Codificar diseños y refactorizar bajo supervisión | Servicios, adaptadores y vistas | [Evolución arquitectónica](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-diseño-del-sistema) |
| T | Aprobar casos, revisar aserciones, verificar ejecución y evaluar resultados | Codificar pruebas y ayudar con comandos y documentación | JUnit, informes y evidencias | [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas) |

### Herramientas, contexto y revisión

D-001 documenta VS Code y GitHub Copilot Chat. Las [autoevaluaciones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Autoevaluación-y-experiencia) recogen Copilot en la de Ana y Codex y ChatGPT en la de Cristina. Son experiencias individuales. El proyecto conserva Visual Paradigm y PlantUML, usa Git y GitHub para integrar, Java 21 y Maven para construir y GitHub Actions para ejecutar JUnit 6, Surefire y controles JaCoCo. La medición [PMD CPD de CU18](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-resumen-testing-cliente.md) es local.

La evidencia persistente incluye decisiones, interfaces, catálogos y guías como la [verificación manual de CU18](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-guia-verificacion-manual.md). El acta 06 menciona una guía de desarrollo. No se localizaron AGENTS.md, PLAN.md, CONTEXT.md ni un archivo identificable de prompts o conversaciones en los nombres del historial revisado. Estos artefactos técnicos permiten recuperar restricciones, pero no reconstruir cada instrucción enviada al agente.

**Propuesta de conservación.** Asociar a cada issue el texto depurado de la instrucción, herramienta, fecha, SHA base, alcance permitido, referencias a decisiones y contratos, respuesta aceptada o descartada, pruebas, cambios humanos y PR. Versionar el registro sin credenciales ni datos clínicos. Esta propuesta no reconstruye conversaciones anteriores.

Para prevenir el desarrollo por sugerencias sin diseño previo (*vibe coding*), el equipo debe fijar primero interfaz y criterio esperado, acotar los archivos del CU, revisar `git diff` y comprobar que las pruebas fallarían ante el defecto. El historial de CU11 permite contrastar [diseño](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/45e4f44), [casos de prueba](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/43c61b3), [implementación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/69b1283), [unitarias](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/748f0ad) e [integración](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/54bf1b9). La secuencia no identifica por sí sola quién escribió cada línea.

El control humano incluye validar diagramas, revisar contratos, comparar cambios con los RF, inspeccionar los resultados de CI y aprobar la PR. [Configuración § 8](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración) distingue cuatro fusiones por otra persona de una aprobación formal previa en la muestra de cuatro PR. La profundidad de una revisión informal no puede deducirse del merge.

## Estimación y esfuerzo registrado

Importes de planificación a 25 €/h. Las diferencias comparan escenarios previstos. Las filas de tareas están incluidas en el trabajo de proyecto y no deben sumarse a los totales.

| Referencia | Sin IA | Con IA | Diferencia prevista |
|---|---|---|---|
| Planificación § 1.2, total publicado | 1093,5 h · 27 338 € | 877 h · 21 925 € | 216,5 h · 5413 € según importes redondeados |
| Replanificación § 1.3 | 1133,9 h · 28 347,50 € | 897,2 h · 22 430 € | 236,7 h · 5917,50 € |
| Trabajo pendiente del calendario § 2.2 | 728,1 h | 573,4 h | 154,7 h |
| [CU05 cliente #143](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/143) | 10 h · 250 € | 8 h · 200 € | 2 h · 50 € |
| [CU16 servidor #164](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/164) y [CU21 servidor #173](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/173), cada uno | 10 h · 250 € | 4 h · 100 € | 6 h · 150 € por tarea |

La estimación con IA aumentó 20,2 h entre ambos planes. El [resumen de imputaciones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación#40-resumen-global-por-iteración) registra 77,9 h y 1947,50 € **parciales**. Incluye It0 con 40 h y registra 4,5 h parciales en It1. D-005 reserva revisión humana. No se ha identificado un total independiente de esas horas ni una ejecución equivalente sin IA. No cabe inferir un ahorro efectivo de este registro.

## Seis ejemplos para inspeccionar

| Integrante | Evidencia | Pregunta de revisión |
|---|---|---|
| Ana Navamuel Hazas, coordinadora | [CU11 #172](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/172) | ¿Se limita la consulta al médico autenticado y se comprueba la navegación? |
| María Ramos Campaya | [CU19 #158](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/158) | ¿Qué eventos quedan registrados cuando se repite una operación? |
| Adriana Rodríguez Delgado | [CU16 #168](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/168) | ¿Se han ensayado datos vacíos, denegación y errores de lectura? |
| Cristina Rodríguez Sánchez-Gil | [CU18 #156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156) | ¿La retirada de permisos afecta a la sesión de citas ya iniciada? |
| Lucía Villoldo Jiménez | [CU05 #144](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/144) | ¿Se recupera la vista después de los errores ERR03 y ERR04? |
| Celia Zarcero de la Morena | [CU04 #148](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/148) | ¿Se validan los límites de la encuesta antes de registrar la respuesta? |
