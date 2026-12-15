# 🏥 Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM

![UCLM](https://img.shields.io/badge/Universidad-UCLM-A6192E)
![ESI](https://img.shields.io/badge/Escuela-ESI-blue)
![ISO II](https://img.shields.io/badge/Asignatura-ISO%20II-purple)
![Grupo](https://img.shields.io/badge/Grupo-3C1.03-green)
![Curso](https://img.shields.io/badge/Curso-2026%2F2027-blue)
![Release](https://img.shields.io/badge/Release-v1.0.1-brightgreen)

**Ingeniería del Software II · ESI UCLM · Grupo 3C1.03 · 2026/2027**

El equipo desarrolla una aplicación cliente-servidor siguiendo el Proceso Unificado de Desarrollo (PUD), con asistencia de IA y supervisión humana. La Wiki reúne la planificación, las decisiones, el trabajo por caso de uso y las evidencias de cada incremento.

**Para evaluar la entrega del 15/12/2026**, comenzar por [Entrega final y evaluación del cumplimiento](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Entrega-final-y-evaluación-del-cumplimiento).

## 📊 Estado del proyecto

**Última actualización: 14/12/2026.**

El proyecto ha completado la implementación e integración funcional de los 22 casos de uso y ha publicado la [release v1.0.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.0) como entrega final de la fase de Transición. La [release v1.0.1](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.1) añade el **lanzador ejecutable**: la aplicación completa se ejecuta con `java -jar radiodiagnostico-1.0.1.jar` (ver el [Manual](Manual-de-instalación-y-usuario)).

| Indicador | Resultado |
|---|---:|
| Requisitos funcionales identificados | 22/22 |
| Implementaciones del servidor integradas | 22/22 |
| Implementaciones del cliente integradas | 22/22 |
| Releases publicadas | 8 |
| Última release | v1.0.1 |
| Pruebas automatizadas superadas | 5007 |
| Fallos, errores y omisiones | 0 |
| Cobertura de líneas del cliente | 94,43 % |
| Cobertura de líneas del servidor | 97,37 % |
| Cobertura de ramas del cliente | 83,04 % |
| Cobertura de ramas del servidor | 90,50 % |
| Duplicación global de código | 2,28 % |

Los resultados de la release reflejan el cumplimiento de los objetivos globales de cobertura y duplicación de código. La documentación recoge la trazabilidad entre requisitos, análisis, diseño, implementación y pruebas.

La composición ejecutable definitiva y la aceptación del producto completo continúan en seguimiento dentro de la fase de Transición, mediante la [issue #106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106).
La release `v1.0.0` acreditó la integración funcional de los 22 casos de uso y la `v1.0.1` completó el lanzamiento conjunto mediante el módulo `aplicacion`. Queda fuera del alcance la comunicación entre procesos independientes.

---

## 👥 Presentación y organización

- 🏠 [Inicio](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Inicio) · contexto, perfiles y ejemplo de trazabilidad.
- 👥 [Equipos y roles](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Equipos-y-roles) · coordinación, responsabilidades y reparto de CU.
- 📝 [Actas de reuniones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Actas-de-reuniones) · acuerdos y compromisos.
- 👤 [Autoevaluación y experiencia](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Autoevaluación-y-experiencia) · reflexiones individuales y valoración del trabajo realizado.

## 💻 Ingeniería y desarrollo

- 📋 [Requisitos y casos de uso](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso) · actores, requisitos funcionales y matriz de trazabilidad de los 22 casos de uso.
- 🏗️ [Arquitectura y diseño del sistema](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-diseño-del-sistema) · módulos, contratos, MVC y catálogo de modelos de análisis, diseño y secuencia.
- 🤖 [Metodología de desarrollo y utilización de IA](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Metodología-de-desarrollo-y-utilización-de-IA) · PUD, RADIT, revisión humana y esfuerzo.
- 💡 [Decisiones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Decisiones) · alternativas, supuestos y justificaciones técnicas.
- 📐 [Diagramas PlantUML y diseños](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas) · documentación UML actualizada.
- 📁 [Archivo Visual Paradigm](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/diagramas/diagramaServidpr.vpp) · modelo disponible en el corte documental de referencia.

## 📋 Gestión del proyecto

- 📅 [Planificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación) · prioridades, fases, iteraciones y entregas.
- 🔄 [Replanificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación#13-replanificación-del-proyecto-30112026) · actualización del calendario del proyecto.
- 💶 [Imputaciones y costes](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación#40-resumen-global-por-iteración) · seguimiento del esfuerzo y costes por iteración.
- ⚙️ [Plan de Gestión de la Configuración](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración) · cambios, PR, versiones y auditorías.
- ✅ [Plan de Gestión de la Calidad](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Calidad) · requisitos, objetivos, umbrales y verificación.
- 🔧 [Gestión del mantenimiento](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Gestión-del-mantenimiento) · defectos, refactorización y regresiones.

## 🧪 Verificación y entrega

- 📊 [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas) · resultados, cobertura, evidencias e histórico por ejecución y caso de uso.
- 📑 [Catálogos y matrices de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/pruebas) · documentación de las pruebas del servidor y del cliente.
- 🧪 [Parte Testing](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Parte-Testing) · repositorios independientes de los Problemas 1, 2 y 3 del Ejercicio Teórico 2.
- 📖 [Manual de instalación y usuario](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Manual-de-instalación-y-usuario) · instrucciones de construcción, verificación, demostraciones por perfil y limitaciones de ejecución.
- 🎯 [Entrega final y evaluación del cumplimiento](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Entrega-final-y-evaluación-del-cumplimiento) · balance del proyecto, evidencias, matriz de cumplimiento docente y actividades pendientes.

---

## 📦 Releases del proyecto

| Iteración | Fase | Release | Estado |
|---|---|---|---|
| It1 | Elaboración | [v0.1.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.1.0) | ✅ Publicada |
| It2 | Construcción | [v0.2.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.2.0) | ✅ Publicada |
| It3 | Construcción | [v0.3.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.3.0) | ✅ Publicada |
| It4 | Construcción | [v0.4.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.4.0) | ✅ Publicada |
| It5 | Construcción | [v0.5.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.5.0) | ✅ Publicada |
| It6 | Construcción | [v0.6.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.6.0) | ✅ Publicada |
| It7 | Construcción | [v0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0) | ✅ Publicada |
| It8 | Transición | [v1.0.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.0) | ✅ Publicada |
| Hotfix | Transición | [v1.0.1](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.1) | ✅ Publicada (lanzador ejecutable) |

---

## 🔗 Acceso al repositorio

**GitHub** · [Repositorio](https://github.com/Ana-NH/ISO26-ISO2-3C1.03) · [Issues](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues) · [Pull Requests](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pulls) · [Actions](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions) · [Projects](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/projects) · [Releases](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases)