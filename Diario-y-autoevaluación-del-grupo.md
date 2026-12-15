# Diario y autoevaluación del grupo 3C1.03

[Volver a Autoevaluación y experiencia](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Autoevaluación-y-experiencia) · [Volver al índice](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Home)

Esta página recoge los apartados de autoevaluación que se piden para la entrega: el diario del proyecto, la autoevaluación del grupo con la nota propuesta, la evaluación de la asignatura y los consejos para el próximo curso. La autoevaluación personal de cada integrante, con su nota individual, está en [Autoevaluación y experiencia](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Autoevaluación-y-experiencia).

## 1. Diario del proyecto

### Octubre · Arranque e Iteración 0

- **05/10 · Acta 01.** Arranque del proyecto, creación del repositorio y reparto de roles. Ana Navamuel asume la coordinación.
- **19/10 · Acta 02.** Elegimos GitHub Copilot en VS Code como agente (D-001) y una estructura Maven multimódulo con un POM padre y los módulos `servidor` y `cliente` (D-002). Configuramos la integración continua con GitHub Actions (`mvn -B verify`). **Primer problema:** cada integrante tenía una versión distinta del JDK y la construcción fallaba en unos equipos y en otros no. Lo resolvimos fijando Java 21 en el POM padre y en el *runner* de CI.
- **26/10 · Acta 03.** Aprobamos el Plan de Gestión de la Configuración (Git Flow, Pull Requests sin autoaprobación y Semantic Versioning). Trasladamos los casos de uso a Issues y al tablero Kanban.

### Noviembre · Primeros casos de uso y aparición de los problemas

- **07/11 · Maven y Git.** Se habían subido al repositorio las carpetas `target/` con código compilado. Añadimos un `.gitignore` y, más tarde, una rama `bugfix/eliminar-target-versionados` (PR #59) para limpiar el histórico.
- **09/11 · Acta 04.** Una auditoría del servidor nos obligó a refactorizar el dominio: pasamos las fechas a `LocalDateTime` y los estados a enumerados antes de seguir. Primer retraso sobre la planificación.
- **16/11 · Acta 05.** Centralizamos Surefire, JaCoCo y Maven Site en el POM padre para generar los informes de pruebas y cobertura.
- **22/11 · Acta 06.** Adoptamos una guía común paso a paso para resolver cada caso de uso, porque cada una lo estaba haciendo de una manera distinta.
- **23/11 · Acta 07.** Repartimos los casos de uso CU04–CU21 entre las seis integrantes. Unificamos Java 21 y la estructura de paquetes por capas (PR #50).

### 30 de noviembre · El punto de inflexión

- **30/11 · Acta 08. Seguimiento con la profesora.** Nos señaló que la lógica de negocio estaba dentro de los *mocks*, que las pruebas no probaban servicios reales, que no usábamos ramas `bugfix/` y que no habíamos publicado ninguna release. **Fue el error más importante del proyecto y cambió toda la planificación:**
  - Paramos el desarrollo de casos de uso nuevos para refactorizar los seis ya implementados (D-0012), partiendo del commit base `7f03df2`.
  - Creamos el módulo `contratos` para compartir interfaces y DTO entre cliente y servidor (D-0013).
  - Replanificamos: pasamos de 24 iteraciones (una por caso de uso) a 9, agrupando casos de uso relacionados. Conservamos la planificación original para que se vean las desviaciones.
  - Nos organizamos en tres subequipos de dos personas y ampliamos el calendario a los fines de semana.

### Diciembre · Refactorización, construcción y releases

- **01/12–06/12 · Iteraciones 1 a 4.** Refactorización de los servicios en ramas `bugfix/CUxx-refactor-servicio` y desarrollo de los clientes Swing MVC. Problemas encontrados:
  - **JaCoCo no bloqueaba la construcción** aunque la cobertura bajara del 80 %. Lo corregimos con `haltOnFailure` (#61, PR #104).
  - **Las pruebas Swing fallaban en GitHub Actions** porque el servidor de CI no tiene pantalla. Lo resolvimos ejecutándolas en modo *headless* (PR #119).
- **07/12 · Acta 09. Regularización de las releases.** Hasta entonces no habíamos publicado ninguna. Publicamos en orden `v0.1.0`, `v0.2.0`, `v0.3.0` y `v0.4.0` en `main` y volvimos a `develop` desde `release/0.4.0` para evitar conflictos. **Problema de Git:** varios commits aparecían firmados por "GitHub Copilot" porque una integrante tenía mal configurado `user.name`. Lo corregimos y lo documentamos.
- **09/12 · Acta 10.** Primera release con el procedimiento completo: rama `release/0.5.0`, versiones sin `-SNAPSHOT`, PR a `main` con aprobación, etiqueta anotada `v0.5.0` y retorno a `develop` en `0.6.0-SNAPSHOT`.
- **12/12.** Release `v0.6.0` (roles y auditoría).
- **14/12.** Completamos los modelos de análisis y de secuencias que faltaban en varios casos de uso, publicamos `v0.7.0` (estadísticas e informes) y la versión final **`v1.0.0`**.
- **15/12 · Hotfix v1.0.1.** Al revisar la entrega comparándola con otros grupos, vimos que la `v1.0.0` no se podía ejecutar como aplicación completa: solo había demos sueltas por caso de uso (#106). Abrimos la rama `hotfix/1.0.1-lanzador` desde `main` y creamos el módulo `aplicacion`, que reúne los 22 casos de uso en un JAR ejecutable con cuatro cuentas de demostración (D-0015). Lo integramos en `main` con el PR #202, publicamos la release **`v1.0.1`** y lo llevamos a `develop` con el PR #203. **Lección:** probar a ejecutar el producto como lo haría un usuario antes de declarar la release final.

## 2. Autoevaluación como grupo

### Nota propuesta: 8,75

### Justificación

**Lo que creemos que está bien hecho:**
- **Los 22 requisitos funcionales (RF00–RF21) están implementados** en servidor y cliente, cada uno en su caso de uso, e integrados en `develop` y en la release `v1.0.0`.
- **Pruebas:** casi 5.000 pruebas automatizadas sin fallos, con cobertura de más del 94 % de líneas en cliente y más del 97 % en servidor. Los umbrales de JaCoCo son bloqueantes, la duplicación de código (PMD CPD) es inferior al 2 % y se han aplicado técnicas de diseño de pruebas (equivalencia, valores límite, Each-Use y Pairwise).
- **Gestión de la configuración:** Git Flow con ramas `feature/`, `bugfix/`, `release/` y `docs/`, todo integrado mediante Pull Requests, ocho releases con Semantic Versioning y CI en cada cambio.
- **Arquitectura:** separación en módulos `contratos`, `servidor` y `cliente`, programación orientada a interfaces y MVC en el cliente, con las decisiones documentadas en `DECISIONS.md`.
- **Trazabilidad y documentación:** actas, Issues, PR, releases y Wiki enlazados entre sí, como muestra la traza de RF03.

**Lo que resta nota, y lo reconocemos:**
- **Empezamos mal:** la lógica en los *mocks* nos obligó a refactorizar y a replanificar a mitad de proyecto.
- **Las releases se publicaron tarde** (a partir del 07/12) y no al cerrar cada iteración.
- **Muchos modelos de análisis se hicieron al final** (14/12) y no antes de implementar, como pide el PUD.
- **No registramos las horas mientras trabajábamos.** Varias fichas se completaron al final con estimaciones.
- **Faltan aprobaciones formales** (*Approve*) en parte de los Pull Requests, aunque siempre fusionó una persona distinta de la autora.
- **La autorización del servidor no es homogénea:** algunos casos de uso (por ejemplo, CU12 y CU13) solo comprueban el rol en el cliente.

### Traza de un requisito: RF03 · Consultar el historial de pruebas realizadas

| Paso | Evidencia |
|---|---|
| Requisito | RF03 → CU03, definido en [Requisitos y casos de uso](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso) |
| Planificación | Iteración 4 replanificada; release v0.4.0 |
| Análisis | Modelos BCE de cliente y servidor, añadidos retrospectivamente en `docs/diagramas/CU03-analisis-*.puml` |
| Diseño y secuencias | Modelos de cliente y servidor en `docs/diagramas/CU03-*` |
| Contrato e implementación | `HistorialPruebasPaciente`; implementación del servidor en PR #124 y cliente en PR #125 |
| Pruebas | Catálogos de CU03, pruebas específicas y evidencias; los totales globales de Surefire se informan aparte |
| Release | [v0.4.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.4.0) |

La traza permite seguir el requisito hasta su implementación, pruebas y release. Los análisis se documentan retrospectivamente y no se presentan como anteriores a la implementación. Tras comprobar `develop` el 15/12/2026, los archivos `CU03-analisis-cliente.puml` y `CU03-analisis-servidor.puml` están publicados y la ampliación no modifica la release original.

## 3. Autoevaluación personal

Las valoraciones individuales de las seis integrantes se recogen en [Autoevaluación y experiencia](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Autoevaluaci%C3%B3n-y-experiencia). Cada integrante debe revisar y confirmar personalmente su texto y la nota propuesta.

## 4. Evaluación de la asignatura

**Lo que nos ha gustado:**
- Hacer un proyecto grande y realista en equipo, en lugar de ejercicios sueltos. Es la primera vez que trabajamos en algo parecido a un proyecto profesional.
- Aprender Git Flow, Maven, integración continua y Semantic Versioning usándolos de verdad. Al principio cuesta, pero al final se entiende para qué sirven.
- La reunión de seguimiento del 30/11 con la profesora: nos señaló errores que no habíamos visto y nos permitió reconducir el proyecto a tiempo.
- Que se permita y se pida usar agentes de IA, pero obligándonos a revisar y justificar lo que generan.

**Lo que no nos ha gustado o cambiaríamos:**
- El enunciado es muy largo y denso. Hasta que no llevábamos varias semanas no entendimos del todo cómo encajaban el PUD, los módulos Maven y las iteraciones. Un ejemplo pequeño y completo de una iteración (del caso de uso a la release) al principio ayudaría mucho.
- Una revisión de seguimiento más temprana, por ejemplo a mediados de noviembre. Los errores de base se habrían corregido antes y la refactorización habría costado menos.
- Más indicaciones sobre cómo documentar el uso de la IA y cómo registrar las horas desde el principio.

## 5. Consejos para los alumnos del año que viene

1. **Leed el enunciado varias veces**, al principio y a mitad del proyecto. Cosas que parecen secundarias (las releases, las ramas `bugfix`, las horas) luego cuentan mucho.
2. **No metáis lógica de negocio en los *mocks*.** Los mocks solo simulan sistemas externos; la lógica va en servicios reales desde el primer día.
3. **Definid la arquitectura común antes de que cada una empiece con su caso de uso:** módulos, contratos, paquetes y estructura del cliente. Nos habría ahorrado una refactorización entera.
4. **Publicad una release al terminar cada iteración**, no todas al final.
5. **Apuntad las horas al acabar cada tarea.** Reconstruirlas al final es mucho más difícil y menos creíble.
6. **Haced los diagramas de análisis antes de implementar**, no al final para cumplir.
7. **Configurad bien Git desde el primer día** (`user.name` y `user.email`) y añadid `target/` al `.gitignore` antes del primer commit.
8. **Pedid siempre *Approve* en los Pull Requests**; fusionar sin aprobación formal resta trazabilidad.
9. **Usad la IA, pero revisadlo todo:** a veces añade cosas que no se piden y se olvida de otras. Vosotras sois las ingenieras; la IA solo implementa.
10. **Antes de editar una página de la wiki, recargadla.** Si dos personas la editan a la vez, la última que guarda borra los cambios de la otra.
11. **Practicad Git y Maven con un proyecto pequeño antes de empezar.** El enunciado lo recomienda y tiene razón.
12. **Pedid una revisión a la profesora pronto.** Cuanto antes os digan qué falla, menos tendréis que rehacer.
