# Guía de lectura del proyecto ISO26-ISO2-3C1.03

[Volver al índice de la Wiki](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Home)

El Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM organiza la actividad de pacientes, médicos, personal administrativo y administradores. El recorrido asistencial enlaza solicitudes, agendas, realización de pruebas, informes e historial. La administración del sistema incorpora configuración, roles, auditoría e integración con servicios simulados.

## Cómo seguir una funcionalidad

El ejemplo de **RF18 · Gestión de roles y permisos** permite recorrer los distintos registros sin confundir su finalidad.

1. Consultar el actor y el alcance en [Requisitos y casos de uso](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso). Localizar a la responsable en [Equipos y roles](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Equipos-y-roles).
2. Revisar la organización de It6 en [Planificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación), los compromisos de las [actas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Actas-de-reuniones) y las [decisiones de arquitectura](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Decisiones). Los números de iteración originales y los replanificados pueden diferir.
3. Abrir la [issue #25](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/25), el [diseño del servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/diagramas/CU18-diseno-servidor.md), el [diseño del cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/diagramas/CU18-diseno-cliente.md) y el [contrato](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionRolesPermisos.java).
4. Comparar las PR [#154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154) y [#156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156) con el [informe de CU18](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#718-cu18--gestionar-roles-y-permisos-de-usuarios) y la [release v0.6.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.6.0). La tarea, la fusión, la aprobación y la publicación tienen registros distintos.
5. Reproducir la demostración desde el [manual provisional](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Manual-de-instalación-y-usuario) y revisar las limitaciones en [Entrega y evaluación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Entrega-final-y-evaluación-del-cumplimiento).

Para consultar la documentación independiente de las prácticas de Testing, revisar [Parte Testing](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Parte-Testing).

## Cómo interpretar las fuentes

La planificación recoge estimaciones e imputaciones parciales. Los informes identifican el alcance de las mediciones. Las etiquetas permiten recuperar el código publicado. La Wiki tiene un historial independiente. Las [autoevaluaciones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Autoevaluación-y-experiencia) recogen el aprendizaje y la autocrítica de cada integrante y no sustituyen los resultados de pruebas.
