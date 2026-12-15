# Requisitos y Casos de Uso

## 1. Matriz de trazabilidad

El sistema de radiodiagnóstico está compuesto por 22 requisitos funcionales, asociados a sus correspondientes casos de uso y distribuidos entre los cuatro perfiles de usuario: paciente, médico, administrativo y administrador.

La siguiente matriz relaciona los requisitos funcionales con los casos de uso, sus actores, la planificación inicial, la replanificación realizada durante el desarrollo y la release correspondiente.

| RF | Descripción | Actor | CdU | Iteración inicial | Iteración replanificada | Release | Implementación | Documentación UML |
|---|---|---|---|---|---|---|---|---|
| RF00 | Iniciar sesión en el sistema | Todos | CU00 | It1 | It1 | v0.1.0 | Integrada | Análisis y diseño S/C |
| RF01 | Consultar y gestionar sus citas programadas | Paciente | CU01 | It8 | It2 | v0.2.0 | Integrada | Análisis y diseño S/C |
| RF02 | Recibir notificaciones y recordatorios para las citas, informes y preparación previa | Paciente | CU02 | It15 | It5 | v0.5.0 | Integrada | Diseño S/C |
| RF03 | Consultar su historial de pruebas realizadas | Paciente | CU03 | It14 | It4 | v0.4.0 | Integrada | Análisis BCE, diseño y secuencias S/C |
| RF04 | Comunicar incidencias y completar encuestas | Paciente | CU04 | It17 | It5 | v0.5.0 | Integrada | Análisis, diseño y secuencias S/C |
| RF05 | Consultar información sobre pruebas de seguimiento y revisiones | Paciente | CU05 | It16 | It5 | v0.5.0 | Integrada | Análisis, diseño y secuencias S/C |
| RF06 | Solicitar pruebas diagnósticas justificadas indicando prioridad | Médico | CU06 | It4 | It1 | v0.1.0 | Integrada | Análisis, diseño y secuencias S/C |
| RF07 | Prescribir pruebas de seguimiento periódico | Médico | CU07 | It10 | It3 | v0.3.0 | Integrada | Análisis y diseño S/C |
| RF08 | Consultar estado de solicitudes y agendas disponibles | Médico | CU08 | It13 | It4 | v0.4.0 | Integrada | Análisis, diseño y secuencias S/C |
| RF09 | Crear y consultar informes e imágenes médicas | Médico | CU09 | It12 | It4 | v0.4.0 | Integrada | Análisis y diseño S/C |
| RF10 | Registrar la realización de la prueba e incidencias | Médico | CU10 | It11 | It4 | v0.4.0 | Integrada | Análisis, diseño y secuencias S/C |
| RF11 | Consultar estadísticas de uso de recursos y tiempos de espera para sus solicitudes | Médico | CU11 | It21 | It7 | v0.7.0 | Integrada | Análisis BCE, diseño y secuencias S/C |
| RF12 | Gestionar la modificación, alta y baja de los pacientes | Administrativo | CU12 | It2 | It1 | v0.1.0 | Integrada | Análisis, diseño y secuencias S/C |
| RF13 | Asignar, reprogramar y cancelar citas | Administrativo | CU13 | It7 | It2 | v0.2.0 | Integrada | Análisis, diseño y secuencias S/C |
| RF14 | Gestionar las agendas diarias de los médicos | Administrativo | CU14 | It6 | It1 | v0.1.0 | Integrada | Análisis, diseño y secuencias S/C |
| RF15 | Gestionar listas de espera, prioridades y huecos de agenda | Administrativo | CU15 | It9 | It3 | v0.3.0 | Integrada | Diseño S/C |
| RF16 | Generar informes sobre la ocupación de las agendas, esperas y cancelaciones | Administrativo | CU16 | It20 | It7 | v0.7.0 | Integrada | Análisis, diseño y secuencias S/C |
| RF17 | Configurar parámetros del sistema | Administrador | CU17 | It3 | It1 | v0.1.0 | Integrada | Análisis BCE, diseño y secuencias S/C |
| RF18 | Gestionar roles y permisos de usuarios | Administrador | CU18 | It18 | It6 | v0.6.0 | Integrada | Análisis y diseño S/C |
| RF19 | Auditar actividades y accesos a datos clínicos | Administrador | CU19 | It19 | It6 | v0.6.0 | Integrada | Análisis y diseño S/C |
| RF20 | Integrar el sistema con otros sistemas hospitalarios | Administrador | CU20 | It5 | It1 | v0.1.0 | Integrada | Análisis, diseño y secuencias S/C |
| RF21 | Generar estadísticas globales y reportes de uso | Administrador | CU21 | It22 | It7 | v0.7.0 | Integrada | Análisis, diseño y secuencias S/C |

**Leyenda:** S/C hace referencia al servidor y al cliente. La columna de documentación UML identifica los archivos PlantUML individuales localizados en el repositorio. La ausencia de una categoría no implica necesariamente que no existan diagramas de ese tipo dentro de otros archivos o en Visual Paradigm.

**Ampliación documental publicada (15/12/2026):** los seis análisis BCE retrospectivos de CU03, CU11 y CU17 están incorporados a `develop`. Distinguen la integración funcional, acreditada 22/22, de la evidencia UML: ambos resultados pueden verificarse por separado. La ampliación no sustituye los modelos originales de diseño/secuencia ni cambia las releases en las que se implementaron los casos de uso.

### Estado final de los requisitos funcionales

Con la publicación de la release v1.0.0 el 14/12/2026, se acredita la integración de los 22 casos de uso correspondientes a los requisitos funcionales del sistema. Tras comprobar `develop` el 15/12/2026, los modelos BCE individuales S/C también están completos para los 22 casos; esta ampliación documental no modifica ni sustituye los modelos originales.

| Indicador | Resultado |
|---|---:|
| Requisitos funcionales identificados | 22/22 |
| Casos de uso implementados e integrados | 22/22 |
| Casos de uso con diseño del servidor y del cliente | 22/22 |
| Casos de uso con archivos específicos de análisis S/C | 22/22 |
| Casos de uso con archivos específicos de secuencias S/C | 22/22 |
| Casos de uso con catálogos de pruebas S/C | 22/22 |
| Releases publicadas | 8 |
| Última release | v1.0.0 |
| Pruebas automatizadas superadas | 5.007 |
| Fallos, errores y omisiones | 0 |

Las notas de las releases v0.7.0 y v1.0.0 publican los resultados globales de Surefire, JaCoCo y PMD CPD. Esta documentación no afirma que se haya repetido una ejecución independiente sobre cada tag.

La implementación funcional se encuentra integrada, aunque la aceptación definitiva debe considerar las limitaciones técnicas y las actividades correspondientes a la fase de Transición.

**Referencias:**

- [Release v0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0)
- [Modelos UML](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas)
- [Catálogos de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/pruebas)
- [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas)
- [Arquitectura y diseño](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Arquitectura-y-diseño)

### Trazabilidad completa asignada

| Caso | RF | Diseño servidor | Diseño cliente | Secuencia servidor | Secuencia cliente | Estado |
|---|---|---|---|---|---|---|
| CU03 | RF03 | [Diseño servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-diseno-servidor.puml) | [Diseño cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-diseno-cliente.puml) | [Secuencia servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-secuencias-servidor.puml) | [Secuencia cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-secuencias-cliente.puml) | Implementado; capturas JaCoCo específicas y Surefire globales incorporadas |
| CU11 | RF11 | [Diseño servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU11-diseno-servidor.puml) | [Diseño cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU11-diseno-cliente.puml) | [Secuencia servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU11-secuencias-servidor.puml) | [Secuencia cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU11-secuencias-cliente.puml) | Implementado y probado; capturas de JaCoCo específica y Surefire de CU11 pendientes |
| CU17 | RF17 | [Diseño servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU17-diseno-servidor.puml) | [Diseño cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU17-diseno-cliente.puml) | [Secuencia servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU17-secuencias-servidor.puml) | [Secuencia cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU17-secuencias-cliente.puml) | Implementado; test vacío eliminado; capturas JaCoCo específicas y Surefire globales incorporadas |

### Consideraciones sobre la planificación

- La iteración inicial corresponde a la planificación original del proyecto.
- La iteración replanificada corresponde a la reorganización del desarrollo en incrementos funcionales.
- Las releases publicadas identifican la versión en la que se incorporó cada caso de uso.
- Las releases previstas no implican que el incremento haya sido publicado o aceptado.
- CU14 estaba inicialmente asociado a v0.2.0, pero finalmente fue incorporado a v0.1.0.
- CU00 es transversal a todos los perfiles del sistema.

La evolución de las iteraciones, las estimaciones y las desviaciones puede consultarse en la página [Planificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificación).

Las versiones publicadas pueden consultarse en el [historial de releases](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases).

## 2. Diagramas de casos de uso

Los diagramas de casos de uso representan las funcionalidades del sistema y su relación con los actores, diferenciando las perspectivas del cliente y del servidor.

### 2.1. Cliente

Representación de las funcionalidades disponibles para los distintos perfiles de usuario a través del cliente de la aplicación.

<img width="1411" height="790" alt="Diagrama de casos de uso del cliente" src="https://github.com/user-attachments/assets/2260c5a2-01d0-4bfd-8226-353baf564872" />

### 2.2. Servidor

Representación de los casos de uso asociados a los servicios y funcionalidades proporcionados por el servidor del sistema de radiodiagnóstico.

<img width="962" height="780" alt="Diagrama de casos de uso del servidor" src="https://github.com/user-attachments/assets/fca6380b-be04-428a-b90d-884d800e22d7" />

Los modelos originales de Visual Paradigm y los modelos complementarios de PlantUML se conservan en el [directorio de diagramas del proyecto](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas).

## 3. Trazabilidad entre requisitos, análisis, diseño e implementación

La documentación de los casos de uso se organiza siguiendo las disciplinas del Proceso Unificado de Desarrollo (PUD), estableciendo relaciones entre los requisitos funcionales, los modelos de análisis, el diseño, la implementación y las pruebas.

### Trazabilidad específica de CU04, CU08, CU14, CU16, CU20 y CU21

Se ha ampliado la documentación UML complementaria de los casos de uso CU04, CU08, CU14, CU16, CU20 y CU21 mediante modelos de análisis BCE, diagramas de diseño de clases y diagramas de secuencia del servidor y del cliente.

Estos modelos permiten establecer la trazabilidad entre los requisitos funcionales, los contratos compartidos, la implementación y las pruebas realizadas. Los diagramas de análisis se han elaborado retrospectivamente a partir de la implementación existente.

<table>
<thead>
<tr>
<th>Requisito</th>
<th>Caso de uso</th>
<th>Análisis</th>
<th>Diseño</th>
<th>Secuencias</th>
</tr>
</thead>
<tbody>
<tr>
<td>RF04</td>
<td>CU04</td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU04-analisis-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU04-analisis-cliente.puml">Cliente</a></td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU04-diseno-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU04-diseno-cliente.puml">Cliente</a></td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU04-secuencias-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU04-secuencias-cliente.puml">Cliente</a></td>
</tr>
<tr>
<td>RF08</td>
<td>CU08</td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU08-analisis-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU08-analisis-cliente.puml">Cliente</a></td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU08-diseno-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU08-diseno-cliente.puml">Cliente</a></td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU08-secuencias-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU08-secuencias-cliente.puml">Cliente</a></td>
</tr>
<tr>
<td>RF14</td>
<td>CU14</td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU14-analisis-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU14-analisis-cliente.puml">Cliente</a></td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU14-diseno-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU14-diseno-cliente.puml">Cliente</a></td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU14-secuencias-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU14-secuencias-cliente.puml">Cliente</a></td>
</tr>
<tr>
<td>RF16</td>
<td>CU16</td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU16-analisis-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU16-analisis-cliente.puml">Cliente</a></td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU16-diseno-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU16-diseno-cliente.puml">Cliente</a></td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU16-secuencias-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU16-secuencias-cliente.puml">Cliente</a></td>
</tr>
<tr>
<td>RF20</td>
<td>CU20</td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU20-analisis-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU20-analisis-cliente.puml">Cliente</a></td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU20-diseno-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU20-diseno-cliente.puml">Cliente</a></td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU20-secuencias-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU20-secuencias-cliente.puml">Cliente</a></td>
</tr>
<tr>
<td>RF21</td>
<td>CU21</td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU21-analisis-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU21-analisis-cliente.puml">Cliente</a></td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU21-diseno-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU21-diseno-cliente.puml">Cliente</a></td>
<td><a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU21-secuencias-servidor.puml">Servidor</a> · <a href="https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU21-secuencias-cliente.puml">Cliente</a></td>
</tr>
</tbody>
</table>

Los modelos se han elaborado tomando como referencia la implementación, los contratos compartidos y los catálogos de pruebas correspondientes. Su incorporación se ha gestionado mediante Pull Requests independientes, manteniendo la trazabilidad documental y el control de cambios.

Los modelos de análisis, diseño y secuencia de CU04, CU08, CU14 y CU21 se encuentran integrados en `develop`, completando la documentación UML complementaria del servidor y del cliente de estos casos de uso.

### Trazabilidad de la implementación del CU21

El RF21 permite al administrador consultar estadísticas globales sobre las solicitudes, las citas, las pruebas realizadas y la ocupación de las agendas.

La implementación mantiene la separación entre cliente y servidor mediante los contratos compartidos `GestionEstadisticasGlobales` y `EstadisticasGlobalesDto`, respetando la arquitectura MVC y el control de acceso mediante sesiones y permisos.

| Elemento | Referencia |
|---|---|
| Requisito funcional | RF21 |
| Caso de uso | [CU21 - Issue #28](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/28) |
| Implementación del servidor | [Issue #173](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/173) |
| Implementación del cliente | [Issue #176](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/176) |
| Pruebas del servidor | [Diseño de pruebas CU21](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU21-casos-prueba.md) |
| Pruebas del cliente | [Diseño de pruebas CU21 Cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU21-casos-prueba-cliente.md) |
| Estado de la implementación | Servidor y cliente integrados en `develop` |
| Documentación UML | Análisis, diseño y secuencias del servidor y del cliente integrados |
| Release publicada | [v0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0) |

La implementación del servidor y del cliente ha superado las pruebas específicas y la verificación completa del proyecto mediante Maven. La cobertura general de líneas del cliente alcanza el 94,43 %, superando el objetivo de calidad establecido del 80 %.

```mermaid
flowchart TD
    RF["Requisito funcional"]
    CU["Caso de uso"]
    AS["Análisis servidor"]
    AC["Análisis cliente"]
    DS["Diseño servidor"]
    DC["Diseño cliente MVC"]
    CO["Contratos compartidos"]
    IS["Implementación servidor"]
    IC["Implementación cliente"]
    PS["Pruebas servidor"]
    PC["Pruebas cliente"]
    IN["Pruebas de integración"]
    PR["Pull Request"]
    RE["Release"]

    RF --> CU
    CU --> AS
    CU --> AC
    AS --> DS
    AC --> DC
    DS --> CO
    DC --> CO
    DS --> IS
    DC --> IC
    CO --> IS
    CO --> IC
    IS --> PS
    IC --> PC
    PS --> IN
    PC --> IN
    IN --> PR
    PR --> RE