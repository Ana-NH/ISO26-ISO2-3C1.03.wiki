# Informes de pruebas
## 1. Objetivo

Esta página recoge los resultados de las pruebas realizadas
durante el desarrollo del sistema de gestión del Servicio
de Radiodiagnóstico.

Su finalidad es realizar un seguimiento de la calidad
del software mediante:

- Registro de las pruebas realizadas por módulo y caso de uso.
- Cobertura de líneas y ramas.
- Comprobación de los criterios de calidad.
- Evidencias de ejecución de las pruebas.
- Trazabilidad entre los casos de prueba y su implementación.
- Identificación y seguimiento de los defectos detectados.
- Evolución de la calidad durante las iteraciones.

## 2. Herramientas y configuración

La configuración de las herramientas de pruebas se encuentra
en el archivo `pom.xml` padre del proyecto, de manera que
los módulos servidor y cliente heredan dicha configuración.

### 2.1. Maven Surefire

Permite ejecutar automáticamente las pruebas JUnit y obtener
los siguientes resultados:

- Pruebas ejecutadas.
- Pruebas superadas.
- Fallos.
- Errores.
- Pruebas omitidas.
- Tiempo de ejecución.

### 2.2. JaCoCo

Se utiliza el plugin `jacoco-maven-plugin`, versión 0.8.16,
para medir la cobertura del código.

Dispone de tres ejecuciones:

- `prepare-agent`: prepara la medición de cobertura.
- `report`: genera el informe de cobertura.
- `check`: comprueba los umbrales configurados.

### 2.3. Maven Site

Permite generar un sitio conjunto con los informes
de los módulos servidor y cliente.

Los plugins utilizados son:

- Maven Project Info Reports: versión 3.9.0.
- Maven Surefire Report: versión 3.5.6.
- JaCoCo: versión 0.8.16.

### 2.4. Generación de informes

Para ejecutar las pruebas y generar los informes
de cobertura se utiliza el siguiente comando
desde la raíz del proyecto:

    mvn clean verify

Los informes de Surefire se encuentran en:

    servidor/target/surefire-reports/
    cliente/target/surefire-reports/

Los informes de JaCoCo se encuentran en:

    servidor/target/site/jacoco/index.html
    cliente/target/site/jacoco/index.html

Para generar el sitio conjunto se utiliza:

    mvn clean install site site:stage

El sitio generado se encuentra en:

    target/staging/index.html

Los informes estarán disponibles cuando existan
pruebas y datos de ejecución en el módulo correspondiente.

### 2.5. PMD CPD

Se utiliza PMD CPD 3.26.0 para medir localmente la duplicación del código Java de producción por módulo, siguiendo el procedimiento documentado en CU14 y CU13. Esta medición no sustituye automáticamente la herramienta prevista en el plan de calidad ni configura un control bloqueante en Maven.

## 3. Criterios de calidad

| Indicador | Objetivo |
|---|---:|
| Pruebas superadas | 100 % |
| Fallos | 0 |
| Errores | 0 |
| Pruebas omitidas sin justificación | 0 |
| Cobertura de líneas | ≥ 80 % |
| Cobertura de ramas | ≥ 80 % |
| Controles JaCoCo | Bloqueantes |
| Duplicación de código | Inferior al 3 % |

### 3.1. Configuración actual de los controles

Actualmente, JaCoCo está configurado con umbrales
bloqueantes del 80 % para líneas y ramas.

- Elemento: `BUNDLE`.
- Contador: `LINE`.
- Valor: `COVEREDRATIO`.
- Mínimo: `0.80`.
- `haltOnFailure`: `true`.

La configuración se aplica a ambos contadores `LINE`
y `BRANCH` con `minimum=0.80` y `haltOnFailure=true`.

## 4. Estrategia de pruebas

Las pruebas se realizan sobre las implementaciones
reales de los servicios del sistema.

Cuando un servicio depende de un sistema externo,
se pueden utilizar Mocks para simular exclusivamente
el comportamiento de dicha dependencia.

Los Mocks no deben contener la lógica de negocio
correspondiente al caso de uso.

Las técnicas de diseño de pruebas utilizadas incluyen:

- Clases de equivalencia.
- Análisis de valores límite, cuando proceda.
- Each-use.
- Pairwise.
- Conjetura de errores.
- Cobertura de líneas y ramas.

Los diseños de pruebas y su trazabilidad se almacenan
en el directorio:

    docs/pruebas/

## 5. Histórico de resultados globales

En este apartado se registran los resultados globales
de los módulos en cada ejecución relevante. Las menciones a trabajo pendiente se refieren a la fecha de cada ejecución. El apartado 9 recoge las fusiones posteriores acreditadas.

| Fecha | Módulo | Versión | Rama | Pruebas | Fallos | Errores | Omitidas | Líneas | Ramas |
|---|---|---|---|---:|---:|---:|---:|---:|---:|
| 01/12/2026 | Servidor | 1.0.0-SNAPSHOT | bugfix/CU00-refactor-servicio | 284 | 0 | 0 | 0 | 69,60 % | 54,55 % |
| 01/12/2026 | Servidor | 1.0.0-SNAPSHOT | bugfix/CU12-refactor-servicio | 378 | 0 | 0 | 0 | 78,25 % | 67,65 % |
| 02/12/2026 | Servidor | 1.0.0-SNAPSHOT | bugfix/CU14-refactor-servicio | 502 | 0 | 0 | 0 | 91,21 % | 84,75 % |
| 02/12/2026 | Servidor | 1.0.0-SNAPSHOT | feature/CU00-cliente | 438 | 0 | 0 | 0 | 89,59 % | 80,20 % |
| 02/12/2026 | Cliente | 1.0.0-SNAPSHOT | feature/CU00-cliente | 53 | 0 | 0 | 0 | 88,78 % | 97,50 % |
| 02/12/2026 | Servidor | 1.0.0-SNAPSHOT | bugfix/CU06-refactor-servicio | 272 | 0 | 0 | 0 | 71 % | 46 % |
| 02/12/2026 | Cliente | 1.1.0-SNAPSHOT | feature/CU12-cliente | 176 | 0 | 0 | 0 | 92,93 % | 92,59 % |
| 02/12/2026 | Servidor | 1.0.0-SNAPSHOT | feature/CU12-cliente | 686 | 0 | 0 | 0 | 91,40 % | 84,75 % |
| 03/12/2026 | Cliente | 1.2.0-SNAPSHOT | feature/CU12-cliente | 176 | 0 | 0 | 0 | 92,93 % | 92,59 % |
| 03/12/2026 | Servidor | 1.0.0-SNAPSHOT | feature/CU12-cliente | 683 | 0 | 0 | 0 | 91,40 % | 84,75 % |
| 03/12/2026 | Cliente | 1.2.0-SNAPSHOT | feature/CU06-cliente | 257 | 0 | 0 | 0 | 96,91 % | 88,96 % |
| 03/12/2026 | Servidor | 1.0.0-SNAPSHOT | feature/CU06-cliente | 718 | 0 | 0 | 0 | 91,78 % | 85,28 % |
| 03/12/2026 | Cliente | 1.2.0-SNAPSHOT | feature/CU20-cliente | 298 | 0 | 0 | 0 | 95,95 % | 84,74 % |
| 03/12/2026 | Servidor | 1.0.0-SNAPSHOT | feature/CU20-cliente | 743 | 0 | 0 | 0 | 92,40 % | 86,20 % |
| 04/12/2026 | Cliente | 1.6.0-SNAPSHOT | feature/CU14-cliente | 417 | 0 | 0 | 0 | 95,75 % | 84,73 % |
| 04/12/2026 | Servidor | 1.0.0-SNAPSHOT | feature/CU14-cliente | 772 | 0 | 0 | 0 | 92,60 % | 86,30 % |
| 04/12/2026 | Cliente | 1.6.0-SNAPSHOT | feature/CU13-servidor | 417 | 0 | 0 | 0 | 95,74 % | 84,73 % |
| 04/12/2026 | Servidor | 1.0.0-SNAPSHOT | feature/CU13-servidor | 874 | 0 | 0 | 0 | 94,48 % | 88,47 % |
| 04/12/2026 | Cliente | 1.6.0-SNAPSHOT | feature/CU13-servidor (fb49be5) | 417 | 0 | 0 | 0 | 95,74 % | 84,73 % |
| 04/12/2026 | Servidor | 1.1.0-SNAPSHOT | feature/CU13-servidor (fb49be5) | 874 | 0 | 0 | 0 | 94,48 % | 88,47 % |
| 04/12/2026 | Cliente | 1.7.0-SNAPSHOT | feature/CU13-cliente (bf9ec75) | 466 | 0 | 0 | 0 | 96,10 % | 85,28 % |
| 04/12/2026 | Servidor | 1.1.0-SNAPSHOT | feature/CU13-cliente (bf9ec75) | 897 | 0 | 0 | 0 | 94,72 % | 88,66 % |
| 04/12/2026 | Cliente | 1.8.0-SNAPSHOT | feature/CU01-cliente (6cc7778) | 525 | 0 | 0 | 0 | 93,59 % | 82,16 % |
| 04/12/2026 | Servidor | 1.2.0-SNAPSHOT | feature/CU01-cliente (6cc7778) | 1004 | 0 | 0 | 0 | 95,08 % | 89,03 % |
| 05/12/2026 | Cliente | 1.9.0-SNAPSHOT | feature/CU07-servidor (9835331) | 595 | 0 | 0 | 0 | 94,97 % | 83,45 % |
| 05/12/2026 | Servidor | 1.4.0-SNAPSHOT | feature/CU07-servidor (9835331) | 1154 | 0 | 0 | 0 | 95,55 % | 89,10 % |
| 05/12/2026 | Cliente | 1.10.0-SNAPSHOT | feature/CU07-cliente (db4ddef) | 705 | 0 | 0 | 0 | 95,16 % | 84,00 % |
| 05/12/2026 | Servidor | 1.4.0-SNAPSHOT | feature/CU07-cliente (db4ddef) | 1161 | 0 | 0 | 0 | 95,55 % | 89,10 % |
| 05/12/2026 | Servidor | 1.3.0-SNAPSHOT | feature/CU15-servidor | 1042 | 0 | 0 | 0 | 95,37 % | 89,18 % |
| 05/12/2026 | Cliente | 1.8.0-SNAPSHOT | feature/CU15-cliente | 595 | 0 | 0 | 0 | 94,97 % | 83,45 % |
| 05/12/2026 | Cliente | 1.10.0-SNAPSHOT | feature/CU10-servidor (3713ec3) | 705 | 0 | 0 | 0 | 95,16 % | 84,00 % |
| 05/12/2026 | Servidor | 1.5.0-SNAPSHOT | feature/CU10-servidor (3713ec3) | 1302 | 0 | 0 | 0 | 96,15 % | 89,30 % |
| 06/12/2026 | Cliente | 1.11.0-SNAPSHOT | feature/CU10-cliente (feb3451) | 823 | 0 | 0 | 0 | 95,15 % | 84,17 % |
| 06/12/2026 | Servidor | 1.5.0-SNAPSHOT | feature/CU10-cliente (feb3451) | 1307 | 0 | 0 | 0 | 96,15 % | 89,30 % |
| 06/12/2026 | Cliente | 1.11.0-SNAPSHOT | feature/CU09-servidor (a958783) | 823 | 0 | 0 | 0 | 95,15 % | 84,17 % |
| 06/12/2026 | Servidor | 1.6.0-SNAPSHOT | feature/CU09-servidor (a958783) | 1421 | 0 | 0 | 0 | 95,35 % | 87,45 % |
| 06/12/2026 | Cliente | 1.12.0-SNAPSHOT | feature/CU09-cliente (0c3a715) | 900 | 0 | 0 | 0 | 93,98 % | 81,32 % |
| 06/12/2026 | Servidor | 1.6.0-SNAPSHOT | feature/CU09-cliente (0c3a715) | 1424 | 0 | 0 | 0 | 95,38 % | 87,45 % |
| 06/12/2026 | Servidor | 1.6.0-SNAPSHOT | feature/CU08-servidor (1e2601e) | 1510 | 0 | 0 | 0 | 95,54 % | 87,60 % |
| 06/12/2026 | Cliente | 1.12.0-SNAPSHOT | feature/CU08-cliente (84333dc) | 1084 | 0 | 0 | 0 | 93,88 % | 81,33 % |
| 06/12/2026 | Servidor | 1.6.0-SNAPSHOT | feature/CU08-cliente (84333dc) | 1527 | 0 | 0 | 0 | 95,54 % | 87,60 % |
| 08/12/2026 | Cliente | 1.14.0-SNAPSHOT | feature/CU05-servidor (4b2128fc) | 1151 | 0 | 0 | 0 | 94,38 % | 81,60 % |
| 08/12/2026 | Servidor | 1.8.0-SNAPSHOT | feature/CU05-servidor (4b2128fc) | 1797 | 0 | 0 | 0 | 96,07 % | 88,51 % |
| 08/12/2026 | Cliente | 1.15.0-SNAPSHOT | feature/CU05-cliente (a02a544) | 1315 | 0 | 0 | 0 | 94,51 % | 82,20 % |
| 08/12/2026 | Servidor | 1.8.0-SNAPSHOT | feature/CU05-cliente (a02a544) | 1810 | 0 | 0 | 0 | 96,07 % | 88,51 % |
| 08/12/2026 | Cliente | 1.15.0-SNAPSHOT | bugfix/CU04-refactor-servicio | 1315 | 0 | 0 | 0 | 94,51 % | 82,20 % |
| 08/12/2026 | Servidor | 1.8.0-SNAPSHOT | bugfix/CU04-refactor-servicio | 2018 | 0 | 0 | 0 | 97,22 % | 90,84 % |
| 08/12/2026 | Cliente | 1.16.0-SNAPSHOT | feature/CU04-cliente (d456ad6) | 1485 | 0 | 0 | 0 | 94,32 % | 82,46 % |
| 08/12/2026 | Servidor | 1.8.0-SNAPSHOT | feature/CU04-cliente (d456ad6) | 2038 | 0 | 0 | 0 | 97,22 % | 90,84 % |
| 09/12/2026 | Cliente | 1.16.0 | release/0.5.0 (9d20e69) | 1485 | 0 | 0 | 0 | 94,32 % | 82,46 % |
| 09/12/2026 | Servidor | 1.8.0 | release/0.5.0 (9d20e69) | 2038 | 0 | 0 | 0 | 97,22 % | 90,84 % |
| 09/12/2026 | Cliente | 1.16.0-SNAPSHOT | feature/CU18-servidor (3acc9b3) | 1528 | 0 | 0 | 0 | 94,32 % | 82,67 % |
| 09/12/2026 | Servidor | 1.8.0-SNAPSHOT | feature/CU18-servidor (3acc9b3) | 2519 | 0 | 0 | 0 | 97,18 % | 90,04 % |
| 10/12/2026 | Cliente | 1.17.0-SNAPSHOT | feature/CU19-servidor (23737a2) | 1633 | 0 | 0 | 0 | 94,11 % | 82,52 % |
| 10/12/2026 | Servidor | 1.10.0-SNAPSHOT | feature/CU19-servidor (23737a2) | 2923 | 0 | 0 | 0 | 97,35 % | 90,73 % |
| 11/12/2026 | Cliente | 1.18.0-SNAPSHOT | feature/CU19-cliente (37fed87) | 1801 | 0 | 0 | 0 | 94,18 % | 82,88 % |
| 11/12/2026 | Servidor | 1.10.0-SNAPSHOT | feature/CU19-cliente (37fed87) | 2928 | 0 | 0 | 0 | 97,38 % | 90,79 % |
| 14/12/2026 | Cliente | 1.19.2-SNAPSHOT | develop (2b4a944) | 1884 | 0 | 0 | 0 | 94,36 % | 83,04 % |
| 14/12/2026 | Servidor | 1.12.0-SNAPSHOT | develop (2b4a944) | 3047 | 0 | 0 | 0 | 97,43 % | 90,50 % |

### Cierre global publicado en las releases v0.7.0 y v1.0.0

Las notas de ambas releases publican las siguientes métricas globales del reactor. Son cifras de módulo o globales y no deben atribuirse a un caso de uso individual. Su publicación no acredita una ejecución nueva e independiente sobre cada tag.

| Indicador | Cliente | Servidor | Global |
|---|---:|---:|---:|
| Surefire: pruebas superadas | 1.952 | 3.055 | 5.007 |
| Fallos / errores / omitidas | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 |
| JaCoCo: líneas | 94,43 % (8.131/8.611) | 97,37 % (3.820/3.923) | — |
| JaCoCo: ramas | 83,04 % (2.762/3.326) | 90,50 % (1.800/1.989) | — |
| PMD CPD | 3,35 % | 0,85 % | 2,28 % (663/29.129 líneas) |

Fuentes: [release v0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0) y [release v1.0.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.0).

Los resultados de cada ejecución corresponden al estado del código existente en la rama indicada en el momento de realizar las pruebas.
Las diferencias en el número de pruebas y en los porcentajes de cobertura entre ramas pueden deberse al desarrollo paralelo de los casos de uso.

### 5.1. Evidencias globales del 01/12/2026 — CU00 Servidor

#### Surefire — Servidor
<img width="1022" height="620" alt="image" src="https://github.com/user-attachments/assets/1f2e15fb-049d-4bee-9e78-af9750c06fac" />

#### JaCoCo — Servidor
<img width="1370" height="347" alt="Captura de pantalla 2026-12-01 171052" src="https://github.com/user-attachments/assets/a54f18b2-8cf1-4fbe-9a6a-c5c6f32eb845" />

#### Cliente

Sin evidencias de pruebas disponibles en esta ejecución.

#### Cobertura global del servidor — 01/12/2026

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 229/329 | 69,60 % | 75 % | No |
| Ramas | 108/198 | 54,55 % | 65 % | No |

Los resultados de cobertura global han sido contrastados
con el informe JaCoCo.

El servicio refactorizado de CU00 alcanza el 100 %
de cobertura de líneas y ramas.

La cobertura global del servidor todavía no alcanza
los objetivos establecidos. Se deberá mejorar durante
las siguientes refactorizaciones y ampliaciones
de las pruebas.

### 5.2. Evidencias globales del 01/12/2026 — CU12 Servidor

**Rama:** `bugfix/CU12-refactor-servicio`

**Comando:** `mvn clean verify`

**Resultado:** BUILD SUCCESS.

#### Surefire — Servidor

378 pruebas ejecutadas, 0 fallos, 0 errores y 0 omitidas.

```text
Tests run: 19, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.132 s -- in es.uclm.esi.iso2.AutenticacionSSOMockTest
Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.039 s -- in es.uclm.esi.iso2.CitaTest
Tests run: 36, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.108 s -- in es.uclm.esi.iso2.GestionAgendasMedicosMockTest
Tests run: 34, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.035 s -- in es.uclm.esi.iso2.GestionCitasPacienteMockTest
Tests run: 30, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.030 s -- in es.uclm.esi.iso2.GestionHistorialPruebasPacienteMockTest
Tests run: 32, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.044 s -- in es.uclm.esi.iso2.GestionIncidenciasEncuestasPacienteMockTest
Tests run: 23, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.021 s -- in es.uclm.esi.iso2.GestionNotificacionesPacienteMockTest
Tests run: 39, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.035 s -- in es.uclm.esi.iso2.GestionSolicitudesMedicoMockTest
Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in es.uclm.esi.iso2.IntegracionHospitalariaMockTest
Tests run: 35, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.121 s -- in es.uclm.esi.iso2.modelo.PacienteTest
Tests run: 14, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in es.uclm.esi.iso2.NotificacionTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in es.uclm.esi.iso2.persistencia.RepositorioPacientesTest
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in es.uclm.esi.iso2.PruebaRealizadaTest
Tests run: 69, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.082 s -- in es.uclm.esi.iso2.servicio.GestionPacientesAdministrativoTest
```

#### JaCoCo — Servidor

<img width="1087" height="196" alt="image" src="https://github.com/user-attachments/assets/9c92952a-d713-413b-937d-d02d1a6d6c7f" />

#### Cliente

Sin evidencias de pruebas disponibles en esta ejecución.

#### Cobertura global del servidor — 01/12/2026

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---|---|---|---|
| Líneas | 295/377 | 78,25 % | 75 % | Sí |
| Ramas | 138/204 | 67,65 % | 65 % | Sí |

Los resultados de cobertura global han sido contrastados
con el informe JaCoCo.

El servicio refactorizado del CU12 alcanza el 100 %
de cobertura de líneas y ramas.

La cobertura global del servidor alcanza los mínimos
establecidos, aunque todavía no supera el objetivo
del 80 % de cobertura de líneas.

Estos resultados corresponden a la rama de trabajo del CU12,
pendiente de integración en develop.

### 5.3. Evidencias globales del 02/12/2026 — CU14 Servidor

**Rama:** `bugfix/CU14-refactor-servicio`

**Comando:** `mvn clean verify`

**Resultado:** BUILD SUCCESS.

**Java:** 21.0.4.

**Maven:** 3.9.16.

#### Surefire — Servidor
**Evidencia de Surefire — Servidor:**
<img width="1535" height="890" alt="image" src="https://github.com/user-attachments/assets/01c45e2d-4ff6-4a7b-9d15-7058cc9db10a" />

#### JaCoCo — Servidor

<img width="1365" height="258" alt="Captura de pantalla 2026-12-02 103631" src="https://github.com/user-attachments/assets/a5d7d974-9530-4c54-bab3-26adacc2a35a" />

#### Cliente

Sin evidencias de pruebas disponibles en esta ejecución, debido a que el módulo cliente todavía no dispone de código ni pruebas.

#### Cobertura global del servidor — 02/12/2026

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 581/637 | 91,21 % | 75 % | Sí |
| Ramas | 300/354 | 84,75 % | 65 % | Sí |

Los resultados de cobertura global han sido contrastados con el informe JaCoCo.

La cobertura global del servidor supera los mínimos establecidos y el objetivo del 80 % de cobertura de líneas.

Estos resultados corresponden a la rama de trabajo del CU14, verificada antes de su integración en develop mediante el PR #73, fusionado el 02/12/2026.

### 5.4. Evidencias globales del 02/12/2026 — CU17 Servidor

Rama bugfix/CU17-refactor-servicio · [#69](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/69) · [Actions #61](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/46768463078/job/143075383284). Fin de Maven en Madrid el 02/12/2026 00:18:37. Cabecera 3d15a3d, checkout temporal de la PR 145583c. Versiones del reactor según el registro de CI, servidor 1.0.0-SNAPSHOT, cliente 1.0.0-SNAPSHOT.

#### Surefire de la ejecución de integración continua

| Módulo | Ejecutadas | Fallos | Errores | Omitidas |
|---|---|---|---|---|
| Servidor | 403 | 0 | 0 | 0 |

Total contabilizado en el job, **403**. BUILD SUCCESS.

#### Alcance de las mediciones

La verificación del servidor recogida en 7.17 y en la PR registra 403 pruebas globales. Las 25 propias son 13 de servicio, 2 de repositorio y 10 del modelo. JaCoCo del módulo registra 371/428 líneas (86,68 %) y 190/246 ramas (77,24 %). En las clases de CU17 se obtuvieron 76/77 y 52/54. El resumen de 29 coincide con añadir las cuatro del adaptador observadas después en #86. Mantener ambos alcances separados.

#### Fuentes de contraste

- [docs/diagramas/CU17-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU17-diseno-cliente.puml)
- [docs/diagramas/CU17-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU17-diseno-servidor.puml)
- [docs/pruebas/CU17-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU17-casos-prueba-cliente.md)
- [docs/pruebas/CU17-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU17-casos-prueba.md)

### 5.5. Evidencias globales del 02/12/2026 — CU06 Servidor

Rama bugfix/CU06-refactor-servicio · [#70](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/70) · [Actions #64](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/46774073490/job/143094838647). Fin de Maven en Madrid el 02/12/2026 00:54:26. Cabecera 4b6edd2, checkout temporal de la PR cb13f36. Versiones del reactor según el registro de CI, servidor 1.0.0-SNAPSHOT, cliente 1.0.0-SNAPSHOT.

#### Surefire de la ejecución de integración continua

| Módulo | Ejecutadas | Fallos | Errores | Omitidas |
|---|---|---|---|---|
| Servidor | 409 | 0 | 0 | 0 |

Total contabilizado en el job, **409**. BUILD SUCCESS.

#### Surefire — Reproducción de la verificación local del servidor

**Commit de referencia:** `444986a`.

**Fecha de reproducción:** 14/12/2026.

**Versión del servidor:** 1.0.0-SNAPSHOT.

**Comando utilizado:**

    mvn -B -pl servidor -am "-Djava.awt.headless=true" clean verify

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Servidor | 272 | 272 | 0 | 0 | 0 |

**Evidencia de Surefire — Servidor:**

<img width="896" height="254" alt="Captura de pantalla 2026-12-14 134352" src="https://github.com/user-attachments/assets/86c5117a-ad35-49ce-8cfd-c4d2cfdac183" />

#### Cobertura global del servidor — Reproducción histórica

**Evidencia de JaCoCo — Servidor:**

<img width="761" height="132" alt="Captura de pantalla 2026-12-14 134404" src="https://github.com/user-attachments/assets/18c05cb4-5170-4eaa-a55a-cdf1f769a469" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Instrucciones | 955/1398 | 68,31 % | — | — |
| Líneas | 262/364 | 71,98 % | 75 % | No |
| Ramas | 115/208 | 55,29 % | 65 % | No |
| Métodos | 74/106 | 69,81 % | — | — |

#### Alcance de las mediciones

El 14/12/2026 se ha reproducido la verificación histórica del servidor de CU06 sobre el commit `444986a`, correspondiente a la implementación de las pruebas de la refactorización inicial.

La reproducción se ha realizado en una copia independiente del repositorio, sin modificar el código fuente, los POM ni las ramas compartidas.

Se han reproducido las 272 pruebas superadas, sin fallos, errores ni omisiones, y los contadores de cobertura que aparecen en la evidencia gráfica original del apartado 7.7.

Los valores anteriores de cobertura global del 71 % de líneas y 46 % de ramas no coincidían con los contadores de la evidencia gráfica. Se actualizan las tablas utilizando los resultados acreditados mediante la reproducción histórica.

ServicioSolicitudesMedicoTest aporta 36 pruebas y el servicio obtiene 37/41 líneas (90,24 %) y 15/18 ramas (83,33 %).

La cobertura global inicial del servidor todavía se encuentra por debajo de los objetivos establecidos, aunque la cobertura específica del servicio CU06 supera ambos umbrales.

La cabecera `4b6edd2` incorpora posteriormente los cambios de develop. La ejecución de integración continua correspondiente a dicha cabecera alcanza 409 pruebas superadas.

Las 52 pruebas específicas posteriores del servidor corresponden a la ampliación realizada el 03/12/2026 durante la implementación del cliente.

#### Fuentes de contraste

- [docs/pruebas/CU06-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU06-casos-prueba-cliente.md)
- [docs/pruebas/CU06-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU06-casos-prueba.md)

### 5.6. Evidencias globales del 02/12/2026 — CU20 Servidor

Rama bugfix/CU20-refactor-servicio · [#71](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/71) · [Actions #66](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/46774475770/job/143096242638). Fin de Maven en Madrid el 02/12/2026 00:57:06. Cabecera 14dbd98, checkout temporal de la PR 02037d2. Versiones del reactor según el registro de CI, servidor 1.0.0-SNAPSHOT, cliente 1.0.0-SNAPSHOT.

#### Surefire de la ejecución de integración continua

| Módulo | Ejecutadas | Fallos | Errores | Omitidas |
|---|---|---|---|---|
| Servidor | 432 | 0 | 0 | 0 |

Total contabilizado en el job, **432**. BUILD SUCCESS.

#### Alcance de las mediciones

La refactorización de §7.20 registra 34 invocaciones de ServicioIntegracionHospitalariaTest y cobertura del servicio declarada del 100 %. La CI confirma esas 34 dentro de las 432. No se conoce aquí el porcentaje global. Las 499 de #77 y la corrección #80 corresponden a revisiones posteriores.

#### Fuentes de contraste

- [docs/diagramas/CU20-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU20-diseno-servidor.puml)
- [docs/pruebas/CU20-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU20-casos-prueba-cliente.md)
- [docs/pruebas/CU20-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU20-casos-prueba.md)

### 5.7. Evidencias globales del 02/12/2026 — CU00 Cliente

**Rama:** `feature/CU00-cliente`

**Commit:** `2775bd0`

**Comando:** `mvn verify`

**Resultado:** BUILD SUCCESS.

**Fecha y hora:** 02/12/2026, 16:55:01.

**Tiempo total de ejecución:** 13,858 s.

#### Surefire — Cliente

53 pruebas ejecutadas, 0 fallos, 0 errores y 0 omitidas.

```text
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.162 s -- in es.uclm.esi.iso2.cliente.configuracion.AplicacionClienteTest
Tests run: 34, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.352 s -- in es.uclm.esi.iso2.cliente.controlador.ControladorAutenticacionTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in es.uclm.esi.iso2.cliente.modelo.SesionUsuarioTest
Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.068 s -- in es.uclm.esi.iso2.cliente.navegacion.NavegadorAplicacionTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.104 s -- in es.uclm.esi.iso2.cliente.vista.VistaInicioSesionTest

Tests run: 53, Failures: 0, Errors: 0, Skipped: 0
```

#### JaCoCo — Cliente

<img width="1417" height="337" alt="image" src="https://github.com/user-attachments/assets/d421c0ba-8055-44e8-9d03-1a7050de1c11" />

#### Surefire — Servidor

438 pruebas ejecutadas, 0 fallos, 0 errores y 0 omitidas.

```text
Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.422 s -- in es.uclm.esi.iso2.CitaTest
Tests run: 36, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.179 s -- in es.uclm.esi.iso2.GestionAgendasMedicosMockTest
Tests run: 34, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.102 s -- in es.uclm.esi.iso2.GestionCitasPacienteMockTest
Tests run: 30, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.087 s -- in es.uclm.esi.iso2.GestionHistorialPruebasPacienteMockTest
Tests run: 32, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.095 s -- in es.uclm.esi.iso2.GestionIncidenciasEncuestasPacienteMockTest
Tests run: 23, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.073 s -- in es.uclm.esi.iso2.GestionNotificacionesPacienteMockTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.489 s -- in es.uclm.esi.iso2.integracion.cu00.AutenticacionCu00IntegracionTest
Tests run: 35, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.079 s -- in es.uclm.esi.iso2.modelo.PacienteTest
Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.047 s -- in es.uclm.esi.iso2.modelo.ParametroSistemaTest
Tests run: 14, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.053 s -- in es.uclm.esi.iso2.NotificacionTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in es.uclm.esi.iso2.persistencia.RepositorioPacientesTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in es.uclm.esi.iso2.persistencia.RepositorioParametrosSistemaTest
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.044 s -- in es.uclm.esi.iso2.PruebaRealizadaTest
Tests run: 28, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.094 s -- in es.uclm.esi.iso2.servicio.AutenticacionSSOServiceTest
Tests run: 69, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.101 s -- in es.uclm.esi.iso2.servicio.GestionPacientesAdministrativoTest
Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.032 s -- in es.uclm.esi.iso2.servicio.GestionParametrosSistemaTest
Tests run: 34, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.058 s -- in es.uclm.esi.iso2.servicio.ServicioIntegracionHospitalariaTest
Tests run: 36, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.068 s -- in es.uclm.esi.iso2.servicio.ServicioSolicitudesMedicoTest

Tests run: 438, Failures: 0, Errors: 0, Skipped: 0
```

#### JaCoCo — Servidor

<img width="1530" height="327" alt="image" src="https://github.com/user-attachments/assets/2025435e-be87-45ee-9e54-bb6c874035ba" />

#### Resumen de ejecución

- Pruebas unitarias y de componentes del cliente: 53.
- Pruebas previas del servidor: 432.
- Pruebas de integración de CU00: 6.
- Total de pruebas ejecutadas: 491.
- Fallos: 0.
- Errores: 0.
- Pruebas omitidas: 0.

#### Resultado de Maven

```text
Reactor Summary:

radiodiagnostico 0.1.0-SNAPSHOT .................... SUCCESS
contratos 0.1.0-SNAPSHOT ........................... SUCCESS
cliente 1.0.0-SNAPSHOT ............................. SUCCESS
servidor 1.0.0-SNAPSHOT ............................ SUCCESS

BUILD SUCCESS
Total time: 13.858 s
Finished at: 2026-12-02T16:55:01+01:00
```
#### Cobertura global del cliente — 02/12/2026

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---|---|---|---|
| Líneas | 174/196 | 88,78 % | 75 % | Sí |
| Ramas | 39/40 | 97,50 % | 65 % | Sí |

#### Cobertura global del servidor — 02/12/2026

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---|---|---|---|
| Líneas | 508/567 | 89,59 % | 75 % | Sí |
| Ramas | 239/298 | 80,20 % | 65 % | Sí |

Los resultados han sido contrastados directamente con
los informes XML de JaCoCo generados durante la ejecución
del 02/12/2026 a las 16:55:01.

Ambos módulos superan los mínimos establecidos del
75 % de cobertura de líneas y del 65 % de cobertura
de ramas.

Asimismo, ambos módulos superan el objetivo adicional
del 80 % de cobertura de líneas.

El control automático de cobertura de ramas continúa
pendiente de incorporación a la configuración Maven.

#### Observaciones

Los módulos cliente y servidor superan los controles de
cobertura configurados actualmente en JaCoCo.

Las seis pruebas de integración de CU00 han sido
superadas satisfactoriamente, utilizando los componentes
reales del cliente y del servidor y simulando únicamente
el proveedor externo SSO.

Durante el desarrollo se detectó y corrigió el defecto
registrado en la Issue
[#74](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/74),
incorporando la prueba de regresión CPC46.

Los resultados corresponden a la rama feature/CU00-cliente,
pendiente de revisión e integración en develop.

Queda pendiente la verificación mediante una compilación
limpia con JDK 21.

Antes de la fusión del cliente se actualizará la rama con los
cambios de develop, incluida la refactorización de CU14 integrada
mediante el PR #73, y se repetirán las pruebas de regresión.

#### Cierre posterior de CU00

La ejecución local de 491 pruebas corresponde a 2775bd0. Tras sincronizar la rama, la verificación local de #75 y la ejecución independiente de Actions #70 registraron cada una 53 pruebas del cliente y 508 del servidor. La cobertura anterior se mantiene asociada a la primera ejecución del cliente. Véase 7.1.

### 5.8. Evidencias globales del 02/12/2026 — CU12 Cliente

**Rama:** `feature/CU12-cliente`

**Commit de referencia de las pruebas:** `1234f6b`

**Comando:** `mvn clean verify`

**Resultado:** BUILD SUCCESS, antes de incorporar el PR #77 de develop.

**Java:** 21.0.13.1 (Temurin).

#### Surefire — Cliente

176 pruebas ejecutadas y superadas, 0 fallos, 0 errores y 0 omitidas.

#### Surefire — Servidor

686 pruebas ejecutadas y superadas, 0 fallos, 0 errores y 0 omitidas.

#### Resumen de ejecución

- Pruebas previas del cliente y servidor: 561.
- Nuevas pruebas unitarias del cliente CU12: 123.
- Nuevas pruebas del adaptador del servidor CU12: 140.
- Nuevas pruebas de integración de CU12: 38 (incluidas en las 686 del servidor).
- Total de pruebas ejecutadas y superadas: 862.
- Fallos, errores y omitidas: 0.
- Módulo contratos: sin pruebas ni informe JaCoCo propio.

#### Cobertura global del cliente — 02/12/2026

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---|---|---|---|
| Líneas | 513/552 | 92,93 % | 75 % | Sí |
| Ramas | 150/162 | 92,59 % | 65 % | Sí |

#### Cobertura global del servidor — 02/12/2026

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---|---|---|---|
| Líneas | 595/651 | 91,40 % | 75 % | Sí |
| Ramas | 300/354 | 84,75 % | 65 % | Sí |

Los resultados se han contrastado con los informes Surefire
y JaCoCo y se encuentran registrados en
`docs/pruebas/CU12-casos-prueba-cliente.md`.
Ambos módulos superan los mínimos establecidos y el objetivo
adicional del 80 % de cobertura de líneas.

#### Observaciones

Tras incorporar el PR #77 de develop y actualizar la versión
del cliente a `1.2.0-SNAPSHOT` en los POM, la ejecución de
`mvn clean verify` finalizó con BUILD FAILURE por un error de
compilación en CU20: `ServicioIntegracionHospitalaria.java`
importa `es.uclm.esi.iso2.modelo.Rol`, clase ausente en la base
actual. El enumerado disponible pertenece al módulo contratos.

En esta última ejecución se superaron las 176 pruebas del cliente,
con los mismos resultados de cobertura. El servidor no llegó a
ejecutar sus pruebas ni a generar un nuevo informe de cobertura.
Se conservan los resultados completos anteriores como evidencia
histórica. La verificación global posterior a la corrección
se recoge en el apartado 5.9.

### 5.9. Evidencias globales del 03/12/2026 — CU12 Cliente


**Rama:** `feature/CU12-cliente`

**Comando:** `mvn clean verify`

**Resultado:** BUILD SUCCESS.

**Fecha y hora:** 03/12/2026, 07:39:56.

**Tiempo total de ejecución:** 23,907 s.

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 176 | 176 | 0 | 0 | 0 |
| Servidor | 683 | 683 | 0 | 0 | 0 |
| **Total** | **859** | **859** | **0** | **0** | **0** |

#### Cobertura global del cliente — 03/12/2026
<img width="1107" height="207" alt="image" src="https://github.com/user-attachments/assets/2d34ed60-3569-482c-93b5-4df53be4ba0c" />


| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---|---|---|---|
| Líneas | 513/552 | 92,93 % | 75 % | Sí |
| Ramas | 150/162 | 92,59 % | 65 % | Sí |

#### Cobertura global del servidor — 03/12/2026
<img width="1070" height="203" alt="image" src="https://github.com/user-attachments/assets/2b1486b0-d9ef-46e4-b752-2d2792ed63c4" />


| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---|---|---|---|
| Líneas | 595/651 | 91,40 % | 75 % | Sí |
| Ramas | 300/354 | 84,75 % | 65 % | Sí |

#### Observaciones


Tras la corrección de CU20 mediante el PR #80, los cuatro
módulos finalizan correctamente la construcción.

Se han confirmado las 859 pruebas globales y las 409
pruebas asociadas al CU12, sin fallos, errores ni omisiones.

Las tres clases principales del cliente CU12, sin incluir
sus clases anidadas, alcanzan el 99,30 % de cobertura de
líneas y el 94,79 % de ramas.

El servidor CU12, incluido el adaptador, alcanza el 100 %
de cobertura de líneas y ramas.

Los resultados se han contrastado con Surefire y JaCoCo.

El PR #81 queda pendiente de revisión independiente
e integración en develop. La duplicación continúa sin medir.

### 5.10. Evidencias globales del 03/12/2026 — CU06 Cliente

**Rama:** `feature/CU06-cliente`

**Commit de referencia:** `88be251`

**Comando:** `mvn clean verify`

**Resultado:** BUILD SUCCESS.

**Java:** 21.0.4 (Temurin).

**Pull Request:** [#87](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/87).

**Integración continua:** Superada mediante GitHub Actions con Java 21.

**Fecha y hora de finalización de CI:** 03/12/2026, 22:47:03.

**Tiempo total de ejecución en CI:** 22,331 s.

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 257 | 257 | 0 | 0 | 0 |
| Servidor | 718 | 718 | 0 | 0 | 0 |
| **Total** | **975** | **975** | **0** | **0** | **0** |

**Evidencia de Surefire — Cliente:**

<img width="896" height="248" alt="surefireCU06cliente" src="https://github.com/user-attachments/assets/4ec6f077-60dd-4aa2-9da9-87274485ffdd" />

**Evidencia de Surefire — Servidor:**

<img width="906" height="248" alt="surefireCU06servidor" src="https://github.com/user-attachments/assets/bced6672-a767-4501-9fd2-cbdaedfebb5e" />

Las capturas de Surefire se han obtenido el 13/12/2026 mediante la reproducción de la ejecución histórica del commit `88be251`, correspondiente al desarrollo de CU06.

La verificación se ha realizado en una copia independiente del repositorio, sin modificar el código fuente, los POM ni las ramas del proyecto compartido.

Los resultados coinciden con la ejecución original del 03/12/2026: 975 pruebas superadas, distribuidas en 257 del cliente y 718 del servidor, sin fallos, errores ni omisiones.

#### Resumen de ejecución

- Pruebas unitarias del servicio CU06: 40.
- Pruebas del adaptador del servidor CU06: 12.
- Pruebas unitarias de vista y controlador del cliente CU06: 40.
- Pruebas de navegación de CU06: 15.
- Pruebas de composición incorporadas para CU06: 10.
- Pruebas de integración cliente-servidor CU06: 13.
- Total de pruebas asociadas a CU06: 130.
- Total de pruebas globales ejecutadas y superadas: 975.
- Fallos, errores y omitidas: 0.

Las pruebas del adaptador y de integración se ejecutan dentro
del módulo servidor.

#### Cobertura global del cliente — 03/12/2026

<img width="881" height="170" alt="Captura de pantalla 2026-12-03 224838" src="https://github.com/user-attachments/assets/51a74ffa-346e-4e69-92f7-e0c60aa02e38" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 1098/1133 | 96,91 % | 75 % | Sí |
| Ramas | 290/326 | 88,96 % | 65 % | Sí |

#### Cobertura global del servidor — 03/12/2026

<img width="798" height="155" alt="image" src="https://github.com/user-attachments/assets/bec76fbe-c813-4e47-ab92-63c806e09e36" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 625/681 | 91,78 % | 75 % | Sí |
| Ramas | 307/360 | 85,28 % | 65 % | Sí |

#### Resultado de Maven

| Módulo | Versión | Resultado |
|---|---|---|
| radiodiagnostico | 0.1.0-SNAPSHOT | SUCCESS |
| contratos | 0.1.0-SNAPSHOT | SUCCESS |
| cliente | 1.2.0-SNAPSHOT | SUCCESS |
| servidor | 1.0.0-SNAPSHOT | SUCCESS |

**Resultado final:** BUILD SUCCESS.

**Evidencia de integración continua:**

[Ejecución de GitHub Actions](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47210242433).

#### Observaciones

Los resultados de cobertura proceden de los informes JaCoCo
generados durante la verificación de la rama de trabajo y
registrados en `docs/pruebas/CU06-casos-prueba-cliente.md`.

La ejecución posterior de GitHub Actions confirma las 975
pruebas superadas, sin fallos, errores ni omisiones, así como
el cumplimiento de los controles de cobertura configurados
en Maven.

Ambos módulos superan los mínimos establecidos del 75 %
de cobertura de líneas y del 65 % de ramas, así como el
objetivo adicional del 80 % de cobertura de líneas.

La duplicación de código se ha medido posteriormente mediante PMD CPD 3.26.0 sobre una copia independiente del commit histórico `88be251`, obteniendo un 0,00 % de duplicación tanto en el cliente como en el servidor.

Se cumple el objetivo de duplicación inferior al 3 % según la métrica local utilizada.

El cliente de CU06 se ha integrado en develop mediante
el PR #87, fusionado el 03/12/2026.

Se mantiene la versión 1.2.0-SNAPSHOT del cliente,
pendiente de coordinación del versionado con el equipo.

### 5.11. Evidencias globales del 03/12/2026 — CU20 Cliente

**Rama:** `feature/CU20-cliente`.

**Commit de referencia:** `a9d4480`.

**Commit final de versionado:** `ffaf2c3`.

**Fase:** Elaboración.

**Iteración:** 1.

**Release objetivo:** v0.1.0.

**Versión del cliente durante las pruebas:** 1.2.0-SNAPSHOT.

**Versión del cliente entregada:** 1.5.0-SNAPSHOT.

**Versión del servidor:** 1.0.0-SNAPSHOT.

**Comando:** `mvn clean verify`.

**Resultado:** BUILD SUCCESS.

**Java:** 21.0.13.1 (Microsoft OpenJDK).

**Maven:** 3.9.16.

**Pull Request:** [#88](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/88).

**Fecha de fusión:** 03/12/2026.

**Integración continua:** Superada mediante GitHub Actions con Java 21, en el commit `ffaf2c3` del PR #88.

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 298 | 298 | 0 | 0 | 0 |
| Servidor | 743 | 743 | 0 | 0 | 0 |
| **Total** | **1041** | **1041** | **0** | **0** | **0** |

**Evidencia de Surefire — Cliente:**

<img width="802" height="770" alt="Captura de pantalla 2026-12-07 141534" src="https://github.com/user-attachments/assets/f89846c5-bba1-4233-a815-82cf1da79515" />

**Evidencia de Surefire — Servidor:**

<img width="801" height="765" alt="Captura de pantalla 2026-12-07 141622" src="https://github.com/user-attachments/assets/85b55e36-11e4-4442-93c0-d6fec7c586a9" />

Las capturas corresponden a los informes Surefire
generados el 07/12/2026 durante la reproducción de
la verificación del commit histórico `a9d4480`.

#### Resumen de ejecución

- Pruebas preexistentes del servicio CU20: 31.
- Pruebas del módulo cliente CU20: 41.
- Pruebas del adaptador del servidor CU20: 20.
- Pruebas de integración cliente-servidor CU20: 5.
- Total de nuevas ejecuciones asociadas al cliente CU20: 66.
- Total de pruebas asociadas al CU20: 97.
- Total de pruebas globales ejecutadas y superadas: 1041.
- Fallos, errores y omitidas: 0.

Se han implementado los 38 casos de prueba diseñados para
la etapa cliente, dando lugar a 66 nuevas ejecuciones de
pruebas, incluidas las variantes parametrizadas.

Las pruebas del adaptador y de integración se ejecutan
dentro del módulo servidor.

#### Cobertura global del cliente — 03/12/2026

<img width="1905" height="337" alt="Captura de pantalla 2026-12-07 134738" src="https://github.com/user-attachments/assets/ac7464d7-e1a9-4556-bbc7-9efdd5612df7" />


| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 1562/1628 | 95,95 % | 75 % | Sí |
| Ramas | 422/498 | 84,74 % | 65 % | Sí |

#### Cobertura global del servidor — 03/12/2026

<img width="1910" height="345" alt="Captura de pantalla 2026-12-07 134715" src="https://github.com/user-attachments/assets/55b536e0-b1c0-439a-ae2b-ec89e29bce61" />


| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 681/737 | 92,40 % | 75 % | Sí |
| Ramas | 331/384 | 86,20 % | 65 % | Sí |

#### Cobertura global del módulo contratos

| Indicador | Elementos cubiertos | Cobertura |
|---|---:|---:|
| Líneas | 32/32 | 100 % |
| Ramas | No aplicable | — |

#### Cobertura global conjunta

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 2275/2397 | 94,91 % | > 80 % | Sí |
| Ramas | 753/882 | 85,37 % | 65 % | Sí |

#### Reproducción de las evidencias de cobertura — 03/12/2026

Las capturas de los informes JaCoCo del cliente y del
servidor se han obtenido el correspondiente al
03/12/2026.

Para reproducir los resultados se ha utilizado una
copia independiente del repositorio, Java 21 y la
instrumentación explícita del agente JaCoCo 0.8.16.

La ejecución ha finalizado con BUILD SUCCESS.

Los contadores de líneas y ramas de ambos módulos
coinciden exactamente con los resultados registrados
durante la verificación original del CU20.

La reproducción se ha realizado sin modificar el
código fuente, los POM ni las ramas del repositorio
compartido.

#### Resultado de Maven

| Módulo | Versión durante la verificación | Resultado |
|---|---|---|
| radiodiagnostico | 0.1.0-SNAPSHOT | SUCCESS |
| contratos | 0.1.0-SNAPSHOT | SUCCESS |
| cliente | 1.2.0-SNAPSHOT | SUCCESS |
| servidor | 1.0.0-SNAPSHOT | SUCCESS |

**Resultado final:** BUILD SUCCESS.

#### Cumplimiento de los objetivos de calidad

| Indicador | Objetivo | Resultado | Cumplimiento |
|---|---|---|---|
| Compilación y verificación | BUILD SUCCESS | BUILD SUCCESS | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Pruebas omitidas | 0 | 0 | Sí |
| Cobertura global de líneas | > 80 % | 94,91 % | Sí |
| Cobertura global de ramas | 65 % | 85,37 % | Sí |
| Duplicación | < 3 % | No medida | Pendiente |
| Integración continua | Superada | SUCCESS | Sí |

#### Integración continua

**Flujo:** Build con Maven.

**Commit verificado:** `ffaf2c3`.

**Resultado:** SUCCESS.

[Evidencia de integración continua — PR #88](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/88/checks).

<img width="660" height="538" alt="Captura de pantalla 2026-12-07 142018" src="https://github.com/user-attachments/assets/c52d5b72-097c-41f0-81c6-ff4d36d4491a" />

#### Observaciones

La verificación se realizó con Java 21 desde la raíz
del proyecto multimódulo.

La ejecución inicial de `mvn clean verify` finalizó
correctamente, pero JaCoCo no generó los datos de ejecución
necesarios para obtener los informes de cobertura.

Se realizó una ejecución instrumentada adicional mediante
el agente JaCoCo 0.8.16, sin modificar los POM ni reducir
los controles de calidad establecidos.

Los resultados de cobertura corresponden a la ejecución
anterior al incremento de versión del cliente a
1.5.0-SNAPSHOT.

Tras actualizar la versión y sincronizar la rama con
develop, se realizó una nueva verificación mediante
`mvn clean verify`, con resultado BUILD SUCCESS.

Ambos módulos superan los mínimos establecidos del 75 %
de cobertura de líneas y del 65 % de ramas, así como el
objetivo adicional del 80 % de cobertura de líneas.

Las pruebas utilizan los servicios reales del servidor
y dobles para las dependencias externas necesarias.
No se realizan conexiones hospitalarias reales.

La medición de duplicación permanece pendiente de
acreditar para esta ejecución histórica, en relación
con la Issue #61.

La implementación del cliente se encuentra registrada en
la Issue #83 y en el PR #88, fusionado en develop el
03/12/2026.

#### Documentación y trazabilidad

- [Diseño de pruebas del servidor CU20](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU20-casos-prueba.md).
- [Diseño y resultados de pruebas del cliente CU20](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU20-casos-prueba-cliente.md).
- [Commit histórico de referencia](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/a9d4480).
- [PR de refactorización del servidor #71](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/71).
- [PR de corrección de integración #80](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/80).
- [PR de implementación del cliente #88](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/88).

### 5.12. Evidencias globales del 03/12/2026 — CU17 Cliente

Rama feature/CU17-cliente · [#86](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/86) · [Actions #78](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47194666874/job/144569321986). Fin de Maven en Madrid el 03/12/2026 21:19:55. Cabecera a450f99, checkout temporal de la PR ddd797f. Versiones del reactor según el registro de CI, contratos 0.1.0-SNAPSHOT, cliente 1.2.0-SNAPSHOT, servidor 1.0.0-SNAPSHOT.

#### Surefire de la ejecución de integración continua

| Módulo | Ejecutadas | Fallos | Errores | Omitidas |
|---|---|---|---|---|
| Cliente | 192 | 0 | 0 | 0 |
| Servidor | 689 | 0 | 0 | 0 |

Total contabilizado en el job, **881**. BUILD SUCCESS.

#### Alcance de las mediciones

El registro distingue 4 pruebas de vista, 10 de controlador y 2 de navegación. Las 2 de integración se ejecutaron en servidor, además de 4 del adaptador. La ficha 7.17 y la PR documentan 272/275 líneas y 59/72 ramas incluyendo adaptador. Solo vista y controlador suman 257/260 líneas. Falta cobertura global por módulo en el material atribuido a esta ejecución.

#### Fuentes de contraste

- [docs/diagramas/CU17-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU17-diseno-cliente.puml)
- [docs/diagramas/CU17-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU17-diseno-servidor.puml)
- [docs/pruebas/CU17-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU17-casos-prueba-cliente.md)
- [docs/pruebas/CU17-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU17-casos-prueba.md)

### 5.13. Evidencias globales del 04/12/2026 — CU14 Cliente

**Rama:** `feature/CU14-cliente`

**Commit de referencia de las pruebas:** `aeedd3f`

**Commit de documentación definitiva:** `00521d9`

**Versión del cliente:** 1.6.0-SNAPSHOT.

**Versión del servidor:** 1.0.0-SNAPSHOT.

**Comando:** `mvn clean verify`

**Resultado:** BUILD SUCCESS.

**Fecha y hora:** 04/12/2026, 02:26:11.

**Java:** 21.0.4 (Eclipse Adoptium).

**Maven:** 3.9.16.

#### Surefire — Cliente y servidor

**Evidencia de Surefire — Cliente:**
<img width="1535" height="476" alt="image" src="https://github.com/user-attachments/assets/ea9bfbb5-6e2e-4aca-b2d5-5b4092299f75" />

**Evidencia de Surefire — Servidor**
<img width="1607" height="512" alt="image" src="https://github.com/user-attachments/assets/95e730f8-c29e-448f-9685-a4f373e32478" />

#### Resumen de ejecución

- Pruebas previas del cliente y servidor: 1041.
- Nuevas pruebas unitarias del cliente CU14: 119.
- Nuevas pruebas unitarias del adaptador del servidor CU14: 8.
- Nuevas pruebas de integración cliente-servidor del CU14: 21.
- Total de nuevas pruebas asociadas al CU14: 148.
- Total de pruebas ejecutadas y superadas: 1189.
- Fallos, errores y omitidas: 0.
- Módulo contratos: sin pruebas ni informe JaCoCo propio.

#### Cobertura global del cliente — 04/12/2026

<img width="1357" height="280" alt="Captura de pantalla 2026-12-04 014818" src="https://github.com/user-attachments/assets/dfd18c41-2fe0-4431-9352-d77dd7a3e2d5" />


| **Indicador** | **Elementos cubiertos** | **Cobertura** | **Objetivo** | **Cumplimiento** |
|---|---:|---:|---:|---|
| Líneas | 1959/2046 | 95,75 % | 75 % | Sí |
| Ramas | 527/622 | 84,73 % | 65 % | Sí |

#### Cobertura global del servidor — 04/12/2026

<img width="1363" height="281" alt="Captura de pantalla 2026-12-04 014830" src="https://github.com/user-attachments/assets/da0a314a-0d50-4225-b021-c630a824256a" />


| **Indicador** | **Elementos cubiertos** | **Cobertura** | **Objetivo** | **Cumplimiento** |
|---|---:|---:|---:|---|
| Líneas | 701/757 | 92,60 % | 75 % | Sí |
| Ramas | 334/387 | 86,30 % | 65 % | Sí |

Los resultados se han contrastado con los informes Surefire y JaCoCo. Ambos módulos superan los mínimos establecidos y el objetivo adicional del 80 % de cobertura de líneas.

#### Análisis de duplicación de código

Se ha realizado un análisis de duplicación mediante PMD CPD utilizando el siguiente comando:

```
mvn org.apache.maven.plugins:maven-pmd-plugin:3.26.0:cpd
```

| **Módulo** | **Líneas contabilizadas** | **Líneas duplicadas** | **Duplicación** | **Objetivo** | **Cumplimiento** |
|---|---:|---:|---:|---:|---|
| Cliente | 3295 | 38 | 1,15 % | Inferior al 3 % | Sí |
| Servidor | 1842 | 0 | 0,00 % | Inferior al 3 % | Sí |
| Contratos | 276 | 0 | 0,00 % | Inferior al 3 % | Sí |

Los porcentajes se han calculado a partir de los informes CPD de cada módulo y del número de líneas no vacías del código Java de producción.

Los tres módulos cumplen el objetivo de duplicación establecido en el Plan de Gestión de la Calidad según la métrica local utilizada.

#### Observaciones

Se han superado las 148 nuevas pruebas asociadas a la implementación del cliente CU14, así como las pruebas de regresión del resto del sistema.

Las pruebas de integración utilizan los componentes reales del cliente y del servidor mediante los contratos compartidos, conforme a la decisión D-0013.

Durante el desarrollo se produjo una incidencia en la fase de limpieza de Maven relacionada con la eliminación de los directorios `target`. La ejecución definitiva de `mvn clean verify` con Java 21 ha finalizado correctamente.

Los resultados corresponden a la rama `feature/CU14-cliente`.

El diseño de pruebas, los resultados y las evidencias gráficas se encuentran registrados en:

- [CU14-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/00521d9/docs/pruebas/CU14-casos-prueba-cliente.md).
- [Evidencias gráficas del CU14](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/00521d9/docs/pruebas/evidencias/CU14).

La implementación se encuentra registrada en la Issue #85 y en el PR #89, pendiente de revisión independiente e integración en develop.

### 5.14. Evidencias globales del 04/12/2026 — CU13 Servidor

**Rama:** `feature/CU13-servidor`

**Commit de implementación:** `f618b72`

**Commit de pruebas y resultados:** `a2a7562`

**Commit de documentación del diseño:** `8da9ccd`

**Versión del cliente:** 1.6.0-SNAPSHOT.

**Versión del servidor:** 1.0.0-SNAPSHOT.

**Comando:** `mvn clean verify`

**Resultado:** BUILD SUCCESS.

**Java:** 21.0.13.1 (Temurin).

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 417 | 417 | 0 | 0 | 0 |
| Servidor | 874 | 874 | 0 | 0 | 0 |
| **Total** | **1291** | **1291** | **0** | **0** | **0** |

**Evidencia de Surefire — Cliente:**

<img width="126" height="122" alt="image" src="https://github.com/user-attachments/assets/d9c99a5c-e7f9-4414-893f-72363d159c2c" />

**Evidencia de Surefire — Servidor:**
<img width="127" height="130" alt="image" src="https://github.com/user-attachments/assets/93f711b3-082b-4e4a-8ea8-e67589630af0" />


#### Resumen de ejecución

- Pruebas previas del cliente y servidor: 1189.
- Nuevas ejecuciones de CU13: 102 (97 de servicio, entidades y persistencia y 5 de integración entre servicios).
- Total de pruebas ejecutadas y superadas: 1291.
- Fallos, errores y omitidas: 0.
- Módulo contratos: sin informe JaCoCo propio.

#### Cobertura global del cliente — 04/12/2026

<img width="1112" height="207" alt="image" src="https://github.com/user-attachments/assets/6a8360a5-7c9e-4644-85e5-9448a7cc4f4d" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 1953/2040 | 95,74 % | 75 % | Sí |
| Ramas | 527/622 | 84,73 % | 65 % | Sí |

#### Cobertura global del servidor — 04/12/2026

<img width="1077" height="201" alt="image" src="https://github.com/user-attachments/assets/f4a16ac7-415b-47b5-b839-7782e2495c2b" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 890/942 | 94,48 % | 75 % | Sí |
| Ramas | 422/477 | 88,47 % | 65 % | Sí |

Los resultados se han contrastado con los informes XML de Surefire y JaCoCo según la verificación documentada en `docs/pruebas/CU13-casos-prueba.md`. Ambos módulos superan los mínimos establecidos y el objetivo adicional de cobertura de líneas superior al 80 %.

#### Análisis de duplicación de código

Se ha reproducido el procedimiento de CU14 utilizando PMD CPD 3.26.0:

```powershell
mvn org.apache.maven.plugins:maven-pmd-plugin:3.26.0:cpd
```

| Módulo | Líneas contabilizadas | Líneas duplicadas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|---|
| Cliente | 3295 | 38 | 1,15 % | Inferior al 3 % | Sí |
| Servidor | 2194 | 0 | 0,00 % | Inferior al 3 % | Sí |
| Contratos | 276 | 0 | 0,00 % | Inferior al 3 % | Sí |

Los porcentajes corresponden a la métrica local de CU14, calculada a partir de los informes CPD y las líneas no vacías del código Java de producción. No constituyen una medición de SonarQube.

 

#### Integración continua

[Build con Maven #86 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47351084769), correspondiente al commit `8da9ccd` del PR #91.

<img width="617" height="206" alt="image" src="https://github.com/user-attachments/assets/03be1c77-0afd-4c7d-a51e-13d366c8a70a" />
#### Observaciones

Se han superado las 102 nuevas pruebas asociadas al servidor CU13 y la regresión existente. Las pruebas incluyen consistencia, concurrencia, restauración ante fallos e integración entre los servicios reales de CU06, CU12, CU13 y CU14, con repositorios compartidos en memoria.

Los resultados corresponden a la rama `feature/CU13-servidor`, no a una ejecución posterior a su fusión en develop. La revisión independiente y la fusión del [PR #91](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/91) permanecen pendientes. El cliente de CU13 todavía no se ha implementado.

La cobertura específica de CU13 y sus limitaciones se recogen en el apartado 7.13. El control automático de ramas y el carácter bloqueante de los umbrales JaCoCo continúan pendientes de regularización.

#### Actualización del servidor — 04/12/2026

Se incrementó la versión del servidor a `1.1.0-SNAPSHOT` en el commit `fb49be5`. La repetición de `mvn clean verify` con Java 21.0.13.1 reprodujo las 1291 pruebas superadas y las mismas métricas de cobertura. Se conservan las evidencias anteriores como histórico de la versión `1.0.0-SNAPSHOT`.

[Build con Maven #87 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47356911559).

El PR #91 se integró en develop mediante el commit `7728b53`.

### 5.15. Evidencias globales del 04/12/2026 — CU13 Cliente

**Rama:** `feature/CU13-cliente`.

**Commit de referencia:** `bf9ec75`.

**Versión del cliente:** 1.7.0-SNAPSHOT.

**Versión del servidor:** 1.1.0-SNAPSHOT.

**Release objetivo:** v0.2.0.

**Comando:** `mvn -Djava.awt.headless=true clean verify`.

**Resultado:** BUILD SUCCESS.

**Java:** 21.0.13.1 (Temurin).

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 466 | 466 | 0 | 0 | 0 |
| Servidor | 897 | 897 | 0 | 0 | 0 |
| **Total** | **1363** | **1363** | **0** | **0** | **0** |

**Evidencia de Surefire — Cliente y servidor:**

<img width="125" height="130" alt="image" src="https://github.com/user-attachments/assets/d51e2801-ee5a-4a3a-8ae9-9812bd6e7311" />

#### Resumen de ejecución

- Pruebas previas: 1291.
- Nuevas pruebas de la etapa cliente: 72 (49 en cliente, 23 en servidor, incluidas 5 de integración).
- Total de pruebas nuevas de CU13 entre ambas etapas: 174 (102 + 72).
- Total global: 1363 pruebas superadas, sin fallos, errores ni omisiones.
- Contratos: sin informe JaCoCo propio.

#### Cobertura global del cliente — 04/12/2026

<img width="1122" height="205" alt="image" src="https://github.com/user-attachments/assets/82417810-95d8-4ddc-87cd-1f07ee212400" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 2315/2409 | 96,10 % | 75 % | Sí |
| Ramas | 643/754 | 85,28 % | 65 % | Sí |

#### Cobertura global del servidor — 04/12/2026

<img width="1073" height="220" alt="image" src="https://github.com/user-attachments/assets/21dede23-2ef1-4d8a-b78d-cd8801e612ba" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 933/985 | 94,72 % | 75 % | Sí |
| Ramas | 430/485 | 88,66 % | 65 % | Sí |

Ambos módulos superan los mínimos establecidos y el objetivo adicional de cobertura de líneas superior al 80 %.

#### Análisis de duplicación de código

```powershell
mvn org.apache.maven.plugins:maven-pmd-plugin:3.26.0:cpd
```

| Módulo | Líneas contabilizadas | Líneas duplicadas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---:|---|
| Cliente | 3892 | 38 | 0,98 % | < 3 % | Sí |
| Servidor | 2331 | 0 | 0,00 % | < 3 % | Sí |
| Contratos | 326 | 0 | 0,00 % | < 3 % | Sí |

Medición local PMD CPD sobre líneas no vacías del código Java de producción; no constituye una medición de SonarQube.

#### Integración continua

[Build con Maven #89 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47381520064), correspondiente al commit `bf9ec75` del PR #93.

#### Observaciones

Se han comprobado las nuevas consultas, el adaptador, Swing MVC, la navegación y la integración con los servicios reales de CU06, CU12 y CU14. Los resultados específicos se detallan en el apartado 7.13. El PR #93 está abierto, pendiente de revisión independiente y fusión. MAN-01 y MAN-02 están pendientes de confirmación humana.

### 5.16. Evidencias globales del 04/12/2026 — CU01 Servidor

**Rama:** `bugfix/CU01-refactor-servicio`

**Commit de implementación:** `e3f99bb`

**Commit de documentación del diseño:** `ceacac6`

**Commit de pruebas y correcciones:** `0ad60df`

**Commit de sesiones autenticadas:** `734a663`

**Commit de corrección de expiración:** `6dbc478`

**Commit de versionado y verificación definitiva:** `529b0f2`

**Versión del cliente:** 1.7.0-SNAPSHOT.

**Versión del servidor:** 1.2.0-SNAPSHOT.

**Versión de contratos:** 0.2.0-SNAPSHOT.

**Comando:** `mvn -o -Djava.awt.headless=true clean verify`

**Resultado:** BUILD SUCCESS.

**Java:** 21.0.4.

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 466 | 466 | 0 | 0 | 0 |
| Servidor | 1000 | 1000 | 0 | 0 | 0 |
| Total | 1466 | 1466 | 0 | 0 | 0 |

**Evidencia de Surefire — Cliente:**

<img width="157" height="165" alt="image" src="https://github.com/user-attachments/assets/7429900e-13ca-416e-9d17-5a117aefc1cc" />

**Evidencia de Surefire — Servidor:**

<img width="185" height="140" alt="image" src="https://github.com/user-attachments/assets/87c58c22-9c6a-4563-80d8-a0cc67939023" />

#### Resumen de ejecución

- Pruebas previas del cliente y servidor: 1363.
- Nuevas ejecuciones asociadas al servidor CU01: 103.
- Total de pruebas ejecutadas y superadas: 1466.
- Fallos, errores y omitidas: 0.
- Módulo contratos: sin informe JaCoCo propio.

#### Cobertura global del cliente — 04/12/2026

<img width="1481" height="287" alt="image" src="https://github.com/user-attachments/assets/86945598-3d30-4f60-a0eb-858e72c80b78" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---:|
| Líneas | 2315/2409 | 96,10 % | 75 % | Sí |
| Ramas | 643/754 | 85,28 % | 65 % | Sí |

#### Cobertura global del servidor — 04/12/2026

<img width="1427" height="382" alt="image" src="https://github.com/user-attachments/assets/ac177532-c7db-42a9-89f1-ae2fe6daabdf" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---:|
| Líneas | 1083/1139 | 95,08 % | 75 % | Sí |
| Ramas | 487/547 | 89,03 % | 65 % | Sí |

Los resultados se han contrastado con los informes XML de Surefire y JaCoCo y con la verificación documentada en `docs/pruebas/CU01-casos-prueba.md`.

Ambos módulos superan los mínimos establecidos y el objetivo adicional de cobertura de líneas superior al 80 %.

#### Análisis de duplicación de código

Se ha reproducido retrospectivamente el procedimiento utilizado en CU13 mediante PMD CPD 3.26.0.

- **Commit de referencia:** `529b0f2`.
- **Fecha de medición retrospectiva:** 13/12/2026.
- **Umbral mínimo:** 100 tokens.
- **Resultado:** BUILD SUCCESS.

**Comando utilizado:**

    mvn org.apache.maven.plugins:maven-pmd-plugin:3.26.0:cpd -DminimumTokens=100 -DincludeTests=false

| Módulo | Líneas contabilizadas | Líneas duplicadas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|---|
| Cliente | 3892 | 38 | 0,98 % | Inferior al 3 % | Sí |
| Servidor | 2698 | 0 | 0,00 % | Inferior al 3 % | Sí |
| Contratos | 362 | 0 | 0,00 % | Inferior al 3 % | Sí |
| **Global ponderado** | **6952** | **38** | **0,55 %** | Inferior al 3 % | **Sí** |

Se ha identificado un único bloque duplicado de 112 tokens, con dos apariciones de 19 líneas en las siguientes clases:

- `VistaGestionIntegraciones.java`, líneas 110-128.
- `VistaGestionPacientes.java`, líneas 114-132.

La duplicación detectada es preexistente. No se han identificado bloques duplicados en los módulos servidor y contratos.

Los porcentajes se han calculado a partir de las líneas físicas duplicadas únicas y las líneas no vacías del código Java de producción, excluyendo las pruebas y el código generado.

Los tres módulos cumplen el objetivo de duplicación inferior al 3 % establecido en el Plan de Gestión de la Calidad.

La medición original no pudo completarse debido a la indisponibilidad del plugin en la caché local y a problemas de acceso mediante proxy a Maven Central. Esta incidencia ha quedado resuelta mediante la ejecución retrospectiva del 13/12/2026 sobre el commit histórico de referencia.

La validación mediante SonarQube permanece pendiente.

#### Integración continua

[Build con Maven #91 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47430322914), correspondiente al commit `529b0f2` del PR #94.

<img width="1252" height="467" alt="image" src="https://github.com/user-attachments/assets/ec8d36b9-01a5-4fe2-9abd-8fbc49a934b0" />

#### Actualización del estado — 07/12/2026

El servidor y el cliente de CU01 se encuentran integrados en develop desde el 05/12/2026. La PR #96 incorporó el cliente a la rama del servidor y la PR #94 integró el incremento conjunto en develop mediante el commit `a63a629`.

CU01 forma parte de la release oficial [v0.2.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.2.0).

Se conservan los resultados históricos de esta ejecución.

### 5.17. Evidencias globales del 04/12/2026 — CU01 Cliente

**Rama:** `feature/CU01-cliente`

**Commit de implementación, diseño y pruebas:** `b7910eb`

**Commit de versionado:** `6cc7778`

**Versión del cliente:** 1.8.0-SNAPSHOT.

**Versión del servidor:** 1.2.0-SNAPSHOT.

**Versión de contratos:** 0.2.0-SNAPSHOT.

**Comando:** `mvn -o -Djava.awt.headless=true clean verify`

**Resultado:** BUILD SUCCESS.

**Java:** 21.0.4.

**Maven:** 3.10.0.

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 525 | 525 | 0 | 0 | 0 |
| Servidor | 1004 | 1004 | 0 | 0 | 0 |
| Total | 1529 | 1529 | 0 | 0 | 0 |

**Evidencia de Surefire — Cliente:**

<img width="152" height="157" alt="Surefire cliente CU01" src="https://github.com/user-attachments/assets/333913d3-9e58-4d93-a7db-e2efeed1bbd1" />

**Evidencia de Surefire — Servidor:**

<img width="162" height="137" alt="Surefire servidor CU01" src="https://github.com/user-attachments/assets/d4f82533-9492-4b2b-b031-af5ae82b0711" />

#### Resumen de ejecución

- Pruebas previas del cliente y servidor: 1466.
- Nuevas ejecuciones asociadas al cliente CU01: 63.
- Nuevas pruebas del módulo cliente: 59.
- Nuevas pruebas de integración en el servidor: 4.
- Total de pruebas ejecutadas y superadas: 1529.
- Fallos, errores y omitidas: 0.
- Módulo contratos: sin informe JaCoCo propio.

#### Cobertura global del cliente — 04/12/2026

<img width="1492" height="255" alt="Cobertura JaCoCo cliente" src="https://github.com/user-attachments/assets/5424d74a-c64e-4721-8236-934ba59decdf" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 2641/2822 | 93,59 % | 75 % | Sí |
| Ramas | 792/964 | 82,16 % | 65 % | Sí |

#### Cobertura global del servidor — 04/12/2026

<img width="1401" height="357" alt="Cobertura JaCoCo servidor" src="https://github.com/user-attachments/assets/eb14308b-ee92-4bb6-b37e-5a333de6c86f" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 1083/1139 | 95,08 % | 75 % | Sí |
| Ramas | 487/547 | 89,03 % | 65 % | Sí |

La cobertura del servidor se mantiene respecto a la verificación anterior, documentada en el apartado 5.16.

Los resultados se han contrastado con los informes XML de Surefire y JaCoCo, según la verificación documentada en `docs/pruebas/CU01-casos-prueba-cliente.md`.

Ambos módulos superan los mínimos establecidos y el objetivo adicional de cobertura de líneas superior al 80 %.

#### Análisis de duplicación de código

Se ha reproducido retrospectivamente el procedimiento utilizado en CU13 mediante PMD CPD 3.26.0.

- **Commit de referencia:** `6cc7778`.
- **Fecha de medición retrospectiva:** 13/12/2026.
- **Umbral mínimo:** 100 tokens.
- **Resultado:** BUILD SUCCESS.

**Comando utilizado:**

    mvn org.apache.maven.plugins:maven-pmd-plugin:3.26.0:cpd -DminimumTokens=100 -DincludeTests=false

| Módulo | Líneas contabilizadas | Líneas duplicadas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|---|
| Cliente | 4558 | 38 | 0,83 % | Inferior al 3 % | Sí |
| Servidor | 2698 | 0 | 0,00 % | Inferior al 3 % | Sí |
| Contratos | 362 | 0 | 0,00 % | Inferior al 3 % | Sí |
| **Global ponderado** | **7618** | **38** | **0,50 %** | Inferior al 3 % | **Sí** |

Se ha identificado un único bloque duplicado de 112 tokens, con dos apariciones de 19 líneas en las siguientes clases:

- `VistaGestionIntegraciones.java`, líneas 110-128.
- `VistaGestionPacientes.java`, líneas 114-132.

La duplicación detectada es preexistente. No se han introducido nuevos bloques duplicados durante la implementación del cliente CU01.

Respecto a la etapa del servidor, el código Java de producción del cliente aumenta en 666 líneas contabilizadas, manteniéndose las mismas 38 líneas duplicadas.

Los porcentajes se han calculado a partir de las líneas físicas duplicadas únicas y las líneas no vacías del código Java de producción, excluyendo las pruebas y el código generado.

Los tres módulos cumplen el objetivo de duplicación inferior al 3 % establecido en el Plan de Gestión de la Calidad.

La medición original no pudo completarse debido a la indisponibilidad del plugin en la caché local y a problemas de acceso mediante proxy a Maven Central. Esta incidencia ha quedado resuelta mediante la ejecución retrospectiva del 13/12/2026 sobre el commit histórico de referencia.

La validación mediante SonarQube permanece pendiente.

#### Integración continua y estado definitivo

La integración conjunta del servidor y cliente de CU01 quedó completada el 05/12/2026 mediante las PR #96 y #94.

La [CI #93](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47507232245), correspondiente al commit `a63a629`, confirmó las 1529 pruebas superadas, sin fallos, errores ni omisiones.

El incremento se encuentra publicado en la release v0.2.0 desde el 07/12/2026.

Posteriormente, la PR #111 incorporó una corrección de advertencias de la demostración de CU01, integrada en develop el 06/12/2026. Esta corrección no forma parte de v0.2.0, pero sí de v0.4.0.

La medición de duplicación pendiente en la ejecución histórica se ha realizado posteriormente durante la preparación de v0.2.0, sin alterar los resultados originales.

La confirmación individual de los recorridos MAN-01 a MAN-07, SonarQube y la actualización de Visual Paradigm quedan pendientes de acreditación.

#### Observaciones

Se han superado las 63 nuevas pruebas asociadas al desarrollo del cliente CU01 y la regresión existente.

Las pruebas incluyen gestión de citas, autenticación, habilitación de acciones según estado, expiración y revocación de sesiones, concurrencia, respuestas obsoletas e integración con los servicios reales de CU00, CU01 y CU13.

Los resultados corresponden a la rama `feature/CU01-cliente`.

La cobertura específica del cliente CU01 y las evidencias funcionales se recogen en el apartado 7.2.

La validación y el renderizado mediante PlantUML permanecen pendientes por falta de herramienta local y problemas de acceso a la distribución oficial.

La confirmación individual de los recorridos manuales MAN-01 a MAN-07, la revisión independiente y la fusión permanecen pendientes.

### 5.18. Evidencias globales del 05/12/2026 — CU10 Servidor

**Rama:** `feature/CU10-servidor`.

**Commit de referencia publicado:** `3713ec3`.

**Versiones:** padre 0.1.0-SNAPSHOT; contratos 0.5.0-SNAPSHOT; cliente 1.10.0-SNAPSHOT; servidor 1.5.0-SNAPSHOT.

**Release objetivo:** v0.4.0.

**Comando:** `mvn -Djava.awt.headless=true clean verify`.

**Resultado:** BUILD SUCCESS, con Java 21 y Maven 3.9.16.

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 705 | 705 | 0 | 0 | 0 |
| Servidor | 1302 | 1302 | 0 | 0 | 0 |
| **Total** | **2007** | **2007** | **0** | **0** | **0** |

<img width="217" height="206" alt="image" src="https://github.com/user-attachments/assets/c440b14f-636f-4815-9485-3582a197c05e" />


- Línea base: 1866 pruebas.
- Nuevas ejecuciones asociadas al servidor CU10: 141.
- Padre y contratos: sin ejecuciones Surefire propias.

#### Cobertura global del cliente — 05/12/2026

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 3443/3618 | 95,16 % | 75 % | Sí |
| Ramas | 1045/1244 | 84,00 % | 65 % | Sí |

<img width="1128" height="211" alt="image" src="https://github.com/user-attachments/assets/9676dda8-3472-4fef-8055-ca6ae8b39504" />


#### Cobertura global del servidor — 05/12/2026

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 1524/1585 | 96,15 % | 75 % | Sí |
| Ramas | 684/766 | 89,30 % | 65 % | Sí |

<img width="1062" height="280" alt="image" src="https://github.com/user-attachments/assets/5a96a6dd-705c-44ff-b1bc-d6e4ef8229e4" />


Ambos módulos superan los mínimos y el objetivo adicional de líneas superior al 80 %.

#### Análisis de duplicación de código

Medición local previa al versionado, mediante Maven PMD Plugin 3.26.0, PMD 7.7.0 y umbral de 100 tokens, sobre Java de producción por módulo.

| Módulo | Líneas contabilizadas | Líneas duplicadas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|---|
| Cliente | 5822 | 38 | 0,65 % | < 3 % | Sí |
| Servidor | 3682 | 0 | 0,00 % | < 3 % | Sí |
| Contratos | 445 | 0 | 0,00 % | < 3 % | Sí |

La medición no se repitió tras el cambio exclusivo de versiones Maven. No constituye una medición de SonarQube.

#### Integración continua

[Build con Maven #104 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47578208992), correspondiente al PR [#108](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/108).
<img width="530" height="213" alt="image" src="https://github.com/user-attachments/assets/28d23d4b-2df5-40b7-9477-f379fd7c82a8" />


El servidor se integró en `develop` el 05/12/2026 a las 23:48:11 (Europe/Madrid), mediante el commit `3e0871d`. La fusión no acredita por sí sola una aprobación formal independiente.

#### Observaciones

Los resultados locales corresponden a la rama del servidor. Se conservan como histórico y se detallan en el [documento de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/3713ec3ffce9651068bdbf08ebffc8447ae59ed2/docs/pruebas/CU10-casos-prueba.md). Las pruebas utilizan servicios, sesiones y repositorios reales en memoria, con proveedores externos sintéticos.

### 5.19. Evidencias globales del 05/12/2026 — CU07 Servidor

**Rama del servidor:** `feature/CU07-servidor`.

**Commit del servidor:** `9835331`.

**Versión del cliente:** 1.9.0-SNAPSHOT.

**Versión del servidor:** 1.4.0-SNAPSHOT.

**Versión de contratos:** 0.4.0-SNAPSHOT.

**Comando:** `mvn clean verify -B`.

**Resultado:** BUILD SUCCESS.

#### Surefire — Etapa del servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 595 | 595 | 0 | 0 | 0 |
| Servidor | 1154 | 1154 | 0 | 0 | 0 |
| **Total** | **1749** | **1749** | **0** | **0** | **0** |

**Evidencia de Surefire — Cliente:**

<img width="902" height="251" alt="Captura de pantalla 2026-12-14 140231" src="https://github.com/user-attachments/assets/955e3119-9121-4cd9-8159-f0b9ed04cdd6" />

**Evidencia de Surefire — Servidor:**

<img width="908" height="255" alt="Captura de pantalla 2026-12-14 140249" src="https://github.com/user-attachments/assets/d54e71e0-12dc-4fb8-ad22-0dfaa1160f59" />

#### Resumen de ejecución

- Pruebas previas del cliente y servidor: 1643.
- Nuevas ejecuciones asociadas al servidor CU07: 106.
- Total de pruebas ejecutadas y superadas: 1749.
- Fallos, errores y omitidas: 0.
- Tasa de éxito: 100 %.

#### Cobertura global del cliente — 05/12/2026

**Evidencia de JaCoCo — Cliente:**

<img width="836" height="154" alt="Captura de pantalla 2026-12-14 140259" src="https://github.com/user-attachments/assets/a9d6d64d-d4cd-4d62-8d5b-0d7e1a4d10ac" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 3094/3258 | 94,97 % | 75 % | Sí |
| Ramas | 948/1136 | 83,45 % | 65 % | Sí |

#### Cobertura global del servidor — 05/12/2026

**Evidencia de JaCoCo — Servidor:**

<img width="799" height="184" alt="Captura de pantalla 2026-12-14 140304" src="https://github.com/user-attachments/assets/c9ec338f-5d96-4453-a674-01e5d33abc98" />>

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 1354/1417 | 95,55 % | 75 % | Sí |
| Ramas | 572/642 | 89,10 % | 65 % | Sí |

Ambos módulos superan los mínimos establecidos del 75 %
de cobertura de líneas y del 65 % de cobertura de ramas,
así como el objetivo adicional de cobertura de líneas
superior al 80 %.

#### Reproducción de las evidencias históricas

Las capturas de Surefire y JaCoCo se han obtenido el
14/12/2026 mediante la reproducción de la ejecución
histórica del commit `9835331`, correspondiente a la
etapa de implementación del servidor CU07.

La verificación se ha realizado en una copia independiente
del repositorio mediante el comando:

    mvn -B "-Djava.awt.headless=true" clean verify

No se ha modificado el código fuente, los POM ni las ramas
del proyecto compartido.

Se han reproducido las 1749 pruebas superadas, distribuidas
en 595 del cliente y 1154 del servidor, sin fallos, errores
ni omisiones.

Los resultados de cobertura del servidor coinciden con los
registrados en el documento de pruebas original.

Estas evidencias corresponden exclusivamente a la etapa
del servidor, anterior a la implementación del cliente CU07.

### 5.20. Evidencias globales del 05/12/2026 — CU07 Cliente

**Rama del cliente:** `feature/CU07-cliente`.

**Commit del cliente:** `db4ddef`.

#### Surefire — Etapa del cliente

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 705 | 705 | 0 | 0 | 0 |
| Servidor | 1161 | 1161 | 0 | 0 | 0 |
| **Total** | **1866** | **1866** | **0** | **0** | **0** |

**Evidencia de Surefire — Cliente:**

<img width="894" height="251" alt="surefireCU07cliente" src="https://github.com/user-attachments/assets/52da29f7-ac81-4847-b3d2-3fb901833a2d" />

**Evidencia de Surefire — Servidor:**

<img width="901" height="261" alt="surefireCU07servidor" src="https://github.com/user-attachments/assets/5b9ec1f3-bff8-4c39-becd-8545acd8a426" />

Las capturas de Surefire se han obtenido el 13/12/2026 mediante la reproducción de la ejecución histórica del commit `db4ddef`, correspondiente al desarrollo de CU07.

La verificación se ha realizado en una copia independiente del repositorio, sin modificar el código fuente, los POM ni las ramas del proyecto compartido.

Los resultados coinciden con la ejecución original del 05/12/2026: 1866 pruebas superadas, distribuidas en 705 del cliente y 1161 del servidor, sin fallos, errores ni omisiones.

### 5.21. Evidencias globales del 05/12/2026 — CU07 Resultados conjuntos

**Versión del cliente:** 1.10.0-SNAPSHOT.

**Versión del servidor:** 1.4.0-SNAPSHOT.

**Versión de contratos:** 0.4.0-SNAPSHOT.

**Release objetivo:** v0.3.0.

**Comando:** `mvn clean verify -B`.

**Resultado:** BUILD SUCCESS.

**Java:** 21.0.4 (Eclipse Adoptium).

**Maven:** 3.9.16.

#### Resumen de ejecución

- Nuevas ejecuciones del servidor CU07: 106.
- Nuevas ejecuciones del módulo cliente CU07: 110.
- Nuevas ejecuciones de integración cliente-servidor: 7.
- Total de nuevas ejecuciones de la etapa cliente: 117.
- Total de pruebas automatizadas asociadas a CU07: 223.
- Total de pruebas globales ejecutadas y superadas: 1866.
- Fallos, errores y omitidas: 0.
- Recorrido de demostración gráfica MAN-01: superado.
- Módulo contratos: sin pruebas JUnit ni informe JaCoCo propio.

Se han realizado dos repeticiones adicionales de 19 pruebas de concurrencia e integración, ambas satisfactorias. Estas ejecuciones no se contabilizan en el total global.

#### Cobertura global del cliente — 05/12/2026

<img width="846" height="167" alt="Captura de pantalla 2026-12-05 183521" src="https://github.com/user-attachments/assets/1f55933f-e5e1-4944-b316-77be197e94c6" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 3443/3618 | 95,16 % | 75 % | Sí |
| Ramas | 1045/1244 | 84,00 % | 65 % | Sí |

#### Cobertura global del servidor — 05/12/2026

<img width="828" height="206" alt="Captura de pantalla 2026-12-05 183525" src="https://github.com/user-attachments/assets/d0eb11cc-4f20-4eca-85a9-fc3206c22b26" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 1354/1417 | 95,55 % | 75 % | Sí |
| Ramas | 572/642 | 89,10 % | 65 % | Sí |

Los resultados se han contrastado con los informes XML de Surefire y JaCoCo.

Ambos módulos superan los mínimos establecidos del 75 % de cobertura de líneas y del 65 % de cobertura de ramas, así como el objetivo adicional de cobertura de líneas superior al 80 %.

#### Análisis de duplicación de código

Se ha realizado un análisis local mediante Maven PMD Plugin 3.26.0, motor PMD 7.7.0 y un umbral de 100 tokens.

**Comando utilizado:**

    mvn org.apache.maven.plugins:maven-pmd-plugin:3.26.0:cpd

**Medición correspondiente a la etapa del servidor:**

| Módulo | Líneas contabilizadas | Líneas duplicadas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|---|
| Cliente | 5263 | 38 | 0,72 % | < 3 % | Sí |
| Servidor | 3300 | 0 | 0,00 % | < 3 % | Sí |
| Contratos | 409 | 0 | 0,00 % | < 3 % | Sí |
| **Global ponderado** | **8972** | **38** | **0,42 %** | < 3 % | Sí |

**Medición correspondiente a la etapa del cliente:**

| Módulo | Líneas contabilizadas | Líneas duplicadas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|---|
| Cliente | 5822 | 38 | 0,65 % | < 3 % | Sí |
| Servidor | 3300 | 0 | 0,00 % | < 3 % | Sí |
| Contratos | 409 | 0 | 0,00 % | < 3 % | Sí |
| **Global ponderado** | **9531** | **38** | **0,40 %** | < 3 % | Sí |

Los porcentajes se han calculado a partir de las líneas físicas duplicadas únicas y las líneas no vacías del código Java de producción. Se excluyen las pruebas y el código generado.

El único bloque detectado contiene 112 tokens y corresponde a dos apariciones de 19 líneas en las siguientes clases:

- `VistaGestionIntegraciones.java`, líneas 110–128.
- `VistaGestionPacientes.java`, líneas 114–132.

Esta duplicación es preexistente y ninguna de estas clases ha sido modificada durante el desarrollo de CU07.

No se han detectado nuevos bloques duplicados en los archivos de CU07 dentro del alcance del análisis CPD.

Todos los módulos cumplen el objetivo de duplicación inferior al 3 % según la métrica local utilizada.

La ejecución de CPD se repitió satisfactoriamente tras el versionado. Los porcentajes registrados corresponden a la medición anterior al cambio exclusivo de los POM.

Esta medición no constituye una comprobación mediante SonarQube.

#### Resultado de Maven

| Módulo | Versión | Resultado |
|---|---|---|
| radiodiagnostico | 0.1.0-SNAPSHOT | SUCCESS |
| contratos | 0.4.0-SNAPSHOT | SUCCESS |
| cliente | 1.10.0-SNAPSHOT | SUCCESS |
| servidor | 1.4.0-SNAPSHOT | SUCCESS |

**Resultado final:** BUILD SUCCESS.

#### Integración continua

- [Build con Maven #98 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47540648062), correspondiente al servidor CU07 y al PR #101.
- [Build con Maven #100 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47552361207), correspondiente al cliente CU07 y al PR #103.
- [Build con Maven #101 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47558915135), correspondiente a la regresión posterior a la integración en develop, commit `996627c`.

El servidor y el cliente se integraron en develop el 05/12/2026 mediante las PR #101 y #103, respectivamente.

La regresión posterior a la integración confirmó las 1866 ejecuciones globales sin fallos, errores ni omisiones, según la evidencia registrada en la Issue #14.

#### Observaciones

Las pruebas de integración utilizan los componentes reales del cliente y del servidor mediante contratos Java compartidos, conforme a D-0013.

Se han comprobado el registro de prescripciones periódicas, la generación automática de solicitudes, la validación de datos, la autorización médica, la recuperación ante fallos, la ausencia de solicitudes duplicadas y la integración con CU06, CU12, CU13 y CU15.

El recorrido manual MAN-01 ha sido confirmado expresamente por la responsable.

El diseño, la trazabilidad y los resultados detallados se encuentran registrados en:

- [CU07-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9835331/docs/pruebas/CU07-casos-prueba.md).
- [CU07-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/db4ddef/docs/pruebas/CU07-casos-prueba-cliente.md).

Los resultados de cobertura y duplicación corresponden a las ramas de trabajo de CU07 en el momento de su verificación local.

### 5.22. Evidencias globales del 05/12/2026 — CU15 Servidor

**Rama del servidor:** `feature/CU15-servidor`.

**Commit de referencia del servidor:** `f98a25b`.

#### Surefire — Etapa del servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 525 | 525 | 0 | 0 | 0 |
| Servidor | 1042 | 1042 | 0 | 0 | 0 |
| **Total** | **1567** | **1567** | **0** | **0** | **0** |

#### Cobertura global del servidor — 05/12/2026

**Evidencia JaCoCo — Servidor:**

<img width="1367" height="423" alt="Captura de pantalla 2026-12-05 115614" src="https://github.com/user-attachments/assets/dafed730-263d-49fe-ad1d-489e01993c6d" />


| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 1173/1230 | 95,37 % | 75 % | Sí |
| Ramas | 511/573 | 89,18 % | 65 % | Sí |

Los resultados corresponden a la etapa de implementación del servidor CU15.

### 5.23. Evidencias globales del 05/12/2026 — CU15 Cliente

**Rama del cliente:** `feature/CU15-cliente`.

**Commit de documentación de pruebas del cliente:** `49510e5`.

**Commit de actualización de versión del cliente:** `e7b449b`.

**Versión del cliente durante la medición:** 1.8.0-SNAPSHOT.

**Versión final del cliente:** 1.9.0-SNAPSHOT.

#### Surefire — Etapa del cliente

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 595 | 595 | 0 | 0 | 0 |
| Servidor | 1048 | 1048 | 0 | 0 | 0 |
| **Total** | **1643** | **1643** | **0** | **0** | **0** |

#### Cobertura global del cliente — 05/12/2026

**Evidencia JaCoCo — Cliente:**

<img width="1372" height="332" alt="Captura de pantalla 2026-12-05 141503" src="https://github.com/user-attachments/assets/9f1b9857-4e96-43ab-ba89-f8366368eb9e" />


| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 3094/3258 | 94,97 % | 75 % | Sí |
| Ramas | 948/1136 | 83,45 % | 65 % | Sí |

#### Análisis de duplicación de código

Se ha realizado un análisis local mediante Maven PMD Plugin 3.26.0, utilizando un umbral de 100 tokens.

**Comando utilizado:**

    mvn org.apache.maven.plugins:maven-pmd-plugin:3.26.0:cpd

| Ámbito | Líneas contabilizadas | Líneas duplicadas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|---|
| Módulo cliente | 5263 | 38 | 0,72 % | < 3 % | Sí |
| Clases específicas del cliente CU15 | 613 | 0 | 0,00 % | < 3 % | Sí |

El único bloque duplicado detectado en el cliente corresponde a código preexistente de las clases `VistaGestionIntegraciones` y `VistaGestionPacientes`, con 112 tokens y dos ocurrencias de 19 líneas.

No se han detectado bloques duplicados en las tres clases específicas del cliente CU15.

La medición se ha realizado sobre código Java de producción mediante CPD y no constituye una medición de SonarQube.

### 5.24. Evidencias globales del 05/12/2026 — CU15 Resultados conjuntos

**Versión del servidor:** 1.3.0-SNAPSHOT.

**Versión de contratos:** 0.3.0-SNAPSHOT.

**Release objetivo:** v0.3.0.

**Comando:** `mvn clean verify`.

**Resultado:** BUILD SUCCESS.

**Java:** 21.0.13.1 (Temurin).

**Maven:** 3.9.16.

#### Resumen de ejecución

- Casos de prueba diseñados para el servidor CU15: 34.
- Ejecuciones específicas del servidor CU15, incluyendo pruebas parametrizadas: 38.
- Nuevas pruebas específicas del módulo cliente CU15: 70.
- Nuevas pruebas de integración cliente-servidor: 6.
- Total de nuevas ejecuciones de la etapa cliente: 76.
- Total de pruebas automatizadas asociadas a CU15: 114.
- Total de pruebas globales ejecutadas y superadas al finalizar el cliente: 1643.
- Fallos, errores y omitidas: 0.
- Comprobaciones de la demostración gráfica superadas: 11/11.

Las seis pruebas de integración cliente-servidor se ejecutan dentro del módulo servidor y están incluidas en sus 1048 ejecuciones.

Ambos módulos superan los mínimos establecidos del 75 % de cobertura de líneas y del 65 % de cobertura de ramas, así como el objetivo adicional de cobertura de líneas superior al 80 %, en sus respectivas mediciones.

#### Observaciones

Durante la generación de los informes de cobertura se detectó una incidencia local relacionada con la extensión de los archivos de ejecución de JaCoCo, generados como `jacoco.exe` en lugar de `jacoco.exec`.

Los informes se recuperaron indicando explícitamente el fichero de datos de ejecución a JaCoCo. Posteriormente se verificaron los controles de cobertura configurados en Maven, obteniendo el resultado `All coverage checks have been met`.

No se modificaron los controles de calidad del proyecto para obtener estos resultados.

Las pruebas de integración utilizan los componentes reales del cliente y del servidor, con repositorios en memoria y simulación del proveedor externo SSO. La composición se realiza dentro de una misma JVM.

Tras incrementar la versión del cliente a 1.9.0-SNAPSHOT se realizó una nueva verificación mediante `mvn clean verify`, con resultado BUILD SUCCESS.

Los resultados de cobertura se conservan como evidencias históricas de las respectivas etapas de implementación de CU15.

#### Integración en develop

La implementación del servidor y del cliente se encuentra integrada en develop mediante los PR #97 y #100, respectivamente.

Se dispone de evidencia de las verificaciones locales satisfactorias y de la fusión de ambos PR. No se acredita una ejecución satisfactoria de integración continua ni una aprobación formal independiente mediante las evidencias disponibles.

#### Documentación y trazabilidad

- [Diseño de pruebas del servidor CU15](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU15-casos-prueba.md).
- [Diseño y resultados de pruebas del cliente CU15](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU15-casos-prueba-cliente.md).
- [Issue del servidor #22](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/22).
- [Issue del cliente #98](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/98).
- [PR del servidor #97](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/97).
- [PR del cliente #100](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/100).

### 5.25. Evidencias globales del 06/12/2026 — CU10 Cliente

**Rama:** `feature/CU10-cliente`.

**Commit de referencia publicado:** `feb3451`.

**Versiones:** padre 0.1.0-SNAPSHOT; contratos 0.5.0-SNAPSHOT; cliente 1.11.0-SNAPSHOT; servidor 1.5.0-SNAPSHOT.

**Release objetivo:** v0.4.0.

**Comando:** `mvn -Djava.awt.headless=true clean verify`.

**Resultado:** BUILD SUCCESS.

**Java:** 21.0.13.1 (Temurin).

**Tiempo de ejecución local:** 1 min 25 s.

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 823 | 823 | 0 | 0 | 0 |
| Servidor | 1307 | 1307 | 0 | 0 | 0 |
| **Total** | **2130** | **2130** | **0** | **0** | **0** |
<img width="182" height="200" alt="image" src="https://github.com/user-attachments/assets/e78cff2e-5ab5-4497-883b-e5cd7ea016cc" />


- Pruebas previas: 2007.
- Nuevas pruebas de cliente: 118.
- Nuevas pruebas de integración ejecutadas en servidor: 5.
- Total de nuevas ejecuciones de la etapa cliente: 123.
- Total asociado a CU10 entre ambas etapas: 264 (141 + 123).

#### Cobertura global del cliente — 06/12/2026

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 3843/4039 | 95,15 % | 75 % | Sí |
| Ramas | 1212/1440 | 84,17 % | 65 % | Sí |
<img width="1112" height="203" alt="image" src="https://github.com/user-attachments/assets/83dd25f4-07dd-4b99-8947-1cdd273c1160" />


#### Cobertura global del servidor — 06/12/2026

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 1524/1585 | 96,15 % | 75 % | Sí |
| Ramas | 684/766 | 89,30 % | 65 % | Sí |
<img width="1088" height="257" alt="image" src="https://github.com/user-attachments/assets/9e232af1-b33f-4f01-b7fc-318f850ebdf5" />


Se generaron y cargaron ambos archivos `jacoco.exec` (57200 bytes en cliente y 62310 bytes en servidor). Ambos módulos superan los mínimos y el objetivo adicional de líneas superior al 80 %.

#### Análisis de duplicación de código

Maven PMD Plugin 3.26.0, PMD 7.7.0, umbral de 100 tokens.

| Módulo | Líneas contabilizadas | Líneas duplicadas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|---|
| Cliente | 6494 | 38 | 0,59 % | < 3 % | Sí |
| Servidor | 3682 | 0 | 0,00 % | < 3 % | Sí |
| Contratos | 445 | 0 | 0,00 % | < 3 % | Sí |
| **Global ponderado** | **10621** | **38** | **0,36 %** | < 3 % | Sí |

Se divide el número de líneas físicas únicas de los intervalos duplicados entre las líneas no vacías del código Java de producción. Se excluyen pruebas, código generado, `target` y coincidencias entre módulos. El único bloque detectado contiene 112 tokens y dos ocurrencias de 19 líneas en `VistaGestionIntegraciones` y `VistaGestionPacientes`. No constituye una medición de SonarQube.

#### Integración continua

[Build con Maven #106 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47631898539), correspondiente al PR [#110](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/110) y al commit `feb3451`.
<img width="562" height="215" alt="image" src="https://github.com/user-attachments/assets/bf42173f-e165-4523-8acf-7b44fd32c6b9" />


#### Observaciones

Los resultados globales locales se recogen en el [documento de pruebas del cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/feb3451250537be31336c090c75d58a0e15b43f2/docs/pruebas/CU10-casos-prueba-cliente.md). Los cinco recorridos manuales han sido confirmados por la responsable. El PR #110 está abierto para revisión, con CI satisfactoria y fusión pendiente en el momento de la comprobación.

### 5.26. Evidencias globales del 06/12/2026 — CU09 Servidor

**Rama** `feature/CU09-servidor` · **Base develop** `1b48cfa` · **Commit verificado** `a958783`.

**Entorno local** Temurin 21.0.4, Maven 3.10.0, JaCoCo 0.8.16, PMD CPD 3.26.0 y PlantUML 1.2025.10.

**Verificación local** `mvn -Djava.awt.headless=true clean verify` en el repositorio original. Resultado **BUILD SUCCESS**.

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 823 | 823 | 0 | 0 | 0 |
| Servidor | 1421 | 1421 | 0 | 0 | 0 |
| **Total** | **2244** | **2244** | **0** | **0** | **0** |

Tasa de éxito del 100 %. Respecto a las 2130 pruebas de la base se añadieron 114 ejecuciones, todas del servidor de CU09. La fecha de ejecución es el 06/12/2026. La etiqueta «Last Published: 1980-02-01» de Surefire pertenece al informe generado.

#### Surefire — Cliente

![Surefire — Cliente](evidencias/CU09/CU09-cliente-surefire.webp)

#### Surefire — Servidor

![Surefire — Servidor](evidencias/CU09/CU09-servidor-surefire.webp)

#### Cobertura JaCoCo

| Ámbito | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| Cliente | 3843/4039 | 95,15 % | 1212/1440 | 84,17 % |
| Servidor | 1926/2020 | 95,35 % | 899/1028 | 87,45 % |
| Reactor instrumentado | 5769/6059 | 95,21 % | 2111/2468 | 85,53 % |
| CU09 Servidor | 390/423 | 92,20 % | 215/262 | 82,06 % |

Las líneas cubiertas se obtienen restando las líneas perdidas de las líneas totales. La primera columna porcentual de las capturas JaCoCo corresponde a instrucciones. Cliente y servidor superaron ambos umbrales bloqueantes de Maven, 75 % de líneas y 65 % de ramas, y el objetivo de líneas superior al 80 % del Plan de Calidad. Se generaron HTML y XML a partir de `jacoco.exec` en ambos módulos.

#### JaCoCo — Cliente

![JaCoCo — Cliente](evidencias/CU09/CU09-cliente-jacoco.png)

#### JaCoCo — Servidor

![JaCoCo — Servidor](evidencias/CU09/CU09-servidor-jacoco.png)

#### Duplicación de código

| Módulo | Líneas duplicadas/físicas | Duplicación PMD CPD | Grupos |
|---|---:|---:|---:|
| Contratos | 0/635 | 0 % | 0 |
| Cliente | 38/7548 | 0,503 % | 1 |
| Servidor | 0/5328 | 0 % | 0 |
| **Reactor** | **38/13511** | **0,281 %** | **1** |

Se ejecutó `mvn org.apache.maven.plugins:maven-pmd-plugin:3.26.0:cpd`. Para reproducir la medición se cuentan las líneas físicas de `*.java` en `src/main/java`, incluidos blancos y comentarios. Se forma la unión de pares (ruta, línea) de las ocurrencias de `target/cpd.xml`, desde `line` hasta `endline` inclusive, o hasta `line + duplication.lines - 1` cuando falta el extremo. El porcentaje es esa unión dividida por las líneas físicas del mismo ámbito, multiplicada por 100. Para el reactor se suman los numeradores y denominadores de los tres módulos.

El único grupo es preexistente en cliente y abarca `VistaGestionIntegraciones.java:110–128` y `VistaGestionPacientes.java:114–132`. El valor cumple el objetivo de duplicación inferior al 3 % según CPD. La comprobación mediante SonarQube queda pendiente.

#### Integración continua

[Build con Maven #111 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47642127488) verificó el commit `a95878318e9ca8832259504cd3939cc5d151185a`. Los registros muestran Temurin Java 21 en el runner, 823 pruebas del cliente y 1421 del servidor, incluidas 114 específicas de CU09. El total de 2244 terminó con cero fallos, errores u omisiones, carga de `jacoco.exec` y controles bloqueantes superados en ambos módulos. El build concluyó con **BUILD SUCCESS** y acredita el funcionamiento de dcm4che en esa CI. La PR #113 se integró en develop el 06/12/2026 mediante el commit `e01e60e`.

Posteriormente, el cliente Swing de CU09 se incorporó mediante la PR #115 y el commit de integración `1ac80fd`.

Ambos módulos forman parte de la release oficial [v0.4.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.4.0), publicada el 07/12/2026.

Los resultados de este apartado se conservan como evidencia histórica de la etapa servidor.

### 5.27. Evidencias globales del 06/12/2026 — CU09 Cliente

- **Rama:** `feature/CU09-cliente`.
- **Commit base:** `a958783`.
- **Commit definitivo:** `0c3a715`.
- **Fase:** Construcción.
- **Iteración:** 4.
- **Release objetivo:** v0.4.0.
- **Versión del padre:** 0.1.0-SNAPSHOT.
- **Versión de contratos:** 0.6.0-SNAPSHOT.
- **Versión del servidor:** 1.6.0-SNAPSHOT.
- **Versión del cliente:** 1.12.0-SNAPSHOT.
- **Java:** Eclipse Temurin 21.0.4.
- **Maven:** 3.10.0.
- **Comando:** `mvn -Djava.awt.headless=true clean verify`.
- **Resultado:** BUILD SUCCESS.
- **Issue:** #114.
- **Pull Request:** #115.

#### Surefire — Cliente y servidor

| **Módulo** | **Ejecutadas** | **Superadas** | **Fallos** | **Errores** | **Omitidas** |
|---|---:|---:|---:|---:|---:|
| Cliente | 900 | 900 | 0 | 0 | 0 |
| Servidor | 1424 | 1424 | 0 | 0 | 0 |
| **Total** | **2324** | **2324** | **0** | **0** | **0** |

**Evidencia de Surefire — Cliente:**

![Surefire global cliente CU09](evidencias/CU09/CU09-cliente-final-surefire.webp)

**Evidencia de Surefire — Servidor:**

![Surefire global servidor CU09](evidencias/CU09/CU09-servidor-final-surefire.webp)

#### Resumen de ejecución

- Pruebas previas del servidor y cliente: 2244.
- Nuevas ejecuciones del controlador CU09: 59.
- Nuevas ejecuciones del visor DICOM: 18.
- Nuevas pruebas de integración cliente-servidor: 3.
- Total de nuevas ejecuciones de la etapa cliente: 80.
- Total de ejecuciones específicas de CU09 entre ambas etapas: 194.
- Total de pruebas globales superadas: 2324.
- Fallos, errores y omitidas: 0.

#### Cobertura global del cliente

| **Indicador** | **Elementos cubiertos** | **Cobertura** | **Objetivo** | **Cumplimiento** |
|---|---:|---:|---:|---|
| Líneas | 4462/4748 | 93,98 % | 75 % | Sí |
| Ramas | 1537/1890 | 81,32 % | 65 % | Sí |

**Evidencia JaCoCo — Cliente:**

![JaCoCo global cliente CU09](evidencias/CU09/CU09-cliente-final-jacoco.png)

#### Cobertura global del servidor

| **Indicador** | **Elementos cubiertos** | **Cobertura** | **Objetivo** | **Cumplimiento** |
|---|---:|---:|---:|---|
| Líneas | 1919/2012 | 95,38 % | 75 % | Sí |
| Ramas | 899/1028 | 87,45 % | 65 % | Sí |

**Evidencia JaCoCo — Servidor:**

![JaCoCo global servidor CU09](evidencias/CU09/CU09-servidor-final-jacoco.png)

#### Cobertura global conjunta

| Indicador | Elementos cubiertos | Cobertura |
|---|---:|---:|
| Líneas | 6381/6760 | 94,39 % |
| Ramas | 2436/2918 | 83,48 % |

Ambos módulos superan los umbrales bloqueantes de JaCoCo y el objetivo adicional de cobertura de líneas superior al 80 %.

#### Análisis de duplicación de código

Medición local mediante PMD CPD 3.26.0.

| Módulo | Líneas duplicadas / físicas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Contratos | 0/635 | 0,00 % | < 3 % | Sí |
| Cliente | 38/8780 | 0,433 % | < 3 % | Sí |
| Servidor | 0/5328 | 0,00 % | < 3 % | Sí |
| **Reactor** | **38/14743** | **0,258 %** | **< 3 %** | **Sí** |

La duplicación detectada es preexistente y corresponde a VistaGestionIntegraciones y VistaGestionPacientes.

Se contabilizan líneas duplicadas únicas respecto a las líneas físicas Java de producción, incluyendo blancos y comentarios. Esta medición no equivale a SonarQube.

#### Integración continua

[Build con Maven #112 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47656442352), correspondiente al commit `0c3a715` de la PR #115.

GitHub Actions confirmó las 2324 pruebas superadas y el cumplimiento de los controles JaCoCo.

#### Observaciones

Las verificaciones definitivas realizadas antes y después del versionado obtuvieron los mismos resultados.

Se comprobó la diferencia entre la cobertura histórica del servidor y su reconstrucción posterior. La reconstrucción del commit `a958783` obtuvo 1918/2012 líneas cubiertas y la nueva integración elevó el numerador a 1919. La medición histórica de 1926/2020 líneas del apartado 5.26 se conserva sin modificaciones, al no disponer de los XML originales necesarios para explicar completamente la diferencia.

El cliente permite crear y consultar informes médicos, incorporar imágenes DICOM sintéticas y visualizar sus píxeles mediante un visor Swing con ajuste proporcional y zoom.

La PR #115 se integró en develop el 06/12/2026 mediante el commit `1ac80fd`.

El servidor y cliente CU09 forman parte de la release v0.4.0, publicada el 07/12/2026.

Las comprobaciones manuales individuales, la revisión independiente formal, SonarQube y Visual Paradigm quedan pendientes de acreditación.

#### Documentación y trazabilidad

- [Diseño del cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/0c3a715/docs/diagramas/CU09-diseno-cliente.md).
- [Diagramas PlantUML](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/0c3a715/docs/diagramas/CU09-diseno-cliente.puml).
- [Catálogo de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/0c3a715/docs/pruebas/CU09-casos-prueba-cliente.md).
- [Issue #114](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/114).
- [PR #115](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/115).
- [Release v0.4.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.4.0).

#### Evidencias de la ejecución del cliente

![CU09-cliente-final-jacoco](evidencias/CU09/CU09-cliente-final-jacoco.png)

![CU09-cliente-final-surefire](evidencias/CU09/CU09-cliente-final-surefire.webp)

![CU09-servidor-final-jacoco](evidencias/CU09/CU09-servidor-final-jacoco.png)

![CU09-servidor-final-surefire](evidencias/CU09/CU09-servidor-final-surefire.webp)

### 5.28. Evidencias globales del 06/12/2026 — CU08 Servidor

**Rama del servidor:** `feature/CU08-servidor`.

**Commit del servidor:** `1e2601e`.

Rama feature/CU08-servidor · [#120](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/120) · [Actions #119](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47692262840/job/146217197430). Fin de Maven en Madrid el 06/12/2026 20:35:46. Cabecera 1e2601e, checkout temporal de la PR 1be6abb. Versiones del reactor según el registro de CI, contratos 0.6.0-SNAPSHOT, cliente 1.12.0-SNAPSHOT, servidor 1.6.0-SNAPSHOT.

#### Surefire de la ejecución de integración continua

| **Módulo** | **Ejecutadas** | **Superadas** | **Fallos** | **Errores** | **Omitidas** |
|---|---:|---:|---:|---:|---:|
| Cliente | 900 | 900 | 0 | 0 | 0 |
| Servidor | 1510 | 1510 | 0 | 0 | 0 |
| **Total** | **2410** | **2410** | **0** | **0** | **0** |

**Resultado:** BUILD SUCCESS.

**Evidencia de Surefire — Cliente:**

<img width="1680" height="482" alt="image" src="https://github.com/user-attachments/assets/1a7e6ad5-61a2-4986-8ef8-0705ecb5eb0e" />

**Evidencia de Surefire — Servidor:**

<img width="1625" height="447" alt="image" src="https://github.com/user-attachments/assets/5d32096f-9009-4233-a59e-cc61d8c9db53" />

#### Cobertura global del cliente — Reproducción local

| **Indicador** | **Elementos cubiertos** | **Cobertura** | **Objetivo** | **Cumplimiento** |
|---|---:|---:|---:|---|
| Líneas | 4462/4748 | 93,98 % | 75 % | Sí |
| Ramas | 1537/1890 | 81,32 % | 65 % | Sí |

**Evidencia de JaCoCo — Cliente:**

<img width="1496" height="277" alt="image" src="https://github.com/user-attachments/assets/a1b02e2b-adae-46d8-b1aa-ecf4075ebd14" />

#### Cobertura global del servidor — Reproducción local

| **Indicador** | **Elementos cubiertos** | **Cobertura** | **Objetivo** | **Cumplimiento** |
|---|---:|---:|---:|---|
| Líneas | 1994/2087 | 95,54 % | 75 % | Sí |
| Ramas | 911/1040 | 87,60 % | 65 % | Sí |

**Evidencia de JaCoCo — Servidor:**

<img width="1427" height="316" alt="image" src="https://github.com/user-attachments/assets/27e62220-85a6-4a7c-8afe-b98df1822891" />

#### Alcance de las mediciones

La ejecución histórica de integración continua registra 900 pruebas de cliente y 1510 pruebas de servidor, con un total de 2410 pruebas superadas.

La PR #120 acredita 30 pruebas de servicio, 45 de adaptador y 11 de integración, con una cobertura del 100 % de líneas y ramas de servicio y adaptador.

Las capturas añadidas corresponden a la reproducción local del commit histórico `1e2601e`.

La reproducción local de JaCoCo confirma los porcentajes históricos registrados en la Wiki para el servidor: 95,54 % de líneas y 87,60 % de ramas.

La PR #120 declara una cobertura global del servidor del 96,33 % de líneas y 89,46 % de ramas. Se conserva esta discrepancia documental, al no disponer de los informes originales necesarios para explicar su origen.

#### Fuentes de contraste

- [docs/diagramas/CU08-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU08-diseno-cliente.puml)
- [docs/diagramas/CU08-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU08-diseno-servidor.puml)
- [docs/diagramas/CU08-secuencias-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU08-secuencias-cliente.puml)
- [docs/diagramas/CU08-secuencias-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU08-secuencias-servidor.puml)
- [docs/pruebas/CU08-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU08-casos-prueba-cliente.md)
- [docs/pruebas/CU08-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU08-casos-prueba.md)

### 5.29. Evidencias globales del 06/12/2026 — CU08 Cliente

**Rama del cliente:** `feature/CU08-cliente`.

**Commit del cliente:** `84333dc`.

**Versión del cliente:** 1.12.0-SNAPSHOT.

**Versión del servidor:** 1.6.0-SNAPSHOT.

**Versión de contratos:** 0.6.0-SNAPSHOT.

**Comando:** `mvn clean verify`.

**Resultado:** BUILD SUCCESS.

**Fecha y hora de la verificación final:** 06/12/2026, 22:24:12.

**Java:** 21.0.4 (Eclipse Adoptium).

**Maven:** 3.9.16.

#### Surefire — Cliente y servidor

**Evidencia de Surefire — Cliente:**
<img width="1542" height="536" alt="image" src="https://github.com/user-attachments/assets/3e8679bc-a3c9-4a53-a2b0-9c8677167f60" />

**Evidencia de Surefire — Servidor:**
<img width="1626" height="505" alt="image" src="https://github.com/user-attachments/assets/4655ee1e-881e-425c-b0f8-6fe14cf9bf09" />

#### Resumen de ejecución

- Nuevas pruebas del servicio CU08: 30.
- Nuevas pruebas del adaptador del servidor CU08: 45.
- Nuevas pruebas de integración del servidor CU08: 11.
- Nuevas pruebas específicas del cliente CU08: 184.
- Nuevas pruebas de integración cliente-servidor CU08: 17.
- Total de pruebas específicas asociadas al CU08: 287.
- Total de pruebas globales ejecutadas y superadas: 2611.
- Fallos, errores y omitidas: 0.
- Recorridos de demostración gráfica superados: 8.
- Capturas de evidencias gráficas: 10.

#### Cobertura global del cliente — 06/12/2026

<img width="1382" height="267" alt="image" src="https://github.com/user-attachments/assets/8616ea5b-9e5e-456b-9146-3c83a55519ad" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 4786/5098 | 93,88 % | 75 % | Sí |
| Ramas | 1612/1982 | 81,33 % | 65 % | Sí |

#### Cobertura global del servidor — 06/12/2026

<img width="1435" height="360" alt="image" src="https://github.com/user-attachments/assets/0730aee9-184e-48e0-aa7f-84fd3439e8e3" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 1994/2087 | 95,54 % | 75 % | Sí |
| Ramas | 911/1040 | 87,60 % | 65 % | Sí |

Los resultados se han contrastado con los informes Surefire
y JaCoCo. Ambos módulos superan los mínimos establecidos
y el objetivo adicional de cobertura de líneas superior al 80 %.

#### Análisis de duplicación de código

Se ha realizado un análisis local mediante PMD CPD,
utilizando Maven PMD Plugin 3.28.0 y CPD 7.17.0.

| Módulo | Líneas contabilizadas | Líneas duplicadas | Duplicación estimada |
|---|---:|---:|---:|
| Cliente | 8402 | 38 | 0,45 % |
| Servidor | — | 0 | 0,00 % |
| Contratos | — | — | Pendiente |

El análisis del servidor no ha detectado duplicaciones.

En el cliente se ha detectado un grupo de duplicación
preexistente entre VistaGestionIntegraciones.java
(líneas 110–128) y VistaGestionPacientes.java
(líneas 114–132).

Ninguna de estas clases ha sido modificada durante
el desarrollo del CU08.

La estimación local del cliente se encuentra por debajo
del objetivo del 3 %, aunque la ejecución de cpd-check
finaliza con BUILD FAILURE debido a la duplicación detectada.

Esta medición no constituye una comprobación mediante
SonarQube, cuyo análisis oficial permanece pendiente.

#### Resultado de Maven

| Módulo | Versión | Resultado |
|---|---|---|
| radiodiagnostico | 0.1.0-SNAPSHOT | SUCCESS |
| contratos | 0.6.0-SNAPSHOT | SUCCESS |
| cliente | 1.12.0-SNAPSHOT | SUCCESS |
| servidor | 1.6.0-SNAPSHOT | SUCCESS |

**Resultado final:** BUILD SUCCESS.

### 5.30. Evidencias globales del 06/12/2026 — CU08 Resultados conjuntos

#### Integración continua

- [Pull Request del servidor #120](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/120).
- [Pull Request del cliente #121](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/121).
- [Ejecución de GitHub Actions del cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47705259899).

| Indicador | Servidor | Cliente |
|---|---|---|
| Integración continua | Superada | Superada |
| Estado de la Pull Request | Merged | Merged |
| Fecha de integración | 06/12/2026, 22:46:41 | 06/12/2026, 22:46:59 |
| Responsable de la fusión | Ana-NH | Ana-NH |
| Commit de fusión | `0a2dde0` | `c3d5adc` |
| Revisión humana independiente formal | Pendiente de confirmación | Pendiente de confirmación |

Ambas Pull Requests se han integrado correctamente en develop, primero la del servidor y posteriormente la del cliente, respetando las dependencias entre módulos.

Las comprobaciones de integración continua han sido superadas en ambas Pull Requests. La revisión humana independiente formal continúa pendiente de confirmación.

#### Observaciones

Las pruebas de integración utilizan los componentes reales
del cliente y del servidor mediante los contratos compartidos,
simulando únicamente las dependencias externas necesarias.

Se han comprobado la autenticación, la autorización,
el aislamiento de los datos de cada médico, la consulta
del estado de las solicitudes, la disponibilidad de agendas,
la validación de fechas y la gestión de errores.

Los resultados corresponden a las ramas de trabajo del CU08
y no a una ejecución posterior a su integración en develop.

La documentación detallada y las evidencias se encuentran en:

- [CU08-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/1e2601e/docs/pruebas/CU08-casos-prueba.md).
- [CU08-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/84333dc/docs/pruebas/CU08-casos-prueba-cliente.md).
- [Evidencias gráficas del CU08](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/84333dc/docs/pruebas/evidencias/CU08-cliente).

### 5.31. Evidencias globales del 06/12/2026 — CU03 Servidor

Rama feature/CU03-servidor · [#124](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/124) · [Actions #123](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47710063275/job/146273415534). Fin de Maven en Madrid el 06/12/2026 23:27:50. Cabecera 4101abf, checkout temporal de la PR c877788. Versiones del reactor según el registro de CI, contratos 0.6.0-SNAPSHOT, cliente 1.12.0-SNAPSHOT, servidor 1.6.0-SNAPSHOT.

#### Surefire de la ejecución de integración continua

| Módulo | Ejecutadas | Fallos | Errores | Omitidas |
|---|---|---|---|---|
| Cliente | 1084 | 0 | 0 | 0 |
| Servidor | 1542 | 0 | 0 | 0 |

Total contabilizado en el job, **2626**. BUILD SUCCESS.

#### Alcance de las mediciones

El catálogo del servidor fecha la ejecución el 06/12. En CI se registraron 9 invocaciones de GestionHistorialPruebasPacienteServiceTest y 6 de HistorialPruebasPacienteAdaptadorTest. El mock histórico aparece además con 30 ejecuciones y no se suma al servicio real. El catálogo y la PR recogen 52/52 líneas y 100 % de ramas propias. No se dispone de cobertura global de ambos módulos ni CPD para este corte.

#### Fuentes de contraste

- [docs/diagramas/CU03-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU03-diseno-cliente.puml)
- [docs/diagramas/CU03-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU03-diseno-servidor.puml)
- [docs/pruebas/CU03-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU03-casos-prueba-cliente.md)
- [docs/pruebas/CU03-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU03-casos-prueba.md)

### 5.32. Evidencias globales del 07/12/2026 — Release v0.2.0

- **Fase:** Construcción.
- **Iteración:** 2.
- **Casos de uso incorporados:** CU13 y CU01.
- **Casos de uso acumulados:** 8.
- **Rama:** `release/0.2.0`.
- **Commit histórico:** `a63a629`.
- **Commit de versionado:** `ea3521f`.
- **Commit de conciliación:** `71330cb`.
- **Commit de integración en main:** `2fc0199`.
- **Issue:** #129.
- **Pull Request:** #130.
- **Etiqueta:** `v0.2.0`.
- **Java:** Eclipse Temurin 21.0.4+7.
- **Maven:** 3.10.0.
- **Comando:** `mvn -Djava.awt.headless=true clean verify`.
- **Resultado:** BUILD SUCCESS.

#### Versiones definitivas

| Módulo | Versión de release |
|---|---|
| Padre | 0.2.0 |
| Contratos | 0.2.0 |
| Servidor | 1.2.0 |
| Cliente | 1.8.0 |

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 525 | 525 | 0 | 0 | 0 |
| Servidor | 1004 | 1004 | 0 | 0 | 0 |
| **Total** | **1529** | **1529** | **0** | **0** | **0** |

**Evidencia Surefire — Cliente:**

**Evidencia Surefire — Servidor:**

Se realizaron tres verificaciones locales: antes del versionado, después del versionado y después de conciliar la rama con main.

Las tres obtuvieron los mismos resultados.

#### Cobertura JaCoCo

**Evidencia JaCoCo — Cliente:**

**Evidencia JaCoCo — Servidor:**

| Ámbito | Líneas cubiertas | Ramas cubiertas |
|---|---:|---:|
| Cliente | 2641/2822 (93,59 %) | 792/964 (82,16 %) |
| Servidor | 1083/1139 (95,08 %) | 487/547 (89,03 %) |
| **Reactor** | **3724/3961 (94,02 %)** | **1279/1511 (84,65 %)** |

Se conserva la configuración histórica de JaCoCo, con un mínimo del 75 % de líneas y `haltOnFailure=false`.

Se ha comprobado expresamente el cumplimiento de los controles, la carga de los datos de ejecución y los contadores XML.

#### Análisis de duplicación de código

| Módulo | Líneas duplicadas / físicas | Duplicación |
|---|---:|---:|
| Contratos | 0/434 | 0,00 % |
| Cliente | 38/5365 | 0,7083 % |
| Servidor | 0/3211 | 0,00 % |
| **Reactor** | **38/9010** | **0,4218 %** |

Medición mediante PMD CPD 3.26.0, utilizando las líneas físicas Java de producción como denominador. No equivale a SonarQube.

#### Cumplimiento de los criterios de calidad

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---|---|---|
| Pruebas superadas | 100 % | 1529/1529 | Sí |
| Fallos, errores y omitidas | 0 | 0 | Sí |
| Líneas cliente | > 80 % | 93,59 % | Sí |
| Líneas servidor | > 80 % | 95,08 % | Sí |
| Ramas cliente | 65 % | 82,16 % | Sí |
| Ramas servidor | 65 % | 89,03 % | Sí |
| Duplicación CPD | < 3 % | 0,4218 % | Sí |
| Integración continua | Correcta | SUCCESS | Sí |
| Publicación de release | Realizada | v0.2.0 | Sí |

#### Integración continua

- [CI #131 — PR #130](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47830671181).
- [CI #132 — main](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47831048660).

Ambas ejecuciones finalizaron con BUILD SUCCESS, 1529 pruebas superadas y los controles JaCoCo satisfechos.

#### Observaciones y estado

La release se preparó recuperando el incremento histórico de la segunda iteración, sin incorporar funcionalidades posteriores.

Se modificaron exclusivamente los cuatro POM mediante nueve sustituciones de versión. Los conflictos con main se resolvieron conservando el contenido de la release verificada.

La etiqueta v0.1.0 permanece intacta.

La PR #130 se integró en main el 07/12/2026. La publicación oficial de v0.2.0 se realizó el mismo día a las 14:41:43, hora española.

La Issue #129 recoge la revisión humana como realizada, aunque su acreditación formal en la PR permanece pendiente de comprobación.

- [Release v0.2.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.2.0).
- [Issue #129](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/129).
- [Pull Request #130](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/130).

### 5.33. Evidencias globales del 07/12/2026 — CU03 Cliente

Rama feature/CU03-cliente · [#125](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/125) · [Actions #125](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47714748726/job/146288284661). Fin de Maven en Madrid el 07/12/2026 00:13:44. Cabecera cb4bc93, checkout temporal de la PR 30e1c92. Versiones del reactor según el registro de CI, contratos 0.6.0-SNAPSHOT, cliente 1.12.0-SNAPSHOT, servidor 1.6.0-SNAPSHOT.

#### Surefire de la ejecución de integración continua

| Módulo | Ejecutadas | Fallos | Errores | Omitidas |
|---|---|---|---|---|
| Cliente | 1096 | 0 | 0 | 0 |
| Servidor | 1544 | 0 | 0 | 0 |

Total contabilizado en el job, **2640**. BUILD SUCCESS.

#### Alcance de las mediciones

El catálogo del cliente fecha la ejecución el 07/12. En CI se registraron 4 pruebas de vista, 6 de controlador y 2 de navegación en cliente y 2 de integración en servidor. La vista cubre 136/136 líneas y el controlador 73/78. Las clases propias suman 209/214 (97,66 %). No se acredita un porcentaje global con esta cifra. Las ramas del cliente y CPD requieren otra fuente.

#### Fuentes de contraste

- [docs/diagramas/CU03-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU03-diseno-cliente.puml)
- [docs/diagramas/CU03-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU03-diseno-servidor.puml)
- [docs/pruebas/CU03-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU03-casos-prueba-cliente.md)
- [docs/pruebas/CU03-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU03-casos-prueba.md)

### 5.34. Evidencias globales del 07/12/2026 — CU02 Servidor

Rama bugfix/CU02-refactor-servicio · [#138](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/138) · [Actions #141](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47904392717/job/146925171614). Fin de Maven en Madrid el 07/12/2026 20:53:35. Cabecera 355c4c9, checkout temporal de la PR 70f708c. Versiones del reactor según el registro de CI, contratos 0.7.0-SNAPSHOT, cliente 1.13.0-SNAPSHOT, servidor 1.7.0-SNAPSHOT.

#### Surefire de la ejecución de integración continua

| Módulo | Ejecutadas | Fallos | Errores | Omitidas |
|---|---|---|---|---|
| Cliente | 1096 | 0 | 0 | 0 |
| Servidor | 1603 | 0 | 0 | 0 |

Total contabilizado en el job, **2699**. BUILD SUCCESS.

#### Alcance de las mediciones

La verificación local descrita en la PR acredita 1603 pruebas de servidor, 95,79 % de líneas y 87,90 % de ramas del módulo. En CU02 son 96 invocaciones con 91,23 % y 86,67 %. El catálogo explica los 95 casos y la doble ejecución de CP-Q06. La fecha y el total de ambos módulos de esta ficha proceden de CI. No se equiparan los datos locales de cobertura a un JaCoCo emitido por Actions.

#### Evidencias gráficas de cobertura JaCoCo

Capturas correspondientes a la verificación local del servidor de CU02 realizada el 07/12/2026.

**Cobertura global del servidor**

Se alcanza una cobertura del 95,79 % de líneas (2070/2161) y del 87,90 % de ramas (937/1066).

<img width="1910" height="391" alt="JaCoCo global del servidor CU02" src="https://github.com/user-attachments/assets/97b2002c-2f0c-412a-9890-3e53fd81eb47" />

**Cobertura del paquete de servicios**

El paquete presenta una cobertura del 96,50 % de líneas y del 93,46 % de ramas.

<img width="1907" height="837" alt="JaCoCo paquete servicio" src="https://github.com/user-attachments/assets/50c67d61-bcf8-4d4e-b3fb-8372fc6ed505" />

**GestionNotificacionesPacienteService**

Cobertura del 100 % de líneas (22/22) y del 100 % de ramas (10/10).

<img width="1691" height="480" alt="JaCoCo GestionNotificacionesPacienteService" src="https://github.com/user-attachments/assets/baf45584-4502-4926-99d6-bbda09a592ad" />

**Notificacion**

Cobertura del 83,87 % de líneas (26/31) y del 80 % de ramas (16/20). Los métodos equals y hashCode no quedan cubiertos en esta ejecución.

<img width="1687" height="467" alt="JaCoCo Notificacion" src="https://github.com/user-attachments/assets/2c08fddf-ce6a-42a4-8d6b-ac4af1fa142a" />

**TipoNotificacion**

Cobertura del 100 % de líneas (4/4). No contiene ramas evaluables.

#### Fuentes de contraste

- [docs/diagramas/CU02-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU02-diseno-cliente.puml)
- [docs/diagramas/CU02-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU02-diseno-servidor.puml)
- [docs/pruebas/CU02-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU02-casos-prueba-cliente.md)
- [docs/pruebas/CU02-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU02-casos-prueba.md)

### 5.35. Evidencias globales del 08/12/2026 — CU02 Cliente

Rama feature/CU02-cliente · [#140](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/140) · [Actions #143](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47948929610/job/147081574608). Fin de Maven en Madrid el 08/12/2026 00:57:04. Cabecera 35d4fe5, checkout temporal de la PR 25604f3. Versiones del reactor según el registro de CI, contratos 0.7.0-SNAPSHOT, cliente 1.14.0-SNAPSHOT, servidor 1.7.0-SNAPSHOT.

#### Surefire de la ejecución de integración continua

| Módulo | Ejecutadas | Fallos | Errores | Omitidas |
|---|---|---|---|---|
| Cliente | 1151 | 0 | 0 | 0 |
| Servidor | 1620 | 0 | 0 | 0 |

Total contabilizado en el job, **2771**. BUILD SUCCESS.

#### Alcance de las mediciones

El catálogo del cliente §14.1–14.4 recoge una ejecución previa al incremento de versión con 55 pruebas cliente y 17 de integración en servidor. Con cliente 1.13.0-SNAPSHOT, la cobertura global fue 94,38 % y 81,60 % en cliente y 95,83 % y 87,83 % en servidor. CPD local registró 104/10921 y 0/5987 líneas físicas. La CI posterior con 1.14.0-SNAPSHOT confirma 2771 ejecuciones. No se traslada la cobertura previa a la versión final.

#### Evidencias gráficas de cobertura JaCoCo

Capturas correspondientes a la verificación local del 08/12/2026 durante la implementación e integración del cliente de CU02, antes del incremento de versión a 1.14.0-SNAPSHOT.

##### Cobertura específica del cliente

**ControladorNotificacionesPaciente**

Cobertura del 99,03 % de líneas (102/103) y del 86,36 % de ramas (57/66).

<img width="1902" height="803" alt="Captura de pantalla 2026-12-08 002714" src="https://github.com/user-attachments/assets/994c35fd-4a6a-423c-aa7a-29a57f04cfc6" />

**VistaNotificacionesPaciente**

Cobertura del 100 % de líneas (121/121) y del 93,55 % de ramas (29/31).

<img width="1911" height="830" alt="Captura de pantalla 2026-12-08 002734" src="https://github.com/user-attachments/assets/58777fed-830f-42a5-bed3-def0b150b715" />

**EstadoNotificacionesPaciente**

Cobertura del 100 % de líneas (15/15) e instrucciones. No contiene ramas evaluables.

<img width="1910" height="446" alt="Captura de pantalla 2026-12-08 002752" src="https://github.com/user-attachments/assets/b936e35e-5ed7-47e3-b1f8-d1f091af3a29" />

##### Cobertura del servidor tras la integración del cliente

**Cobertura global del servidor**

Se alcanza una cobertura del 95,83 % de líneas (2092/2183) y del 87,83 % de ramas (938/1068).

<img width="1910" height="422" alt="Captura de pantalla 2026-12-08 002817" src="https://github.com/user-attachments/assets/c1548141-541b-4b1e-a110-751e078f57f2" />

**GestionNotificacionesPacienteService**

Cobertura del 100 % de líneas (32/32) y del 91,67 % de ramas (11/12).

<img width="1900" height="646" alt="Captura de pantalla 2026-12-08 002851" src="https://github.com/user-attachments/assets/795bad93-b528-45d1-a357-6542e4e2f8f3" />

**Notificacion**

Cobertura del 83,87 % de líneas (26/31) y del 80 % de ramas (16/20). Los métodos equals y hashCode no quedan cubiertos en esta ejecución.

<img width="1910" height="475" alt="Captura de pantalla 2026-12-08 002923" src="https://github.com/user-attachments/assets/27ca79bc-845a-4194-bbc9-8d62df4e68b8" />

**TipoNotificacion**

Cobertura del 100 % de líneas (4/4). No contiene ramas evaluables.

<img width="1911" height="251" alt="Captura de pantalla 2026-12-08 002931" src="https://github.com/user-attachments/assets/713d68dc-9e7e-432b-8248-c7b2965a7335" />

**NotificacionesPacienteAdaptador**

Cobertura del 100 % de líneas (12/12) e instrucciones. No contiene ramas evaluables.

<img width="1910" height="397" alt="Captura de pantalla 2026-12-08 002954" src="https://github.com/user-attachments/assets/543667ea-a1b9-4af8-93fe-c31f4d495501" />


La cobertura específica total documentada para CU02 alcanza el 98,50 % de líneas y el 88,99 % de ramas en el cliente, y el 93,67 % de líneas y el 84,38 % de ramas en el servidor.

Las mediciones corresponden a la ejecución local de JaCoCo y se mantienen diferenciadas de los resultados de integración continua y de la etapa previa de implementación del servidor.

#### Fuentes de contraste

- [docs/diagramas/CU02-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU02-diseno-cliente.puml)
- [docs/diagramas/CU02-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU02-diseno-servidor.puml)
- [docs/pruebas/CU02-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU02-casos-prueba-cliente.md)
- [docs/pruebas/CU02-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU02-casos-prueba.md)

### 5.36. Evidencias globales del 08/12/2026 — CU05 Servidor

**Fase:** Construcción. **Iteración:** 5. **Release objetivo:** v0.5.0.

**Issue:** [#141](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/141). **Pull Request:** [#142](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/142).

**Commit de referencia:** `4b2128fc`. **Commit de integración:** `10aa4a3`.

**Comando local:** `mvn "-Dmaven.repo.local=$cu05Cache" -o "-Djava.awt.headless=true" clean verify` (caché temporal por incidencia de acceso a la caché Maven del entorno local).

**Java:** 21. **Resultado:** BUILD SUCCESS. **Tiempo local:** 2 min 02 s.

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 1151 | 1151 | 0 | 0 | 0 |
| Servidor | 1797 | 1797 | 0 | 0 | 0 |
| **Total** | **2948** | **2948** | **0** | **0** | **0** |

Se añadieron 177 ejecuciones JUnit del servidor CU05: 103 del servicio, 57 del adaptador y 17 de integración. Las 2771 ejecuciones de la base anterior se conservaron.

**Evidencia de Surefire — Cliente (1151 ejecuciones)**

<img width="1196" height="363" alt="image" src="https://github.com/user-attachments/assets/9dac078d-f940-432b-8973-8d7a02891ed6" />

**Evidencia de Surefire — Servidor (1797 ejecuciones)**

<img width="1247" height="380" alt="image" src="https://github.com/user-attachments/assets/60fb7188-ea33-439a-882b-b7c663956258" />

#### Cobertura JaCoCo

| Ámbito | Líneas | Ramas |
|---|---:|---:|
| Cliente global | 94,38 % | 81,60 % |
| Servidor global | 96,07 % | 88,51 % |
| Servicio de consulta CU05 | 102/102 (100 %) | 78/80 (97,50 %) |

Ambos módulos superan los controles de cobertura y el objetivo adicional de líneas superior al 80 %.

**Evidencia de JaCoCo — Cliente**

<img width="1117" height="237" alt="image" src="https://github.com/user-attachments/assets/a94ee824-3804-4e7a-9e58-61b28d67e3d6" />
**Evidencia de JaCoCo — Servidor**

<img width="1093" height="266" alt="image" src="https://github.com/user-attachments/assets/85470293-9b96-4110-9211-b2a0fcadcf54" />
#### Duplicación CPD

Maven PMD Plugin 3.26.0, PMD 7.7.0, mínimo 100 tokens, código Java productivo y análisis independiente por módulo.

| Módulo | Líneas duplicadas/analizadas | Tokens duplicados/analizados |
|---|---:|---:|
| Contratos | 0/777 | 0/1894 |
| Cliente | 104/9376 | 568/53962 |
| Servidor | 0/5342 | 0/27750 |
| Global ponderado | 104/15495 (0,6712 %) | 568/83606 (0,6794 %) |

Se mantienen los dos bloques de duplicación preexistentes del cliente. No se detectaron nuevos bloques atribuibles al servidor CU05. No se incluyen coincidencias entre módulos ni se trata de una medición SonarQube.

#### Versionado e integración continua

| Módulo | Versión |
|---|---|
| Padre | 0.5.0-SNAPSHOT |
| Contratos | 0.8.0-SNAPSHOT |
| Cliente | 1.14.0-SNAPSHOT |
| Servidor | 1.8.0-SNAPSHOT |

- [Build con Maven #145 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48029857504): 2948 ejecuciones, sin fallos, errores ni omisiones; controles JaCoCo superados.
- [Build con Maven #146 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48039107869): ejecución posterior al merge.
- Revisión formal APPROVED por `adrianarodriguez22` el 08/12/2026 a las 11:22:14 (hora de Madrid).
- PR #142 fusionado en `develop` el 08/12/2026 a las 11:22:54 (hora de Madrid).

**Evidencia de integración continua — PR #142**

<img width="537" height="217" alt="image" src="https://github.com/user-attachments/assets/7007a7c0-c098-48d0-b2a1-8f64b1c6ae00" />

### 5.37. Evidencias globales del 08/12/2026 — CU05 Cliente

**Rama:** `feature/CU05-cliente`. **Commit final:** `a02a544`.

**Issue:** [#143](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/143). **Pull Request:** [#144](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/144).

**Comando local:** `mvn "-Djava.awt.headless=true" clean verify`.

**Java:** 21. **Resultado:** BUILD SUCCESS. **Tiempo local:** 2 min 26 s (verificación tras actualizar la documentación).

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 1315 | 1315 | 0 | 0 | 0 |
| Servidor | 1810 | 1810 | 0 | 0 | 0 |
| **Total** | **3125** | **3125** | **0** | **0** | **0** |

Se añadieron 177 ejecuciones respecto a la base del servidor CU05: 164 en cliente y 13 en servidor. El lanzador gráfico no forma parte del recuento JUnit.

**Evidencia de Surefire — Cliente (1315 ejecuciones)**
<img width="1182" height="275" alt="image" src="https://github.com/user-attachments/assets/bdd9d7d0-3a91-4211-882d-a8a01de247bc" />


**Evidencia de Surefire — Servidor (1810 ejecuciones)**
<img width="1212" height="340" alt="image" src="https://github.com/user-attachments/assets/bef4749a-7073-4fb2-ab44-13a5e0660fa1" />



#### Cobertura JaCoCo

| Ámbito | Líneas | Ramas |
|---|---:|---:|
| Modelo CU05 | 95,00 % | 85,71 % |
| Vista CU05 | 98,01 % | 86,11 % |
| Controlador CU05 | 95,43 % | 89,06 % |
| Cliente global | 94,51 % | 82,20 % |
| Servidor global | 96,07 % | 88,51 % |

Se superan los mínimos del 75 % de líneas y 65 % de ramas y el objetivo adicional de líneas superior al 80 %.

**Evidencia de JaCoCo — Cliente**

<img width="1117" height="217" alt="image" src="https://github.com/user-attachments/assets/002dc9a9-87d3-453c-a344-ed60e60c0b3e" />

**Evidencia de JaCoCo — Servidor**

<img width="1087" height="250" alt="image" src="https://github.com/user-attachments/assets/e6573191-015e-48d8-84f8-064e8b38e8ee" />

#### Duplicación CPD

Mismo procedimiento de CU05 servidor; medición local de código Java productivo por módulo.

| Módulo | Líneas duplicadas/analizadas | % líneas | Tokens duplicados/analizados | % tokens |
|---|---:|---:|---:|---:|
| Contratos | 0/777 | 0,0000 % | 0/1894 | 0,0000 % |
| Cliente | 104/10170 | 1,0226 % | 568/59208 | 0,9593 % |
| Servidor | 0/5342 | 0,0000 % | 0/27750 | 0,0000 % |
| **Global ponderado** | **104/16289** | **0,6385 %** | **568/88852** | **0,6393 %** |

Los dos bloques detectados ya existían en la base `10aa4a3`: ControladorConfiguracionParametros (174–206) / ControladorHistorialPruebasPaciente (145–177), 172 tokens por copia; VistaGestionIntegraciones (110–128) / VistaGestionPacientes (114–132), 112 tokens por copia. No se detectan bloques nuevos ni eliminados. No se miden duplicaciones entre módulos. Se cumple el objetivo inferior al 3 % según CPD; SonarQube permanece pendiente.

#### Versionado e integración continua

| Módulo | Versión final |
|---|---|
| Padre | 0.5.0-SNAPSHOT |
| Contratos | 0.8.0-SNAPSHOT |
| Cliente | 1.15.0-SNAPSHOT |
| Servidor | 1.8.0-SNAPSHOT |

La dependencia del cliente con alcance `test` del servidor se sincroniza a `1.15.0-SNAPSHOT`.

[Build con Maven #147 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48079470033), correspondiente al PR #144: 1315 ejecuciones en cliente, 1810 en servidor, 0 fallos, 0 errores, 0 omisiones y ambos controles JaCoCo superados, según los registros de la ejecución remota.

El PR #144 está abierto y pendiente de aprobación independiente y merge en el momento de esta actualización. No se acredita todavía la ejecución posterior al merge.

**Evidencia de integración continua — PR #144**

<img width="557" height="222" alt="image" src="https://github.com/user-attachments/assets/b97fbe94-6859-42cf-baf8-ce9b03d901f5" />

### 5.38. Evidencias globales del 08/12/2026 — CU04 Servidor

Rama bugfix/CU04-refactor-servicio · [#147](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/147) · [Actions #149](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48128026556/job/147696279415). Fin de Maven en Madrid el 08/12/2026 19:18:03. Cabecera 1f127d8, checkout temporal de la PR 9fb93b4. Versiones del reactor según el registro de CI, contratos 0.8.0-SNAPSHOT, cliente 1.15.0-SNAPSHOT, servidor 1.8.0-SNAPSHOT.

#### Surefire de la ejecución de integración continua

| Módulo | Ejecutadas | Fallos | Errores | Omitidas |
|---|---|---|---|---|
| Cliente | 1315 | 0 | 0 | 0 |
| Servidor | 2018 | 0 | 0 | 0 |

Total contabilizado en el job, **3333**. BUILD SUCCESS.

**Evidencia de Surefire — Cliente:**
<img width="1347" height="422" alt="image" src="https://github.com/user-attachments/assets/8daaf4f1-ccdc-45fb-95a3-afd85dbac373" />

**Evidencia de Surefire — Servidor:**
<img width="1250" height="422" alt="image" src="https://github.com/user-attachments/assets/5fb8bf5f-8d52-4fce-99a1-7b2650f5f50c" />

#### Cobertura global del cliente — CU04 Servidor

**Evidencia de JaCoCo — Cliente:**

<img width="1245" height="327" alt="image" src="https://github.com/user-attachments/assets/954e19a5-9fea-4f26-ba6d-e878da944ff5" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 5835/6175 | 94,49 % | 75 % | Sí |
| Ramas | 1995/2427 | 82,20 % | 65 % | Sí |

#### Cobertura global del servidor — CU04 Servidor

**Evidencia de JaCoCo — Servidor:**

<img width="1072" height="257" alt="image" src="https://github.com/user-attachments/assets/2d71ecb8-3063-48b5-9011-c7fa7df7768f" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 2376/2444 | 97,22 % | 75 % | Sí |
| Ramas | 1081/1190 | 90,84 % | 65 % | Sí |

#### Alcance de las mediciones

La tabla inicial del 08/12 y #147 documentan la verificación previa a la etapa cliente. El cliente obtuvo 94,51 % de líneas y 82,20 % de ramas. El servidor obtuvo 97,22 % y 90,84 %. Las 208 pruebas propias del servidor cubren el 100 % de líneas y el 98,61 % de ramas. El cierre posterior d456ad6, con 1485 y 2038 pruebas, se conserva aparte. Sus imágenes no acreditan esta etapa.

#### Fuentes de contraste

- [docs/diagramas/CU04-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU04-diseno-cliente.puml)
- [docs/diagramas/CU04-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU04-diseno-servidor.puml)
- [docs/diagramas/CU04-secuencias-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU04-secuencias-cliente.puml)
- [docs/diagramas/CU04-secuencias-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU04-secuencias-servidor.puml)
- [docs/pruebas/CU04-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU04-casos-prueba-cliente.md)
- [docs/pruebas/CU04-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU04-casos-prueba.md)

### 5.39. Evidencias globales del 08/12/2026 — CU04 Cliente — cierre conjunto

**Ramas:** `bugfix/CU04-refactor-servicio` y `feature/CU04-cliente`.

**Commit final de referencia:** `d456ad6`.

**Versión del cliente:** 1.16.0-SNAPSHOT.

**Versión del servidor:** 1.8.0-SNAPSHOT.

**Versión de contratos:** 0.8.0-SNAPSHOT.

**Comando:** `mvn clean verify`.

**Resultado:** BUILD SUCCESS.

**Fecha y hora:** 08/12/2026, 23:58:52.

**Tiempo total de ejecución:** 3 minutos y 34 segundos.

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 1485 | 1485 | 0 | 0 | 0 |
| Servidor | 2038 | 2038 | 0 | 0 | 0 |
| **Total** | **3523** | **3523** | **0** | **0** | **0** |

#### Cobertura global del cliente

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 6292/6671 | 94,32 % | 75 % | Sí |
| Ramas | 2101/2548 | 82,46 % | 65 % | Sí |

#### Cobertura global del servidor

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 2376/2444 | 97,22 % | 75 % | Sí |
| Ramas | 1081/1190 | 90,84 % | 65 % | Sí |

#### Análisis de duplicación

El análisis local mediante PMD CPD no ha detectado duplicaciones en el servidor. En el cliente se han identificado dos bloques duplicados preexistentes, ajenos al CU04.

La validación oficial mediante SonarQube permanece pendiente.

#### Evidencias

- [Surefire y regresión global](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/d456ad6/docs/pruebas/evidencias/CU04-cliente/QA01-surefire-regresion-global.png).
- [JaCoCo cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/d456ad6/docs/pruebas/evidencias/CU04-cliente/QA02-jacoco-cliente.png).
- [JaCoCo servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/d456ad6/docs/pruebas/evidencias/CU04-cliente/QA03-jacoco-servidor.png).
- [Integración continua](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48185510077).

#### Observaciones

Ambos módulos superan los objetivos de cobertura de líneas y ramas establecidos.

Se han superado 398 pruebas automatizadas específicas del CU04 y 10 pruebas manuales.

El servidor se ha integrado mediante la PR #147 el 08/12/2026 y el cliente mediante la PR #148 el 09/12/2026.

### 5.40. Evidencias globales del 09/12/2026 — Release v0.5.0 (Iteración 5)

- **Fase:** Construcción.
- **Iteración:** 5.
- **Casos de uso incorporados:** CU02, CU05 y CU04.
- **Rama de release:** `release/0.5.0`.
- **Commit base de develop:** `807110b`.
- **Commit de versionado definitivo:** `9d20e69`.
- **Issue de release:** [#150](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/150).
- **Pull Request a main:** [#151](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/151).
- **Pull Requests de retorno a develop:** [#152](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/152) (`release/0.5.0` → `develop`) y [#153](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/153) (`chore/version-0.6.0-SNAPSHOT` → `develop`).
- **Etiqueta:** `v0.5.0` (creada sobre el merge del PR #151 en `main`).
- **Comando:** `mvn "-Djava.awt.headless=true" clean verify`.
- **Resultado:** BUILD SUCCESS.

#### Versiones definitivas publicadas (`main`)

| Módulo | Versión de release (`v0.5.0`) | Siguiente versión en `develop` (`chore/version-0.6.0-SNAPSHOT`) |
|---|---|---|
| Padre (`radiodiagnostico`) | 0.5.0 | 0.6.0-SNAPSHOT |
| Contratos | 0.8.0 | 0.9.0-SNAPSHOT |
| Cliente | 1.16.0 | 1.17.0-SNAPSHOT |
| Servidor | 1.8.0 | 1.9.0-SNAPSHOT |

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 1485 | 1485 | 0 | 0 | 0 |
| Servidor | 2038 | 2038 | 0 | 0 | 0 |
| **Total** | **3523** | **3523** | **0** | **0** | **0** |

#### Cobertura JaCoCo

| Ámbito | Líneas cubiertas | Ramas cubiertas |
|---|---:|---:|
| Cliente | 6292/6671 (94,32 %) | 2101/2548 (82,46 %) |
| Servidor | 2376/2444 (97,22 %) | 1081/1190 (90,84 %) |
| **Reactor** | **8668/9115 (95,10 %)** | **3182/3738 (85,13 %)** |

Ambos módulos superan los mínimos establecidos (75 % de líneas y 65 % de ramas) y el objetivo adicional de cobertura de líneas superior al 80 %.

#### Análisis de duplicación de código

Medición local mediante Maven PMD Plugin 3.26.0 (`mvn org.apache.maven.plugins:maven-pmd-plugin:3.26.0:cpd`), con umbral de 100 tokens sobre líneas físicas de código Java de producción (`src/main/java`).

| Módulo | Bloques | Líneas duplicadas / físicas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|---|
| Contratos | 0 | 0/1079 | 0,00 % | < 3 % | Sí |
| Cliente | 2 | 104/13306 | 0,78 % | < 3 % | Sí |
| Servidor | 0 | 0/6799 | 0,00 % | < 3 % | Sí |
| **Reactor** | **2** | **104/21184** | **0,49 %** | **< 3 %** | **Sí** |

Los dos bloques detectados en el cliente son preexistentes y ajenos a los casos de uso de la Iteración 5. Esta medición local no sustituye la comprobación mediante SonarQube.

#### Cumplimiento de los criterios de calidad

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---|---|---|
| Pruebas superadas | 100 % | 3523/3523 | Sí |
| Fallos, errores y omitidas | 0 | 0 | Sí |
| Líneas cliente | > 80 % | 94,32 % | Sí |
| Líneas servidor | > 80 % | 97,22 % | Sí |
| Ramas cliente | ≥ 65 % | 82,46 % | Sí |
| Ramas servidor | ≥ 65 % | 90,84 % | Sí |
| Duplicación CPD | < 3 % | 0,49 % | Sí |
| Integración continua | Correcta | SUCCESS | Sí |
| Publicación de release | Realizada | v0.5.0 | Sí |

#### Observaciones y trazabilidad

La rama `release/0.5.0` se creó directamente desde `develop` (`807110b`) y modificó exclusivamente las versiones de los cuatro `pom.xml` para retirar `-SNAPSHOT` (`9d20e69`), sin incorporar funcionalidad adicional.

Tras la aprobación independiente y la fusión en `main` con integración continua en verde ([PR #151](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/151)), se creó la etiqueta anotada `v0.5.0` y se publicó la GitHub Release. A continuación se completó el retorno a `develop` en dos Pull Requests: integración directa de `release/0.5.0` ([PR #152](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/152)) y actualización a `0.6.0-SNAPSHOT` mediante `chore/version-0.6.0-SNAPSHOT` ([PR #153](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/153)). Las ramas `release/0.5.0` y `chore/version-0.6.0-SNAPSHOT` se conservan sin borrar.

- [Release v0.5.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.5.0).
- [Issue #150](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/150).
- [Pull Request a main #151](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/151).
- [Pull Request de retorno #152](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/152) y [Pull Request de versionado #153](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/153).
- Documentación de pruebas de la iteración: [CU02 servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v0.5.0/docs/pruebas/CU02-casos-prueba.md), [CU02 cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v0.5.0/docs/pruebas/CU02-casos-prueba-cliente.md), [CU05 servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v0.5.0/docs/pruebas/CU05-casos-prueba.md), [CU05 cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v0.5.0/docs/pruebas/CU05-casos-prueba-cliente.md), [CU04 servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v0.5.0/docs/pruebas/CU04-casos-prueba.md) y [CU04 cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v0.5.0/docs/pruebas/CU04-casos-prueba-cliente.md).

### 5.41. Evidencias globales del 09/12/2026 — CU18 Servidor

**Rama:** `feature/CU18-servidor`.

**Commit de diseño:** `dda6aef`.

**Commit de implementación:** `517e09b`.

**Commit de diseño de pruebas:** `6447f84`.

**Commit de referencia de las pruebas:** `3acc9b3`.

**Commit publicado tras la sincronización:** `76864b3`.

**Fase:** Construcción.

**Iteración:** 6.

**Release objetivo:** v0.6.0.

**Versión del cliente durante las pruebas:** 1.16.0-SNAPSHOT.

**Versión del servidor durante las pruebas:** 1.8.0-SNAPSHOT.

**Versión del cliente entregada:** 1.17.0-SNAPSHOT.

**Versión del servidor entregada:** 1.9.0-SNAPSHOT.

**Comando:** `mvn "-Djava.awt.headless=true" clean verify`.

**Resultado:** BUILD SUCCESS.

**Java:** 21.0.4 (Eclipse Adoptium).

**Maven:** 3.10.0.

**Pull Request:** [#154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154).

**Integración continua:** Superada mediante GitHub Actions.

#### Surefire — Cliente y servidor

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 1528 | 1528 | 0 | 0 | 0 |
| Servidor | 2519 | 2519 | 0 | 0 | 0 |
| **Total** | **4047** | **4047** | **0** | **0** | **0** |

#### Resumen de ejecución

- Pruebas previas del cliente y servidor: 3523.
- Nuevas ejecuciones en servidor: 481.
- Nuevas ejecuciones de regresión en cliente CU01: 43.
- Total de nuevas ejecuciones asociadas al incremento CU18: 524.
- Total de pruebas globales ejecutadas y superadas: 4047.
- Fallos, errores y omitidas: 0.

Las pruebas de regresión del cliente corresponden a las
adaptaciones de CU01 derivadas de la implementación de CU18.

#### Cobertura global del cliente — 09/12/2026

<img width="1420" height="300" alt="image" src="https://github.com/user-attachments/assets/c0258ab1-8a43-4302-b879-a03296cab670" />

#### Cobertura global del servidor — 09/12/2026

<img width="1327" height="331" alt="image" src="https://github.com/user-attachments/assets/2eb82f20-ae3e-45da-ac34-7de9fb52f09e" />

#### Cobertura global conjunta

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 9115/9577 | 95,18 % | > 80 % | Sí |
| Ramas | 3402/3989 | 85,28 % | 65 % | Sí |

#### Cobertura específica de CU18

| Componente | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| 15 nuevas fuentes del servidor | 344/355 | 96,90 % | 163/191 | 85,34 % |
| ServicioSesiones | 134/139 | 96,40 % | 53/60 | 88,33 % |
| ControladorCitasPaciente | 165/173 | 95,38 % | 109/124 | 87,90 % |

#### Cobertura Each-Use y Pairwise

| Técnica | Elementos cubiertos | Cobertura |
|---|---:|---:|
| Each-Use | 90/90 niveles | 100 % |
| Pairwise | 503/503 pares factibles | 100 % |

Se han verificado las 120 filas combinatorias diseñadas
y la trazabilidad individual de las 524 nuevas invocaciones
registradas mediante Surefire.

#### Análisis de duplicación de código

Medición local mediante PMD CPD 3.26.0 sobre las líneas
físicas del código Java de producción.

| Ámbito | Líneas contabilizadas | Líneas duplicadas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---:|---|
| Proyecto | 22485 | 104 | 0,4625 % | Inferior al 3 % | Sí |

La medición local mediante PMD CPD no sustituye la
comprobación oficial mediante SonarQube.

#### Resultado de Maven tras la sincronización

| Módulo | Versión | Resultado |
|---|---|---|
| radiodiagnostico | 0.6.0-SNAPSHOT | SUCCESS |
| contratos | 0.9.0-SNAPSHOT | SUCCESS |
| cliente | 1.17.0-SNAPSHOT | SUCCESS |
| servidor | 1.9.0-SNAPSHOT | SUCCESS |

**Resultado final:** BUILD SUCCESS.

#### Integración continua

**Flujo:** Build con Maven.

**Ejecución:** #159.

**Commit verificado:** `76864b3`.

**Resultado:** SUCCESS.

[Evidencia de integración continua](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48394357868).

#### Observaciones

Los resultados detallados de cobertura corresponden
al cierre de Testing del servidor de CU18.

Ambos módulos superan los mínimos establecidos del
75 % de cobertura de líneas y del 65 % de ramas,
así como el objetivo adicional del 80 % de líneas.

Se ha implementado la gestión de roles y permisos
mediante servicios reales, reutilizando la autenticación
SSO y los mecanismos de sesiones existentes.

El catálogo contiene 26 permisos funcionales, de los
cuales cuatro están aplicados efectivamente en las
operaciones de CU18 y CU01.

Los otros 22 permisos permanecen pendientes de
aplicación transversal y no pueden editarse.

Tras incorporar los cambios de versionado mediante
la PR #153 se ha repetido la verificación local
con resultado BUILD SUCCESS.

La implementación se encuentra registrada en la
Issue #149 y en la PR #154, integrada en develop mediante 745cf9a.
La revisión independiente queda pendiente de acreditación.

#### Documentación y trazabilidad

- [Diseño del servidor CU18](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/76864b3/docs/diagramas/CU18-diseno-servidor.md).
- [Diagramas PlantUML](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/76864b3/docs/diagramas/CU18-diseno-servidor.puml).
- [Diseño de pruebas CU18](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/76864b3/docs/pruebas/CU18-casos-prueba.md).
- [Regresiones del cliente CU01](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/76864b3/docs/pruebas/CU18-casos-prueba-regresion-cliente-CU01.md).
- [Matrices Each-Use y Pairwise](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/76864b3/docs/pruebas/CU18-matrices).
- [Issue #149](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/149).
- [Pull Request #154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154).
### 5.42. Evidencias globales del 10/12/2026 — CU18 Cliente

Rama feature/CU18-cliente · [#156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156) · [Actions #161](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48430647537/job/148756026081). Fin de Maven en Madrid el 10/12/2026 00:30:20. Cabecera bf7ffb4, checkout temporal de la PR 3c8b34a. Versiones del reactor según el registro de CI, contratos 0.9.0-SNAPSHOT, cliente 1.17.0-SNAPSHOT, servidor 1.9.0-SNAPSHOT.

#### Surefire de la ejecución de integración continua

| Módulo | Ejecutadas | Fallos | Errores | Omitidas |
|---|---|---|---|---|
| Cliente | 1633 | 0 | 0 | 0 |
| Servidor | 2532 | 0 | 0 | 0 |

Total contabilizado en el job, **4165**. BUILD SUCCESS.

#### Alcance de las mediciones

La PR documenta 6918/7352 líneas y 2426/2939 ramas en cliente (94,10 % y 82,55 %), 2790/2871 y 1274/1415 en servidor (97,18 % y 90,04 %). El reactor ponderado alcanza 94,96 % y 84,98 %. El resumen de Testing registra 136/23568 líneas duplicadas (0,5771 %) mediante PMD CPD 3.26.0. Las 118 pruebas adicionales se desglosan en 105 en cliente y 13 en servidor. La base era 4047. El commit de pruebas es 4a1c031 y la cabecera sincronizada es bf7ffb4. Las métricas se citan como resultados documentados de la etapa.

#### Fuentes de contraste

- [docs/diagramas/CU18-diseno-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/diagramas/CU18-diseno-cliente.md)
- [docs/diagramas/CU18-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/diagramas/CU18-diseno-cliente.puml)
- [docs/diagramas/CU18-diseno-servidor.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/diagramas/CU18-diseno-servidor.md)
- [docs/diagramas/CU18-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/diagramas/CU18-diseno-servidor.puml)
- [docs/pruebas/CU18-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/pruebas/CU18-casos-prueba-cliente.md)
- [docs/pruebas/CU18-casos-prueba-regresion-cliente-CU01.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/pruebas/CU18-casos-prueba-regresion-cliente-CU01.md)
- [docs/pruebas/CU18-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/pruebas/CU18-casos-prueba.md)
- [docs/pruebas/CU18-guia-verificacion-manual.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/pruebas/CU18-guia-verificacion-manual.md)
- [docs/pruebas/CU18-matrices-cliente/Factores-y-matrices.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/pruebas/CU18-matrices-cliente/Factores-y-matrices.md)
- [docs/pruebas/CU18-matrices-cliente/Indice-trazabilidad.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/pruebas/CU18-matrices-cliente/Indice-trazabilidad.md)
- [docs/pruebas/CU18-matrices-cliente/Plan-JUnit-e-integracion.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/pruebas/CU18-matrices-cliente/Plan-JUnit-e-integracion.md)
- [docs/pruebas/CU18-matrices-cliente/Pruebas-manuales-y-evidencias.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/pruebas/CU18-matrices-cliente/Pruebas-manuales-y-evidencias.md)
- [docs/pruebas/CU18-matrices/Indice-de-trazabilidad.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/pruebas/CU18-matrices/Indice-de-trazabilidad.md)
- [docs/pruebas/CU18-matrices/Matrices-Each-Use-Pairwise.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/pruebas/CU18-matrices/Matrices-Each-Use-Pairwise.md)
- [docs/pruebas/CU18-resumen-testing-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/pruebas/CU18-resumen-testing-cliente.md)
- [docs/pruebas/evidencias/CU18-cliente/README.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b/docs/pruebas/evidencias/CU18-cliente/README.md)

#### Verificación documental de la ejecución local de cliente

El historial local sitúa HEAD en **bf7ffb42eed753b9ea4b4b75022aef0321ff0d1b** desde las 00:19:35 del 10/12/2026. Las sesiones JaCoCo abarcan de 00:20:22 a 00:22:55 (Madrid). Los XML de Surefire y los totales HTML y XML de JaCoCo corresponden a esta copia. El SHA se atribuye por el historial local, sin certificación del estado del árbol en aquel instante. La ejecución de Actions #161 utilizó la fusión temporal 3c8b34a.

| Módulo | Surefire | Líneas | Ramas |
|---|---:|---:|---:|
| Cliente | 1633/1633 | 6918/7352 (94,10 %) | 2426/2939 (82,55 %) |
| Servidor | 2532/2532 | 2790/2871 (97,18 %) | 1274/1415 (90,04 %) |

Total local **4165/4165**. La CI confirmó el mismo total. Ambas ejecuciones se registran por separado y no se suman.

**Surefire — cliente (1633/1633)**. Captura del resumen calculado el 13/12/2026 a partir de los XML originales archivados; no es una captura del informe HTML de Surefire.

![CU18 etapa cliente — Surefire cliente](evidencias/CU18/CU18-etapa-cliente-Surefire-cliente-resumen-XML.png)

**Surefire — servidor (2532/2532)**. Captura del resumen calculado a partir de los XML originales archivados.

![CU18 etapa cliente — Surefire servidor](evidencias/CU18/CU18-etapa-cliente-Surefire-servidor-resumen-XML.png)

**JaCoCo — cliente**. Captura del informe HTML histórico archivado, recuperada el 13/12/2026.

![CU18 etapa cliente — JaCoCo cliente](evidencias/CU18/CU18-etapa-cliente-JaCoCo-cliente.png)

**JaCoCo — servidor**. Captura del informe HTML histórico archivado, recuperada el 13/12/2026.

![CU18 etapa cliente — JaCoCo servidor](evidencias/CU18/CU18-etapa-cliente-JaCoCo-servidor.png)

### 5.43. Evidencias globales del 10/12/2026 — CU19 Servidor

**Rama del servidor:** `feature/CU19-servidor`.

**Commit final del servidor:** `23737a2`.

#### Surefire — Etapa del servidor (10/12/2026)

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 1633 | 1633 | 0 | 0 | 0 |
| Servidor | 2923 | 2923 | 0 | 0 | 0 |
| Contratos | 0 | 0 | 0 | 0 | 0 |
| **Total** | **4556** | **4556** | **0** | **0** | **0** |

- Pruebas previas del cliente y servidor: 4167.
- Nuevas ejecuciones asociadas al servidor CU19: 389.
- Total de pruebas ejecutadas y superadas: 4556.

**Evidencia de Surefire — Servidor:**

<img width="910" height="178" alt="surefireGlobalCU19" src="https://github.com/user-attachments/assets/07e4a6da-58b4-4f71-adea-2acd674d58d0" />

#### Cobertura global durante la etapa del servidor — 10/12/2026

| Módulo | Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---|---:|---:|---:|---|
| Cliente | Líneas | 6920/7353 | 94,11 % | 75 % | Sí |
| Cliente | Ramas | 2426/2940 | 82,52 % | 65 % | Sí |
| Servidor | Líneas | 3383/3475 | 97,35 % | 75 % | Sí |
| Servidor | Ramas | 1625/1791 | 90,73 % | 65 % | Sí |

**Evidencia de JaCoCo — Servidor:**

<img width="797" height="182" alt="CU19 Servidor" src="https://github.com/user-attachments/assets/3d897809-bdb1-4a9b-b761-7d24cfb202a6" />

### 5.44. Evidencias globales del 11/12/2026 — CU19 Cliente

**Rama del cliente:** `feature/CU19-cliente`.

**Commit de Testing del cliente:** `0e7d157`.

**Commit de documentación del cliente:** `661313b`.

**Commit final del cliente:** `37fed87`.

#### Surefire — Etapa del cliente (11/12/2026)

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 1801 | 1801 | 0 | 0 | 0 |
| Servidor | 2928 | 2928 | 0 | 0 | 0 |
| Contratos | 0 | 0 | 0 | 0 | 0 |
| **Total** | **4729** | **4729** | **0** | **0** | **0** |

**Evidencia de Surefire — Cliente:**

<img width="896" height="251" alt="ClienteSurefireCU19" src="https://github.com/user-attachments/assets/e9ecaffa-0fb8-4a84-8540-615563e155a6" />

**Evidencia de Surefire — Servidor:**

<img width="897" height="260" alt="ServidorSurefireCU19" src="https://github.com/user-attachments/assets/72cfcbf3-6205-4a99-af61-caebf2445281" />

#### Cobertura global del cliente — 11/12/2026

<img width="826" height="152" alt="Cliente CU19" src="https://github.com/user-attachments/assets/e96bda35-5a63-4dcc-b151-434690df8417" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 7149/7591 | 94,18 % | 75 % | Sí |
| Ramas | 2518/3038 | 82,88 % | 65 % | Sí |

#### Cobertura global del servidor — 11/12/2026

<img width="789" height="183" alt="image" src="https://github.com/user-attachments/assets/c0fc8261-b341-468b-8d85-03af6077f604" />

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 3384/3475 | 97,38 % | 75 % | Sí |
| Ramas | 1626/1791 | 90,79 % | 65 % | Sí |

#### Cobertura global conjunta

| Indicador | Elementos cubiertos | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|---|
| Líneas | 10533/11066 | 95,18 % | > 80 % | Sí |
| Ramas | 4144/4829 | 85,81 % | 65 % | Sí |

La cobertura conjunta se calcula mediante la suma de los contadores de cliente y servidor, no mediante la media aritmética de los porcentajes.

Los resultados se han contrastado con los informes XML de Surefire y JaCoCo.

Ambos módulos superan los mínimos establecidos y el objetivo adicional de cobertura de líneas superior al 80 %.

#### Resultado de Maven

| Módulo | Versión final | Resultado |
|---|---|---|
| radiodiagnostico | 0.6.0-SNAPSHOT | SUCCESS |
| contratos | 0.10.0-SNAPSHOT | SUCCESS |
| cliente | 1.18.0-SNAPSHOT | SUCCESS |
| servidor | 1.10.0-SNAPSHOT | SUCCESS |

**Resultado final:** BUILD SUCCESS.

La verificación posterior al versionado del cliente reprodujo las 4729 pruebas superadas y los mismos contadores de cobertura JaCoCo.

### 5.45. Resultados conjuntos del 10/12/2026 y 11/12/2026 — CU19

**Fase:** Construcción.

**Iteración:** 6.

**Release objetivo:** v0.6.0.

**Versión final del cliente:** 1.18.0-SNAPSHOT.

**Versión final del servidor:** 1.10.0-SNAPSHOT.

**Versión de contratos:** 0.10.0-SNAPSHOT.

**Versión del padre:** 0.6.0-SNAPSHOT.

**Comando:** `mvn -B "-Djava.awt.headless=true" clean verify`.

**Resultado:** BUILD SUCCESS.

**Java:** 21.0.4 (Eclipse Adoptium).

**Maven:** 3.9.16.

#### Resumen de ejecución

- Casos automatizados diseñados para el servidor: 79.
- Nuevas ejecuciones asociadas al servidor CU19: 389.
- Casos automatizados diseñados para el cliente: 33.
- Nuevas ejecuciones del módulo cliente: 168.
- Nuevas ejecuciones de integración cliente-servidor: 5.
- Total de nuevas ejecuciones de la etapa cliente: 173.
- Total de casos automatizados diseñados para CU19: 112.
- Total de ejecuciones automatizadas asociadas a CU19: 562.
- Total de pruebas globales ejecutadas y superadas: 4729.
- Fallos, errores y omitidas: 0.
- Recorridos de demostración gráfica: 5/5 superados.
- Módulo contratos: sin ejecución Surefire ni informe JaCoCo propio.

Los recorridos manuales se contabilizan de forma independiente de las invocaciones JUnit.

#### Análisis de duplicación de código

Se ha realizado un análisis local mediante Maven PMD Plugin 3.26.0, con un umbral de 100 tokens.

**Comando utilizado:**

    mvn -B org.apache.maven.plugins:maven-pmd-plugin:3.26.0:cpd

**Medición correspondiente a la etapa del servidor:**

| Módulo | Líneas contabilizadas | Líneas duplicadas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---:|---|
| Contratos | 1392 | 0 | 0,00 % | < 3 % | Sí |
| Cliente | 14446 | 136 | 0,941 % | < 3 % | Sí |
| Servidor | 9154 | 0 | 0,00 % | < 3 % | Sí |
| **Global ponderado** | **24992** | **136** | **0,544 %** | **< 3 %** | **Sí** |

**Medición correspondiente a la etapa del cliente:**

| Módulo | Líneas contabilizadas | Líneas duplicadas | Duplicación | Objetivo | Cumplimiento |
|---|---:|---:|---:|---:|---|
| Contratos | 1392 | 0 | 0,00 % | < 3 % | Sí |
| Cliente | 14946 | 176 | 1,178 % | < 3 % | Sí |
| Servidor | 9154 | 0 | 0,00 % | < 3 % | Sí |
| **Global ponderado** | **25492** | **176** | **0,690 %** | **< 3 %** | **Sí** |

Los porcentajes se han calculado mediante la unión de los intervalos de líneas físicas duplicadas del código Java de producción, incluyendo líneas vacías y comentarios en el denominador. Se excluyen las pruebas y el código generado.

Durante la etapa del servidor se conservaron los tres bloques de duplicación preexistentes.

Durante la etapa del cliente se identificaron dos bloques preexistentes sin cambios, un bloque preexistente ampliado y un nuevo bloque de duplicación en las declaraciones de AplicacionCliente y ControladorAutenticacion.

La duplicación permanece por debajo del objetivo del 3 %. La refactorización de estos bloques queda fuera del alcance de CU19.

Se conserva la medición realizada antes del versionado, dado que el incremento de versión no modificó código Java.

Esta medición local no constituye una comprobación mediante SonarQube.

#### Integración continua

- [Build con Maven #163 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48627687055), correspondiente al servidor CU19 y al PR #158.
- [Build con Maven #165 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48679209820), correspondiente al cliente CU19 y al PR #160.

El servidor se integró en develop el 10/12/2026 y el cliente el 11/12/2026.

Ambas Pull Requests fueron fusionadas por adrianarodriguez22, integrante distinta de la responsable del desarrollo.

#### Observaciones

Las pruebas de integración utilizan los componentes reales del cliente y del servidor mediante contratos Java compartidos, conforme a D-0012 y D-0013.

Se han comprobado la autorización del administrador, el registro de operaciones críticas, la conservación de la identidad del actor, la generación de eventos de auditoría, la ausencia de información clínica sensible en los eventos, la consistencia de las instantáneas y el tratamiento de fallos de registro.

El cliente permite consultar y actualizar el registro de auditoría mediante una interfaz Swing de solo lectura, con operaciones asíncronas y control de respuestas obsoletas.

La integración se realiza dentro de una misma JVM, con repositorios en memoria y dependencias externas controladas.

La auditoría se limita a las operaciones instrumentadas en la composición actual. La integración transversal de los restantes casos de uso se encuentra pendiente en #106.

El diseño, la trazabilidad y los resultados detallados se encuentran registrados en:

- [CU19-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/23737a2/docs/pruebas/CU19-casos-prueba.md).
- [CU19-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/37fed87/docs/pruebas/CU19-casos-prueba-cliente.md).

Los resultados de cobertura y duplicación corresponden a las respectivas ramas de trabajo en el momento de su verificación local.

### 5.46. Evidencias globales del 13/12/2026 — CU16 Servidor

Rama feature/CU16-servidor · [#165](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/165) · [Actions #171](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49154648225/job/151209237566). Fin de Maven en Madrid el 13/12/2026 20:43:06. Cabecera 6e9dc0c, checkout temporal de la PR 768fab0. Versiones del reactor según el registro de CI, contratos 0.11.0-SNAPSHOT, cliente 1.18.1-SNAPSHOT, servidor 1.11.0-SNAPSHOT.

#### Surefire de la ejecución de integración continua

| Módulo | Ejecutadas | Fallos | Errores | Omitidas |
|---|---|---|---|---|
| Cliente | 1801 | 0 | 0 | 0 |
| Servidor | 2963 | 0 | 0 | 0 |

Total contabilizado en el job, **4764**. BUILD SUCCESS.

#### Alcance de las mediciones

Tras reforzar CP-16 se cuentan en CI 17 invocaciones del servicio, 2 de integración, 14 de seguridad y 2 de coherencia. El catálogo conserva otra ejecución de 1801 + 2962 con 34 específicas y una selección posterior de 52 que incluye 31 regresiones de CU18. La cobertura del catálogo agrega sesiones, por lo que no se atribuye al job final. La interfaz completa permanece pendiente según #165.

#### Fuentes de contraste

- [docs/diagramas/CU16-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU16-diseno-servidor.puml)
- [docs/pruebas/CU16-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU16-casos-prueba.md)

### 5.47. Verificación global de develop — 14/12/2026, CU11 y CU21

El servidor de CU21 se integró mediante [PR #175](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/175), antes de la ejecución de integración continua del commit `042cf25`. El corte anterior de la Wiki (`a4301d4`) no incluía esa integración. La diferencia entre los totales de ambos cortes no se atribuye íntegramente a CU21 sin comparar cada clase de prueba.

La última ejecución de `develop` consultada es [Actions #189, job 151670522248](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49294590144/job/151670522248), sobre `9a78501`, con resultado `success`. El job con desglose Surefire disponible es [Actions #182, job 151627005835](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49282016010/job/151627005835), sobre `042cf25`, también satisfactorio.

Se repitió localmente `mvn "-Djava.awt.headless=true" clean verify` con Java 21.0.12.1 y Maven 3.9.16 sobre el código de `develop` disponible en `2b4a944`. Resultado: `BUILD SUCCESS`. Los commits posteriores hasta `9a78501` incorporan documentación, no cambios de código de producción.

| Módulo | Versión del POM | Ejecutadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| contratos | 0.12.0-SNAPSHOT | Sin suite Surefire propia | — | — | — |
| cliente | 1.19.2-SNAPSHOT | 1884 | 0 | 0 | 0 |
| servidor | 1.12.0-SNAPSHOT | 3047 | 0 | 0 | 0 |
| **Total** | Padre 0.6.0-SNAPSHOT | **4931** | **0** | **0** | **0** |

La ejecución local generó los informes Surefire y JaCoCo en `cliente/target/` y `servidor/target/`. Contratos no genera un CSV JaCoCo independiente. Las comprobaciones `jacoco:check` de cliente y servidor finalizaron correctamente.

| Ámbito JaCoCo | Instrucciones | Líneas | Ramas | Métodos |
|---|---:|---:|---:|---:|
| Cliente — módulo | 95,28 % (37034/38869) | 94,36 % (7867/8337) | 83,04 % (2697/3248) | 96,38 % (1653/1715) |
| Servidor — módulo | 97,52 % (18696/19172) | 97,43 % (3823/3924) | 90,50 % (1800/1989) | 98,39 % (1039/1056) |
| **Ponderado cliente + servidor** | **96,02 % (55730/58041)** | **95,34 % (11690/12261)** | **85,87 % (4497/5237)** | **97,15 % (2692/2771)** |

La ponderación incluye únicamente cliente y servidor, que disponen de informes JaCoCo.

PMD CPD 3.26.0 / PMD 7.7.0 se ejecutó localmente con `-DminimumTokens=100 -DincludeTests=false`. Se cuentan líneas físicas duplicadas únicas por fichero y líneas físicas analizadas; las pruebas se excluyen.

| Módulo | Bloques CPD | Líneas duplicadas / físicas analizadas | Duplicación |
|---|---:|---:|---:|
| contratos | 0 | 0/1596 | 0,0000 % |
| cliente | 12 | 330/16346 | 2,0188 % |
| servidor | 1 | 88/10366 | 0,8489 % |
| **Ponderado** | **13** | **418/28308** | **1,4766 %** |

El resultado ponderado queda por debajo del objetivo del 3 %. CPD es una medición local; no se ha localizado una ejecución CPD asociada a GitHub Actions. No se infiere que el porcentaje global corresponda exclusivamente a CU11.

### Evidencias estructuradas de CU03, CU11 y CU17

Las evidencias actuales están organizadas en tres carpetas permanentes dentro de `docs/pruebas/evidencias/`.

Cada carpeta contiene informes de Surefire, JaCoCo y, cuando procede, PMD CPD. Las capturas PNG disponibles se identifican con su alcance; los totales globales de módulo no se atribuyen a un caso de uso individual.

#### CU03 — Consultar el historial de pruebas realizadas

- [Surefire — servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU03/surefire-servidor.html)
- [Surefire — cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU03/surefire-cliente.html)
- [JaCoCo — servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU03/jacoco-servidor.csv)
- [JaCoCo — cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU03/jacoco-cliente.csv)
- [Fichero de resumen](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU03/README.md)

Surefire acredita 29 ejecuciones específicas: 0 fallos, 0 errores y 0 omitidas.

Las clases principales alcanzan:

- `GestionHistorialPruebasPacienteService`: 19/19 líneas y 8/8 ramas.
- `HistorialPruebasPacienteAdaptador`: 33/33 líneas y 8/8 ramas.
- `VistaHistorialPruebasPaciente`: 136/136 líneas y 28/36 ramas.
- `ControladorHistorialPruebasPaciente`: 73/78 líneas y 22/30 ramas.

Las capturas JaCoCo específicas corresponden a `GestionHistorialPruebasPacienteService`, `HistorialPruebasPacienteAdaptador`, `ControladorHistorialPruebasPaciente` y `VistaHistorialPruebasPaciente`. Las capturas Surefire muestran los totales globales de cliente y servidor, no las 29 ejecuciones específicas de CU03. Las capturas históricas QA01–QA03 se conservan sin duplicarlas. Véanse el [inventario de evidencias](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU03/README.md) y sus [capturas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/pruebas/evidencias/CU03).

#### CU11 — Estadísticas de uso y tiempos de espera

- [Surefire — servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU11/surefire-servidor.html)
- [Surefire — cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU11/surefire-cliente.html)
- [JaCoCo — servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU11/jacoco-servidor.csv)
- [JaCoCo — cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU11/jacoco-cliente.csv)
- [CPD — servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU11/cpd-servidor.html)
- [CPD — cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU11/cpd-cliente.html)
- [Fichero de resumen](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU11/README.md)

Surefire acredita 39 ejecuciones específicas: 39 superadas, 0 fallos, 0 errores y 0 omitidas. Este resultado es distinto de los totales globales de módulo publicados en el apartado anterior.

Las clases principales alcanzan:

- `ServicioEstadisticasMedico`: 204/208 líneas y 122/138 ramas.
- `GestionEstadisticasMedicoAdaptador`: 21/21 líneas y 8/10 ramas.
- `VistaEstadisticasMedico`: 227/227 líneas y 36/42 ramas.
- `ControladorEstadisticasMedico`: 134/139 líneas y 55/60 ramas.

Los informes CPD enlazados corresponden a mediciones de módulo y no a una medición exclusiva de CU11.

Las capturas actuales bajo `docs/pruebas/evidencias/CU11/` muestran clases de `EstadisticasGlobales` y `ListasEspera`; no acreditan cobertura de las estadísticas individuales por médico. Las 39 ejecuciones específicas de CU11 son un resultado distinto de los totales globales. Las capturas JaCoCo de las clases de CU11 y las capturas Surefire correspondientes siguen pendientes de incorporación. No atribuir el total del módulo ni las capturas de otros componentes a CU11. Véase el [inventario de evidencias](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU11/README.md).

##### Casos propuestos pendientes de vincular

Las siguientes entradas forman una tabla de diseño propuesta. No se presentan como casos JUnit ejecutados ni como resultados Surefire hasta que exista una vinculación explícita de cada identificador con una clase y una invocación comprobable.

| Identificador | Tipo | Diseño propuesto | Estado |
|---|---|---|---|
| CP-EE-01 | Equivalencia | Consulta válida para el médico autenticado con filtros vacíos. | Diseño propuesto pendiente de vincular a JUnit/Surefire |
| CP-EE-02 | Equivalencia | Consulta válida con fechas, modalidad y prioridad. | Diseño propuesto pendiente de vincular a JUnit/Surefire |
| CP-EE-03 | Equivalencia | Consulta de otro médico rechazada por el adaptador. | Diseño propuesto pendiente de vincular a JUnit/Surefire |
| CP-EE-04 | Equivalencia | Sesión inexistente o con rol distinto de médico rechazada. | Diseño propuesto pendiente de vincular a JUnit/Surefire |
| CP-EE-05 | Equivalencia | Identidad profesional no resoluble o identificador de filtro ajeno rechazado. | Diseño propuesto pendiente de vincular a JUnit/Surefire |
| CP-ERR-01 | Error | Fecha desde posterior a fecha hasta o formato inválido. | Diseño propuesto pendiente de vincular a JUnit/Surefire |
| CP-ERR-02 | Error | Respuesta nula, cancelación o fallo del servicio/worker. | Diseño propuesto pendiente de vincular a JUnit/Surefire |
| CP-ERR-03 | Error | Cambio o revocación de sesión durante una consulta asíncrona. | Diseño propuesto pendiente de vincular a JUnit/Surefire |

#### CU17 — Configurar parámetros del sistema

- [Surefire — servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU17/surefire-servidor.html)
- [Surefire — cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU17/surefire-cliente.html)
- [JaCoCo — servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU17/jacoco-servidor.csv)
- [JaCoCo — cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU17/jacoco-cliente.csv)
- [CPD — servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU17/cpd-servidor.html)
- [CPD — cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU17/cpd-cliente.html)
- [Fichero de resumen](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU17/README.md)

Surefire acredita 47 ejecuciones específicas listadas: 0 fallos, 0 errores y 0 omitidas.

Las clases principales alcanzan:

- `GestionParametrosSistemaImpl`: 27/28 líneas y 22/24 ramas.
- `GestionParametrosSistemaAdaptador`: 15/15 líneas y 0/0 ramas.
- `ParametroSistema`: 32/32 líneas y 20/20 ramas.
- `RepositorioParametrosSistema`: 17/17 líneas y 10/10 ramas.
- `VistaConfiguracionParametros`: 164/164 líneas y 22/24 ramas.
- `ControladorConfiguracionParametros`: 93/96 líneas y 37/48 ramas.

El fichero vacío `GestionParametrosSistemaMockTest.java` fue eliminado.

Los informes PMD CPD enlazados corresponden a mediciones de módulo, no a una medición exclusiva de CU17.

Las capturas JaCoCo disponibles son específicas de las clases de CU17; las capturas Surefire son resúmenes globales de los módulos cliente y servidor, no pruebas exclusivas de CU17. Los informes CPD enlazados también son de módulo. Véase el [inventario de evidencias](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU17/README.md) y las [capturas disponibles](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/pruebas/evidencias/CU17).

#### Criterio documental

Mientras no se incorporen las capturas PNG manuales, el estado se declara mediante los enlaces a Surefire, JaCoCo y CPD. Las demostraciones Swing quedan identificadas como pendientes de confirmación visual y no se presentan como ejecutadas.

### 5.48. Evidencias globales del 14/12/2026 — CU21 Cliente

**Rama:** `feature/CU21-cliente`.

**Fase:** Construcción.

**Iteración:** 7.

**Release objetivo:** v0.7.0.

**Versión del cliente durante la verificación:** 1.19.2-SNAPSHOT.

**Versión del cliente entregada:** 1.20.0-SNAPSHOT.

**Versión del servidor:** 1.12.0-SNAPSHOT.

**Comando:** `mvn clean verify`.

**Resultado:** BUILD SUCCESS.

#### Resumen de las nuevas pruebas

| Tipo de prueba | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Vista del cliente | 24 | 24 | 0 | 0 | 0 |
| Controlador del cliente | 22 | 22 | 0 | 0 | 0 |
| Navegación | 12 | 12 | 0 | 0 | 0 |
| Composición del cliente | 10 | 10 | 0 | 0 | 0 |
| Integración cliente-servidor | 8 | 8 | 0 | 0 | 0 |
| **Total** | **76** | **76** | **0** | **0** | **0** |

Las ocho pruebas de integración cliente-servidor se ejecutan dentro del módulo servidor.

#### Cobertura global del cliente

| Indicador | Cobertura | Objetivo | Cumplimiento |
|---|---:|---:|---:|
| Instrucciones | 95,33 % | — | — |
| Líneas | 94,43 % | 75 % | Sí |
| Ramas | 83,04 % | 65 % | Sí |
| Líneas (objetivo adicional) | 94,43 % | > 80 % | Sí |

#### Cobertura específica del cliente

| Clase | Cobertura de líneas |
|---|---:|
| VistaEstadisticasGlobales | 100 % |
| ControladorEstadisticasGlobales | 98,39 % |
| NavegadorAplicacion | 96,28 % |
| AplicacionCliente | 83,76 % |

Las clases específicas del CU21 superan el objetivo adicional del 80 % de cobertura de líneas. Las clases compartidas de navegación y composición también superan dicho objetivo.

#### Resultado de Maven

| Módulo | Versión durante la verificación | Resultado |
|---|---|---|
| radiodiagnostico | 0.6.0-SNAPSHOT | SUCCESS |
| contratos | 0.12.0-SNAPSHOT | SUCCESS |
| cliente | 1.19.2-SNAPSHOT | SUCCESS |
| servidor | 1.12.0-SNAPSHOT | SUCCESS |

**Resultado final:** BUILD SUCCESS.

#### Observaciones

Las pruebas verifican la presentación de estadísticas globales, el control de acceso, la gestión de errores, la actualización de datos, la navegación y la vinculación de la fachada a la sesión autenticada.

Las pruebas de integración utilizan los servicios reales del servidor y simulan el proveedor externo de autenticación SSO.

La verificación gráfica se ha realizado mediante tres escenarios: datos poblados, ausencia total de datos y ausencia parcial de datos.

La duplicación específica de esta nueva versión deberá contrastarse mediante la herramienta de medición correspondiente.

## 6. Resumen de cobertura por caso de uso

Los resultados se actualizarán conforme avance la
implementación y refactorización de los casos de uso.

La cobertura corresponde a las clases identificadas
como responsables de cada caso de uso.

| CU | Líneas servidor | Ramas servidor | Pruebas servidor | Líneas cliente | Ramas cliente | Pruebas cliente | Estado |
|---|---:|---:|---:|---:|---:|---:|---|
| CU00 | 100 % | 100 % | 28/28 | 88,78 % | 97,50 % | 53/53 | Servidor y cliente integrados (#62 y #75) en v0.1.0. Integración simulada 6/6. Cobertura cliente de la ejecución de 491. Cierre de 561 en 7.1. |
| CU01 | 100 % (servicio y adaptador) | 100 % (servicio y adaptador) | 103/103 | 90,48 % | 81,06 % | 59/59 | Servidor y cliente integrados mediante PR #94 y #96; 4 pruebas adicionales de integración cliente-servidor; 166 nuevas ejecuciones específicas entre ambas etapas; 1529 pruebas globales superadas; publicado en v0.2.0; comprobaciones manuales pendientes de acreditación. Véase apartado 7.2. |
| CU02 | — | — | — | — | — | — | Servidor y cliente implementados, integrados en develop y publicados en v0.5.0 (Iteración 5); desglose en 7.3 |
| CU03 | — | — | — | — | — | — | Servidor y cliente integrados (#124 y #125). Desglose en 7.4 |
| CU04 | 100 % | 98,61 % | 208/208 | 95,29 % | 84,16 % | 190/190 | Servidor (#147) y cliente (#148) integrados en develop y publicados en v0.5.0; 398 pruebas específicas y 10 pruebas manuales superadas |
| CU05 | 100 % (servicio) | 97,50 % (servicio) | 177/177 | Modelo 95,00 %; vista 98,01 %; controlador 95,43 % | Modelo 85,71 %; vista 86,11 %; controlador 89,06 % | 164/164 | Servidor (#142) y cliente (#144) integrados en develop y publicados en v0.5.0; 13 ejecuciones adicionales en servidor durante la etapa cliente; MAN01–MAN09 superados; CI satisfactoria |
| CU06 | 90,24 % (servicio) | 88,89 % (servicio) | 52/52 | 97,86 % | 95,24 % | 65/65 | Servidor y cliente integrados en develop; integración simulada 13/13; verificación global superada el 03/12/2026 |
| CU07 | 96,55 % | 93,85 % | 106/106 | 95,58 % | 89,19 % | 110/110 | Servidor y cliente integrados en develop (#101 y #103); integración cliente-servidor 7/7; 223 ejecuciones específicas superadas; 1866 pruebas globales superadas; MAN-01 superado; CI satisfactoria |
| CU08 | 100 % (servicio y adaptador) | 100 % (servicio y adaptador) | 86/86 | 97,86 % | 82,26 % | 184/184 | Servidor y cliente integrados en develop mediante PR #120 y #121; integración continua superada; integración cliente-servidor 17/17; 287 pruebas específicas en total; 2611 pruebas globales superadas; MAN01 a MAN08 superados; revisión independiente formal pendiente de confirmación |
| CU09 | 92,20 % | 82,06 % | 114/114 | 89,82 % | 73,84 % | 77/77 | Servidor y cliente integrados mediante PR #113 y #115; integración cliente-servidor 3/3; 194 ejecuciones nuevas entre ambas etapas; 2324 pruebas globales superadas; CI satisfactoria; publicado en v0.4.0; verificación manual parcialmente acreditada. Véase apartado 7.10. |
| CU10 | 97,78 % | 94,23 % | 141/141 | 95,26 % | 85,63 % | 118/118 | Servidor integrado (#108); cliente integrado (#110), 5 pruebas adicionales de integración en servidor, 264 nuevas ejecuciones entre ambas etapas; MAN-01 a MAN-05 superados; CI satisfactoria |
| CU11 | 98,27 % | 87,84 % | 16/16 | 98,67 % | 89,22 % | 23/23 | 39/39 ejecuciones específicas superadas; servidor y cliente integrados. Cobertura manual y matrices Each-Use/Pairwise sin acreditar. Véase 7.21. || CU12 | 100 % | 100 % | 248/248 | 98,37 % | 95,10 % | 123/123 | Servidor integrado; cliente integrado mediante #81; integración simulada 38/38; verificación global superada el 03/12/2026 |
| CU13 | 96,72 % | 91,00 % | 102/102 | 96,39 % | 85,47 % | 49/49 | Servidor integrado (#91); cliente integrado (#93); 23 pruebas adicionales en servidor durante la etapa cliente (incluidas 5 de integración); 174 nuevas pruebas en total; comprobaciones manuales pendientes |
| CU14 | 100 % | 98,53 % | 114/114 | 94,89 % | 84,91 % | 119/119 | Servidor integrado; cliente integrado mediante #89; integración simulada 21/21; verificación global superada el 04/12/2026 |
| CU15 | 100 % | 93,75 % | 38/38 | 97,94 % | 89,58 % | 70/70 | Servidor y cliente integrados en develop (#97 y #100); integración cliente-servidor 6/6; 114 ejecuciones específicas superadas; 1643 pruebas globales superadas el 05/12/2026; 11/11 comprobaciones gráficas superadas; CI no acreditada |
| CU16 | — | — | — | — | — | — | Servidor integrado (#165). Cliente sin resultados acreditados. Véase 7.16 |
| CU17 | 98,70 % | 96,30 % | 29/29 | 98,85 % | 81,94 % | 16/16 | Servidor integrado; cliente integrado mediante #86; integración simulada 2/2 |
| CU18 | 96,90 % (15 nuevas fuentes) | 85,34 % (15 nuevas fuentes) | 481/481 | 92,15 % | 83,48 % | 118/118 (incluidas 13 de integración) | Servidor y cliente implementados, verificados e integrados en develop mediante PR #154 y #156; 43 pruebas adicionales de regresión del cliente CU01; 4165 pruebas globales superadas; Each-Use y Pairwise al 100 %; CI satisfactoria; 12/12 pruebas manuales registradas como superadas |
| CU19 | 99,33 % (clases nuevas del servidor) | 98,96 % (clases nuevas del servidor) | 389/389 | 93,82 % (MVC nuevo) | 87,50 % (MVC nuevo) | 168/168 | Servidor y cliente integrados en develop mediante PR #158 y #160; integración cliente-servidor 5/5; 562 ejecuciones automatizadas específicas superadas; 4729 pruebas globales superadas; MAN-01 a MAN-05 superados; CI satisfactoria. Véase apartado 7.19. |
| CU20 | 100 % | 100 % | 51/51 | 93,24 % | 75,97 % | 41/41 | Servidor y cliente integrados en develop; integración simulada 5/5; verificación global superada el 03/12/2026; PR #88 fusionado |
| CU21 | 98,21 % (servicio); 100 % (adaptador) | 80 % (servicio) | 52/52 | Vista 100 %; controlador 98,39 % | — | 68/68 | Servidor integrado mediante PR #175; cliente implementado y verificado; integración cliente-servidor 8/8; 128 ejecuciones específicas superadas entre ambas etapas; tres escenarios gráficos verificados. Véase apartado 7.22. |

La cobertura global de cada módulo se obtiene
directamente de JaCoCo y no mediante la media
de las coberturas individuales de los casos de uso.

## 7. Informes individuales por caso de uso

### 7.1. CU00 — Autenticación SSO

#### Datos generales

| Campo | Valor |
|---|---|
| Fecha | 01/12/2026 |
| Módulo | Servidor |
| Versión durante las pruebas | 1.0.0-SNAPSHOT |
| Tipo de actuación | Refactorización |
| Rama | `bugfix/CU00-refactor-servicio` |
| Decisión arquitectónica | D-0012 |
| Clase bajo prueba | `AutenticacionSSOService` |
| Clase de pruebas | `AutenticacionSSOServiceTest` |
| Dependencia externa simulada | `ProveedorSSOMock` |

#### Objetivo

Verificar el funcionamiento del servicio real
de autenticación SSO, comprobando la validación
de las entradas y la delegación de la autenticación
al proveedor externo.

#### Servidor

##### Diseño de pruebas

El diseño y la trazabilidad se encuentran en:

    docs/pruebas/CU00-casos-prueba.md

Se han utilizado las siguientes técnicas:

- Clases de equivalencia.
- Each-use.
- Pairwise.
- Conjetura de errores.
- Cobertura de líneas y ramas.

Se han cubierto los casos CP-01 a CP-29 mediante
28 ejecuciones de pruebas.

##### Resultados de Surefire

| Indicador | Resultado |
|---|---:|
| Pruebas ejecutadas | 28 |
| Pruebas superadas | 28 |
| Fallos | 0 |
| Errores | 0 |
| Pruebas omitidas | 0 |
| Tiempo de ejecución | 0,183 s |

**Evidencia de Surefire:**

<img width="1100" height="146" alt="CU00-Surefire" src="https://github.com/user-attachments/assets/5d6e0e8f-ed53-49c2-8a49-b71effb6ea3b" />

##### Resultados de JaCoCo

| Indicador | Elementos cubiertos | Cobertura |
|---|---:|---:|
| Instrucciones | 30/30 | 100 % |
| Líneas | 6/6 | 100 % |
| Ramas | 8/8 | 100 % |
| Métodos | 2/2 | 100 % |

**Evidencia de JaCoCo:**

<img width="1341" height="250" alt="C00-JaCoCo-servicio" src="https://github.com/user-attachments/assets/ec7fb515-f340-4ac0-8548-147264ec432e" />

##### Cumplimiento de los criterios de calidad

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---:|---:|---|
| Pruebas superadas | 100 % | 100 % | Sí |
| Cobertura de líneas | 75 % | 100 % | Sí |
| Cobertura de ramas | 65 % | 100 % | Sí |

##### Observaciones

- Se ha sustituido el Mock del caso de uso por
  un servicio real.
- Se ha incorporado la inyección de dependencias.
- El Mock simula únicamente el proveedor externo.
- Se conservan los escenarios de prueba anteriores.
- Se han aplicado las técnicas each-use y pairwise.
- La documentación del diseño de pruebas se completó
  después de la implementación inicial de los tests.
- Se ha revisado la trazabilidad entre los casos
  documentados y las pruebas implementadas.
- No se ha comprobado la conexión con el SSO
  hospitalario real.
- La cobertura global del servidor todavía requiere
  mejoras.

##### Estado

Pruebas unitarias del servicio superadas.

Servidor integrado en develop mediante #62 (476cb7a). No consta aprobación formal independiente.

La parte cliente y la integración efectiva con el
SSO hospitalario quedan fuera del alcance de esta
verificación.


##### Actualización del estado del servidor — 02/12/2026

El servicio refactorizado de CU00 ya se ha integrado en develop.
En la ejecución del apartado 5.7 se han superado nuevamente
las 28 pruebas de AutenticacionSSOServiceTest, sin fallos,
errores ni omisiones (0,094 s). Se conserva el informe del
01/12/2026 como evidencia histórica de la refactorización.

#### Cliente — 02/12/2026

##### Datos generales

| Campo | Valor |
|---|---|
| Fecha | 02/12/2026 |
| Módulo | Cliente |
| Versión durante las pruebas | 1.0.0-SNAPSHOT |
| Release objetivo | v0.1.0 |
| Fase | Elaboración |
| Iteración | 1 |
| Tipo de actuación | Implementación de nueva funcionalidad |
| Rama | `feature/CU00-cliente` |
| Decisiones arquitectónicas | D-0012 y D-0013 |
| Clases bajo prueba | `AplicacionCliente`, `ControladorAutenticacion`, `SesionUsuario`, `NavegadorAplicacion` y `VistaInicioSesion` |
| Issue | [#64](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/64) |
| Commit de referencia | `2775bd0` |
| Pull Request | #75 · aprobada por Ana-NH e integrada en develop |

##### Objetivo

Verificar el funcionamiento del cliente de autenticación SSO,
la validación de entradas, la delegación al servicio del servidor,
el tratamiento de errores, la sesión y la navegación según el rol.

##### Diseño de pruebas

El diseño y la trazabilidad se encuentran en:

    docs/pruebas/CU00-casos-prueba-cliente.md

Se han utilizado las siguientes técnicas:

- Clases de equivalencia.
- Each-use.
- Pairwise.
- Conjetura de errores y tratamiento de excepciones.
- Pruebas de asincronía y navegación.
- Pruebas de regresión.
- Cobertura de líneas y ramas.

El criterio Each-use se cubre mediante CPC01, CPC06, CPC11
y CPC16. El criterio Pairwise se cubre mediante las 16
combinaciones de DNI y contraseña de CPC01 a CPC16.

Se han documentado 46 casos de prueba unitarios y de
componentes, materializados en 53 ejecuciones JUnit.
CPC46 corresponde a la regresión del defecto #74.

##### Trazabilidad de las pruebas

| Casos de prueba | Componente | Clase de pruebas |
|---|---|---|
| CPC01–CPC29 y CPC46 | Validación, autenticación, sesión, navegación y asincronía | ControladorAutenticacionTest |
| CPC30–CPC31 | Modelo de sesión | SesionUsuarioTest |
| CPC32–CPC38 | Navegación | NavegadorAplicacionTest |
| CPC39–CPC44 | Formulario de inicio de sesión | VistaInicioSesionTest |
| CPC45 | Configuración de la aplicación | AplicacionClienteTest |
| CPI01–CPI06 | Integración cliente-servidor | AutenticacionCu00IntegracionTest |

##### Resultados de Surefire

| Clase de pruebas | Ejecutadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| AplicacionClienteTest | 1 | 0 | 0 | 0 |
| ControladorAutenticacionTest | 34 | 0 | 0 | 0 |
| SesionUsuarioTest | 5 | 0 | 0 | 0 |
| NavegadorAplicacionTest | 7 | 0 | 0 | 0 |
| VistaInicioSesionTest | 6 | 0 | 0 | 0 |
| **Total cliente CU00** | **53** | **0** | **0** | **0** |

Pruebas superadas: 53/53.

Las evidencias de Surefire se encuentran en el apartado 5.7.

##### Resultados de JaCoCo

| Indicador | Elementos cubiertos | Cobertura |
|---|---:|---:|
| Líneas | 174/196 | 88,78 % |
| Ramas | 39/40 | 97,50 % |

La cobertura corresponde al módulo cliente, cuya única
funcionalidad implementada en esta rama es CU00.
Las evidencias de JaCoCo se encuentran en el apartado 5.7.

##### Pruebas de integración cliente-servidor

Las pruebas se encuentran en `AutenticacionCu00IntegracionTest`,
dentro de `servidor/src/test/java/es/uclm/esi/iso2/integracion/cu00/`.

| Caso | Descripción | Resultado |
|---|---|---|
| CPI01 | Autenticación como paciente | Superado |
| CPI02 | Autenticación como médico | Superado |
| CPI03 | Autenticación como administrativo | Superado |
| CPI04 | Autenticación como administrador | Superado |
| CPI05 | Rechazo de credenciales incorrectas | Superado |
| CPI06 | Validación local sin invocar el servicio del servidor | Superado |

- Pruebas ejecutadas y superadas: 6/6.
- Fallos, errores y omitidas: 0.
- Tiempo de ejecución: 0,489 s.

Se utilizan la vista, el controlador y el navegador reales,
junto con AutenticacionSSOService. ProveedorSSOMock simula
únicamente el proveedor externo de autenticación SSO.

La composición se realiza en una misma JVM mediante interfaces
Java compartidas y una dependencia Maven de alcance `test`
desde servidor hacia cliente, conforme a D-004 y D-0013.

Las seis pruebas están incluidas en las 438 ejecuciones del
servidor registradas en el apartado 5.7.

##### Cumplimiento de los criterios de calidad del cliente

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---|---|---|
| Pruebas superadas | 100 % | 100 % (53/53) | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Pruebas omitidas | 0 | 0 | Sí |
| Cobertura de líneas | 75 % | 88,78 % | Sí |
| Cobertura de ramas | 65 % | 97,50 % | Sí |
| Objetivo de cobertura de líneas | > 80 % | 88,78 % | Sí |
| Duplicación | < 3 % | No medida | Pendiente |

##### Verificación gráfica

Se ha implementado `DemoAplicacionCliente` para ejecutar
la aplicación Swing en un entorno controlado de pruebas.

Se ha comprobado el arranque del formulario de inicio de
sesión y el acceso al área inicial del administrativo.
Las áreas iniciales de los roles son provisionales y se
ampliarán con los restantes casos de uso.

El lanzador y el proveedor simulado quedan fuera de los
artefactos de producción.

**Evidencia — Formulario de inicio de sesión:**

<img width="627" height="472" alt="image" src="https://github.com/user-attachments/assets/d2940304-80cf-4dd9-a0e5-17d8e1de7def" />

**Evidencia — Área inicial del administrativo:**

<img width="612" height="467" alt="image" src="https://github.com/user-attachments/assets/03e46e38-b660-4185-9111-79410809a9cc" />

Las demás comprobaciones visuales manuales se registrarán
cuando hayan sido confirmadas.

##### Defectos detectados y corregidos

- Issue: [#74](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/74).
- Defecto: mensaje residual de autenticación en curso tras un acceso correcto.
- Prueba de regresión: CPC46.
- Resultado previo a la corrección: no superado.
- Resultado posterior a la corrección: superado.
- Commit de corrección: `a85fe71`.
- Estado de #74: corregido y verificado, con regresión CPC46 e integración en #75. La Issue seguía abierta en el corte consultado.

##### Trazabilidad de commits

- `6bae6cb`: incorporación de la decisión arquitectónica D-0013.
- `18477f2`: incorporación del módulo contratos.
- `28c42b1`: implementación del cliente Swing.
- `45a46c7`: diseño de pruebas.
- `d083de6`: implementación de las pruebas unitarias.
- `a85fe71`: corrección del defecto #74 y prueba de regresión.
- `fb46f8b`: concreción de la integración en D-0013.
- `2775bd0`: pruebas de integración y demostración Swing.

##### Observaciones y estado

El cliente de CU00 se encuentra implementado y verificado
mediante pruebas unitarias, de componentes y de integración
simulada. La ejecución de `mvn verify` del 02/12/2026 a
las 16:55:01 finalizó con BUILD SUCCESS.

La integración simulada no acredita una conexión real
con el SSO corporativo ni una comunicación de red entre
procesos independientes. La sesión del cliente contiene
el rol, no la contraseña, y no sustituye la autorización
del servidor.

En el corte inicial quedaron pendientes las comprobaciones manuales restantes,
la actualización de los diagramas de Visual Paradigm,
la trazabilidad con los requisitos funcionales, el
versionado del cliente, la incorporación de los últimos
cambios de develop, la verificación limpia con JDK 21 y
la revisión independiente y fusión de la Pull Request.

#### Ejecuciones y cobertura

| Etapa | Fecha documentada | Cliente | Servidor | Total | Referencia |
|---|---|---:|---:|---:|---|
| Servidor | 01/12/2026 | — | 284 | 284 | 5.1 · PR #62 |
| Cliente inicial | 02/12/2026 16:55:01 | 53 | 438 | 491 | 5.7 · 2775bd0 |
| Cliente sincronizado | 02/12/2026 17:46:37 | 53 | 508 | 561 | PR #75 |

| Ejecución | Ámbito | Líneas | Ramas |
|---|---|---:|---:|
| 284 | Servidor | 229/329 (69,60 %) | 108/198 (54,55 %) |
| 284 | Servicio | 6/6 | 8/8 |
| 491 | Cliente | 174/196 (88,78 %) | 39/40 (97,50 %) |
| 491 | Servidor | 508/567 (89,59 %) | 239/298 (80,20 %) |
| 561 | Ambos módulos | Sin informe acreditado | Sin informe acreditado |

En las dos ejecuciones de cliente las seis pruebas de integración se contabilizan en servidor. El cierre local utilizó JDK 25 con destino Java 21 y mvn clean verify. Actions #70 utilizó Temurin 21 y mvn -B verify. No consta aprobación formal en #62. La medición retrospectiva CPD queda pendiente de autorización.

#### Integración y verificación posterior de CU00

Las 284 pruebas iniciales corresponden al servidor de la primera etapa. La ejecución histórica del cliente 2775bd0 registró 491 pruebas y cliente 1.0.0-SNAPSHOT. Tras sincronizar la rama, la verificación de cierre de #75 registró 561 (53 cliente y 508 servidor, incluidas las seis de integración). La versión entregada del cliente fue 1.1.0-SNAPSHOT.

El servidor se integró mediante #62 (476cb7a) y el cliente mediante #75 (813314f). Ambas fusiones están incluidas en v0.1.0. Los flujos #58 y #70 finalizaron correctamente. Consta aprobación de Ana-NH en #75. El defecto #74 se corrigió en a85fe71 y se cubrió con CPC46. La Issue permanece abierta en el corte consultado. La verificación gráfica individualizada acredita el formulario y el área administrativa. La demostración utiliza un proveedor simulado.

[Actions #58](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/46691651448/job/142800408464), [Actions #70](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/46931517346/job/143641183930)

### 7.2. CU01 — Consultar y gestionar sus citas programadas

#### Datos generales

| Campo | Valor |
|---|---|
| Fecha de la verificación | 04/12/2026 |
| Requisito funcional | RF01 |
| Actor | Paciente |
| Módulos | Servidor y cliente |
| Versión del servidor | `1.2.0-SNAPSHOT` |
| Versión del cliente | `1.8.0-SNAPSHOT` |
| Versión de contratos | `0.2.0-SNAPSHOT` |
| Release objetivo | v0.2.0 |
| Fase | Construcción |
| Iteración | 2 |
| Tipo de actuación | Refactorización del servidor, sesiones autenticadas e implementación del cliente Swing MVC |
| Rama del servidor | `bugfix/CU01-refactor-servicio` |
| Rama del cliente | `feature/CU01-cliente` |
| Decisiones arquitectónicas | D-0011, D-0012, D-0013 y propuesta D-0014 |
| Issue original | [#8](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/8) |
| Issue del servidor | [#82](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/82) |
| Issue del cliente | [#95](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/95) |
| Pull Request del servidor | #94 |
| Pull Request del cliente | #96 |
| Integración en develop | 05/12/2026 |
| Commit de integración | `a63a629` |
| Release publicada | [v0.2.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.2.0) |
| Fecha de publicación | 07/12/2026 |

#### Actualización del estado definitivo

El servidor y el cliente de CU01 se encuentran integrados en develop desde el 05/12/2026 y publicados en v0.2.0 desde el 07/12/2026.

La corrección posterior de advertencias de la demostración, registrada mediante la PR #111, se integró el 06/12/2026 y forma parte de v0.4.0.

La verificación de la release v0.2.0 ha confirmado 1529 pruebas superadas, sin fallos, errores ni omisiones, y una duplicación global del 0,4218 % mediante PMD CPD.

Se conservan las métricas históricas de desarrollo.

Quedan pendientes de acreditación individual los recorridos manuales MAN-01 a MAN-07, la revisión humana independiente formal, SonarQube, Visual Paradigm y los acuerdos arquitectónicos correspondientes.

#### Objetivo

Verificar que el paciente autenticado puede consultar sus propias citas, confirmarlas, solicitar un cambio y cancelarlas cuando su estado lo permite. Comprobar la conservación del motivo mientras la petición de cambio está pendiente y del histórico al cancelar.

Comprobar la identidad resuelta por el servidor, la vigencia y revocación de las sesiones, y la consistencia entre citas, solicitudes y huecos de agenda al operar con CU13.

#### Servidor

##### Diseño de pruebas

El diseño del servidor y el diseño de pruebas se encuentran en:

- [CU01-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/529b0f2/docs/diagramas/CU01-diseno-servidor.puml).
- [CU01-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/529b0f2/docs/pruebas/CU01-casos-prueba.md).

Se han utilizado clases de equivalencia, análisis de valores límite, Each-Use, Pairwise, transiciones de estado, inyección de fallos, pruebas de concurrencia, integración y regresión.

##### Trazabilidad de las pruebas

| Casos de prueba | Operación o componente | Clase de pruebas |
|---|---|---|
| CON-*, VAL-*, TR-*, OWN-*, PW-* | Consultas, validaciones, transiciones, titularidad y matriz Pairwise | GestionCitasPacienteServiceTest |
| AUT-*, SES-01 a SES-08, SES-10 a SES-13 | Autorización en el adaptador y ciclo de vida de sesiones | CitasPacienteAdaptadorTest, ServicioSesionesTest |
| CC-*, FAL-* | Contención de monitores y restauración ante fallos | ConcurrenciaCitasPacienteTest, GestionCitasPacienteServiceTest |
| MOD-* y escenarios históricos | Modelo de citas y 51 pruebas históricas trazadas | CitaTest, GestionCitasPacienteMockTest y escenarios trasladados a GestionCitasPacienteServiceTest |
| INT-01 a INT-06, SES-09 | Integración entre servicios reales y compatibilidad con CU13 | GestionCitasPacienteIntegracionTest, GestionCitasClienteCu13IntegracionTest y suites de servicio |
| REG-* | Regresión | Suites existentes y reactor Maven |

##### Cobertura Each-Use y Pairwise

| Matriz | Combinaciones ejecutadas | Pares cubiertos | Cobertura de pares |
|---|---:|---:|---:|
| PW — Mutaciones de citas del paciente | 23 | 63/63 | 100 % |

Se han verificado **42/42 niveles Each-Use**, incluidos los de referencia de sesión inválida y revocada. La prueba de cobertura Pairwise comprueba los pares aplicables sobre las mismas filas que ejecutan las pruebas parametrizadas.

##### Resultados de Surefire — Servidor CU01

| Clase de pruebas | Nuevas ejecuciones | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| GestionCitasPacienteServiceTest | 48 | 0 | 0 | 0 |
| CitasPacienteAdaptadorTest | 8 | 0 | 0 | 0 |
| ConcurrenciaCitasPacienteTest | 15 | 0 | 0 | 0 |
| ServicioSesionesTest | 24 | 0 | 0 | 0 |
| GestionCitasPacienteIntegracionTest | 7 | 0 | 0 | 0 |
| Ampliación de regresión CU13 | 1 | 0 | 0 | 0 |
| **Total** | **103** | **0** | **0** | **0** |

| Módulo | Pruebas superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| Cliente | 466 | 0 | 0 | 0 |
| Servidor | 1000 | 0 | 0 | 0 |
| **Total del reactor** | **1466** | **0** | **0** | **0** |

##### Resultados de JaCoCo — Servidor CU01

| Alcance | Líneas cubiertas | Ramas cubiertas |
|---|---:|---:|
| Cliente global (regresión) | 96,10 % | 85,28 % |
| Servidor global | 95,08 % | 89,03 % |
| Servicio de citas del paciente y adaptador | 100 % | 100 % |
| Servicio de sesiones y su clase anidada | 95,31 % | 88,46 % |

Las evidencias gráficas correspondientes al cierre del servidor se encuentran en el apartado 5.16.

##### Consistencia, concurrencia y restauración

| Escenario | Resultado |
|---|---|
| Mutaciones del paciente frente a reprogramación o cancelación de CU13 | Superado |
| Dos peticiones de cambio o dos cancelaciones simultáneas | Superado |
| Fallos antes y después de escribir en los repositorios | Superado |
| Operación admitida antes de expirar o revocar la sesión | Superado |
| Llamada posterior a la expiración o revocación | Denegada antes del acceso a citas |

Las pruebas de concurrencia comprueban la espera efectiva en el monitor esperado. Las pruebas de restauración comparan las instantáneas de la cita, la solicitud y el hueco, incluido el motivo pendiente.

##### Integración entre servicios y regresión

| Caso | Descripción | Resultado |
|---|---|---|
| INT-01 e INT-02 | Alta, solicitud, agenda y asignación por los servicios existentes. Consulta, confirmación y cambio en CU01 y reprogramación en CU13 | Superado |
| INT-03, INT-04 e INT-06 | Cancelación desde ambos servicios, histórico y nueva asignación de la solicitud | Superado |
| SES-07 y SES-09 | Apertura de sesión con CU00, aislamiento entre pacientes y repositorios compartidos con CU13 | Superado |
| REG-02 | Actualización del cliente Swing existente de CU13 tras operaciones del paciente | Superado |

La integración utiliza servicios internos reales en una JVM y un doble del proveedor SSO externo. Las ejecuciones de integración están incluidas en los resultados de Surefire.

##### Cumplimiento de los criterios de calidad

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---|---|---|
| Verificación local | BUILD SUCCESS | BUILD SUCCESS | Sí |
| Fallos, errores y omisiones | 0 | 0 | Sí |
| Cobertura de líneas del servidor | > 80 % | 95,08 % | Sí |
| Cobertura de ramas del servidor | ≥ 65 % | 89,03 % | Sí |
| Duplicación mediante PMD CPD | < 3 % | 0,55 % servidor y 0,50 % cliente (mediciones retrospectivas por etapa) | Cumple |
| Análisis mediante SonarQube | Evidencia registrada | Pendiente | Pendiente |
| Integración continua | Correcta |[Build con Maven #91 — SUCCESS](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47430322914) | Si|
| Revisión humana independiente | Realizada | Pendiente | Pendiente |

PMD CPD 3.26.0 no pudo resolverse desde la caché Maven y falló el acceso a Maven Central mediante el proxy. Los siete bloques PlantUML pasaron la comprobación estructural. La validación con el motor, el renderizado y la actualización de Visual Paradigm quedan pendientes.

##### Defectos detectados y corregidos

Se corrigió la expiración de sesiones ante saltos del reloj de pared con una fuente monotónica. Las regresiones verifican retrocesos y adelantos, límites de expiración, revocación y el cruce del límite del contador. También se reforzaron las comprobaciones de contención y las aserciones del segundo paciente.

##### Trazabilidad de commits

- `ceacac6`: diseño del servidor y casos de prueba.
- `e3f99bb`: servicio real de CU01 e integración con CU13.
- `0ad60df`: refuerzo de concurrencia y trazabilidad.
- `734a663`: sesiones autenticadas compatibles con CU00.
- `6dbc478`: expiración monotónica.
- `529b0f2`: versiones y verificación definitiva.

##### Observaciones y estado del servidor

El servidor está implementado y verificado en la rama `bugfix/CU01-refactor-servicio`. La persistencia y el registro de sesiones son en memoria y la integración se ha comprobado en una JVM.

La integración continua del PR #94 ha finalizado correctamente.

El cliente de CU01 también se encuentra implementado y verificado localmente en la rama `feature/CU01-cliente`.

Quedan pendientes la ratificación de D-0014 y del versionado independiente de contratos, el acuerdo con CU12 sobre las bajas y el acuerdo con CU13 sobre el acceso administrativo al motivo de cambio.

La fusión en develop se completó el 05/12/2026. La revisión humana independiente queda pendiente de acreditación.

#### Cliente — 04/12/2026

Issue #95 · `feature/CU01-cliente` · Cliente `1.8.0-SNAPSHOT` · Dependencia PR #94

La pantalla **Mis citas** permite consultar las citas propias y su histórico, confirmar una cita programada, solicitar un cambio con motivo obligatorio y cancelar previa confirmación. La sesión de CU00 vincula el contrato de citas a la identidad verificada por el servidor en el ensamblaje en una JVM. El cliente limpia el estado al abandonar el panel, ignora las respuestas obsoletas y vuelve a inicio de sesión cuando el servidor deniega el acceso de la sesión vigente.

Las 63 ejecuciones nuevas abarcan controlador de citas (49), autenticación Swing (10) e integración real (4). Se verificaron 38/38 niveles Each-Use, 36/36 pares PW-A en 24 filas y 33/33 pares PW-R en 12 filas. Incluyen verificación del cambio de usuario con respuesta retenida y de la visibilidad desde CU13 de los cambios realizados por el paciente. La regresión completa del reactor terminó correctamente.

##### Resultados de Surefire — Cliente CU01

| Alcance | Nuevas ejecuciones | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| Controlador y pruebas del cliente de citas | 49 | 0 | 0 | 0 |
| Autenticación Swing | 10 | 0 | 0 | 0 |
| Integración con servicios reales | 4 | 0 | 0 | 0 |
| **Total** | **63** | **0** | **0** | **0** |

| Módulo | Pruebas superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| Cliente | 525 | 0 | 0 | 0 |
| Servidor | 1004 | 0 | 0 | 0 |
| **Total del reactor** | **1529** | **0** | **0** | **0** |

##### Resultados de JaCoCo — Cliente CU01

| Alcance | Líneas cubiertas | Ramas cubiertas |
|---|---:|---:|
| Cliente global | 93,59 % | 82,16 % |
| Servidor global | 95,08 % | 89,03 % |
| Vista, estado y controlador de CU01 | 90,48 % | 81,06 % |

Las evidencias gráficas de Surefire y JaCoCo se encuentran en el apartado 5.17.

##### Cobertura Each-Use y Pairwise — Cliente

| Técnica | Combinaciones ejecutadas | Elementos cubiertos | Cobertura |
|---|---:|---:|---:|
| Each-Use | — | 38/38 niveles | 100 % |
| Pairwise PW-A | 24 | 36/36 pares | 100 % |
| Pairwise PW-R | 12 | 33/33 pares | 100 % |

##### Trazabilidad de commits del cliente

- `b7910eb`: implementación Swing MVC, integración autenticada, diseño y pruebas.
- `6cc7778`: actualización de la versión del cliente a `1.8.0-SNAPSHOT`.

La cobertura global de cliente corresponde a la regresión del cliente existente. Contratos carece de informe JaCoCo propio.

##### Recorridos manuales y capturas

| Caso | Recorrido | Estado | Espacio para capturas |
|---|---|---|---|
| MAN-01 | Listado propio e histórico | Pendiente | `CU01-cliente-01-listado.png` |
| MAN-02 | Confirmación y refresco | Pendiente | `CU01-cliente-02-confirmada.png` |
| MAN-03 | Motivo obligatorio y solicitud de cambio | Pendiente | `CU01-cliente-03-motivo-obligatorio.png`, `CU01-cliente-04-cambio-solicitado.png` |
| MAN-04 | Rechazo de la confirmación y cancelación efectiva | Pendiente | `CU01-cliente-05-confirmacion-cancelacion.png`, `CU01-cliente-06-historico.png` |
| MAN-05 | Listado vacío, teclado, tamaño y retorno al área paciente | Pendiente | `CU01-cliente-07-sin-citas.png`, `CU01-cliente-08-area-paciente.png` |
| MAN-06 | Expiración, respuesta tardía y segundo paciente | Pendiente | `CU01-cliente-09-sesion-finalizada.png`, `CU01-cliente-10-segundo-paciente.png` |
| MAN-07 | Visibilidad de estados desde CU13 | Pendiente | `CU01-cliente-11-regresion-cu13.png` |

Incorporar cada captura después de confirmar el resultado del recorrido correspondiente. Las instrucciones y los datos de la demo figuran en [el catálogo de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/feature/CU01-cliente/docs/pruebas/CU01-casos-prueba-cliente.md).

SonarQube y la revisión humana independiente quedan pendientes de acreditación. Se verificó la integración continua y se completó la fusión.

##### Interfaz gráfica del cliente CU01

**Consulta de citas propias e histórico**

La interfaz muestra las citas del paciente autenticado,
su fecha y hora, el tipo de prueba y su estado.
Las acciones permanecen deshabilitadas cuando no
hay ninguna cita seleccionada.

<img width="860" height="702" alt="image" src="https://github.com/user-attachments/assets/1da34cb2-9afe-4399-b09f-5860eacc5360" />

**Solicitud de cambio de cita**

Al seleccionar una cita susceptible de cambio,
la aplicación permite introducir el motivo mediante
un diálogo específico.

<img width="857" height="722" alt="image" src="https://github.com/user-attachments/assets/03ae126b-10eb-4a9b-9b9d-0dbe492bc955" />

#### Seguimiento de la duplicación y de la integración

El bloqueo original de Maven Central se conserva como incidencia histórica. El 13/12/2026 se realizaron mediciones retrospectivas con Maven PMD CPD 3.26.0 y 100 tokens. Los commits 529b0f2 y 6cc7778 registraron respectivamente 38/6952 (0,55 %) y 38/7618 (0,50 %) sobre líneas no vacías de Java de producción. Ambos cumplen el objetivo inferior al 3 %. Los resultados figuran en las evidencias del 04/12/2026 de servidor y cliente.

Las PR #96 y #94 se integraron el 05/12/2026 y el incremento se publicó en v0.2.0. La corrección de #111 pertenece a un incremento posterior. La acreditación individual de MAN-01 a MAN-07 se mantiene separada de las pruebas automatizadas.

[Actions #92](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47507193844/job/145634055513), [Actions #110](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47636323160/job/146040227818)

| Ejecución CI | Referencia | Cliente | Servidor | Total |
|---|---|---:|---:|---:|
| #91 | 529b0f2, comprobado sobre 50351af | 466 | 1000 | 1466 |
| #92 | 553f1d7, comprobado sobre 5e4abbe | 525 | 1004 | 1529 |
| #110 · corrección posterior #111 | 4f4f68c, comprobado sobre 9ae5547 | 823 | 1307 | 2130 |

La integración de #96 produjo 553f1d7 y la de #94 produjo a63a629. No consta una ejecución de PR atribuible directamente a 6cc7778. Los resultados retrospectivos de duplicación se detallan en 5.16 y 5.17.

### 7.3. CU02 — Recibir notificaciones y recordatorios

#### Servidor

El servidor implementa la consulta y el marcado con control de titularidad. #138 acredita 96 invocaciones para 95 casos, 91,23 % de líneas y 86,67 % de ramas. La generación, programación y entrega de avisos queda fuera del alcance acreditado.

#### Cliente

El cliente presenta los avisos y permite marcarlos. El catálogo §14 registra 55 pruebas unitarias y 17 de integración, 52 pares factibles cubiertos y 262/266 líneas y 97/109 ramas propias. El servidor en este segundo corte obtiene 74/79 y 27/32. La demostración gráfica se ha realizado y sus evidencias se incluyen en el apartado siguiente. #140 tiene revisión APPROVED y CI satisfactoria.

##### Evidencias funcionales de la aplicación Swing

La demostración gráfica de CU02 se realizó el 08/12/2026 mediante `DemoNotificacionesPacienteCu02`, verificando la interacción entre el cliente Swing y el servidor dentro de la misma JVM, con dobles de prueba para la autenticación SSO y el almacenamiento de notificaciones.

**1. Acceso al área del paciente**

El usuario autenticado con rol PACIENTE dispone del botón Notificaciones para acceder a CU02.

<img width="627" height="922" alt="Captura de pantalla 2026-12-08 001154" src="https://github.com/user-attachments/assets/bdc904e9-a240-4bab-8bd9-87b2f5075ab4" />

**2. Consulta de todas las notificaciones**

Se muestran los tres tipos de avisos contemplados: recordatorio de cita, preparación previa e informe disponible, diferenciando las notificaciones pendientes de las leídas.

<img width="632" height="922" alt="Captura de pantalla 2026-12-08 001208" src="https://github.com/user-attachments/assets/4b6f1616-eeed-44bf-96ae-ab88cf676a8a" />

**3. Visualización del mensaje completo**

Al seleccionar una notificación, su contenido se muestra en el área de mensaje seleccionado, que permite consultar textos extensos mediante desplazamiento.

<img width="630" height="915" alt="Captura de pantalla 2026-12-08 001244" src="https://github.com/user-attachments/assets/72ecaa02-5777-4090-8aa5-8b4c36c831cf" />

**4. Filtrado de notificaciones pendientes**

Al seleccionar el filtro Pendientes, únicamente se muestran las dos notificaciones que todavía no han sido leídas.

<img width="622" height="922" alt="Captura de pantalla 2026-12-08 001308" src="https://github.com/user-attachments/assets/b3b23a97-2558-4933-b052-b0513eb01a86" />


**5. Marcado de una notificación como leída**

La aplicación confirma la operación mediante el mensaje «Notificación marcada como leída». El aviso desaparece del listado de pendientes, permaneciendo únicamente el aviso de preparación previa.

<img width="627" height="927" alt="Captura de pantalla 2026-12-08 001322" src="https://github.com/user-attachments/assets/984e8e4a-5e4a-4179-8ec3-22d46d863186" />


**6. Actualización del listado completo**

Al volver al filtro Todas, el recordatorio de cita aparece con estado Leída, conservándose las tres notificaciones originales.

<img width="628" height="921" alt="Captura de pantalla 2026-12-08 001341" src="https://github.com/user-attachments/assets/f7a306d3-226e-4484-9e2e-a66c3bdb519f" />


**7. Aislamiento de notificaciones entre pacientes**

Al acceder con el paciente B, únicamente se muestra su aviso exclusivo, sin visualizar las notificaciones del paciente anterior.

<img width="628" height="925" alt="Captura de pantalla 2026-12-08 001426" src="https://github.com/user-attachments/assets/f04cae62-342c-426f-b239-ffbd8b630d1b" />

**8. Paciente sin notificaciones**

La consulta de todas las notificaciones devuelve un listado vacío y muestra el mensaje «No hay notificaciones». El botón de marcado permanece deshabilitado.

<img width="627" height="916" alt="Captura de pantalla 2026-12-08 001455" src="https://github.com/user-attachments/assets/e3e76513-c20d-4cb1-ba48-5ad4f0e79563" />

**9. Consulta de pendientes con listado vacío**

Al seleccionar el filtro Pendientes, se muestra el mensaje «No hay notificaciones pendientes», sin habilitar operaciones de marcado.

<img width="625" height="922" alt="Captura de pantalla 2026-12-08 001520" src="https://github.com/user-attachments/assets/300dad53-dec8-457f-8e40-dc24293bb084" />

**10. Restricción de acceso según el rol**

El usuario autenticado con rol MEDICO no dispone del botón Notificaciones en su área inicial, evidenciando la restricción de acceso desde la interfaz gráfica.

<img width="630" height="925" alt="Captura de pantalla 2026-12-08 001615" src="https://github.com/user-attachments/assets/a78d1db0-81ac-4bec-8931-1bb18778c987" />

**11. Validación de la autenticación**

Ante credenciales incorrectas, la aplicación impide el inicio de sesión y muestra un mensaje de error.

<img width="626" height="923" alt="Captura de pantalla 2026-12-08 001637" src="https://github.com/user-attachments/assets/8cfca5b8-c6a7-43f2-8589-6b1de269684e" />

También se comprueba la validación de los campos obligatorios cuando no se introduce la contraseña.

<img width="621" height="922" alt="Captura de pantalla 2026-12-08 001628" src="https://github.com/user-attachments/assets/a411bcc4-b189-4e23-9adb-9eca91f665d9" />

**12. Gestión de errores durante la consulta**

Ante un fallo de consulta, la aplicación muestra el mensaje «No se pudo consultar el listado. Pulse Actualizar», mantiene deshabilitado el marcado y permite reintentar la operación.

<img width="626" height="925" alt="Captura de pantalla 2026-12-08 001735" src="https://github.com/user-attachments/assets/3b17cffd-b7ff-49f9-93b4-00207844083e" />

**Conclusión de la demostración gráfica.** Las evidencias muestran el funcionamiento de la consulta, el filtrado, el marcado como leído, la separación de avisos entre pacientes y la gestión de estados vacíos y errores. La demostración se limita al entorno de pruebas integrado dentro de la misma JVM y no acredita la generación, programación o entrega real de notificaciones mediante sistemas externos.

##### Trazabilidad

[#138](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/138), [#140](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/140)

- [docs/diagramas/CU02-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU02-diseno-cliente.puml)
- [docs/diagramas/CU02-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU02-diseno-servidor.puml)
- [docs/pruebas/CU02-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU02-casos-prueba-cliente.md)
- [docs/pruebas/CU02-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU02-casos-prueba.md)

#### Estado de integración

Servidor y cliente integrados en develop mediante #138 y #140.

### 7.4. CU03 — Consultar el historial de pruebas realizadas

#### Servidor

Servicio real y adaptador con identidad de paciente. Las suites tienen 9 + 6 invocaciones. Se cubren 19/19 y 33/33 líneas respectivamente y todas las ramas declaradas.

#### Cliente

La vista y el controlador cubren 209/214 líneas. Surefire distingue 12 invocaciones cliente y 2 de integración. El catálogo agrupa identificadores de diseño que no equivalen uno a uno a ejecuciones. Existe DemoHistorialPruebasCu03, sin que su existencia confirme la inspección visual.

##### Trazabilidad

[#124](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/124), [#125](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/125)

- [docs/diagramas/CU03-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU03-diseno-cliente.puml)
- [docs/diagramas/CU03-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU03-diseno-servidor.puml)
- [docs/pruebas/CU03-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU03-casos-prueba-cliente.md)
- [docs/pruebas/CU03-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU03-casos-prueba.md)

#### Estado de integración

Servidor integrado mediante #124 (2287640) y cliente mediante #125 (ea14dcd).

#### Cierre técnico actualizado — 14/12/2026

| Área | Resultado verificable |
|---|---|
| Implementación servidor | `GestionHistorialPruebasPacienteService`: 19/19 líneas, 8/8 ramas |
| Implementación adaptador servidor | `HistorialPruebasPacienteAdaptador`: 33/33 líneas, 8/8 ramas |
| Implementación cliente | `VistaHistorialPruebasPaciente`: 136/136 líneas, 28/36 ramas; `ControladorHistorialPruebasPaciente`: 73/78 líneas, 22/30 ramas |
| Pruebas | Catálogos servidor y cliente presentes; integración cliente-servidor presente |
| Reactor | `mvn "-Djava.awt.headless=true" clean verify` — `BUILD SUCCESS` |
| PMD CPD | Cliente 1,689 %; servidor 0,270 % sobre código de producción |
| Evidencias gráficas | Capturas JaCoCo específicas y Surefire global incorporadas el 15/12/2026; la inspección visual de la demo sigue sin acreditarse |

- [Diseño servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-diseno-servidor.puml)
- [Diseño cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-diseno-cliente.puml)
- [Secuencia servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-secuencias-servidor.puml)
- [Secuencia cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-secuencias-cliente.puml)

#### Actualización de evidencias — 15/12/2026

Se incorporaron cuatro capturas JaCoCo específicas de las clases de CU03 y dos capturas Surefire con los totales globales de los módulos cliente y servidor. Estas capturas no representan exclusivamente las 29 ejecuciones de CU03. QA01–QA03 son evidencias históricas y se conservan sin duplicarlas. La existencia de capturas de cobertura y pruebas no acredita por sí sola la inspección visual de la demo.

- [Inventario y alcance de las capturas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU03/README.md)
- [Capturas CU03](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/pruebas/evidencias/CU03/capturas)

### 7.5. CU04 — Comunicar incidencias y completar encuestas

#### Servidor y cliente

| Actividad | Servidor | Cliente |
|---|---|---|
| Requisitos y análisis | Completados | Completados |
| Diseño | Completado | Completado |
| Implementación | Completada | Completada |
| Diseño e implementación de pruebas | Completados | Completados |
| Pruebas específicas | 208/208 | 190/190, incluida integración |
| Verificación y regresión | Superadas | Superadas |
| Diagramas PlantUML | Elaborados | Elaborados |
| Actualización de Visual Paradigm | Pendiente | Pendiente |
| Documentación de pruebas | Completada | Completada |
| Informes de pruebas y evidencias en la Wiki | Actualizados | Actualizados |
| Versionado Maven | Conservado | Actualizado a 1.16.0-SNAPSHOT |
| Integración continua | Superada | Superada |
| Verificación gráfica | No aplica | 10/10 pruebas manuales |
| Revisión humana independiente formal | Pendiente de confirmación | Pendiente de confirmación |
| Integración en develop | Completada | Completada |
| Fecha de integración | 08/12/2026 | 09/12/2026 |

#### Seguimiento del esfuerzo y coste

| Campo | Resultado |
|---|---|
| Esfuerzo real aproximado del servidor | 1 h (25 €) |
| Esfuerzo real aproximado del cliente | 2 h (50 €) |
| Esfuerzo real total aproximado del CU04 | 3 h (75 €) |

#### Observaciones

Se ha completado la refactorización del servidor del CU04
y la implementación del cliente gráfico mediante Java Swing
y arquitectura MVC.

Se han superado 398 pruebas automatizadas específicas,
10 pruebas manuales y la regresión global de 3523 pruebas.

El servidor se integró el 08/12/2026 mediante la PR #147
y el cliente el 09/12/2026 mediante la PR #148.

Los resultados de calidad y las evidencias se encuentran
recogidos en el apartado Informes de pruebas.

Quedan pendientes las comprobaciones conjuntas mediante
SonarQube, la actualización de Visual Paradigm y la
confirmación definitiva del versionado y de la revisión
independiente.

#### Servidor

Las ocho clases de #147 aportan 54 + 20 + 15 + 54 + 18 + 18 + 20 + 9 = 208 ejecuciones. La cobertura específica es 100 % de líneas y 98,61 % de ramas. Each-Use cubre 31/31. La regresión global previa suma 3333.

#### Cliente

La etapa cliente de #148 incluye 170 pruebas unitarias y 20 de integración. Con las 208 anteriores suman 398 específicas. El cierre de 3523 registra 95,29 % de líneas y 84,16 % de ramas del MVC y diez comprobaciones manuales documentadas en §9. La matriz conjunta y DEF-CU04-CLI-01 se documentan en esta misma ficha.

##### Trazabilidad

[#147](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/147), [#148](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/148)

- [docs/diagramas/CU04-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU04-diseno-cliente.puml)
- [docs/diagramas/CU04-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU04-diseno-servidor.puml)
- [docs/diagramas/CU04-secuencias-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU04-secuencias-cliente.puml)
- [docs/diagramas/CU04-secuencias-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU04-secuencias-servidor.puml)
- [docs/pruebas/CU04-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU04-casos-prueba-cliente.md)
- [docs/pruebas/CU04-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU04-casos-prueba.md)

### 7.6. CU05 — Consultar información sobre pruebas de seguimiento y revisiones periódicas

#### Datos generales

| Elemento | Servidor | Cliente |
|---|---|---|
| Requisito | RF05 | RF05 |
| Actor | Paciente | Paciente |
| Fase / iteración | Construcción / 5 | Construcción / 5 |
| Release objetivo | v0.5.0 | v0.5.0 |
| Issue | [#141](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/141) | [#143](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/143) |
| PR | [#142](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/142) | [#144](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/144) |
| Versión | 1.8.0-SNAPSHOT | 1.15.0-SNAPSHOT |
| Fecha de verificación | 08/12/2026 | 08/12/2026 |
| Estado | Integrado en develop; revisión formal aprobada | Verificación local y CI superadas; revisión independiente y merge pendientes |

Issue general: [#12](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/12).

#### Servidor

Se implementa `ConsultaSeguimientoPaciente` mediante el servicio real de consulta y un adaptador vinculado a la sesión autenticada. Se devuelven únicamente los planes del paciente, los datos de periodicidad y una página de ocurrencias desde un ordinal válido. El servidor calcula las fechas teóricas a partir de la fecha de inicio del plan y relaciona solicitudes, citas vigentes y realizaciones acreditadas mediante los repositorios compartidos de CU07, CU13 y CU10. La ausencia de información vinculada no implica por sí sola un estado clínico. Se utiliza una lectura coordinada por página, sin prometer una instantánea global entre páginas. El máximo predeterminado es 100 ocurrencias por página y es configurable en composición. La autorización se realiza en el servidor en cada operación.

| Indicador | Resultado |
|---|---:|
| Características Each-Use | 23 |
| Niveles Each-Use | 140 |
| Casos dirigidos | 48 |
| Filas Pairwise | 62 |
| Pares factibles cubiertos | 208/208 (100 %) |
| Escenarios de integración independientes | 8 |
| Comprobaciones concurrentes | 7 |
| Comprobaciones de rendimiento | 3 |
| Comprobaciones únicas de diseño | 128 |
| Ejecuciones JUnit nuevas | 177/177 |

INT09 agrupa comprobaciones concurrentes ya contabilizadas; no incrementa el número de casos únicos.

| Matriz | Filas | Pares factibles cubiertos |
|---|---:|---:|
| P1 | 41 | 89/89 |
| P2 | 14 | 88/88 |
| P3 | 7 | 31/31 |
| **Total** | **62** | **208/208** |

Se verifican autorización, aislamiento, valores límite de ordinal, periodos, integridad de vínculos y coordinación de repositorios. El servicio alcanza 102/102 líneas y 78/80 ramas. Los resultados globales y la CI se recogen en el apartado 5.36.

##### Eficiencia de desempeño del servidor

La medición local se realizó en Windows con i7-13620H, tres JVM, 20 calentamientos y 100 muestras por combinación, utilizando tamaños de página de 1, 100 y 300. Para una página de 100 ocurrencias sin solicitudes se registró un p95 de 10,5–18,3 µs y aproximadamente 17,6 kB de asignaciones JVM; con vínculos enriquecidos, 41,5–46,5 µs y 69,5 kB. Con 100000 citas adicionales, el p95 registrado fue de 1,36–2,38 ms. No son mediciones de tráfico de red, SLA ni de carga concurrente representativa de producción. La búsqueda de citas bajo coordinación compartida es un riesgo de escalabilidad que conviene vigilar.

#### Cliente

La pantalla Swing **Seguimientos** permite consultar prescripciones propias y ocurrencias, mostrar fechas teóricas, estados de solicitudes, citas vigentes y realizaciones acreditadas, navegar por páginas, acceder directamente a ordinales válidos y actualizar el resultado.

La arquitectura MVC separa `EstadoConsultaSeguimientoPaciente`, `VistaConsultaSeguimientoPaciente` y `ControladorConsultaSeguimientoPaciente`. Se reutilizan la autenticación y navegación comunes. El cliente no envía el DNI, no calcula fechas teóricas ni interpreta estados clínicos; conserva una sola página y un historial de ordinales. La paginación depende del servidor. Se realizan lecturas mediante SwingWorker fuera del EDT y actualizaciones de Swing en el EDT. Las consultas y sus resultados se vinculan a la identidad de sesión, activación y petición para evitar exponer datos de otro paciente. Una denegación de la sesión vigente activa el cierre común; las denegaciones de sesiones anteriores no afectan a la nueva sesión.

| Indicador | Resultado |
|---|---:|
| Características Each-Use | 38 |
| Niveles Each-Use ejercitados | 147 |
| Casos dirigidos superados | 28 |
| Filas Pairwise superadas | 90 |
| Pares factibles cubiertos | 363/363 (100 %) |
| Casos de concurrencia superados | 10 |
| Escenarios de integración superados | 8 |
| Comprobaciones automatizadas superadas | 136 |
| Recorridos manuales superados | 9 |
| Comprobaciones únicas de diseño | 145 |
| Ejecuciones JUnit nuevas | 177/177 |

| Matriz | Filas superadas | Pares factibles cubiertos |
|---|---:|---:|
| P1 — Presentación | 19/19 | 72/72 |
| P2 — Paginación | 20/20 | 119/119 |
| P3 — Estados y errores | 34/34 | 115/115 |
| P4 — Sesión y concurrencia | 17/17 | 57/57 |
| **Total** | **90/90** | **363/363** |

Las matrices se comprueban enumerando los pares factibles. Las pruebas de concurrencia emplean sincronización determinista. Las pruebas de integración utilizan el servidor real y sus repositorios compartidos, con dobles limitados a las dependencias externas y a la observación controlada. Se comprueba la evolución del seguimiento tras emisión, asignación, reprogramación y realización; también la revocación y el aislamiento de sesiones.

##### Defectos detectados y corregidos

| Defecto | Causa | Corrección | Estado |
|---|---|---|---|
| ERR03 | La fase ENTRADA_INVALIDA ocultaba la advertencia de una página desactualizada | Marca de vigencia independiente de la fase | Corregido y verificado |
| ERR04 | Tras un salto fallido sin página confirmada, el mensaje recomendaba Actualizar, que consulta el ordinal 1 | Indicar Ir para repetir el salto sin modificar Actualizar ni el historial | Corregido y verificado |

Los dos defectos fueron identificados durante el diseño y reproducidos mediante pruebas originales, que fallaron en la primera ejecución. La construcción ordinaria terminó entonces en BUILD FAILURE; la ejecución diagnóstica con `maven.test.failure.ignore=true` no se considera aceptación. El commit `e08157a` corrigió ambos defectos sin alterar las expectativas. Las reproducciones originales, las 177 ejecuciones nuevas y la regresión ordinaria posterior pasaron. Véanse los resultados definitivos del apartado 5.37 y la tabla de defectos del apartado 8.

##### Demostración gráfica y recorridos manuales

Lanzador: `servidor/src/test/java/es/uclm/esi/iso2/integracion/cu05/DemoConsultaSeguimientoPacienteCu05.java`.

El montaje utiliza los servicios reales de CU07, CU13, CU10 y CU05, sesiones autenticadas, repositorios compartidos, datos sintéticos, reloj clínico fijado al 05/03/2026 a las 08:00 (Madrid) y dos ocurrencias por página. Se emplean tres perfiles de paciente y un perfil médico. La demostración permite una reprogramación real de CU13 observada desde CU05.

```powershell
mvn -pl servidor -am clean test-compile
$cp = 'servidor\target\test-classes;servidor\target\classes;cliente\target\classes;contratos\target\classes'
& "$env:JAVA_HOME\bin\java.exe" '-Djava.awt.headless=false' -cp $cp es.uclm.esi.iso2.integracion.cu05.DemoConsultaSeguimientoPacienteCu05
```

La ingeniera responsable confirmó la superación de MAN01–MAN09 el 08/12/2026. La aceptación manual no se atribuye al agente.

| Caso | Recorrido | Resultado |
|---|---|---|
| MAN01 | Acceso al menú según rol | Superado |
| MAN02 | Consulta y selección de prescripciones | Superado |
| MAN03 | Consulta de solicitudes, citas y realizaciones | Superado |
| MAN04 | Navegación paginada y salto directo | Superado |
| MAN05 | Validación de ordinales | Superado |
| MAN06 | Actualización tras reprogramación real, conservando el plan y ordinal | Superado |
| MAN07 | Paciente sin seguimientos | Superado |
| MAN08 | Navegación y cierre de sesión | Superado |
| MAN09 | Aislamiento entre pacientes | Superado |

##### Evidencias gráficas de CU05

Las capturas se incorporarán desde las evidencias reales de la ejecución manual. No se han facilitado imágenes de CU05 en el archivo recibido; se reservan los siguientes espacios.

**MAN01 — Acceso desde el menú del paciente y comprobación del menú médico.**
<img width="743" height="642" alt="Captura de pantalla 2026-12-08 144337" src="https://github.com/user-attachments/assets/38c6f682-e5b1-4836-8420-31838e33c29b" />

<img width="742" height="610" alt="Captura de pantalla 2026-12-08 144615" src="https://github.com/user-attachments/assets/8750ab6f-8fa9-487c-9901-3936983b0cca" />

**MAN02 — Consulta de prescripciones de seguimiento.**

<img width="740" height="638" alt="Captura de pantalla 2026-12-08 144411" src="https://github.com/user-attachments/assets/58d5afc9-e74d-40c0-b9fd-611f381184ba" />

**MAN03 — Consulta de solicitudes, citas y realizaciones.**

<img width="742" height="631" alt="Captura de pantalla 2026-12-08 145307" src="https://github.com/user-attachments/assets/f4682343-dc27-4a2e-b291-1a9f7b767833" />

**MAN05 — Validación de ordinales.**

<img width="742" height="632" alt="Captura de pantalla 2026-12-08 145419" src="https://github.com/user-attachments/assets/2d57bbac-5fa4-4898-b86c-1b7d441ac500" />


**MAN07 — Paciente sin seguimientos.**

<img width="733" height="627" alt="Captura de pantalla 2026-12-08 145816" src="https://github.com/user-attachments/assets/b2b3f06e-8ce6-47f0-b3d9-104dec7e8cff" />

#### Cumplimiento de indicadores y limitaciones

| Característica | Indicador verificado | Resultado |
|---|---|---|
| Adecuación funcional | Pruebas del alcance de RF05 | Superadas |
| Fiabilidad | Regresión completa | 3125/3125, sin fallos, errores ni omisiones |
| Seguridad | Autorización y aislamiento | Superadas en los escenarios probados |
| Compatibilidad | Integración con CU07, CU13 y CU10 | Superada |
| Mantenibilidad | JaCoCo y duplicación CPD | Objetivos medidos superados |
| Capacidad de interacción | Pruebas manuales | 9/9 |
| Eficiencia de desempeño | Paginación, consultas fuera del EDT y mediciones locales del servidor | Verificada en el entorno de pruebas |

El entorno utiliza repositorios en memoria. Una lectura lenta puede retrasar la última intención de la misma activación, aunque las acciones de salida permanecen disponibles. Estos resultados no certifican un entorno sanitario de producción. SonarQube y Visual Paradigm quedan sin marcar como completados. La aprobación y el merge del cliente se actualizarán cuando consten en GitHub. La release v0.5.0 corresponde al conjunto de la iteración 5, no exclusivamente a CU05.

#### Documentación y trazabilidad

- [Diseño servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/4b2128fc916de418980a06ab30458b245f291c17/docs/diagramas/CU05-diseno-servidor.puml) — cinco bloques PlantUML validados.
- [Diseño de pruebas servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/4b2128fc916de418980a06ab30458b245f291c17/docs/pruebas/CU05-casos-prueba.md).
- [Diseño cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a02a544604d1359d3798d4bfc433d6742dd92d55/docs/diagramas/CU05-diseno-cliente.puml) — siete diagramas renderizados y validados.
- [Diseño y resultados de pruebas cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a02a544604d1359d3798d4bfc433d6742dd92d55/docs/pruebas/CU05-casos-prueba-cliente.md).
- [Demostración gráfica](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a02a544604d1359d3798d4bfc433d6742dd92d55/servidor/src/test/java/es/uclm/esi/iso2/integracion/cu05/DemoConsultaSeguimientoPacienteCu05.java).
- [PR #142](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/142) y [PR #144](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/144).
- [CI servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48029857504) y [CI cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48079470033).

### 7.7. CU06 — Solicitar pruebas diagnósticas justificadas indicando prioridad

#### Datos generales

| Campo | Valor |
|---|---|
| Fecha de ejecución | 02/12/2026 |
| Requisito funcional asociado | RF06 |
| Actor principal | Médico |
| Módulo evaluado | Servidor |
| Versión del módulo | 1.0.0-SNAPSHOT |
| Release objetivo | v0.1.0 |
| Fase / Iteración | Elaboración · Iteración 1 (replanificada) |
| Tipo de actuación | Refactorización / Bugfix |
| Rama verificada | `bugfix/CU06-refactor-servicio` |
| Commit de implementación | `6ae3535` |
| Commit de implementación de pruebas | `444986a` |
| Fecha de reproducción histórica | 14/12/2026 |
| Decisiones arquitectónicas | D-004, D-006, D-0011 y D-0012 |
| Clases bajo prueba | `ServicioSolicitudesMedico`, `SolicitudPrueba`, `Prioridad` |
| Clase de pruebas JUnit | `ServicioSolicitudesMedicoTest` |
| Doble de prueba utilizado | `RepositorioSolicitudesMock` |
| Issue | [#66](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/66) (original #13) |
| Pull Request | [#70](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/70) |

#### Objetivo

Verificar el funcionamiento del servicio real de solicitud
de pruebas diagnósticas, comprobando el cumplimiento del
contrato GestionSolicitudesMedico y del requisito funcional
RF06.

Se pretende garantizar la validación de los datos
obligatorios, la existencia del paciente y del tipo de
prueba, el registro de la indicación clínica, la justificación
y la prioridad, así como la generación de un identificador
único y la asignación del estado inicial PENDIENTE_CITACION.

También se comprueba la consulta de solicitudes por médico,
la independencia de las solicitudes registradas y la
tolerancia ante fallos del repositorio.

#### Servidor

##### Diseño de pruebas

El diseño del servidor se encuentra en:

`docs/diagramas/CU06-diseno-servidor.puml`

El diseño de pruebas y su trazabilidad se encuentran en:

`docs/pruebas/CU06-casos-prueba.md`

Se han utilizado las siguientes técnicas:

- Clases de equivalencia válidas e inválidas.
- Análisis de valores límite.
- Each-Use.
- Pairwise.
- Conjetura de errores.
- Pruebas de tolerancia a fallos.
- Pruebas de regresión.
- Cobertura de líneas y ramas.

Se han documentado inicialmente los casos CP-01 a CP-18,
materializados en 36 ejecuciones JUnit.

Se comprueban entradas de longitud mínima válida de un
carácter y entradas de longitud elevada de 500 caracteres.

Los 500 caracteres constituyen un dato de prueba y no
un límite máximo establecido por RF06.

##### Trazabilidad de las pruebas iniciales

| Casos de prueba | Operación o componente | Clase de pruebas |
|---|---|---|
| CP-01 | Inyección de dependencias | ServicioSolicitudesMedicoTest |
| CP-02 a CP-04 | Registro con las tres prioridades | ServicioSolicitudesMedicoTest |
| CP-05 y CP-06 | Valores límite y textos de longitud elevada | ServicioSolicitudesMedicoTest |
| CP-07 a CP-10 | Validación de campos obligatorios | ServicioSolicitudesMedicoTest |
| CP-11 a CP-13 | Paciente o tipo de prueba inexistente | ServicioSolicitudesMedicoTest |
| CP-14 | Solicitudes duplicadas e identificadores únicos | ServicioSolicitudesMedicoTest |
| CP-15 a CP-17 | Consulta de solicitudes por médico | ServicioSolicitudesMedicoTest |
| CP-18 | Tolerancia a fallos del repositorio | ServicioSolicitudesMedicoTest |

##### Resultados de Surefire — 02/12/2026

| Ámbito | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| ServicioSolicitudesMedicoTest | 36 | 36 | 0 | 0 | 0 |
| Global módulo servidor | 272 | 272 | 0 | 0 | 0 |

**Evidencia de Surefire:**

<img width="578" height="47" alt="Surefire CU06 servidor" src="https://github.com/user-attachments/assets/0a6a54dc-cc22-4951-b463-d3190f000671" />

##### Resultados de JaCoCo — 02/12/2026

| Clase / Ámbito | Instrucciones | Líneas | Ramas | Métodos |
|---|---:|---:|---:|---:|
| ServicioSolicitudesMedico | 91 % (136/149) | 90,24 % (37/41) | 83,33 % (15/18) | 100 % (5/5) |
| Prioridad | 100 % (26/26) | 100 % (4/4) | No aplica | 100 % (1/1) |
| SolicitudPrueba | 68 % (80/117) | 94,12 % (32/34) | 50 % (3/6) | 100 % (12/12) |
| Global módulo servidor | 68,31 % (955/1398) | 71,98 % (262/364) | 55,29 % (115/208) | 69,81 % (74/106) |

**Evidencias de JaCoCo:**

<img width="764" height="88" alt="JaCoCo CU06 servidor" src="https://github.com/user-attachments/assets/a9e5eb80-c799-40ec-a634-a419917cf654" />

<img width="785" height="167" alt="JaCoCo CU06 modelo" src="https://github.com/user-attachments/assets/0b563a3b-f239-43cb-835d-31fdabf19ed3" />

<img width="789" height="104" alt="JaCoCo CU06 cobertura" src="https://github.com/user-attachments/assets/e3270deb-ef94-45ba-b2c7-a5c5d69bdf21" />

##### Cumplimiento de los criterios de calidad iniciales

| Criterio | Objetivo | Resultado del servicio | Cumplimiento |
|---|---:|---:|---|
| Pruebas superadas | 100 % | 36/36 | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Pruebas omitidas | 0 | 0 | Sí |
| Cobertura de líneas | 75 % | 90,24 % | Sí |
| Cobertura de ramas | 65 % | 83,33 % | Sí |
| Objetivo de cobertura de líneas | > 80 % | 90,24 % | Sí |

##### Observaciones de la refactorización inicial

- Se ha sustituido el Mock del caso de uso por un servicio
  real.
- Se ha conservado el contrato GestionSolicitudesMedico.
- Se han separado las responsabilidades en los paquetes
  modelo, servicio y persistencia.
- Se ha incorporado la inyección de dependencias mediante
  el constructor del servicio.
- RepositorioSolicitudesMock simula exclusivamente el
  almacenamiento en memoria.
- La lógica de negocio se encuentra en
  ServicioSolicitudesMedico.
- Se comprueba la validación de los campos obligatorios
  y la existencia del paciente y del tipo de prueba.
- Se comprueba la generación de identificadores únicos,
  incluso ante solicitudes con datos idénticos.
- Se han conservado los escenarios de regresión anteriores.
- La cobertura global inicial del servidor se encontraba
  por debajo de los objetivos establecidos.
- La persistencia permanente y las integraciones externas
  reales no forman parte de esta verificación inicial.

##### Actualización del estado y ampliación de las pruebas del servidor — 03/12/2026

El servicio refactorizado de CU06 se ha integrado en develop
mediante el PR #70.

Se conservan los resultados del 02/12/2026 como evidencia
histórica de la refactorización inicial.

Durante la implementación del cliente se han ampliado las
pruebas del servicio y se ha incorporado un adaptador en el
servidor para conectar el contrato compartido con la lógica
de negocio real, conforme a D-0012 y D-0013.

###### Ampliación del diseño de pruebas

Se ha actualizado el documento:

[docs/pruebas/CU06-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/88be251e4b7064e1f766f4bf6a735eecbe7cdbe1/docs/pruebas/CU06-casos-prueba.md)

Las principales ampliaciones son:

- Incorporación de CP-19a, CP-19b y CP-19c para completar
  la matriz Pairwise.
- Incorporación de CP-20 para comprobar la generación de
  un identificador alternativo ante una colisión.
- Comprobación de los datos almacenados.
- Comprobación de la recuperación del servicio después
  de un fallo del repositorio.
- Incorporación de ADP-01 a ADP-12 para verificar el
  adaptador del servidor.

###### Matriz Pairwise del servicio

| Caso | DNI del paciente | Código de prueba | Prioridad |
|---|---|---|---|
| CP-02 | 12345678A | RX-TORAX | URGENTE |
| CP-03 | 87654321B | TAC-CRANEAL | PREFERENTE |
| CP-04 | 12345678A | TAC-CRANEAL | ORDINARIO |
| CP-19a | 87654321B | TAC-CRANEAL | URGENTE |
| CP-19b | 12345678A | RX-TORAX | PREFERENTE |
| CP-19c | 87654321B | RX-TORAX | ORDINARIO |

La matriz utiliza tres factores: DNI del paciente,
código del tipo de prueba y prioridad.

Las seis combinaciones cubren los 16 pares posibles:

- DNI y código del tipo de prueba: 4/4 pares.
- DNI y prioridad: 6/6 pares.
- Código del tipo de prueba y prioridad: 6/6 pares.

Los parámetros nulos, vacíos y en blanco se comprueban
adicionalmente mediante Each-Use.

###### Pruebas del adaptador del servidor

Se ha implementado SolicitudPruebaDiagnosticaAdaptadorTest
para comprobar la adaptación del contrato compartido al
servicio real.

| Casos | Objetivo |
|---|---|
| ADP-01 a ADP-03 | Registro correcto con las tres prioridades y comprobación de los datos almacenados |
| ADP-04 | Rechazo de un DTO nulo |
| ADP-05 | Rechazo de prioridad nula |
| ADP-06 y ADP-07 | Rechazo de paciente o tipo de prueba inexistente |
| ADP-08 a ADP-10 | Rechazo de identidad médica ausente, vacía o en blanco |
| ADP-11 | Propagación de la denegación de autorización simulada |
| ADP-12 | Tratamiento del fallo del repositorio |

El adaptador se verifica utilizando ServicioSolicitudesMedico
real, RepositorioSolicitudesMock y un doble de prueba de
IdentidadMedico.

###### Resultados de Surefire actualizados

| Clase de pruebas | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| ServicioSolicitudesMedicoTest | 40 | 40 | 0 | 0 | 0 |
| SolicitudPruebaDiagnosticaAdaptadorTest | 12 | 12 | 0 | 0 | 0 |
| **Total servidor CU06** | **52** | **52** | **0** | **0** | **0** |

###### Resultados de JaCoCo actualizados

| Indicador | Elementos cubiertos | Cobertura |
|---|---:|---:|
| Líneas de ServicioSolicitudesMedico | 37/41 | 90,24 % |
| Ramas de ServicioSolicitudesMedico | 16/18 | 88,89 % |

La cobertura de ramas del servicio ha aumentado del
83,33 % al 88,89 % tras la ampliación de las pruebas.

Estas cifras corresponden a la ejecución seleccionada
de las suites del servidor CU06 del 03/12/2026.

No se dispone en este informe de una medición conjunta
actualizada de todas las clases propias del servidor CU06.

**Evidencia de JaCoCo — Servicio:**

<img width="924" height="183" alt="image" src="https://github.com/user-attachments/assets/4563a8ad-fc83-4446-8c29-fdf9ee855b2c" />

###### Estado del servidor

Las pruebas específicas del servidor se han ampliado de
36 a 52 ejecuciones, incluyendo las 12 pruebas del
nuevo adaptador.

Todas las pruebas se han superado sin fallos, errores
ni omisiones.

Los resultados se han confirmado posteriormente mediante
la ejecución global de mvn clean verify y GitHub Actions
del PR #87.

El servidor se encuentra implementado, verificado e
integrado en develop.

La identidad médica real, la autorización efectiva,
la persistencia permanente y la integración con las
fuentes externas de pacientes y tipos de prueba quedan
pendientes de las siguientes fases del proyecto.

---

#### Cliente — 03/12/2026

##### Datos generales

| Campo | Valor |
|---|---|
| Fecha de ejecución | 03/12/2026 |
| Requisito funcional | RF06 |
| Actor principal | Médico |
| Módulo | Cliente e integración cliente-servidor |
| Versión del cliente durante las pruebas | 1.2.0-SNAPSHOT |
| Versión del servidor durante las pruebas | 1.0.0-SNAPSHOT |
| Release objetivo | v0.1.0 |
| Fase | Elaboración |
| Iteración | 1 (replanificada) |
| Tipo de actuación | Implementación de nueva funcionalidad |
| Rama | `feature/CU06-cliente` |
| Decisiones arquitectónicas | D-0012 y D-0013 |
| Clases bajo prueba | VistaSolicitudPruebaDiagnostica, ControladorSolicitudesMedico, NavegadorAplicacion, AplicacionCliente y SolicitudPruebaDiagnosticaAdaptador |
| Dependencias simuladas | ProveedorSSOMock, RepositorioSolicitudesMock e IdentidadMedico |
| Issue | [#78](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/78) |
| Issues relacionados | #13 y #66 |
| Commit de referencia | `88be251` |
| Pull Request | [#87](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/87) |
| Commit de fusión | `94b796b` |
| Fecha de fusión | 03/12/2026 |
| Integración continua | Superada |

##### Objetivo

Verificar el funcionamiento del cliente de CU06,
permitiendo al médico registrar una solicitud de
prueba diagnóstica mediante una interfaz gráfica Swing.

Se pretende garantizar la correcta introducción y
validación de los siguientes datos:

- DNI del paciente.
- Código del tipo de prueba diagnóstica.
- Indicación clínica.
- Justificación.
- Prioridad: URGENTE, PREFERENTE u ORDINARIO.

También se comprueba la delegación al servicio real
del servidor, la confirmación del registro, el
tratamiento de errores y la integración con la
autenticación y navegación comunes de CU00.

##### Diseño de pruebas

El diseño de pruebas y su trazabilidad se encuentran en:

[docs/pruebas/CU06-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/88be251e4b7064e1f766f4bf6a735eecbe7cdbe1/docs/pruebas/CU06-casos-prueba-cliente.md)

Se han utilizado las siguientes técnicas:

- Clases de equivalencia.
- Each-Use.
- Pairwise.
- Conjetura de errores.
- Pruebas de transición de estado.
- Pruebas de navegación.
- Pruebas de asincronía y ciclo de vida.
- Pruebas de regresión.
- Cobertura de líneas y ramas.

Las pruebas Each-Use comprueban los campos obligatorios
mediante entradas válidas, vacías y en blanco, así como
la ausencia de prioridad y los diferentes estados de
la sesión del usuario.

##### Matriz Pairwise del cliente

Para las pruebas del controlador se utilizan dos niveles
por cada campo textual:

- 0: texto simple.
- 1: texto rodeado de espacios.

El factor prioridad dispone de tres niveles:

- U: URGENTE.
- P: PREFERENTE.
- O: ORDINARIO.

| Caso | DNI | Código | Indicación | Justificación | Prioridad |
|---|---|---|---|---|---|
| PW-01 | 0 | 0 | 0 | 0 | U |
| PW-02 | 1 | 1 | 1 | 1 | U |
| PW-03 | 0 | 0 | 1 | 1 | P |
| PW-04 | 1 | 1 | 0 | 0 | P |
| PW-05 | 0 | 1 | 0 | 1 | O |
| PW-06 | 1 | 0 | 1 | 0 | O |

Se han cubierto los 48 pares posibles:

- Pares entre campos textuales: 24/24.
- Pares entre campos textuales y prioridad: 24/24.

Las seis combinaciones permiten comprobar la conservación
de los datos al construir el DTO compartido.

La aceptación definitiva de los datos corresponde al
servicio real del servidor. La aceptación por el doble
del contrato en las pruebas unitarias no implica que
el servidor acepte los textos rodeados de espacios.

##### Trazabilidad de las pruebas

| Casos de prueba | Componente | Clase de pruebas |
|---|---|---|
| VIS-01 a VIS-06 | Formulario, prioridades, mensajes y limpieza | VistaSolicitudPruebaDiagnosticaTest |
| EU-00 a EU-11 | Validación de campos obligatorios | ControladorSolicitudesMedicoTest |
| PW-01 a PW-06 | Combinación de parámetros y prioridad | ControladorSolicitudesMedicoTest |
| CTL-01 a CTL-10 | Controlador, sesión, errores y asincronía | ControladorSolicitudesMedicoTest |
| NAV-01 a NAV-15 | Navegación, roles y ciclo de vida | NavegadorSolicitudPruebaDiagnosticaTest |
| CMP-01 a CMP-10 | Composición de la aplicación | AplicacionClienteTest |
| ADP-01 a ADP-12 | Adaptación del contrato al servicio real | SolicitudPruebaDiagnosticaAdaptadorTest |
| INT-01 a INT-13 | Integración cliente-servidor | SolicitudPruebaDiagnosticaCu06IntegracionTest |
| MAN-01 a MAN-11 | Verificación gráfica | DemoSolicitudPruebaDiagnosticaCu06 |

##### Resultados de Surefire

| Clase de pruebas | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| VistaSolicitudPruebaDiagnosticaTest | 8 | 8 | 0 | 0 | 0 |
| ControladorSolicitudesMedicoTest | 32 | 32 | 0 | 0 | 0 |
| NavegadorSolicitudPruebaDiagnosticaTest | 15 | 15 | 0 | 0 | 0 |
| AplicacionClienteTest (nuevas pruebas CU06) | 10 | 10 | 0 | 0 | 0 |
| **Total cliente CU06** | **65** | **65** | **0** | **0** | **0** |
| SolicitudPruebaDiagnosticaAdaptadorTest | 12 | 12 | 0 | 0 | 0 |
| SolicitudPruebaDiagnosticaCu06IntegracionTest | 13 | 13 | 0 | 0 | 0 |
| **Total cliente, adaptador e integración** | **90** | **90** | **0** | **0** | **0** |

Junto con las 40 pruebas del servicio real del servidor,
el total de pruebas asociadas a CU06 asciende a 130/130.

Las pruebas parametrizadas se contabilizan por ejecución
JUnit.

Las pruebas del adaptador y de integración se ejecutan
dentro del módulo servidor.

Las comprobaciones visuales manuales no están incluidas
en estos totales.

**Evidencia de Surefire:**

[Ejecución de GitHub Actions — PR #87](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47210242433).

##### Resultados de JaCoCo

| Clase / Alcance | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| VistaSolicitudPruebaDiagnostica | 110/110 | 100 % | 8/8 | 100 % |
| ControladorSolicitudesMedico, incluido SwingWorker | 73/77 | 94,81 % | 32/34 | 94,12 % |
| **Clases propias del cliente CU06** | **183/187** | **97,86 %** | **40/42** | **95,24 %** |
| NavegadorAplicacion | 144/144 | 100 % | 47/54 | 87,04 % |
| AplicacionCliente | 50/63 | 79,37 % | 8/12 | 66,67 % |

Las cifras individuales corresponden a las ejecuciones
documentadas de vista, controlador, navegación y composición
del 03/12/2026.

La cobertura específica de CU06 corresponde a sus clases
propias de vista y controlador.

NavegadorAplicacion y AplicacionCliente son componentes
compartidos con otros casos de uso y se presentan por
separado.

Las pruebas de composición se ejecutan sin instanciar
el JFrame, por lo que la presentación de la ventana
principal queda fuera de su cobertura automatizada.

**Evidencia de JaCoCo — Vista:**

<img width="858" height="364" alt="image" src="https://github.com/user-attachments/assets/a8f4c2fb-df3a-445e-ae96-f12cf0a3f49c" />

**Evidencia de JaCoCo — Controlador:**

<img width="943" height="254" alt="image" src="https://github.com/user-attachments/assets/25ce6ecb-be3a-44c9-82d2-d6510c215a9b" />
##### Pruebas de integración cliente-servidor

Las pruebas de integración se encuentran en:

`servidor/src/test/java/es/uclm/esi/iso2/integracion/cu06/SolicitudPruebaDiagnosticaCu06IntegracionTest.java`

| Caso | Descripción | Resultado |
|---|---|---|
| INT-01 | Alta urgente del primer paciente con RX-TORAX | Superado |
| INT-02 | Alta preferente del segundo paciente con TAC-CRANEAL | Superado |
| INT-03 | Alta ordinaria del primer paciente con TAC-CRANEAL | Superado |
| INT-04 | Alta urgente del segundo paciente con TAC-CRANEAL | Superado |
| INT-05 | Alta preferente del primer paciente con RX-TORAX | Superado |
| INT-06 | Alta ordinaria del segundo paciente con RX-TORAX | Superado |
| INT-07 | Restricción de acceso sin sesión médica | Superado |
| INT-08 | Restricción de acceso con rol paciente | Superado |
| INT-09 | Rechazo de paciente inexistente | Superado |
| INT-10 | Rechazo de tipo de prueba inexistente | Superado |
| INT-11 | Rechazo de identidad médica ausente en servidor | Superado |
| INT-12 | Denegación simulada de autorización | Superado |
| INT-13 | Tratamiento del fallo del repositorio | Superado |

- Pruebas ejecutadas: 13.
- Pruebas superadas: 13.
- Fallos: 0.
- Errores: 0.
- Omitidas: 0.
- Tiempo de ejecución en GitHub Actions: 0,865 s.
- Cobertura Pairwise de integración: 16/16 pares.

Se utilizan la vista, el controlador, el navegador,
el servicio de autenticación, el adaptador y el
servicio de solicitudes reales.

Las únicas dependencias simuladas corresponden al
proveedor externo SSO, el repositorio de solicitudes
y la resolución de la identidad médica.

La integración se realiza dentro de una misma JVM
mediante contratos Java compartidos y una dependencia
Maven de alcance test desde servidor hacia cliente,
conforme a D-0013.

Se comprueba que los datos almacenados coinciden
con los introducidos, que el identificador de
solicitud mostrado corresponde al registrado y
que el estado inicial es PENDIENTE_CITACION.

También se comprueba que las operaciones rechazadas
no alteran las solicitudes existentes.

##### Duplicación de código

El 03/12/2026 se ha realizado una medición local de la
duplicación del código Java de producción correspondiente
al commit `88be251`, mediante Maven PMD Plugin 3.26.0
(CPD), utilizando un umbral de 100 tokens.

| Módulo | Archivos Java | Líneas duplicadas / Líneas no vacías | Duplicación | Cumplimiento |
|---|---:|---:|---:|---|
| Cliente | 12 | 0/1797 | 0,00 % | Sí |
| Servidor | 49 | 0/1674 | 0,00 % | Sí |

**Comando utilizado:**

    mvn org.apache.maven.plugins:maven-pmd-plugin:3.26.0:cpd

**Resultado:** BUILD SUCCESS.

Ambos módulos cumplen el objetivo de duplicación inferior
al 3 %. Los informes `target/cpd.xml` no registran bloques
duplicados.

La medición se ha realizado sobre una copia temporal del
commit, sin modificar los POM ni el código fuente.

La comprobación mediante SonarQube continúa pendiente,
conforme al plan de calidad.

##### Cumplimiento de los criterios de calidad

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---:|---:|---|
| Pruebas automatizadas asociadas a CU06 | 100 % | 130/130 | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Pruebas omitidas | 0 | 0 | Sí |
| Cobertura de líneas del servicio CU06 | > 80 % | 90,24 % | Sí |
| Cobertura de ramas del servicio CU06 | ≥ 65 % | 88,89 % | Sí |
| Cobertura de líneas de las clases propias del cliente | > 80 % | 97,86 % | Sí |
| Cobertura de ramas de las clases propias del cliente | ≥ 65 % | 95,24 % | Sí |
| Cobertura global de líneas del cliente | > 80 % | 96,91 % | Sí |
| Cobertura global de ramas del cliente | ≥ 65 % | 88,96 % | Sí |
| Cobertura global de líneas del servidor | > 80 % | 91,78 % | Sí |
| Cobertura global de ramas del servidor | ≥ 65 % | 85,28 % | Sí |
| Duplicación mediante PMD CPD | < 3 % | 0,00 % en cliente y servidor | Sí |
| Comprobación mediante SonarQube | Completada | Pendiente | Pendiente |
| Verificación global | BUILD SUCCESS | BUILD SUCCESS | Sí |
| Integración continua | Superada | Superada | Sí |

Los resultados anteriores no implican que se hayan
completado todas las comprobaciones manuales ni todos
los criterios documentales de cierre.

##### Verificación gráfica

Se ha implementado el lanzador
DemoSolicitudPruebaDiagnosticaCu06 dentro del entorno
de pruebas para ejecutar la aplicación Swing común
con el servicio real de CU06.

Se ha comprobado manualmente:

- Inicio de sesión y acceso al área médica.
- Apertura del formulario de solicitud de pruebas.
- Introducción de los datos de la solicitud.
- Selección de la prioridad urgente.
- Registro satisfactorio de una solicitud.
- Presentación del identificador generado.
- Presentación del estado PENDIENTE_CITACION.
- Limpieza automática del formulario tras el registro.
- Validación del formulario completamente vacío.

**Evidencia — Área inicial del médico:**

<img width="395" height="314" alt="Captura de pantalla 2026-12-03 221951" src="https://github.com/user-attachments/assets/280cd474-8352-419c-b6f2-faf9257c7f63" />

**Evidencia — Formulario de solicitud de pruebas diagnósticas:**

<img width="410" height="326" alt="Captura de pantalla 2026-12-03 222003" src="https://github.com/user-attachments/assets/f53d27ee-83c1-44e6-8b93-4ec5c97478e9" />

**Evidencia — Introducción de los datos de la solicitud:**

<img width="401" height="313" alt="Captura de pantalla 2026-12-03 222053" src="https://github.com/user-attachments/assets/a3d8a97b-299d-4f02-82f0-7e0f1b970bf9" />

**Evidencia — Confirmación de registro:**

<img width="399" height="311" alt="Captura de pantalla 2026-12-03 222102" src="https://github.com/user-attachments/assets/9a9bb73d-e697-4c3f-b200-79df15bcd4da" />

**Evidencia — Validación de campos obligatorios:**

<img width="394" height="310" alt="Captura de pantalla 2026-12-03 222128" src="https://github.com/user-attachments/assets/d8511217-0b5c-49bc-ae3a-02082afb32e0" />

Las restantes comprobaciones manuales diseñadas quedan
pendientes de confirmación individual.

Los correspondientes escenarios funcionales se encuentran
cubiertos, cuando procede, mediante las pruebas
automatizadas.

El lanzador y las dependencias simuladas quedan fuera
de los artefactos de producción.

##### Defectos detectados y corregidos

Durante la implementación del controlador se detectó
un problema relacionado con la pérdida o sustitución
de la sesión médica mientras se encontraba una
solicitud pendiente de respuesta.

- Caso de regresión: CTL-08.
- Defecto: finalización de una solicitud cuando la
  sesión médica ya no es válida.
- Corrección: comprobación de la vigencia de la sesión
  al finalizar la operación.
- Comportamiento posterior: se descarta la actualización
  visual de la respuesta, se limpia el formulario y
  se informa al usuario.
- Resultado de regresión: superado.

También se ha comprobado mediante CTL-09 y NAV-15
que una respuesta perteneciente a un contexto anterior
no modifica un formulario abierto posteriormente.

El trabajo enviado previamente al servidor no se
cancela automáticamente.

El registro de los escenarios y de su resolución se
encuentra en el documento de pruebas del cliente.

##### Trazabilidad de commits

- `a272070`: definición de los contratos compartidos.
- `0f76b25`: implementación del adaptador del servidor.
- `381aef0`: implementación de vista y controlador Swing.
- `a97b497`: verificación y documentación de las pruebas
  del cliente.
- `d61f4a6`: ampliación de las pruebas y trazabilidad
  del servidor.
- `9507643`: incorporación de los cambios de develop.
- `49f4fc4`: integración en la navegación y composición
  común.
- `8d3be8e`: pruebas de integración cliente-servidor
  y demostración Swing.
- `88be251`: documentación de los resultados de
  pruebas del cliente.
- `94b796b`: fusión del PR #87 en develop.

##### Observaciones

- Se ha implementado el cliente utilizando Java 21,
  Swing, MVC, SOLID e inyección de dependencias.
- Se ha reutilizado la autenticación y navegación
  común de CU00.
- Se ha restringido el acceso gráfico al formulario
  al rol MEDICO.
- Se ha utilizado SwingWorker para ejecutar las
  operaciones sin bloquear el EDT.
- Se han incorporado mecanismos para impedir registros
  simultáneos desde el mismo formulario.
- Se han separado las responsabilidades de presentación
  y lógica de negocio.
- El cliente delega las operaciones en el servicio
  real del servidor mediante contratos compartidos.
- No existen dependencias circulares entre módulos.
- La dependencia del servidor hacia el cliente
  tiene alcance test.
- Se han aplicado las técnicas Each-Use y Pairwise.
- Se han incorporado pruebas unitarias, de componentes,
  de navegación y de integración.
- Se ha utilizado Codex como herramienta de asistencia
  para el análisis, diseño, implementación y generación
  de pruebas, bajo supervisión humana, conforme a D-005.
- La documentación de las pruebas de navegación y
  composición se completó después de su implementación.
- Las pruebas de integración y las comprobaciones
  manuales se diseñaron antes de su implementación.
- La elaboración de los diagramas y la actualización
  de la Wiki se aplazaron hasta finalizar la
  implementación y la subida del código.

##### Limitaciones

La integración simulada no acredita una conexión
real con el SSO hospitalario ni una comunicación
de red entre procesos independientes.

CU00 conserva únicamente el rol en la sesión
del cliente. La vinculación verificable entre
el DNI autenticado y la identidad médica real
queda pendiente.

La restricción gráfica de acceso no sustituye
la autorización efectiva del servidor.

El repositorio de solicitudes utilizado durante
las pruebas y la demostración almacena los datos
en memoria. La persistencia permanente queda
pendiente de integración.

El tipo de prueba se introduce mediante su código,
puesto que todavía no existe un contrato compartido
para consultar un catálogo real.

##### Estado

El servidor y el cliente de CU06 se encuentran
implementados y verificados.

La ejecución de mvn clean verify del 03/12/2026
finalizó con 975 pruebas superadas, sin fallos,
errores ni omisiones.

La integración continua mediante GitHub Actions
ha finalizado correctamente.

El cliente se ha integrado en develop mediante
el PR #87, fusionado el 03/12/2026.

Quedan pendientes la medición de duplicación,
la coordinación del versionado, las comprobaciones
manuales no confirmadas individualmente y la
finalización de los criterios documentales
correspondientes.

### 7.8. CU07 — Prescribir pruebas de seguimiento periódico

#### Servidor — 05/12/2026

##### Datos generales

| Campo | Valor |
|---|---|
| Fecha de ejecución | 05/12/2026 |
| Requisito funcional | RF07 |
| Actor principal | Médico |
| Módulo | Servidor |
| Versión del servidor | 1.4.0-SNAPSHOT |
| Versión de contratos | 0.4.0-SNAPSHOT |
| Release objetivo | v0.3.0 |
| Fase | Construcción |
| Iteración | 3 |
| Tipo de actuación | Implementación de nueva funcionalidad |
| Rama | `feature/CU07-servidor` |
| Decisiones arquitectónicas | D-0012 y D-0013 |
| Clases bajo prueba | `PrescripcionSeguimiento`, `UnidadPeriodicidad`, `RepositorioPrescripcionesSeguimiento`, `ServicioSeguimientoPeriodico`, `PrescripcionSeguimientoAdaptador`, `ProgramadorSeguimientoPeriodico` y componentes compartidos |
| Issue | [#99](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/99) |
| Commit de referencia | `9835331` |
| Pull Request | [#101](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/101) |
| Commit de fusión | `bab1e09` |
| Fecha de fusión | 05/12/2026 |
| Integración continua | Superada |

##### Objetivo

Verificar el funcionamiento del servicio real de prescripción de pruebas de seguimiento periódico, garantizando el cumplimiento del requisito funcional RF07.

Se pretende comprobar que el médico puede establecer un plan de seguimiento indicando el paciente, el tipo de prueba, la indicación clínica, la justificación, la prioridad, la fecha inicial, el intervalo, la unidad de periodicidad y el número total de pruebas.

El sistema debe generar automáticamente las solicitudes correspondientes cuando se alcancen las fechas previstas, sin necesidad de que el médico vuelva a intervenir.

También se comprueba la autorización del médico, la conservación de los datos, la recuperación ante fallos, la idempotencia de las ocurrencias y la integración con los servicios existentes de CU06, CU12, CU13 y CU15.

##### Diseño de pruebas

El diseño del servidor se encuentra en:

`docs/diagramas/CU07-diseno-servidor.puml`

El diseño de pruebas y su trazabilidad se encuentran en:

[docs/pruebas/CU07-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9835331/docs/pruebas/CU07-casos-prueba.md).

Se han utilizado las siguientes técnicas:

- Clases de equivalencia.
- Análisis de valores límite.
- Each-Use.
- Pairwise.
- Conjetura de errores.
- Pruebas de transición de estado.
- Pruebas de concurrencia.
- Pruebas de recuperación ante fallos.
- Pruebas de integración.
- Pruebas de regresión.
- Cobertura de líneas y ramas.

Se han diseñado los casos CP-01 a CP-58, materializados en 106 ejecuciones JUnit.

##### Matriz Pairwise del servidor

La matriz Pairwise utiliza tres factores:

- Unidad de periodicidad: DIAS, SEMANAS y MESES.
- Prioridad: URGENTE, PREFERENTE y ORDINARIO.
- Fecha inicial: hoy o futura.

| Combinación de factores | Pares cubiertos | Cobertura |
|---|---:|---:|
| Unidad y prioridad | 9/9 | 100 % |
| Unidad y fecha inicial | 6/6 | 100 % |
| Prioridad y fecha inicial | 6/6 | 100 % |
| **Total** | **21/21** | **100 %** |

Las nueve combinaciones correspondientes a CP-01 a CP-09 cubren todos los pares definidos en la matriz.

Las entradas inválidas y los valores límite se comprueban adicionalmente mediante casos específicos.

##### Trazabilidad de las pruebas

| Casos de prueba | Operación o componente | Clase de pruebas |
|---|---|---|
| CP-01 a CP-09 | Matriz Pairwise y registro de prescripciones | ServicioSeguimientoPeriodicoTest |
| CP-10 a CP-20 | Entidad, validaciones, periodicidad y calendario | PrescripcionSeguimientoTest |
| CP-21 a CP-23 | Almacenamiento y consulta de prescripciones | RepositorioPrescripcionesSeguimientoTest |
| CP-24 a CP-36 | Validación clínica, generación, idempotencia, concurrencia y recuperación | ServicioSeguimientoPeriodicoTest |
| CP-37 a CP-38 | Colisiones y recuperación de solicitudes | ServicioSolicitudesMedicoSeguimientoTest |
| CP-39 a CP-40 | Independencia de planes y pacientes inactivos | ServicioSeguimientoPeriodicoTest |
| CP-41 a CP-44 | Adaptación del contrato y autorización médica | PrescripcionSeguimientoAdaptadorTest |
| CP-45 | Admisión médica y renovación de sesión | ServicioSesionesMedicoTest |
| CP-46 a CP-51 | Integración entre servicios reales | SeguimientoPeriodicoCu07IntegracionTest |
| CP-52 a CP-58 | Programación automática y ciclo de vida | ProgramadorSeguimientoPeriodicoTest |

##### Resultados de Surefire

| Clase de pruebas | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| PrescripcionSeguimientoTest | 37 | 37 | 0 | 0 | 0 |
| RepositorioPrescripcionesSeguimientoTest | 3 | 3 | 0 | 0 | 0 |
| ServicioSeguimientoPeriodicoTest | 28 | 28 | 0 | 0 | 0 |
| ServicioSolicitudesMedicoSeguimientoTest | 2 | 2 | 0 | 0 | 0 |
| ServicioSesionesMedicoTest | 1 | 1 | 0 | 0 | 0 |
| PrescripcionSeguimientoAdaptadorTest | 10 | 10 | 0 | 0 | 0 |
| ProgramadorSeguimientoPeriodicoTest | 11 | 11 | 0 | 0 | 0 |
| SeguimientoPeriodicoCu07IntegracionTest | 14 | 14 | 0 | 0 | 0 |
| **Total servidor CU07** | **106** | **106** | **0** | **0** | **0** |

Se han implementado y superado los 58 casos diseñados, incluyendo sus variantes parametrizadas.

Las pruebas específicas de CU07 y las pruebas de regresión existentes han finalizado satisfactoriamente.

##### Resultados de JaCoCo

| Clase / Ámbito | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| PrescripcionSeguimiento | 41/41 | 100 % | 21/21 | 100 % |
| UnidadPeriodicidad | 4/4 | 100 % | No aplica | No aplica |
| RepositorioPrescripcionesSeguimiento | 10/10 | 100 % | 4/4 | 100 % |
| ServicioSeguimientoPeriodico | 46/46 | 100 % | 15/16 | 93,75 % |
| PrescripcionSeguimientoAdaptador | 20/20 | 100 % | 8/8 | 100 % |
| ProgramadorSeguimientoPeriodico | 33/39 | 84,62 % | 13/16 | 81,25 % |
| ComposicionCitasAdministrativas.ConSeguimientoPeriodico | 14/14 | 100 % | No aplica | No aplica |
| **Total clases nuevas del servidor CU07** | **168/174** | **96,55 %** | **61/65** | **93,85 %** |

**Cobertura agregada del servidor CU07:**

| Indicador | Elementos cubiertos | Cobertura |
|---|---:|---:|
| Instrucciones | 714/735 | 97,14 % |
| Líneas | 168/174 | 96,55 % |
| Ramas | 61/65 | 93,85 % |
| Métodos | 44/44 | 100 % |

La cobertura se ha obtenido mediante la ejecución de la suite global del servidor. El agregado incluye exclusivamente las nuevas clases ejecutables de CU07.

Las clases compartidas modificadas se contabilizan por separado en el documento de pruebas del servidor.

**Evidencia de JaCoCo — Servicio:**

<img width="931" height="160" alt="image" src="https://github.com/user-attachments/assets/15c4c006-ae59-442d-8a1a-6e4ca6179558" />

**Evidencia de JaCoCo — Modelo:**

<img width="879" height="227" alt="image" src="https://github.com/user-attachments/assets/42f3972e-d722-44c9-8743-9e4686b1bed6" />

**Evidencia de JaCoCo — Persistencia:**

<img width="753" height="152" alt="image" src="https://github.com/user-attachments/assets/423a6ee9-9bae-4e17-8c54-e521d8a5e75f" />

**Evidencia de JaCoCo — Programador periódico:**

<img width="912" height="153" alt="image" src="https://github.com/user-attachments/assets/88ef792a-c6fc-49b0-be6d-df32071d357f" />

##### Cumplimiento de los criterios de calidad del servidor

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---|---|---|
| Pruebas superadas | 100 % | 106/106 | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Pruebas omitidas | 0 | 0 | Sí |
| Cobertura de líneas | 75 % | 96,55 % | Sí |
| Cobertura de ramas | 65 % | 93,85 % | Sí |
| Objetivo adicional de cobertura de líneas | > 80 % | 96,55 % | Sí |
| Duplicación del módulo servidor | < 3 % | 0,00 % | Sí |
| Verificación global | BUILD SUCCESS | BUILD SUCCESS | Sí |
| Integración continua | Superada | Superada | Sí |

##### Observaciones del servidor

- Se ha implementado el servicio real de seguimiento periódico.
- Se han separado las responsabilidades en modelo, persistencia, servicio, adaptación de contratos y programación automática.
- Se ha utilizado inyección de dependencias mediante los constructores.
- Se han incorporado contratos Java compartidos para la comunicación con el cliente.
- Las fechas de las ocurrencias se calculan tomando como referencia la fecha inicial del plan.
- Se comprueban los límites de calendario, incluidos los meses de diferente duración y los años bisiestos.
- La generación de solicitudes se realiza mediante un programador periódico real.
- Las solicitudes generadas se almacenan en el repositorio compartido con CU06, CU13 y CU15.
- Se comprueba que las sucesivas revisiones del programador no generan duplicados de una misma ocurrencia.
- Se conserva el estado de las solicitudes existentes, evitando sobrescribir modificaciones realizadas posteriormente por otros casos de uso.
- La autorización se comprueba mediante la sesión real del servidor y la resolución de la identidad profesional.
- El diseño de las pruebas se documentó y revisó antes de implementar los tests.
- Se ha utilizado Codex como herramienta de asistencia bajo supervisión humana, conforme a D-005.

##### Limitaciones del servidor

La persistencia se realiza mediante repositorios en memoria. No se garantiza la conservación de las prescripciones ni de las solicitudes después de reiniciar el servidor.

La fuente profesional real utilizada para resolver la identidad médica queda pendiente de integración.

El programador periódico debe iniciarse y cerrarse explícitamente desde la composición correspondiente. Todavía no existe un punto de arranque de producción del servidor que gestione su ciclo de vida.

La idempotencia se limita a las ocurrencias de una misma prescripción dentro de la instancia compartida del repositorio. No implica la eliminación de planes clínicamente equivalentes registrados de forma independiente.

Las pruebas concurrentes comprueban determinados órdenes de ejecución, pero no todos los entrelazados posibles.

##### Estado del servidor

El servidor CU07 se encuentra implementado, verificado e integrado en develop mediante el PR #101.

Se han superado 106 ejecuciones específicas y 1749 pruebas globales durante la etapa del servidor.

La cobertura y la duplicación se encuentran dentro de los objetivos establecidos.

---

#### Cliente — 05/12/2026

##### Datos generales

| Campo | Valor |
|---|---|
| Fecha de ejecución | 05/12/2026 |
| Requisito funcional | RF07 |
| Actor principal | Médico |
| Módulo | Cliente e integración cliente-servidor |
| Versión del cliente | 1.10.0-SNAPSHOT |
| Versión del servidor | 1.4.0-SNAPSHOT |
| Versión de contratos | 0.4.0-SNAPSHOT |
| Release objetivo | v0.3.0 |
| Fase | Construcción |
| Iteración | 3 |
| Tipo de actuación | Implementación de nueva funcionalidad |
| Rama | `feature/CU07-cliente` |
| Decisiones arquitectónicas | D-0012 y D-0013 |
| Clases bajo prueba | EstadoSeguimientoPeriodico, VistaSeguimientoPeriodico, ControladorSeguimientoPeriodico, ControladorAutenticacion, NavegadorAplicacion y AplicacionCliente |
| Issue | [#102](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/102) |
| Issue relacionada | #99 |
| Commit de referencia | `db4ddef` |
| Pull Request | [#103](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/103) |
| Commit de fusión | `996627c` |
| Fecha de fusión | 05/12/2026 |
| Integración continua | Superada |

##### Objetivo

Verificar el funcionamiento del cliente de CU07, permitiendo al médico registrar prescripciones de seguimiento periódico mediante una interfaz gráfica Swing.

Se pretende garantizar la correcta introducción y validación de los datos del formulario:

- DNI del paciente.
- Código del tipo de prueba.
- Indicación clínica.
- Justificación.
- Prioridad.
- Fecha inicial.
- Intervalo de seguimiento.
- Unidad de periodicidad: DIAS, SEMANAS o MESES.
- Número total de pruebas.

También se comprueba la delegación al servicio real del servidor, la presentación del identificador generado, el tratamiento de errores y la integración con la autenticación y navegación comunes.

##### Diseño de pruebas

El diseño del cliente se encuentra en:

`docs/diagramas/CU07-diseno-cliente.puml`

El diseño de pruebas y su trazabilidad se encuentran en:

[docs/pruebas/CU07-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/db4ddef/docs/pruebas/CU07-casos-prueba-cliente.md).

Se han utilizado las siguientes técnicas:

- Clases de equivalencia.
- Análisis de valores límite.
- Each-Use.
- Pairwise.
- Conjetura de errores.
- Pruebas de transición de estado.
- Pruebas de asincronía y concurrencia.
- Pruebas de autenticación y navegación.
- Pruebas de integración.
- Pruebas de regresión.
- Cobertura de líneas y ramas.

Se han diseñado 48 casos de prueba:

- 42 casos de cliente y composición.
- 5 casos de integración cliente-servidor.
- 1 caso de demostración gráfica manual.

Los 47 casos automatizables han dado lugar a 117 ejecuciones JUnit.

##### Matriz Pairwise del cliente

La matriz Pairwise utiliza tres factores de tres niveles:

- Prioridad: URGENTE, PREFERENTE y ORDINARIO.
- Unidad de periodicidad: DIAS, SEMANAS y MESES.
- Fecha: ordinaria, bisiesta con espacios exteriores y pasada sintácticamente válida.

| Caso | Prioridad | Unidad | Fecha introducida |
|---|---|---|---|
| PW-01 | URGENTE | DIAS | 2027-01-31 |
| PW-02 | URGENTE | SEMANAS | 2028-02-29 con espacios |
| PW-03 | URGENTE | MESES | 2000-01-01 |
| PW-04 | PREFERENTE | DIAS | 2028-02-29 con espacios |
| PW-05 | PREFERENTE | SEMANAS | 2000-01-01 |
| PW-06 | PREFERENTE | MESES | 2027-01-31 |
| PW-07 | ORDINARIO | DIAS | 2000-01-01 |
| PW-08 | ORDINARIO | SEMANAS | 2027-01-31 |
| PW-09 | ORDINARIO | MESES | 2028-02-29 con espacios |

| Combinación de factores | Pares cubiertos | Cobertura |
|---|---:|---:|
| Prioridad y unidad | 9/9 | 100 % |
| Prioridad y fecha | 9/9 | 100 % |
| Unidad y fecha | 9/9 | 100 % |
| **Total** | **27/27** | **100 %** |

Las nueve combinaciones permiten comprobar la transformación de los datos del formulario en el DTO compartido.

La aceptación clínica de una fecha pasada corresponde al servidor. Su inclusión en la matriz del cliente permite comprobar que la regla de negocio se delega correctamente y no se duplica en la interfaz.

Las entradas vacías, incorrectas y los límites numéricos se comprueban adicionalmente mediante Each-Use y análisis de valores límite.

##### Trazabilidad de las pruebas

| Casos de prueba | Componente | Clase de pruebas |
|---|---|---|
| MO-01 a MO-03 | Estado de presentación | EstadoSeguimientoPeriodicoTest |
| VS-01 a VS-05 | Vista Swing, mensajes y controles | VistaSeguimientoPeriodicoTest |
| PW-01 a PW-09 | Matriz Pairwise del formulario | ControladorSeguimientoPeriodicoTest |
| VA-01 a VA-05 | Validación de entradas y límites | ControladorSeguimientoPeriodicoTest |
| RE-01 a RE-03 | Respuestas y tratamiento de errores | ControladorSeguimientoPeriodicoTest |
| CL-01 a CL-03 | Ciclo de vida y acceso | ControladorSeguimientoPeriodicoTest |
| CC-01 a CC-04 | Concurrencia y respuestas obsoletas | ControladorSeguimientoPeriodicoTest |
| CC-05 | Denegación desde otra pantalla | AplicacionClienteSeguimientoPeriodicoTest |
| AU-01 a AU-04 | Autenticación y vinculación de sesión | AutenticacionSeguimientoPeriodicoTest |
| NA-01 a NA-03 | Navegación y restricción de acceso | NavegadorSeguimientoPeriodicoTest |
| CO-01 a CO-02 | Composición y compatibilidad | AplicacionClienteSeguimientoPeriodicoTest |
| IT-01 a IT-05 | Integración cliente-servidor | SeguimientoPeriodicoClienteCu07IntegracionTest |
| MAN-01 | Demostración gráfica | DemostracionSeguimientoPeriodicoCu07 |

##### Resultados de Surefire

| Clase de pruebas | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| EstadoSeguimientoPeriodicoTest | 8 | 8 | 0 | 0 | 0 |
| VistaSeguimientoPeriodicoTest | 14 | 14 | 0 | 0 | 0 |
| ControladorSeguimientoPeriodicoTest | 64 | 64 | 0 | 0 | 0 |
| AutenticacionSeguimientoPeriodicoTest | 8 | 8 | 0 | 0 | 0 |
| NavegadorSeguimientoPeriodicoTest | 4 | 4 | 0 | 0 | 0 |
| AplicacionClienteSeguimientoPeriodicoTest | 12 | 12 | 0 | 0 | 0 |
| **Total cliente CU07** | **110** | **110** | **0** | **0** | **0** |
| SeguimientoPeriodicoClienteCu07IntegracionTest | 7 | 7 | 0 | 0 | 0 |
| **Total etapa cliente** | **117** | **117** | **0** | **0** | **0** |

Junto con las 106 ejecuciones de la etapa del servidor, el total de pruebas automatizadas asociadas a CU07 asciende a 223/223.

Las siete pruebas de integración se ejecutan dentro del módulo servidor.

Las comprobaciones manuales y las dos repeticiones específicas de concurrencia e integración no están incluidas en estos totales.

Las evidencias globales de Surefire se encuentran en el apartado 5.20.

##### Resultados de JaCoCo

| Clase / Ámbito | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| EstadoSeguimientoPeriodico | 16/16 | 100 % | No aplica | No aplica |
| VistaSeguimientoPeriodico | 136/136 | 100 % | 12/12 | 100 % |
| ControladorSeguimientoPeriodico | 129/142 | 90,85 % | 54/62 | 87,10 % |
| **Clases propias del cliente CU07** | **281/294** | **95,58 %** | **66/74** | **89,19 %** |

**Cobertura agregada del MVC de CU07:**

| Indicador | Elementos cubiertos | Cobertura |
|---|---:|---:|
| Instrucciones | 1296/1331 | 97,37 % |
| Líneas | 281/294 | 95,58 % |
| Ramas | 66/74 | 89,19 % |
| Métodos | 49/49 | 100 % |

**Cobertura de las clases compartidas modificadas:**

| Clase | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| ControladorAutenticacion | 156/175 | 89,14 % | 88/104 | 84,62 % |
| NavegadorAplicacion | 338/357 | 94,68 % | 111/148 | 75,00 % |
| AplicacionCliente | 160/179 | 89,39 % | 29/36 | 80,56 % |

La cobertura específica del cliente CU07 corresponde a sus clases propias de modelo, vista y controlador, incluidas sus clases internas.

Las clases compartidas se presentan por separado y sus porcentajes corresponden a la ejecución de la suite global, no exclusivamente a las pruebas nuevas de CU07.

**Evidencia de JaCoCo — Modelo:**

<img width="859" height="142" alt="image" src="https://github.com/user-attachments/assets/da787f74-7583-490d-a7ed-5793618cfe20" />

**Evidencia de JaCoCo — Vista:**

<img width="866" height="328" alt="image" src="https://github.com/user-attachments/assets/d715c4cf-d403-492a-a525-af9ce9e753d1" />

**Evidencia de JaCoCo — Controlador:**

<img width="925" height="352" alt="image" src="https://github.com/user-attachments/assets/cf481037-121d-4789-80e3-80cbfd4dea37" />

##### Pruebas de integración cliente-servidor

Las pruebas se encuentran en:

`servidor/src/test/java/es/uclm/esi/iso2/integracion/cu07/SeguimientoPeriodicoClienteCu07IntegracionTest.java`

| Caso | Descripción | Ejecuciones | Resultado |
|---|---|---:|---|
| IT-01 | Registro desde Swing y generación inmediata de una solicitud visible en CU15 | 1 | Superado |
| IT-02 | Generación futura de solicitudes sin sesión médica activa y ausencia de duplicados | 1 | Superado |
| IT-03 | Rechazo de paciente o tipo de prueba inexistente | 2 | Superado |
| IT-04 | Rechazo de sesiones revocadas o expiradas | 2 | Superado |
| IT-05 | Rechazo de identidad profesional ausente | 1 | Superado |
| **Total** | | **7** | **7/7 superadas** |

Se utilizan los componentes reales del cliente y del servidor, incluyendo las vistas Swing, los controladores, la autenticación, las sesiones, los adaptadores, los servicios, el programador periódico y los repositorios en memoria.

Las dependencias controladas corresponden al proveedor externo SSO, la resolución de identidad profesional, el catálogo de tipos de prueba y los relojes utilizados para reproducir los vencimientos y expiraciones.

La integración se realiza dentro de una misma JVM mediante contratos Java compartidos y una dependencia Maven de alcance `test` desde servidor hacia cliente, conforme a D-0013.

Se comprueba que las solicitudes generadas contienen los datos de la prescripción registrada y que aparecen en la lista de espera gestionada mediante CU15.

##### Verificación gráfica

Se ha implementado el lanzador:

`DemostracionSeguimientoPeriodicoCu07`

El lanzador se encuentra en el entorno de pruebas del servidor y permite ejecutar la aplicación Swing común utilizando los servicios reales de CU07.

Se utilizan datos ficticios y repositorios en memoria.

**Caso MAN-01 — Registro de una prescripción y generación automática de una solicitud.**

| Comprobación | Resultado |
|---|---|
| Inicio de sesión como médico | Superado |
| Coexistencia de las opciones CU06 y CU07 | Superado |
| Acceso al formulario de seguimiento periódico | Superado |
| Introducción de los datos de la prescripción | Superado |
| Registro de la prescripción | Superado |
| Presentación del identificador generado | Superado |
| Limpieza del formulario | Superado |
| Cierre de sesión médica | Superado |
| Acceso como administrativo | Superado |
| Visualización de la solicitud generada en CU15 | Superado |
| Coincidencia del identificador de la solicitud con el plan | Superado |
| Ausencia de duplicados al actualizar la lista | Superado |
| Ausencia de CU07 en el área administrativa | Superado |
| Cierre correcto de la aplicación | Superado |

Durante la demostración se ha registrado una prescripción con los siguientes datos:

| Campo | Valor |
|---|---|
| DNI del paciente | 12345678Z |
| Código del tipo de prueba | ECO |
| Médico solicitante | MED-101 |
| Prioridad | ORDINARIO |
| Fecha | 05/12/2026 |
| Intervalo | 1 mes |
| Número total de pruebas | 1 |
| Identificador de la prescripción | 8124c0ec-cd14-4c95-95e4-bb8d1933d1f5 |
| Identificador de la solicitud generada | SOL-SEG-8124c0ec-cd14-4c95-95e4-bb8d1933d1f5-1 |

**Evidencia — Área inicial del médico y coexistencia de CU06 y CU07:**

<img width="957" height="464" alt="Captura de pantalla 2026-12-05 184141" src="https://github.com/user-attachments/assets/1ad92294-d0c8-4496-855e-58f3cf3716ac" />

**Evidencia — Confirmación de registro y limpieza del formulario:**

<img width="959" height="503" alt="Captura de pantalla 2026-12-05 184222" src="https://github.com/user-attachments/assets/20984132-6780-4bbd-9d3f-2f55f376b5f3" />

**Evidencia — Solicitud generada automáticamente y visualizada en CU15:**

<img width="959" height="503" alt="Captura de pantalla 2026-12-05 184400" src="https://github.com/user-attachments/assets/cd7a7337-ec25-4984-af4a-e22ff6130939" />

<img width="959" height="506" alt="Captura de pantalla 2026-12-05 184410" src="https://github.com/user-attachments/assets/90a08562-9540-498d-9155-d49a373c429e" />

<img width="959" height="505" alt="Captura de pantalla 2026-12-05 190310" src="https://github.com/user-attachments/assets/ddfeaf94-54b8-4bb9-991e-795611d4c0f8" />


El identificador de la solicitud aparece parcialmente truncado en la captura debido al ancho de la columna. La responsable comprobó expresamente su coincidencia completa con el identificador de la prescripción.

Todas las comprobaciones manuales de MAN-01 han sido confirmadas por la responsable.

El lanzador y las dependencias externas simuladas quedan fuera de los artefactos de producción.

##### Correcciones realizadas tras la auditoría de pruebas

Durante la revisión de las pruebas del servidor se reforzaron las comprobaciones correspondientes a la concurrencia, la recuperación ante fallos, la autorización y el ciclo de vida del programador periódico.

En el cliente se identificaron y corrigieron los hallazgos H1 a H9:

| Hallazgo | Corrección |
|---|---|
| H1 | Utilización de valores esperados independientes para comprobar los colores de los mensajes |
| H2 | Comprobación defensiva del registro sin acceso autorizado mediante los listeners reales |
| H3 | Refuerzo de la observación de posibles llamadas inesperadas al contrato |
| H4 | Utilización de datos diferenciados para comprobar la independencia de operaciones y sesiones |
| H5 | Propagación de los errores de los trabajadores al hilo de prueba |
| H6 | Ampliación de las comprobaciones de navegación, roles y coexistencia con CU06 |
| H7 | Verificación de las pasadas del programador periódico real |
| H8 | Comprobación de la admisión inicial de la misma sesión antes de revocarla o provocar su expiración |
| H9 | Refuerzo de la gestión del EDT, temporizadores, interrupciones y recursos de prueba |

Las correcciones se han incorporado antes de la verificación definitiva.

Estos hallazgos corresponden al refuerzo de las pruebas y sus mecanismos de observación, no necesariamente a defectos del código de producción.

Se realizaron dos ejecuciones adicionales de 19 pruebas de concurrencia e integración, ambas satisfactorias.

El detalle de las correcciones y sus limitaciones se encuentra registrado en los documentos de pruebas del servidor y del cliente.

##### Cumplimiento de los criterios de calidad

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---|---|---|
| Pruebas automatizadas asociadas a CU07 | 100 % | 223/223 | Sí |
| Casos diseñados de la etapa cliente | 100 % | 48/48 | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Pruebas omitidas | 0 | 0 | Sí |
| Cobertura de líneas del servidor CU07 | > 80 % | 96,55 % | Sí |
| Cobertura de ramas del servidor CU07 | ≥ 65 % | 93,85 % | Sí |
| Cobertura de líneas del cliente CU07 | > 80 % | 95,58 % | Sí |
| Cobertura de ramas del cliente CU07 | ≥ 65 % | 89,19 % | Sí |
| Cobertura global de líneas del cliente | > 80 % | 95,16 % | Sí |
| Cobertura global de ramas del cliente | ≥ 65 % | 84,00 % | Sí |
| Cobertura global de líneas del servidor | > 80 % | 95,55 % | Sí |
| Cobertura global de ramas del servidor | ≥ 65 % | 89,10 % | Sí |
| Duplicación del servidor | < 3 % | 0,00 % | Sí |
| Duplicación del cliente | < 3 % | 0,65 % | Sí |
| Duplicación global ponderada | < 3 % | 0,40 % | Sí |
| Verificación gráfica | Superada | MAN-01 superado | Sí |
| Verificación global | BUILD SUCCESS | BUILD SUCCESS | Sí |
| Integración continua | Superada | Superada | Sí |

La evaluación de duplicación corresponde a la métrica local de PMD CPD descrita en el apartado 5.21.

##### Trazabilidad de commits del cliente

- `063c3eb`: diseño del cliente de seguimiento periódico.
- `e122c0e`: implementación del modelo, vista y controlador.
- `336a8e8`: incorporación de los cambios de develop.
- `e10e9a6`: integración de autenticación, navegación y composición.
- `07c5b12`: diseño de los casos de prueba del cliente.
- `5090f9d`: implementación y verificación de pruebas del cliente e integración.
- `ed23734`: incorporación de la demostración gráfica MAN-01.
- `177a765`: documentación de resultados de pruebas y calidad.
- `db4ddef`: actualización de la versión del cliente a 1.10.0-SNAPSHOT.
- `996627c`: fusión del PR #103 en develop.

##### Observaciones

- Se ha implementado el cliente utilizando Java 21, Swing, MVC, SOLID e inyección de dependencias.
- Se ha reutilizado la autenticación y navegación común de CU00.
- Se ha restringido el acceso al formulario de CU07 al rol MEDICO.
- Se mantiene la coexistencia con CU06 dentro del área médica.
- Se utiliza SwingWorker para realizar las operaciones sin bloquear el EDT.
- Se evita el envío simultáneo de varias operaciones de registro desde el mismo contexto de sesión.
- Se comprueba el tratamiento de respuestas correspondientes a contextos o sesiones anteriores.
- La lógica de negocio permanece en el servidor.
- La confirmación del cliente acredita el registro de la prescripción, no la asignación efectiva de una cita.
- Las solicitudes generadas se visualizan mediante CU15.
- No existen dependencias circulares entre los módulos.
- La dependencia del servidor hacia el cliente tiene alcance test.
- Se han aplicado las técnicas Each-Use y Pairwise.
- Se han utilizado componentes reales en las pruebas de integración.
- Se ha utilizado Codex como herramienta de asistencia bajo supervisión humana.
- El diseño de pruebas se documentó antes de implementar los tests.
- Los diagramas se documentaron inicialmente mediante PlantUML, aplazando la actualización del modelo compartido de Visual Paradigm y de la Wiki hasta finalizar la implementación.

##### Limitaciones

La integración cliente-servidor se realiza dentro de la misma JVM, por lo que no acredita una comunicación de red entre procesos independientes.

No se ha comprobado la conexión con el proveedor SSO hospitalario ni con la fuente real de identidad profesional.

La persistencia permanente de las prescripciones y solicitudes queda fuera del alcance de la implementación actual.

La interfaz permite introducir el código del tipo de prueba, puesto que no existe un contrato compartido de consulta del catálogo real para esta funcionalidad.

Las pruebas concurrentes reproducen órdenes de ejecución controlados y utilizan ventanas de observación acotadas. No garantizan la cobertura de todos los entrelazados posibles.

El contrato actual no dispone de una operación de reconciliación de prescripciones ante un resultado incierto. Por ello, el cliente informa del riesgo de generar otra prescripción si el médico decide repetir el envío.

La medición de duplicación mediante PMD CPD no sustituye el análisis oficial previsto mediante SonarQube.

##### Estado final

El servidor y el cliente de CU07 se encuentran implementados, verificados e integrados en develop mediante las PR #101 y #103.

Se han diseñado 106 casos de prueba entre ambas etapas, de los cuales 105 son automatizables y uno corresponde a la demostración gráfica MAN-01.

Se han superado 223 ejecuciones JUnit específicas de CU07.

La verificación global ha finalizado con 1866 pruebas superadas, sin fallos, errores ni omisiones.

La cobertura de líneas y ramas y la duplicación de código cumplen los objetivos de calidad establecidos.

La demostración gráfica MAN-01 ha sido superada y confirmada expresamente por la responsable.

La integración continua de ambas Pull Requests y la regresión posterior a su fusión han finalizado satisfactoriamente.

Quedan pendientes la actualización definitiva del modelo compartido de Visual Paradigm, el registro del esfuerzo real y la finalización de los criterios documentales de cierre correspondientes.

### 7.9. CU08 — Consultar estado de solicitudes y agendas disponibles

#### Datos generales

| Campo | Valor |
|---|---|
| Fecha de verificación | 06/12/2026 |
| Requisito y actor | RF08 · Médico |
| Fase | Construcción |
| Iteración | 4 |
| Release objetivo | v0.4.0 |
| Rama del servidor | `feature/CU08-servidor` |
| Rama del cliente | `feature/CU08-cliente` |
| Versión del servidor | 1.6.0-SNAPSHOT |
| Versión del cliente | 1.12.0-SNAPSHOT |
| Versión de contratos | 0.6.0-SNAPSHOT |
| Commit del servidor | `1e2601e` |
| Commit del cliente | `84333dc` |
| Commit de fusión del servidor | `0a2dde0` |
| Commit de fusión del cliente | `c3d5adc` |
| Fecha de integración del servidor | 06/12/2026, 22:46:41 |
| Fecha de integración del cliente | 06/12/2026, 22:46:59 |
| Responsable de ambas fusiones | Ana-NH |
| Integración continua | Superada en ambos módulos |
| Esfuerzo real aproximado del servidor | 1 h |
| Esfuerzo real aproximado del cliente | 2 h |
| Esfuerzo real total aproximado | 3 h |
| Coste real total estimado | 75 € |
| Estado | Implementado, verificado e integrado en develop |

- [Issue principal #15](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/15).
- [Issue del servidor #116](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/116).
- [Issue del cliente #117](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/117).
- [PR del servidor #120](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/120).
- [PR del cliente #121](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/121).

#### Objetivo

Verificar que el médico autenticado puede consultar el estado
de sus propias solicitudes de pruebas diagnósticas y los
huecos disponibles de su agenda autorizada para una fecha
determinada.

Las operaciones son de solo lectura y reutilizan los servicios
y repositorios existentes, manteniendo las comprobaciones de
autorización y la lógica de negocio en el servidor.

#### Diseño y técnicas de prueba

Se han utilizado clases de equivalencia, análisis de valores
límite, conjetura de errores, Each-Use y Pairwise.

Las pruebas verifican sesiones válidas e inválidas, perfiles
autorizados y no autorizados, fechas válidas e incorrectas,
resultados vacíos, errores de consulta y cambios de sesión.

Se han utilizado implementaciones reales de los servicios,
simulando exclusivamente las dependencias externas necesarias.

#### Servidor

##### Resultados de las pruebas del servidor

| Tipo de prueba | Ejecutadas | Superadas | Fallos | Errores |
|---|---:|---:|---:|---:|
| Servicio | 30 | 30 | 0 | 0 |
| Adaptador | 45 | 45 | 0 | 0 |
| Integración | 11 | 11 | 0 | 0 |
| **Total** | **86** | **86** | **0** | **0** |

##### Cobertura específica del servidor

| Clase | Líneas | Ramas |
|---|---:|---:|
| ServicioConsultaSolicitudesAgendas | 100 % | 100 % |
| ConsultaSolicitudesAgendasAdaptador | 100 % | 100 % |

#### Cliente

##### Resultados de las pruebas del cliente

| Componente | Ejecutadas | Superadas | Fallos | Errores |
|---|---:|---:|---:|---:|
| Modelo | 33 | 33 | 0 | 0 |
| Vista | 23 | 23 | 0 | 0 |
| Controlador | 109 | 109 | 0 | 0 |
| Autenticación | 7 | 7 | 0 | 0 |
| Navegación | 12 | 12 | 0 | 0 |
| Integración cliente-servidor | 17 | 17 | 0 | 0 |
| **Total** | **201** | **201** | **0** | **0** |

##### Cobertura específica del cliente

| Clase | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| EstadoConsultaSolicitudesAgendas | 70/70 | 100 % | 10/10 | 100 % |
| VistaConsultaSolicitudesAgendas | 100/100 | 100 % | 8/8 | 100 % |
| ControladorConsultaSolicitudesAgendas | 105/111 | 94,59 % | 33/44 | 75,00 % |
| **Total MVC** | **275/281** | **97,86 %** | **51/62** | **82,26 %** |

Las cifras corresponden a las tres clases principales del MVC,
sin incluir las clases anidadas ni las clases compartidas
con otros casos de uso.

#### Resumen de pruebas específicas

| Ámbito | Ejecutadas | Superadas |
|---|---:|---:|
| Servidor | 86 | 86 |
| Cliente | 184 | 184 |
| Integración cliente-servidor | 17 | 17 |
| **Total CU08** | **287** | **287** |

Todas las pruebas específicas han sido superadas,
sin fallos, errores ni omisiones.

#### Pruebas de integración

Se ha verificado la integración con los mecanismos de
autenticación de CU00 y con los servicios de CU06, CU07,
CU10, CU13 y CU14.

Las pruebas comprueban la titularidad de las solicitudes,
la disponibilidad de los huecos, el aislamiento entre médicos,
la revocación de sesiones y el carácter de solo lectura
de las operaciones.

#### Demostración gráfica

| Caso | Descripción | Resultado |
|---|---|---|
| MAN01 | Consulta de solicitudes del médico autenticado | Superado |
| MAN02 | Consulta de huecos disponibles de su agenda | Superado |
| MAN03 | Consulta de una fecha sin huecos disponibles | Superado |
| MAN04 | Introducción de una fecha incorrecta | Superado |
| MAN05 | Limpieza de resultados al salir y volver a entrar | Superado |
| MAN06 | Aislamiento de solicitudes y agenda de otro médico | Superado |
| MAN07 | Comprobación de acceso con perfil administrativo | Superado |
| MAN08 | Comprobación de acceso con perfil paciente | Superado |

Los ocho recorridos se han realizado utilizando la aplicación
gráfica y los servicios reales del servidor con datos sintéticos.

#### Evidencias gráficas

**Consulta de solicitudes:**

![MAN01 — Solicitudes](https://raw.githubusercontent.com/Ana-NH/ISO26-ISO2-3C1.03/84333dc/docs/pruebas/evidencias/CU08-cliente/CU08-MAN01-solicitudes.png)

**Consulta de agenda disponible:**

![MAN02 — Agenda disponible](https://raw.githubusercontent.com/Ana-NH/ISO26-ISO2-3C1.03/84333dc/docs/pruebas/evidencias/CU08-cliente/CU08-MAN02-agenda.png)

**Validación de fechas:**

![MAN04 — Fecha incorrecta](https://raw.githubusercontent.com/Ana-NH/ISO26-ISO2-3C1.03/84333dc/docs/pruebas/evidencias/CU08-cliente/CU08-MAN04-fecha-incorrecta.png)

El conjunto completo de las diez capturas se encuentra en:

[Evidencias gráficas del CU08](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/84333dc/docs/pruebas/evidencias/CU08-cliente).

#### Documentación del diseño y las pruebas

- [Diagrama de diseño del servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/1e2601e/docs/diagramas/CU08-diseno-servidor.puml).
- [Diagramas de secuencia del servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/1e2601e/docs/diagramas/CU08-secuencias-servidor.puml).
- [Diagrama de diseño del cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/84333dc/docs/diagramas/CU08-diseno-cliente.puml).
- [Diagramas de secuencia del cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/84333dc/docs/diagramas/CU08-secuencias-cliente.puml).
- [Documento de casos de prueba del servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/1e2601e/docs/pruebas/CU08-casos-prueba.md).
- [Documento de casos de prueba del cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/84333dc/docs/pruebas/CU08-casos-prueba-cliente.md).

#### Observaciones y estado

Se han superado las 287 pruebas específicas asociadas
al CU08 y las 2611 pruebas globales del sistema, sin fallos,
errores ni pruebas omitidas.

Las coberturas globales y específicas superan los objetivos
establecidos en el Plan de Gestión de la Calidad.

Durante el desarrollo se han corregido incidencias relacionadas
con la actualización de componentes Swing, el lanzamiento
de consultas asíncronas y la ejecución de las pruebas.

El servidor y el cliente se han integrado en develop el
06/12/2026 mediante las PR #120 y #121, respectivamente.
Ambas fusiones han sido realizadas por Ana-NH y las
comprobaciones de integración continua han sido superadas.

El esfuerzo real aproximado ha sido de 1 hora para el
servidor y 2 horas para el cliente, con un total de 3 horas
y un coste estimado de 75 €. Estos datos se encuentran
registrados en la página [[Planificación]].

La persistencia y los proveedores utilizados en las pruebas
corresponden a un entorno simulado con datos sintéticos.
Queda pendiente la acreditación de una fuente real de
identidad profesional.

También quedan pendientes el análisis oficial de SonarQube,
la actualización del modelo general de Visual Paradigm,
la confirmación de la revisión humana independiente y
la coordinación definitiva del versionado con el equipo.

Los resultados de cobertura y pruebas corresponden a las
verificaciones realizadas en las ramas de trabajo antes
de su integración en develop.

### 7.10. CU09 — Crear y consultar informes e imágenes médicas

#### Datos generales

| Campo | Valor |
|---|---|
| Fecha de verificación | 06/12/2026 |
| Requisito y actor | RF09 · Médico |
| Fase, iteración y release objetivo | Construcción · iteración 4 replanificada · v0.4.0 |
| Rama y base | `feature/CU09-servidor` · `1b48cfa` |
| Versiones Maven | Servidor `1.6.0-SNAPSHOT` · contratos `0.6.0-SNAPSHOT` · cliente `1.11.0-SNAPSHOT` · padre `0.1.0-SNAPSHOT` |

[Issue original #16](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/16) · [Issue servidor #112](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/112) · [PR #113](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/113) · [Diseño `2754ca2`](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/2754ca26dc7988f224058f0cfe06b4c85771823c) · [Implementación `a958783`](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/a95878318e9ca8832259504cd3939cc5d151185a) · [CI #111](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47642127488)

#### Servidor

##### Diseño y técnicas de prueba

El catálogo contiene 51 casos dirigidos inicialmente diseñados. Surefire registró 94 invocaciones dirigidas y 20 filas Pairwise, para **114 ejecuciones superadas** con cero fallos, errores y omisiones. Las particiones de equivalencia separan identidades, permisos, entradas y estados válidos e inválidos. Los valores límite ejercitan texto, dimensiones, bytes, cuotas y plazos. Each-Use verifica cada nivel y Pairwise las combinaciones de dos factores. La concurrencia usa barreras deterministas. La inyección de fallos comprueba que las escrituras rechazadas conservan el estado. La integración usa los servicios reales del montaje sintético y la regresión ejecuta el reactor completo.

##### Trazabilidad

| Evidencia | Casos o familias del catálogo |
|---|---|
| Autenticación, autorización, identidad profesional canónica y listado de pruebas accesibles | A01–A06, B01–B04, PW-A |
| Aislamiento de datos clínicos y acceso por identificadores ajenos | A05–A06, G02, J01, K03 |
| Creación y consulta de informes, normalización, reintentos y disponibilidad derivada | C01–C04, D01–D02, E01–E02, K01, PW-R |
| Incorporación y recuperación DICOM, procedencia, estructura y píxeles | F01–F02, G01–G03, H01–H05, J01–J02, O02, PW-D |
| Límites, duplicados, consistencia y fallos de proveedor o persistencia | I01–I05, K01–K03, L01–L03, M01–M04 |
| Expiración, revocación y sustitución de identidad antes de publicar | N01–N02 |
| Integración CU00–CU06–CU10–CU09 y regresión | O01–O02, P01–P02 y reactor completo |

##### Each-Use y Pairwise

Each-Use cubrió **83/83 niveles (100 %)**. Los pares factibles se comprobaron sobre las filas superadas.

| Matriz | Exhaustivas | Filas ejecutadas | Pares cubiertos |
|---|---:|---:|---:|
| PW-A | 24 | 12 | 26/26 |
| PW-R | 8 | 4 | 12/12 |
| PW-D | 8 | 4 | 12/12 |
| **Total** | **40** | **20** | **50/50** |

Cobertura Pairwise del 100 %. JaCoCo específico del servidor CU09 registró 390/423 líneas (92,20 %) y 215/262 ramas (82,06 %). Las cifras del reactor, CPD y las evidencias globales quedan en el [apartado 5.26](#526-evidencias-globales-del-06122026--cu09-servidor).

##### Auditoría y diagramas

Se endureció la validación de la longitud de metainformación Part 10 y se añadieron dos regresiones DICOM para los límites declarados incoherentes, además de la prueba de desempate por identificador con fechas iguales. El reactor final en el repositorio original pasó después del versionado, sin advertencias de compilación. `git diff --check` terminó correctamente durante la auditoría. Los ocho diagramas se elaboraron, validaron y renderizaron con PlantUML 1.2025.10.

[Especificación de diseño](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a95878318e9ca8832259504cd3939cc5d151185a/docs/diagramas/CU09-diseno-servidor.md) · [Diagramas PlantUML](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a95878318e9ca8832259504cd3939cc5d151185a/docs/diagramas/CU09-diseno-servidor.puml) · [Catálogo de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a95878318e9ca8832259504cd3939cc5d151185a/docs/pruebas/CU09-casos-prueba.md)

##### Observaciones y estado

El servidor usa datos sintéticos, repositorios en memoria y un proveedor sintético sin conexión con hospitales reales. El perfil DICOM admitido se limita al subconjunto descrito en el diseño. La PR #113 se integró en develop y la CI fue satisfactoria. El cliente se integró posteriormente mediante la PR #115. Ambas etapas forman parte de la [release v0.4.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.4.0), publicada el 07/12/2026.

Quedan pendientes la ratificación de la política de autorización, la acreditación de una fuente profesional canónica real, la política para bajas e históricos y la ratificación del perfil y los límites DICOM. También quedan pendientes la aceptación de `dcm4che-core:5.34.3` y la ratificación de su licencia, la comprobación mediante SonarQube, la actualización de Visual Paradigm, el registro del esfuerzo real y la auditoría humana independiente. El servidor se integró mediante #113 (e01e60e) y el cliente Swing mediante #115 (1ac80fd).

#### Cliente

##### Datos generales

| Campo | Valor |
|---|---|
| Requisito y actor | RF09 · Médico |
| Fase | Construcción · Iteración 4 · v0.4.0 |
| Fecha y rama | 06/12/2026 · feature/CU09-cliente |
| Seguimiento | #16 · #114 · PR #115 |
| Entorno | Maven 3.10.0 · Temurin 21.0.4 · mvn -Djava.awt.headless=true clean verify |
| Versiones SNAPSHOT | Padre 0.1.0 · Contratos 0.6.0 · Cliente 1.12.0 · Servidor 1.6.0 |

##### Diseño de pruebas y trazabilidad

RF09 comprende la selección de pruebas, la incorporación del informe por el médico realizador y la consulta de imágenes por el solicitante. El controlador cubre permisos, actualización, validación y errores del proveedor. El visor cubre presentación y zoom. Las 80 ejecuciones adicionales se suman a las 114 de servidor para un total específico de 194.

| Clase o grupo | Módulo | Ejecuciones |
|---|---|---:|
| ControladorInformesImagenesTest | Cliente | 59 |
| VisorImagenDicomTest | Cliente | 18 |
| InformesImagenesClienteCu09IntegracionTest | Servidor | 3 |

##### Each-Use y Pairwise

| Matriz | Filas | Niveles | Pares |
|---|---:|---:|---:|
| PW-S · rol, selección, presencia y refresco | 6 | — | 16 |
| PW-I · longitud 1 y 4096, blancos y CRLF | 4 | — | 12 |
| PW-M · imágenes y fallos del proveedor | 4 | — | 12 |
| PW-V · geometría y zoom | 4 | — | 12 |
| Total | 18 | 25/25 | 52/52 |

##### Resultados Surefire

Los totales incluyen la regresión de otros casos de uso. Las pruebas específicas ya están contabilizadas en su módulo.

| Ámbito | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| Cliente | 900 | 0 | 0 | 0 |
| Servidor | 1424 | 0 | 0 | 0 |
| Total | 2324 | 0 | 0 | 0 |

##### Cobertura JaCoCo

| Ámbito | Líneas cubiertas | Ramas cubiertas |
|---|---:|---:|
| Cliente | 4462/4748 (93,98 %) | 1537/1890 (81,32 %) |
| Servidor | 1919/2012 (95,38 %) | 899/1028 (87,45 %) |
| Global | 6381/6760 (94,39 %) | 2436/2918 (83,48 %) |
| Archivos nuevos de cliente | 609/678 (89,82 %) | 319/432 (73,84 %) |

##### Pruebas de integración

INT-01 e INT-02 comparten el recorrido en el que el realizador incorpora el informe, el solicitante lo consulta y se deniega el acceso a un tercero. Dos variantes comprueban la invalidación de sesión durante la lectura. INT-03 se contrasta también con los casos de concurrencia. No hay correspondencia uno a uno entre identificadores y ejecuciones.

##### Duplicación CPD

Maven PMD CPD 3.26.0. El recuento histórico incluye líneas físicas en blanco y comentarios. Cliente 38/8780, servidor 0/5328 y contratos 0/635. El global ponderado es 38/14743 (0,258 %, inferior al 3 %). Las coincidencias anteriores afectan a VistaGestionIntegraciones y VistaGestionPacientes.

##### Verificación gráfica

| Caso | Estado documentado |
|---|---|
| MAN-01 | Parcial. Acceso y listado acreditados. Falta entrar como R, comprobar que el listado solo contiene sus pruebas y seleccionar una para verificar el detalle correspondiente. |
| MAN-02 | Parcial. Consulta comunicada. Falta confirmar blancos, cancelación, alta válida y solo lectura. |
| MAN-03 | Parcial. Visualización comunicada. Falta confirmar incorporación, metadatos y correspondencia del patrón con el fixture. |
| MAN-04 | Parcial. Controles de zoom y ajuste acreditados. Falta abrir la imagen rectangular, comprobar su proporción al ajustar y redimensionar, llegar al 400 % y al 25 %, y volver a Ajustar. |
| MAN-05 | Pendiente. Falta confirmar identidad solicitante, ambas lecturas y altas deshabilitadas. |
| MAN-06 | Pendiente. Falta confirmar el médico sin pruebas y el refresco del listado vacío. |
| MAN-07 | Pendiente. Falta confirmar vuelta, reentrada, cierre y limpieza tras acceder con X. |
| MAN-08 | Pendiente. Falta confirmar reentrada con escritura retenida y efecto único tras liberar. |
| MAN-09 | Pendiente. Falta confirmar el mensaje, la continuidad de sesión y el refresco después del fallo del proveedor. |

**Evidencias gráficas recuperadas del cliente CU09** (ilustran los recorridos parciales; no acreditan por sí solas la totalidad de MAN-01 a MAN-04).

**Acceso desde el área médica:**

![CU09 — Acceso médico](evidencias/CU09/CU09-cliente-acceso-medico.webp)

**Consulta de informe:**

![CU09 — Consulta de informe](evidencias/CU09/CU09-cliente-consulta-informe.webp)

**Visualización DICOM:**

![CU09 — Visor DICOM](evidencias/CU09/CU09-cliente-visor-dicom.png)

##### Integración continua

[Actions #112](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/47656442352) finalizó correctamente sobre la fusión temporal ae0b494. La [PR #115](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/115) integró 0c3a715 en develop mediante 1ac80fd. No consta aprobación formal.

##### Defectos

Ante una escritura de resultado incierto, el cliente bloquea el reintento hasta releer el estado. También se documentaron ajustes de fechas, ayudas, ordenación y mnemónicos con pruebas de regresión (§8).

##### Estado de implementación

Cliente integrado. Las cuatro verificaciones parciales y las cinco pendientes siguen abiertas. Las capturas del §5.26 corresponden al servidor y las del §5.27 al cierre del cliente.

##### Esfuerzo y coste

No consta imputación específica del cliente en Planificación. Quedan sin cuantificar las horas y el coste real.

##### Observaciones y limitaciones

El entorno sintético no acredita la conexión hospitalaria ni la identidad profesional real. Quedan pendientes el perfil DICOM, la licencia y las comprobaciones de SonarQube y Visual Paradigm. Véanse el [catálogo](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/0c3a715/docs/pruebas/CU09-casos-prueba-cliente.md) y el [diseño](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/0c3a715/docs/diagramas/CU09-diseno-cliente.md).

### 7.11. CU10 — Registrar la realización de la prueba e incidencias

#### Datos generales

| Campo | Valor |
|---|---|
| Fecha | 05/12/2026 |
| Requisito funcional | RF10 |
| Actor | Médico |
| Módulo | Servidor |
| Versión del servidor | 1.5.0-SNAPSHOT |
| Versión de contratos | 0.5.0-SNAPSHOT |
| Release objetivo | v0.4.0 |
| Fase | Construcción |
| Iteración | 4 |
| Tipo de actuación | Implementación de nueva funcionalidad |
| Rama | `feature/CU10-servidor` |
| Inicio real | 05/12/2026, 20:14:38 (Europe/Madrid) |
| Decisiones arquitectónicas | D-002, D-004, D-005, D-008, D-0012, D-0013; D-0014 como propuesta |
| Issue original | [#17](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/17) |
| Issue de implementación | [#107](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/107) |
| Pull Request | [#108](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/108) |

#### Objetivo

Verificar que el médico autenticado puede consultar las citas asignadas a su agenda y registrar una única realización por cita, con incidencias opcionales, manteniendo la coherencia entre cita, solicitud, hueco y prueba realizada. Comprobar autorización, selección observada, catálogo, restricciones temporales, restauración ante fallos y concurrencia.

#### Servidor

##### Diseño de pruebas

- [CU10-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/3713ec3ffce9651068bdbf08ebffc8447ae59ed2/docs/diagramas/CU10-diseno-servidor.puml).
- [CU10-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/3713ec3ffce9651068bdbf08ebffc8447ae59ed2/docs/pruebas/CU10-casos-prueba.md).

Se han aplicado clases de equivalencia, análisis de valores límite, Each-Use, Pairwise, transiciones de estado, inyección de fallos, concurrencia, integración y regresión. Se han validado y renderizado cinco diagramas PlantUML.

##### Trazabilidad y resultados de Surefire

| Clase de pruebas | Nuevas ejecuciones | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| GestionRealizacionPruebasAdaptadorTest | 41 | 0 | 0 | 0 |
| ServicioRealizacionPruebasTest | 80 | 0 | 0 | 0 |
| RepositorioPruebasRealizadasTest | 3 | 0 | 0 | 0 |
| CompatibilidadPruebaRealizadaCu10Test | 2 | 0 | 0 | 0 |
| RestauracionRealizacionPruebasTest | 6 | 0 | 0 | 0 |
| ConcurrenciaRealizacionPruebasTest | 6 | 0 | 0 | 0 |
| RealizacionPruebasCu10IntegracionTest | 3 | 0 | 0 | 0 |
| **Total** | **141** | **0** | **0** | **0** |

<img width="1073" height="137" alt="image" src="https://github.com/user-attachments/assets/f2d40b06-431b-4f2f-a5da-2aed453ccca6" />


La trazabilidad detallada RF10–caso de prueba–JUnit se encuentra en el documento de pruebas del servidor. Las tres ejecuciones de integración están incluidas en las 141 nuevas pruebas y estas en las 2007 ejecuciones globales del apartado 5.18.

##### Each-Use y Pairwise

| Matriz | Combinaciones exhaustivas | Filas ejecutadas | Pares cubiertos | Cobertura |
|---|---:|---:|---:|---:|
| Registro de realización | 36 | 9 | 37/37 | 100 % |

Factores: estado de la cita, instante de registro, incidencias y estado activo/inactivo del paciente. Los niveles Each-Use se ejercitan mediante los casos diseñados. La cobertura de pares es independiente de JaCoCo.

##### Resultados de JaCoCo

| Clase | Líneas cubiertas | Ramas cubiertas |
|---|---:|---:|
| ServicioRealizacionPruebas | 80/82 | 84/88 |
| GestionRealizacionPruebasAdaptador | 27/27 | 6/6 |
| RepositorioPruebasRealizadas | 19/20 | 8/10 |
| ConRealizacionPruebas | 6/6 | No aplica |
| **Total de cuatro clases medidas** | **132/135 (97,78 %)** | **98/104 (94,23 %)** |
<img width="1452" height="458" alt="image" src="https://github.com/user-attachments/assets/959c28d3-d36a-4d37-880a-029aae6ead69" />
<img width="1500" height="246" alt="image" src="https://github.com/user-attachments/assets/6b742912-7115-43b5-b00d-5100b718240b" />
<img width="1113" height="282" alt="image" src="https://github.com/user-attachments/assets/dfffa852-6234-4a1c-9cea-56691870429e" />
<img width="1451" height="106" alt="image" src="https://github.com/user-attachments/assets/d8c65788-2ca6-4807-a3c5-07cdaca74d4b" />



##### Consistencia, concurrencia e integración

| Escenario | Resultado |
|---|---|
| Consulta de citas propias y autorización por sesión e identidad profesional | Superado |
| Registro único, selección observada y catálogo validado | Superado |
| Transición de cita y solicitud a REALIZADA; conservación del hueco OCUPADO | Superado |
| Restauración ante fallos parciales recuperables | 6/6 |
| Concurrencia | 6/6 |
| Integración entre servicios reales | 3/3 |

Se reutilizan repositorios compartidos y la coordinación en el orden agendas → solicitudes → citas → realizaciones. Se conserva el modelo histórico de `PruebaRealizada` y se prepara la lectura compartida para otros casos de uso.

##### Cumplimiento de los criterios de calidad

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---:|---:|---|
| Pruebas nuevas superadas | 100 % | 141/141 | Sí |
| Fallos, errores y omitidas | 0 | 0 | Sí |
| Líneas | 75 % | 97,78 % | Sí |
| Ramas | 65 % | 94,23 % | Sí |
| Objetivo adicional de líneas | > 80 % | 97,78 % | Sí |
| Duplicación servidor | < 3 % | 0,00 % | Sí |
| Integración continua | Correcta | SUCCESS (#104) | Sí |
| Revisión humana independiente | Realizada | Sin aprobación formal acreditada | Pendiente de acreditar |

##### Defectos detectados y corregidos

Durante la revisión se corrigieron el tratamiento de horas locales ambiguas o inexistentes, el manejo de respuestas nulas y excepciones de los proveedores, y se precisaron las restricciones del catálogo dentro de la sección crítica, las excepciones públicas y la representación de la restauración. Se verificaron mediante las pruebas específicas y la regresión.

##### Trazabilidad de commits

- `8482003`: diseño del servidor.
- `e002ee9`: implementación.
- `8a756e2`: diseño de pruebas.
- `6cb7ac6`: implementación de pruebas.
- `2c0da93`: versionado.
- `3713ec3`: documentación final publicada.
- `3e0871d`: integración mediante PR #108.

##### Observaciones y estado

He utilizado Codex como asistencia para inspección, propuesta de alternativas, implementación, pruebas y documentación. El servidor está integrado en `develop` desde el 05/12/2026, con CI satisfactoria. No consta aprobación formal independiente en la revisión consultada.

La fecha de realización corresponde al momento de registro en servidor. Se rechazan horas locales programadas ambiguas o inexistentes. La selección observada no distingue una reprogramación seguida de retorno a los mismos valores. La persistencia es en memoria; los proveedores reales de identidad y catálogo y la coordinación definitiva con CU03, CU08 y CU09 siguen pendientes. D-0014 continúa siendo una propuesta pendiente de ratificación. La actualización del modelo general de Visual Paradigm y el esfuerzo real quedan pendientes de acreditación.

#### Cliente — 06/12/2026

##### Datos generales

| Campo | Valor |
|---|---|
| Requisito | RF10 |
| Actor | Médico |
| Fase / iteración | Construcción / 4 |
| Release objetivo | v0.4.0 |
| Versión cliente | 1.11.0-SNAPSHOT |
| Versión servidor | 1.5.0-SNAPSHOT |
| Versión contratos | 0.5.0-SNAPSHOT |
| Rama | `feature/CU10-cliente` |
| Inicio real | 05/12/2026, 22:55:54 (Europe/Madrid) |
| Issue | [#109](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/109) |
| PR | [#110](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/110) |
| Commit publicado | `feb3451` |
| Decisiones | D-0012, D-0013; D-0014 como propuesta |

##### Objetivo y diseño de pruebas

Verificar el acceso desde el área médica, la consulta por fecha, selección de citas propias, registro con y sin incidencias, confirmación previa, actualización del listado, manejo de errores y limpieza de datos al salir o cerrar sesión. Se comprueba la delegación al servicio real mediante contratos compartidos, la ejecución fuera del EDT y el descarte de respuestas obsoletas.

- [CU10-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/feb3451250537be31336c090c75d58a0e15b43f2/docs/diagramas/CU10-diseno-cliente.puml).
- [CU10-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/feb3451250537be31336c090c75d58a0e15b43f2/docs/pruebas/CU10-casos-prueba-cliente.md).

El diseño contiene 63 casos automatizados previstos y cinco recorridos manuales. Se validaron y renderizaron seis diagramas PlantUML. Se aplicaron clases de equivalencia, valores límite, Each-Use, Pairwise, transiciones de estado, asincronía, concurrencia, integración y regresión.

##### Trazabilidad y resultados de Surefire

| Clase de pruebas | Módulo | Nuevas ejecuciones superadas | Casos del diseño |
|---|---|---:|---|
| AplicacionClienteRealizacionPruebasTest | Cliente | 5 | CP-A-02, CP-A-07 a CP-A-09 |
| AutenticacionRealizacionPruebasTest | Cliente | 8 | CP-A-01, CP-A-03, CP-A-05, CP-A-06 |
| ConcurrenciaRealizacionPruebasClienteTest | Cliente | 24 | CP-X-01 a CP-X-07, CP-X-09 |
| ControladorRealizacionPruebasTest | Cliente | 75 | CP-A-04, CP-C-01 a CP-C-07, CP-S-02 a CP-S-05, CP-R-01 a CP-R-08, CP-F-01 a CP-F-04, CP-X-08, PW-C y PW-R |
| EstadoRealizacionPruebasTest | Cliente | 2 | CP-C-07, CP-S-01, CP-S-02 |
| NavegadorRealizacionPruebasTest | Cliente | 1 | CP-A-07, CP-A-08 |
| VistaRealizacionPruebasTest | Cliente | 3 | CP-S-01, CP-S-05, CP-S-06 |
| RealizacionPruebasClienteCu10IntegracionTest | Servidor | 5 | CP-INT-01 a CP-INT-04 |
| **Total** | | **123** | |
<img width="1146" height="152" alt="image" src="https://github.com/user-attachments/assets/db630973-ea0b-41fb-9ff0-f1925d1a5fa6" />
<img width="1138" height="52" alt="image" src="https://github.com/user-attachments/assets/0866014e-55cb-4072-a56c-d9a668b0baf8" />


Cero fallos, errores y omisiones. Las 118 ejecuciones del módulo cliente y las cinco de integración están incluidas en las 2130 pruebas globales del apartado 5.25. CP-REG-01 se acredita mediante la ejecución del reactor completo.

##### Each-Use y Pairwise

| Matriz | Combinaciones factibles | Filas ejecutadas | Pares cubiertos | Cobertura |
|---|---:|---:|---:|---:|
| PW-C — Consulta | 12 | 6 | 16/16 | 100 % |
| PW-R — Registro | 18 | 9 | 21/21 | 100 % |
| **Total** | **30** | **15** | **37/37** | **100 %** |

Se han ejercitado los niveles de los 12 factores Each-Use. La comprobación de JUnit reconstruye los pares de las filas ejecutadas y verifica la cobertura de las matrices, independiente de JaCoCo.

##### Resultados de JaCoCo

| Clase | Líneas cubiertas | Ramas cubiertas |
|---|---:|---:|
| VistaRealizacionPruebas | 120/131 (91,60 %) | 22/26 (84,62 %) |
| EstadoRealizacionPruebas | 52/52 (100 %) | 16/16 (100 %) |
| ControladorRealizacionPruebas | 190/197 (96,45 %) | 111/132 (84,09 %) |
| **Total clases propias CU10 cliente** | **362/380 (95,26 %)** | **149/174 (85,63 %)** |

Los contadores incluyen clases internas. Los componentes comunes se contabilizan por separado (clases principales):

| Componente | Líneas cubiertas | Ramas cubiertas |
|---|---:|---:|
| AplicacionCliente | 172/188 | 32/40 |
| ControladorAutenticacion | 141/153 | 91/104 |
| NavegadorAplicacion | 351/371 | 117/156 |

Las ramas no cubiertas incluyen aspectos del diálogo nativo en headless, interrupción o cancelación de SwingWorker, llamadas al ciclo de vida fuera del EDT y determinadas comprobaciones defensivas.

##### Concurrencia e integración cliente-servidor

Se superaron los nueve escenarios de concurrencia diseñados, incluyendo doble envío, reentrada modal, salida y vuelta con registro pendiente y descarte de respuestas tardías. CP-X-04 acredita el descarte de la respuesta en el controlador tras invalidar el contexto; la revocación y el retorno al login se verificaron en pruebas separadas.

Los cuatro recorridos CP-INT-01 a CP-INT-04 se superaron en cinco ejecuciones. Se comprobaron consultas de citas propias, registros con y sin incidencias, selección obsoleta y revocación. CP-INT-01 utiliza `AplicacionCliente` y `ConRealizacionPruebas`; los restantes montajes emplean los servicios, sesiones y repositorios reales para inspeccionar los almacenes compartidos.

##### Cumplimiento de los criterios de calidad

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---:|---:|---|
| Pruebas automáticas nuevas | 100 % | 123/123 | Sí |
| Fallos, errores y omitidas | 0 | 0 | Sí |
| Líneas cliente CU10 | 75 % | 95,26 % | Sí |
| Ramas cliente CU10 | 65 % | 85,63 % | Sí |
| Objetivo adicional de líneas | > 80 % | 95,26 % | Sí |
| Duplicación global cliente | < 3 % | 0,59 % | Sí |
| Integración continua | Correcta | SUCCESS (#106) | Sí |
| Verificación manual | Realizada | 5/5 | Sí |
| Revisión humana independiente | Realizada | Pendiente | Pendiente |

##### Verificación gráfica

Se ha incorporado el lanzador [DemoRealizacionPruebasCu10.java](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/feb3451250537be31336c090c75d58a0e15b43f2/servidor/src/test/java/es/uclm/esi/iso2/integracion/cu10/DemoRealizacionPruebasCu10.java), en las fuentes de prueba del servidor. Emplea servicios, sesiones y repositorios reales con SSO, identidad profesional y catálogo sintéticos, y reloj clínico controlado. Conserva el diálogo Swing nativo y la ejecución habitual mediante SwingWorker.

| Caso | Comprobación | Resultado |
|---|---|---|
| MAN-01 | Acceso médico, consulta de citas propias y presentación | Superado |
| MAN-02 | Cancelación, confirmación y registro con incidencias | Superado |
| MAN-03 | Registro sin incidencias y refresco | Superado |
| MAN-04 | Fecha inválida, selección obsoleta y recuperación | Superado |
| MAN-05 | Salida, limpieza de datos, cierre de sesión y restricción por rol | Superado |

Los cinco recorridos han sido confirmados por la responsable. Las instrucciones y datos sintéticos se recogen en el documento de pruebas. 
**Evidecia grafica - Aceeso desde el área de médico
<img width="766" height="907" alt="image" src="https://github.com/user-attachments/assets/7ffa0f61-773d-4cb0-9602-9ccfd36e25f9" />

**Evidencia gráfica — Consulta de citas asignadas:**
<img width="765" height="827" alt="image" src="https://github.com/user-attachments/assets/af5e010a-3cff-4062-ae9b-73674ba32547" />
**Evidencia gráfica — Diálogo de confirmación:**
<img width="753" height="860" alt="image" src="https://github.com/user-attachments/assets/28a55ed5-8ed5-4171-b94f-e00f135059a4" />

**Evidencia gráfica — Registro con incidencias:**
<img width="763" height="865" alt="image" src="https://github.com/user-attachments/assets/e59dca9b-6b79-4527-919e-0f30a0c93769" />

**Evidencia gráfica — Registro sin incidencias:**
<img width="765" height="846" alt="image" src="https://github.com/user-attachments/assets/3b32d27a-06a6-4de8-aa26-7ae5b7077e73" />

**Evidencia gráfica — Validación de fecha incorrecta:**
<img width="606" height="837" alt="image" src="https://github.com/user-attachments/assets/1e4ee97d-4722-4149-ad73-e1b07d17084a" />


**Evidencia gráfica — Rechazo de selección obsoleta:**
Hacemos por la terminal la operación y al intentarla hacer de nuevo en la interfaz lo rechaza
<img width="638" height="135" alt="image" src="https://github.com/user-attachments/assets/bc5c29ac-217d-4394-b7ec-9c78002a9d35" />

<img width="592" height="801" alt="image" src="https://github.com/user-attachments/assets/4c03404c-9c6d-4311-bb2b-b137afa2dbf0" />

**Evidencia gráfica — Limpieza del formulario:**
Si no guardo algo, al salir se limpia
<img width="613" height="872" alt="image" src="https://github.com/user-attachments/assets/1aee84ef-d26d-445d-87dc-249456903381" />
<img width="615" height="867" alt="image" src="https://github.com/user-attachments/assets/1ebb8e65-4b96-4d90-abb5-472420aa015a" />


**Evidencia gráfica — Cierre de sesión:**
<img width="467" height="577" alt="image" src="https://github.com/user-attachments/assets/e944f98c-0a97-430d-b49b-e3ff3bf18230" />


##### Defectos detectados y corregidos

Se corrigieron cinco hallazgos de la auditoría: bloqueo del estado CONFIRMANDO ante fallo del diálogo, aceptación de citas incoherentes, interpretación HTML en componentes Swing, clasificación incorrecta de fallos de lanzamiento de workers y tratamiento incorrecto de excepciones al vincular el contrato. Se incorporaron pruebas de regresión para estos escenarios.

Se autorizaron dos puntos de inyección mínimos: `Predicate<CitaRealizacionDto>` para la confirmación y `Consumer<SwingWorker<?, ?>>` para el lanzamiento. Los constructores originales conservan el comportamiento de producción. Se actualizaron y validaron los diagramas. Durante las pruebas se corrigió además una espera del test de login dependiente de una etiqueta cambiante. La compilación incremental del lanzador presentó una incidencia de resolución de tipos, resuelta mediante recompilación limpia. No se confirmó un defecto funcional adicional de producción.

##### Trazabilidad de commits

- `7b6bd8a`: diseño MVC.
- `f84130b`: implementación auditada.
- `8158544`: diseño de pruebas.
- `b85b3bb`: pruebas y mejoras de testabilidad.
- `d4527e9`: demostración gráfica.
- `feb3451`: estado final publicado, con versionado y documentación.

##### Observaciones y estado

He utilizado Codex como asistencia durante el análisis, diseño, implementación, pruebas y documentación. El cliente está implementado, versionado y verificado localmente. El PR #110 está abierto para revisión, con CI satisfactoria. No se considera cerrada la integración del cliente hasta su fusión y aceptación.

La integración se realiza en una misma JVM, con persistencia en memoria. Sigue pendiente conectar los proveedores reales de identidad profesional y catálogo. El contrato agrupa motivos de rechazo y no establece un plazo máximo de espera; una operación que no finaliza puede mantener bloqueado el registro. Una consulta posterior no acredita por sí sola el resultado de un registro incierto. Quedan pendientes de acreditación la revisión independiente, la actualización del modelo general de Visual Paradigm y el esfuerzo real.

**Actualización del estado de integración.** La PR #110 del cliente se integró en develop (1b48cfa). Las menciones anteriores a la fusión pendiente corresponden al momento de las pruebas.

### 7.12. CU12 — Gestión de pacientes

#### Datos generales

| Campo | Valor |
|---|---|
| Fecha | 01/12/2026 |
| Requisito funcional | RF12 |
| Módulo | Servidor |
| Versión durante las pruebas | 1.0.0-SNAPSHOT |
| Release objetivo | v0.1.0 |
| Fase | Elaboración |
| Iteración | 1 |
| Tipo de actuación | Refactorización |
| Rama | `bugfix/CU12-refactor-servicio` |
| Decisión arquitectónica | D-0012 |
| Clases bajo prueba | `GestionPacientesAdministrativoImpl`, `Paciente` y `RepositorioPacientes` |
| Clases de pruebas | `GestionPacientesAdministrativoTest`, `PacienteTest` y `RepositorioPacientesTest` |
| Dependencia externa simulada | Ninguna |
| Commit de diseño | `d1745bd` |
| Commit de implementación | `f24484f` |
| Commit de diseño de pruebas | `b280b0c` |
| Commit de implementación de pruebas | `d88be41` |
| Issue | [#63](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/63) |
| Pull Request | [#65](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/65) |

#### Objetivo

Verificar el funcionamiento del servicio real de gestión de pacientes, comprobando las operaciones de alta, modificación, baja lógica y consulta por DNI.

Se pretende garantizar el cumplimiento del contrato original del CU12, la validación de los datos obligatorios, la conservación de la información ante operaciones incorrectas y la ausencia de regresiones tras la refactorización.

#### Servidor

##### Diseño de pruebas

El diseño del servidor se encuentra en:

`docs/diagramas/CU12-diseno-servidor.puml`

El diseño de pruebas y su trazabilidad se encuentran en:

`docs/pruebas/CU12-casos-prueba.md`

Se han utilizado las siguientes técnicas:

- Clases de equivalencia.
- Análisis de valores límite.
- Each-use.
- Pairwise binario.
- Escenarios normales y alternativos.
- Pruebas de regresión.
- Cobertura de líneas y ramas.

Se han cubierto los casos CP-01 a CP-40 y las combinaciones PW-01 a PW-08 mediante 108 ejecuciones de pruebas.

Las ocho combinaciones Pairwise se han ejecutado tanto para el alta como para la modificación de pacientes.

La matriz Pairwise cubre las 60 combinaciones binarias de validez correspondientes a las 15 parejas de parámetros. Al distinguir todas las clases de equivalencia, la matriz cubre 60 de las 200 combinaciones posibles.

Las entradas nulas, vacías y en blanco se comprueban adicionalmente mediante Each-use.

##### Trazabilidad de las pruebas

| Casos de prueba | Operación o componente | Clase de pruebas |
|---|---|---|
| CP-01 a CP-10 | Alta de pacientes | GestionPacientesAdministrativoTest |
| CP-11 a CP-20 | Modificación de pacientes | GestionPacientesAdministrativoTest |
| CP-21 a CP-24 | Baja lógica | GestionPacientesAdministrativoTest |
| CP-25 a CP-28 | Consulta de pacientes | GestionPacientesAdministrativoTest |
| PW-01 a PW-08 | Pairwise de alta y modificación | GestionPacientesAdministrativoTest |
| CP-29 a CP-35 y CP-40 | Entidad Paciente | PacienteTest |
| CP-36 a CP-39 | Repositorio de pacientes | RepositorioPacientesTest |

Los identificadores de los casos de prueba se incluyen en las anotaciones `@DisplayName` y en los nombres de las invocaciones parametrizadas de JUnit.

##### Resultados de Surefire

| Indicador | Resultado |
|---|---|
| Pruebas ejecutadas | 108 |
| Pruebas superadas | 108 |
| Fallos | 0 |
| Errores | 0 |
| Pruebas omitidas | 0 |
| Tiempo de ejecución acumulado de las tres clases de pruebas | 0,206 s |

Resultados por clase:

| Clase de pruebas | Ejecutadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| GestionPacientesAdministrativoTest | 69 | 0 | 0 | 0 |
| PacienteTest | 35 | 0 | 0 | 0 |
| RepositorioPacientesTest | 4 | 0 | 0 | 0 |
| **Total CU12** | **108** | **0** | **0** | **0** |

Evidencia de Surefire:

<img width="1016" height="53" alt="image" src="https://github.com/user-attachments/assets/dfe2f169-d359-4d53-a9a5-5948008be1ba" />


##### Resultados de JaCoCo

| Indicador | Elementos cubiertos | Cobertura |
|---|---|---|
| Líneas | 109/109 | 100 % |
| Ramas | 58/58 | 100 % |
| Métodos | 28/28 | 100 % |
| Clases | 3/3 | 100 % |

Cobertura por clase:

| Clase | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| GestionPacientesAdministrativoImpl | 47/47 | 100 % | 14/14 | 100 % |
| Paciente | 55/55 | 100 % | 44/44 | 100 % |
| RepositorioPacientes | 7/7 | 100 % | No aplica | No aplica |
| **Total CU12** | **109/109** | **100 %** | **58/58** | **100 %** |

El repositorio no contiene estructuras condicionales que generen ramas contabilizadas por JaCoCo.

Evidencia de JaCoCo — Servicio:

<img width="1103" height="125" alt="image" src="https://github.com/user-attachments/assets/fc4b7e76-d569-44bb-92a5-0f0af4ccd4bf" />


Evidencia de JaCoCo — Modelo:

<img width="953" height="126" alt="image" src="https://github.com/user-attachments/assets/30cb7926-6a94-4fd4-93cc-6ec32475d8e8" />


Evidencia de JaCoCo — Persistencia:
<img width="1042" height="117" alt="image" src="https://github.com/user-attachments/assets/7e07cbfa-0d46-46ea-b4e9-5cebd501b9e7" />

##### Cumplimiento de los criterios de calidad

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---|---|---|
| Pruebas superadas | 100 % | 100 % | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Pruebas omitidas | 0 | 0 | Sí |
| Cobertura de líneas | 75 % | 100 % | Sí |
| Cobertura de ramas | 65 % | 100 % | Sí |
| Objetivo de cobertura de líneas | > 80 % | 100 % | Sí |
| Duplicación | < 3 % | No medida | Pendiente |

##### Observaciones

- Se ha sustituido el Mock del caso de uso por un servicio real.
- Se ha conservado el contrato original de GestionPacientesAdministrativo.
- Se han separado las responsabilidades en los paquetes modelo, servicio y persistencia.
- Se ha incorporado la inyección del repositorio mediante el constructor del servicio.
- No se necesitan Mocks adicionales, puesto que no existen dependencias externas directas en la implementación actual.
- El repositorio comienza vacío y los datos ficticios se preparan explícitamente en las pruebas.
- Se conservan los escenarios de prueba anteriores.
- Se comprueba que las operaciones rechazadas no alteran los datos almacenados.
- El diseño de pruebas se ha documentado antes de implementar los tests.
- Se han aplicado las técnicas Each-use y Pairwise binario.
- Se ha utilizado Codex como herramienta de asistencia en sustitución de Copilot.
- Durante la primera ejecución se detectó una advertencia de JaCoCo relacionada con las clases compiladas anteriormente. Se resolvió mediante `mvn clean verify`.
- La verificación se ha realizado con JDK 25.0.1 y Maven 3.9.16, utilizando release 21. Queda pendiente comprobar la ejecución con JDK 21.
- La cobertura global del servidor en esta rama alcanza el 78,25 % de líneas y el 67,65 % de ramas, superando los mínimos establecidos.
- No se ha comprobado la persistencia permanente en una base de datos.
- No se ha verificado la autorización administrativa ni la integración con CU00.
- La actualización del modelo general de Visual Paradigm queda pendiente de confirmación por parte de la integrante responsable.

##### Estado

Pruebas unitarias del servicio superadas.

La ejecución de `mvn clean verify`, realizada el 01/12/2026 a las 19:42:04, ha finalizado con BUILD SUCCESS.

El servicio real del CU12 alcanza el 100 % de cobertura de líneas y ramas contabilizadas.

Pendiente de revisión humana independiente e integración en develop mediante Pull Request.

La parte cliente, la autorización administrativa, la persistencia permanente y la integración efectiva con otros componentes quedan fuera del alcance de esta verificación.

##### Actualización del estado del servidor — 02/12/2026

El servicio refactorizado de CU12 se ha integrado en develop
mediante el PR #65. Las 108 pruebas originales se han superado
nuevamente en la ejecución del apartado 5.8 con JDK 21.
Se conserva el informe del 01/12/2026 como evidencia histórica.

#### Cliente — 02/12/2026

##### Datos generales

| Campo | Valor |
|---|---|
| Fecha | 02/12/2026 |
| Requisito funcional | RF12 |
| Módulo | Cliente e integración cliente-servidor |
| Versión del cliente durante las pruebas | 1.1.0-SNAPSHOT |
| Versión del servidor durante las pruebas | 1.0.0-SNAPSHOT |
| Release objetivo | v0.1.0 |
| Fase | Elaboración |
| Iteración | 1 |
| Tipo de actuación | Implementación de nueva funcionalidad |
| Rama | `feature/CU12-cliente` |
| Decisiones arquitectónicas | D-0012 y D-0013 |
| Clases bajo prueba | `VistaGestionPacientes`, `ControladorGestionPacientes`, `EstadoGestionPacientes`, `NavegadorAplicacion` y `GestionPacientesAdaptador` |
| Dependencia externa simulada | Proveedor SSO |
| Issue | [#76](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/76) |
| Commit de referencia de las pruebas | `1234f6b` |
| Pull Request | Pendiente de confirmación de apertura |

##### Objetivo

Verificar el funcionamiento del cliente de gestión de pacientes,
la validación de entradas, la delegación al servicio real del
servidor, el tratamiento de errores y la integración con la sesión
y la navegación de CU00.

Se comprueban las operaciones de consulta, alta, modificación
y baja lógica de pacientes por parte del personal administrativo.

##### Diseño de pruebas

El diseño y la trazabilidad se encuentran en:

    docs/pruebas/CU12-casos-prueba-cliente.md

Se han utilizado las siguientes técnicas:

- Clases de equivalencia.
- Análisis de valores límite.
- Each-use.
- Pairwise.
- Transiciones de estado.
- Pruebas de asincronía y navegación.
- Pruebas de regresión.
- Cobertura de líneas y ramas.

| Matriz Pairwise | Filas | Parejas cubiertas | Cobertura |
|---|---:|---:|---:|
| PW-SA — Alta desde Swing | 27 | 219/219 | 100 % |
| PW-SM — Modificación desde Swing | 18 | 114/114 | 100 % |
| PW-CA — Alta mediante contrato | 31 | 257/257 | 100 % |
| PW-CM — Modificación mediante contrato | 31 | 257/257 | 100 % |

Los porcentajes corresponden a las parejas aplicables según
las clases de equivalencia y restricciones del diseño. No
representan la cobertura de código medida por JaCoCo.

##### Trazabilidad de las pruebas

| Casos de prueba | Componente | Clase de pruebas |
|---|---|---|
| MOD | Estado de presentación | EstadoGestionPacientesTest |
| VIS | Vista Swing | VistaGestionPacientesTest |
| CTL, EU-SW, EU-LIM y PW-SM | Controlador y validación del formulario | ControladorGestionPacientesTest |
| NAV-01 a NAV-06 | Navegación | NavegadorGestionPacientesTest |
| ADP, EU-CT, PW-CA y PW-CM | Contrato y adaptador | GestionPacientesAdaptadorTest |
| INT-01 a INT-06 y PW-SA | Integración cliente-servidor | GestionPacientesCu12IntegracionTest |

Los casos NAV-07 a NAV-09 quedan pendientes de la coordinación
de los cambios en la composición común de la aplicación.

##### Resultados de Surefire

| Clase de pruebas | Ejecutadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| EstadoGestionPacientesTest | 11 | 0 | 0 | 0 |
| VistaGestionPacientesTest | 13 | 0 | 0 | 0 |
| ControladorGestionPacientesTest | 89 | 0 | 0 | 0 |
| NavegadorGestionPacientesTest | 10 | 0 | 0 | 0 |
| **Total cliente CU12** | **123** | **0** | **0** | **0** |
| GestionPacientesAdaptadorTest | 140 | 0 | 0 | 0 |
| GestionPacientesCu12IntegracionTest | 38 | 0 | 0 | 0 |
| **Total nuevas pruebas CU12** | **301** | **0** | **0** | **0** |

Pruebas nuevas superadas: 301/301 (263 unitarias y 38 de integración).

Junto con las 108 pruebas originales del servidor, el total de
pruebas asociadas a CU12 asciende a 409/409. Las pruebas del
adaptador y de integración se ejecutan en el módulo servidor.

Las evidencias numéricas se encuentran en el apartado 5.8 y en
el documento de diseño y resultados de pruebas del cliente.

##### Resultados de JaCoCo

| Alcance | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| Clases propias del cliente CU12 | 301/306 | 98,37 % | 97/102 | 95,10 % |
| Servidor CU12, incluido el adaptador | 128/128 | 100 % | 58/58 | 100 % |

La cobertura específica del cliente corresponde a sus clases
propias de vista, controlador y estado de presentación. La del
servidor incluye adaptador, servicio, entidad y repositorio.
Los resultados globales por módulo se recogen en el apartado 5.8.

##### Pruebas de integración cliente-servidor

Las pruebas se encuentran en `GestionPacientesCu12IntegracionTest`,
dentro de `servidor/src/test/java/es/uclm/esi/iso2/integracion/cu12/`.

| Caso | Descripción | Resultado |
|---|---|---|
| INT-01 | Recorrido de consulta, alta, modificación, baja y consulta final | Superado |
| INT-02 | Rechazo de altas duplicadas | Superado |
| INT-03 | Restricción gráfica de acceso según el rol | Superado |
| INT-04 | Cancelación de baja | Superado |
| INT-05 | Rechazo de modificación de ficha dada de baja en servidor | Superado |
| INT-06 | Limpieza de datos al navegar y reautenticar | Superado |
| PW-SA | 27 combinaciones de alta desde Swing | 27/27 |

Se han ejecutado 11 pruebas correspondientes a INT-01 a INT-06,
incluidas sus variantes, y 27 pruebas parametrizadas de PW-SA.

Se utilizan los componentes reales del cliente y del servidor,
con repositorio en memoria, proveedor SSO simulado y confirmación
de baja controlada. La composición se realiza en una misma JVM
mediante contratos Java compartidos y dependencia Maven de alcance
`test` desde servidor hacia cliente.

Las 38 pruebas están incluidas en las 686 ejecuciones del módulo
servidor del apartado 5.8.

##### Cumplimiento de los criterios de calidad del cliente

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---|---|---|
| Pruebas ejecutadas superadas | 100 % | 301/301 | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Pruebas omitidas | 0 | 0 | Sí |
| Cobertura de líneas | 75 % | 98,37 % | Sí |
| Cobertura de ramas | 65 % | 95,10 % | Sí |
| Objetivo de cobertura de líneas | > 80 % | 98,37 % | Sí |
| Duplicación | < 3 % | No medida | Pendiente |
| Verificación global tras actualizar develop | BUILD SUCCESS | Bloqueada por CU20 | Pendiente |
| Revisión independiente | Realizada | Pendiente | Pendiente |

Los resultados de las pruebas ejecutadas no implican que se hayan
completado todos los casos diseñados ni todos los criterios de cierre.

##### Verificación gráfica

Se ha implementado `DemoGestionPacientesCu12` en el entorno de
pruebas para ejecutar el cliente Swing con el servicio real de
CU12. Se ha realizado la demostración manual de la gestión de
pacientes y se dispone de una captura de la interfaz.
<img width="502" height="453" alt="image" src="https://github.com/user-attachments/assets/77301ba3-f17b-44f7-a9e5-b560b7a0d04d" />


Los casos MAN-01 a MAN-06 quedan pendientes de registro individual
de sus resultados. El lanzador y el proveedor simulado quedan
fuera de los artefactos de producción.

##### Trazabilidad de commits

- `12eddee`: adaptación de contratos compartidos.
- `c462d1c`: implementación del cliente Swing.
- `8421674`: integración en la navegación común.
- `806435d`: diseño de pruebas del cliente.
- `0f845ea`: implementación de pruebas unitarias.
- `1234f6b`: pruebas de integración cliente-servidor y demostración.
- `a423191`: actualización de diagramas del cliente.

##### Observaciones y estado

El cliente de CU12 se encuentra implementado y verificado mediante
pruebas unitarias y de integración simulada. La última ejecución
completa del 02/12/2026 obtuvo 862 pruebas superadas con Java 21.
La nueva ejecución de `mvn clean verify` del 03/12/2026, tras
resolver la incidencia de CU20, obtuvo 859 pruebas globales
superadas (apartado 5.9). Se mantienen las coberturas globales;
las cifras específicas de CU12 de este informe corresponden
a la ejecución del 02/12/2026.

Se ha utilizado Codex como herramienta de asistencia, con revisión
parcial del código y verificación de los resultados. El diseño de
pruebas se documentó antes de implementar los tests. La elaboración
de los diagramas se aplazó hasta el final de la implementación por
acuerdo del equipo.

Se ha generado `docs/diagramas/CU12-diseno-cliente.puml`. Queda
pendiente validar su renderizado y actualizar el modelo compartido
de Visual Paradigm.

La integración simulada no acredita la conexión con el SSO real,
la comunicación de red entre procesos independientes, la persistencia
permanente ni la autorización efectiva del servidor.

Quedan pendientes NAV-07 a NAV-09, la medición de duplicación,
las comprobaciones manuales individualizadas, la revisión independiente,
la comprobación de los resultados específicos de CU12 en la nueva
ejecución y la fusión del cliente en develop. No se considera cerrado el caso de uso.

**Actualización del estado de integración.** La PR #81 del cliente se integró en develop (c353c8f). Las menciones anteriores a la fusión pendiente corresponden al momento de las pruebas.

### 7.13. CU13 — Asignar, reprogramar y cancelar citas

#### Datos generales

| Campo | Valor |
|---|---|
| Fecha | 04/12/2026 |
| Requisito funcional | RF13 |
| Actor | Administrativo |
| Módulo | Servidor |
| Versión durante las pruebas | 1.0.0-SNAPSHOT |
| Release objetivo | v0.2.0 |
| Fase | Construcción |
| Iteración | 2 |
| Tipo de actuación | Implementación de nueva funcionalidad |
| Rama | `feature/CU13-servidor` |
| Decisiones arquitectónicas | D-004, D-005, D-008, D-0012 y D-0013 |
| Issue original | [#20](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/20) |
| Issue de implementación | [#90](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/90) |
| Pull Request | [#91](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/91) |

#### Objetivo

Verificar la asignación, reprogramación y cancelación de citas de pruebas solicitadas por médicos, utilizando el servicio real de CU13 y reutilizando el modelo de CU01 y los componentes de CU06, CU12 y CU14.

Comprobar las transiciones de estado, las asociaciones entre cita, solicitud y hueco, la prevención de asignaciones duplicadas, la conservación del histórico y la restauración de los registros ante fallos parciales.

#### Servidor

##### Diseño de pruebas

El diseño del servidor y el diseño de pruebas se encuentran en:

- [CU13-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/8da9ccd/docs/diagramas/CU13-diseno-servidor.puml).
- [CU13-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a2a7562/docs/pruebas/CU13-casos-prueba.md).

Se han utilizado clases de equivalencia, análisis de valores límite, Each-Use, Pairwise, transiciones de estado, inyección de fallos, pruebas de concurrencia, integración y regresión.

##### Trazabilidad de las pruebas

| Casos de prueba | Operación o componente | Clase de pruebas |
|---|---|---|
| ASI-*, REP-*, CAN-* | Asignación, reprogramación y cancelación | GestionCitasAdministrativoTest |
| PW-A-*, PW-R-* | Matrices Pairwise | GestionCitasAdministrativoTest |
| FAL-*, CON-* | Restauración y concurrencia | GestionCitasAdministrativoTest |
| PER-C-* | Repositorio de citas | RepositorioCitasTest |
| PER-S-* | Repositorio de solicitudes | RepositorioSolicitudesEnMemoriaTest |
| PER-H-* | Copias y restauración de huecos | RepositorioAgendasMedicosTest |
| MOD-* | Modelo común de citas y copias | CitaTest |
| INT-* | Integración entre servicios reales | GestionCitasCu13IntegracionTest |
| REG-* | Regresión | Suites existentes y reactor Maven |

##### Cobertura Each-Use y Pairwise

| Matriz | Combinaciones ejecutadas | Pares cubiertos | Cobertura de pares |
|---|---:|---:|---:|
| PW-A — Asignación | 15 | 39/39 | 100 % |
| PW-R — Reprogramación | 18 | 45/45 | 100 % |
| **Total** | **33** | **84/84** | **100 %** |

Se han ejecutado las clases Each-Use y las transiciones válidas no representadas como escenarios exitosos en las matrices. La cobertura de pares se ha comprobado independientemente de la cobertura de código de JaCoCo.

##### Resultados de Surefire

| Clase de pruebas | Nuevas ejecuciones | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| GestionCitasAdministrativoTest | 75 | 0 | 0 | 0 |
| RepositorioCitasTest | 8 | 0 | 0 | 0 |
| RepositorioSolicitudesEnMemoriaTest | 6 | 0 | 0 | 0 |
| GestionCitasCu13IntegracionTest | 5 | 0 | 0 | 0 |
| RepositorioAgendasMedicosTest | 2 | 0 | 0 | 0 |
| CitaTest | 6 | 0 | 0 | 0 |
| **Total de nuevas ejecuciones CU13** | **102** | **0** | **0** | **0** |

Pruebas superadas: 102/102. Los valores de las clases ampliadas representan únicamente las nuevas ejecuciones. Las cinco ejecuciones de integración están incluidas en las 102 pruebas nuevas del servidor, no se suman de nuevo.

**Evidencia de Surefire — Pruebas específicas CU13:**

<img width="796" height="217" alt="image" src="https://github.com/user-attachments/assets/35fe9f17-bcfc-44cd-8655-477082788fd8" />
Las evidencias globales se encuentran en el apartado 5.14.

##### Resultados de JaCoCo

La cobertura corresponde al conjunto de clases nuevas y adaptadas de CU13, no exclusivamente al servicio nuevo.

| Indicador | Elementos cubiertos | Cobertura |
|---|---:|---:|
| Líneas | 324/335 | 96,72 % |
| Ramas | 182/200 | 91,00 % |

**Evidencia de JaCoCo — Cobertura específica CU13:**

<img width="606" height="237" alt="image" src="https://github.com/user-attachments/assets/b578bddf-a699-4ca6-8043-7dbc4b27adca" />
La clase `SolicitudPrueba` presenta 11/22 ramas cubiertas (50 %). Las once ramas pendientes corresponden exclusivamente al constructor heredado de CU06: dos por cada validación de DNI, médico, tipo de prueba, indicación y justificación, y una de prioridad nula. CU13 añadió constantes y un constructor de copia sin introducir ramas. El constructor de copia tiene sus 11/11 líneas cubiertas. No se han añadido pruebas de CU06 únicamente para incrementar el porcentaje.

##### Consistencia, concurrencia y restauración

| Escenario | Resultado |
|---|---|
| Dos asignaciones de una misma solicitud | Superado |
| Dos asignaciones de solicitudes distintas al mismo hueco | Superado |
| Asignación CU13 frente a bloqueo CU14: CU13 primero | Superado |
| Asignación CU13 frente a bloqueo CU14: CU14 primero | Superado |
| Fallo parcial de asignación (FAL-01) | Superado |
| Fallo parcial de reprogramación (FAL-02) | Superado |
| Fallo parcial de cancelación (FAL-03) | Superado |

Se han comparado los campos relevantes de los registros y sus asociaciones, no únicamente `equals()`. Se ha verificado la conservación del hueco original tras una reprogramación fallida y la restauración de cita, solicitud y hueco tras fallos parciales.

##### Integración entre servicios y regresión

| Caso | Descripción | Resultado |
|---|---|---|
| INT-01 | Registrar paciente, hueco y solicitud mediante CU12, CU14 y CU06, y asignar mediante CU13 | Superado |
| INT-02 | Reprogramar y cancelar, consultando los estados desde los servicios y repositorios compartidos | Superado |
| INT-03 | Baja previa de paciente y comprobación de asignación, reprogramación y cancelación | Superado (tres variantes) |

Total de ejecuciones de integración: 5/5, sin fallos, errores ni omisiones. Se utilizan servicios reales y las mismas instancias de los repositorios en memoria, con datos ficticios. La comprobación de bajas de pacientes es secuencial.

Se han superado también las pruebas existentes de CU01, CU06, CU12 y CU14 y el reactor completo (1291 ejecuciones). La regresión de CU01 acredita compatibilidad con el modelo heredado, pero no la visibilidad de las citas de CU13 desde su servicio, que todavía utiliza un mock independiente.

##### Cumplimiento de los criterios de calidad

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---:|---:|---|
| Pruebas superadas CU13 | 100 % | 102/102 | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Pruebas omitidas | 0 | 0 | Sí |
| Cobertura de líneas CU13 | 75 % | 96,72 % | Sí |
| Cobertura de ramas CU13 | 65 % | 91,00 % | Sí |
| Objetivo de cobertura de líneas | > 80 % | 96,72 % | Sí |
| Duplicación global del servidor | Inferior al 3 % | 0,00 % | Sí |
| Integración continua | Correcta | BUILD SUCCESS | Sí |
| Revisión humana independiente | Realizada | Pendiente | Pendiente |

La duplicación se ha medido localmente mediante PMD CPD 3.26.0. Las métricas globales por módulo y la evidencia de integración continua se encuentran en el apartado 5.14.

##### Defectos detectados y corregidos

Durante la inspección estática se detectaron dos defectos, corregidos en el commit `f618b72`:

- El repositorio de agendas exponía referencias mutables que permitían modificar los huecos fuera de la coordinación. Se incorporaron copias defensivas al guardar y consultar. Se adaptó la preparación de un escenario Pairwise de CU14 para persistir explícitamente el hueco, conservando sus aserciones. Las 86 pruebas de `GestionAgendasMedicosTest` pasaron tras la corrección.
- `RepositorioCitas.restaurar` permitía utilizar una clave diferente del ID de la cita. Se incorporó una validación previa a la escritura, conservando la eliminación de entradas nuevas cuando se restaura con un registro nulo.

Las pruebas específicas de persistencia y restauración y la regresión global se han superado. No se han identificado otros defectos de producción en los casos ejecutados.

##### Trazabilidad de commits

- `f618b72`: implementación del servidor y corrección de los defectos detectados.
- `a2a7562`: implementación de pruebas y documentación de resultados.
- `8da9ccd`: documentación del diseño del servidor (cuatro diagramas PlantUML renderizados).

##### Observaciones y estado

He utilizado Codex como asistencia para inspección, propuesta de alternativas, implementación, codificación de pruebas y documentación. La revisión humana independiente permanece pendiente.

El servidor se encuentra implementado y verificado en su rama de trabajo, con persistencia en memoria. Las garantías de concurrencia se limitan a servicios que comparten repositorios y monitores; no abarcan las bajas concurrentes de CU12. La autorización efectiva del servidor y la migración del servicio CU01 al repositorio común permanecen pendientes.

La integración continua del PR #91 ha finalizado correctamente. Quedan pendientes la revisión independiente, la fusión en develop, la validación del modelo compartido de Visual Paradigm y el desarrollo y verificación del cliente CU13. No se considera cerrado el caso de uso completo.

##### Actualización del estado del servidor — 04/12/2026

Versión final verificada: `1.1.0-SNAPSHOT` (`fb49be5`). Se conservan los resultados históricos de la versión inicial. El servidor está integrado en develop mediante el PR #91 (commit `7728b53`). La integración del PR no se utiliza como prueba de una revisión humana formal no documentada.

#### Cliente — 04/12/2026

##### Datos generales

| Campo | Valor |
|---|---|
| Requisito | RF13 |
| Actor | Administrativo |
| Fase / iteración | Construcción / 2 |
| Release objetivo | v0.2.0 |
| Versión cliente | 1.7.0-SNAPSHOT |
| Versión servidor | 1.1.0-SNAPSHOT |
| Rama | `feature/CU13-cliente` |
| Issue | [#92](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/92) |
| PR | [#93](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/93) |
| Commit de verificación | `bf9ec75` |
| Decisiones | D-0012, D-0013; estados D-008 |

##### Objetivo y diseño de pruebas

Verificar la búsqueda por DNI, las consultas de solicitudes pendientes, citas e histórico y huecos disponibles, las operaciones de asignación, reprogramación y cancelación, la navegación y la composición con servicios reales. Se comprueba que las reglas de negocio permanecen en el servidor y que el cliente gestiona correctamente las respuestas obsoletas, la confirmación de cancelación y los errores.

- [CU13-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf9ec75/docs/pruebas/CU13-casos-prueba-cliente.md).
- [CU13-diseno-cliente.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf9ec75/docs/diagramas/CU13-diseno-cliente.puml).

Se han aplicado clases de equivalencia, valores límite, Each-Use, Pairwise, pruebas de asincronía, integración y regresión.

##### Trazabilidad y resultados de Surefire

| Clase de pruebas | Módulo | Nuevas ejecuciones superadas |
|---|---|---:|
| ControladorGestionCitasAdministrativasTest | Cliente | 41 |
| AplicacionClienteGestionCitasTest | Cliente | 7 |
| EstadoGestionCitasAdministrativasTest | Cliente | 1 |
| GestionCitasAdministrativasAdaptadorTest | Servidor | 11 |
| ConsultasGestionCitasAdministrativoTest | Servidor | 7 |
| GestionCitasClienteCu13IntegracionTest | Servidor | 5 |
| **Total** | | **72** |

Cero fallos, errores y omisiones. Las 49 pruebas del cliente y las 23 del servidor están incluidas en las 1363 ejecuciones globales del apartado 5.15. Las cinco de integración no se suman de nuevo.

**Evidencia de Surefire — suites específicas de la etapa cliente:**

<img width="612" height="226" alt="image" src="https://github.com/user-attachments/assets/2de8f6a0-09c1-4b49-9368-1ad88e5757d9" />

##### Each-Use y Pairwise

| Matriz | Casos | Pares cubiertos | Cobertura |
|---|---:|---:|---:|
| PW-REF — Refresco independiente después de escritura | 6 | 16/16 | 100 % |
| PW-CON — Consultas y contexto | 8 | 20/20 | 100 % |
| **Total** | **14** | **36/36** | **100 %** |

Se han ejecutado los casos Each-Use y comprobado los pares de ambas matrices. El porcentaje de pares es independiente de JaCoCo.

##### Resultados de JaCoCo

| Alcance | Líneas cubiertas | Ramas cubiertas |
|---|---:|---:|
| Cliente CU13 y clases comunes adaptadas | 667/692 (96,39 %) | 200/234 (85,47 %) |
| Clases del servidor incorporadas o adaptadas en esta etapa | 194/194 (100,00 %) | 75/77 (97,40 %) |

**Evidencia de cobertura específica:**

<img width="457" height="157" alt="image" src="https://github.com/user-attachments/assets/466a12e0-ec06-4e6f-9fdc-22f4423ae965" />

##### Integración cliente-servidor

| Caso | Descripción | Resultado |
|---|---|---|
| INT-01 | Registrar paciente, solicitud y hueco con los servicios reales y asignar desde CU13 | Superado |
| INT-02 | Reprogramar y comprobar conservación de ID, liberación del origen y ocupación del destino | Superado |
| INT-03 | Consultar y cancelar una cita de paciente inactivo, conservando el histórico | Superado |
| INT-04 | Rechazar un destino que ha dejado de estar disponible desde la consulta (asignación/reprogramación) | Superado (dos variantes) |

Total: 5/5 ejecuciones. La composición utiliza los mismos repositorios en memoria y contratos Java en una JVM. Se simulan las dependencias externas necesarias. La integración no acredita comunicación de red entre procesos independientes ni persistencia permanente.

##### Cumplimiento de los criterios de calidad

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---:|---:|---|
| Pruebas automáticas de la etapa cliente | 100 % | 72/72 | Sí |
| Fallos, errores y omitidas | 0 | 0 | Sí |
| Cobertura de líneas cliente CU13 | 75 % | 96,39 % | Sí |
| Cobertura de ramas cliente CU13 | 65 % | 85,47 % | Sí |
| Objetivo adicional de líneas | > 80 % | 96,39 % | Sí |
| Duplicación global cliente | < 3 % | 0,98 % | Sí |
| Integración continua | Correcta | SUCCESS (#89) | Sí |
| Verificación manual | Realizada | Pendiente de confirmación | Pendiente |
| Revisión humana independiente | Realizada | Pendiente | Pendiente |

##### Verificación gráfica

Se ha preparado `DemoGestionCitasCu13` en el código de pruebas, con datos ficticios y servicios reales compartidos. El lanzador se ha compilado; las comprobaciones manuales todavía no están confirmadas.

| Caso | Comprobación | Estado |
|---|---|---|
| MAN-01 | Acceso administrativo, consultas, teclado, ratón, legibilidad y redimensionado | Pendiente de confirmación |
| MAN-02 | Asignación, reprogramación, rechazo y confirmación de cancelación, cambio de DNI y salida/reentrada | Pendiente de confirmación |

**Evidencia — Solicitud pendiente y huecos disponibles:**



**Evidencia — Cita asignada:**

<img width="680" height="678" alt="image" src="https://github.com/user-attachments/assets/799eccae-3c12-489c-ae39-7246916ad8d6" />
**Evidencia — Cita reprogramada:**

<img width="682" height="677" alt="image" src="https://github.com/user-attachments/assets/e6fe5183-2e91-4305-998e-eb32e262ac9c" />
**Evidencia — Cita cancelada:**

<img width="685" height="681" alt="image" src="https://github.com/user-attachments/assets/de6054a5-8c0f-4292-b267-70b713779aba" />
##### Defectos detectados y corregidos

Durante la revisión del controlador se corrigieron dos defectos: el refresco conjunto descartaba resultados válidos ante un fallo parcial, y al cambiar el DNI permanecía visible el mensaje del paciente anterior. Se incorporaron refrescos independientes y limpieza del mensaje, con pruebas específicas de regresión (`e388e78`). En la revisión de pruebas se reforzaron las aserciones NAV-02 y NAV-03 sobre destinos de navegación y compatibilidad de las fábricas anteriores (`e865072`). No se identificaron defectos de producción adicionales en la ejecución de las pruebas automáticas.

##### Trazabilidad de commits

- `e388e78`: Swing MVC y correcciones del controlador.
- `f71b08f`: navegación y composición.
- `e865072`: pruebas automáticas y documentación, incluidas NAV-02 y NAV-03 reforzadas.
- `521ada3`: lanzador de demostración.
- `43f7f61`: diagramas de clases y cuatro secuencias PlantUML, procesados correctamente.
- `6e1a768`: documentación de cierre.
- `f876366`: incorporación de develop.
- `329780f`: incremento de versión del cliente.
- `bf9ec75`: verificación definitiva.

##### Observaciones y estado

He utilizado Codex como asistencia para propuesta de diseño, implementación, pruebas y documentación. El servidor está integrado y el cliente está implementado, versionado y verificado automáticamente. El PR #93 está abierto como borrador, con CI satisfactoria. Quedan pendientes la confirmación de MAN-01 y MAN-02, la revisión independiente y la fusión. El control de rol es gráfico; la autorización efectiva del servidor, la coordinación con bajas concurrentes de CU12 y la migración de CU01 siguen pendientes. No se considera cerrado el caso de uso completo.

**Actualización del estado de integración.** La PR #93 del cliente se integró en develop (760bda9). Las menciones anteriores a la fusión pendiente corresponden al momento de las pruebas.

### 7.14. CU14 — Gestionar las agendas diarias de los médicos

#### Datos generales

| Campo | Valor |
|---|---|
| Fecha | 02/12/2026 |
| Requisito funcional | RF14 |
| Módulo | Servidor |
| Versión durante las pruebas | 1.0.0-SNAPSHOT |
| Release objetivo | v0.1.0 |
| Fase | Elaboración |
| Iteración | 1 |
| Tipo de actuación | Refactorización |
| Rama | `bugfix/CU14-refactor-servicio` |
| Decisión arquitectónica | D-0012 |
| Clases bajo prueba | GestionAgendasMedicosImpl, HuecoAgenda, EstadoHueco y RepositorioAgendasMedicos |
| Clases de pruebas | GestionAgendasMedicosTest, HuecoAgendaTest y RepositorioAgendasMedicosTest |
| Dependencia externa simulada | Ninguna |
| Commit de diseño | `688b5d4` |
| Commit de implementación | `2f1be1d` |
| Commit de diseño de pruebas | `51a4010` |
| Commit de implementación de pruebas | `8abb95c` |
| Commit de documentación de resultados | `e505efc` |
| Commit verificado | `e505efc` |
| Issue | [#72](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/72) (original #21) |
| Pull Request | [#73](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/73) |
| Commit de fusión | `4b9f666` |
| Fecha de fusión | 02/12/2026 |
| Revisión y fusión independiente | Lucía Villoldo Jiménez |
| Integración continua | Superada (1 check) |

#### Objetivo

Verificar el funcionamiento del servicio real de gestión de agendas diarias de los médicos, comprobando las operaciones de consulta de agendas, habilitación, bloqueo y desbloqueo de huecos.

Se pretende garantizar el cumplimiento del contrato original del CU14, la validación de las entradas, la detección de solapamientos entre huecos y la conservación de los datos ante operaciones incorrectas.

#### Servidor

##### Diseño de pruebas

El diseño del servidor se encuentra en:

`docs/diagramas/CU14-diseno-servidor.puml`

El diseño de pruebas y su trazabilidad se encuentran en:

`docs/pruebas/CU14-casos-prueba.md`

Se han utilizado las siguientes técnicas:

- Clases de equivalencia.
- Análisis de valores límite.
- Each-use.
- Pairwise mediante agrupaciones de clases de equivalencia.
- Escenarios normales y alternativos.
- Conjetura de errores.
- Pruebas de regresión.
- Cobertura de líneas y ramas.

Se han cubierto los casos CP-01 a CP-76 y las 27 combinaciones Pairwise documentadas mediante 106 ejecuciones de pruebas.

Las combinaciones Pairwise se realizan sobre clases agrupadas. Las clases de equivalencia individuales se comprueban adicionalmente mediante Each-use.

##### Trazabilidad de las pruebas

| Casos de prueba | Operación o componente | Clase de pruebas |
|---|---|---|
| CP-01 a CP-09 | Consultar agenda diaria | GestionAgendasMedicosTest |
| CP-10 a CP-36 | Habilitar huecos | GestionAgendasMedicosTest |
| CP-37 a CP-46 | Bloquear huecos | GestionAgendasMedicosTest |
| CP-47 a CP-54 | Desbloquear huecos | GestionAgendasMedicosTest |
| CP-55 a CP-61 | Modelo HuecoAgenda | HuecoAgendaTest |
| CP-62 a CP-70 y CP-72 | Repositorio de agendas | RepositorioAgendasMedicosTest |
| CP-71 | Inyección de dependencias | GestionAgendasMedicosTest |
| CP-73 a CP-76 | Integridad y fiabilidad | GestionAgendasMedicosTest |
| PW-C01 a PW-C09 | Pairwise de consulta | GestionAgendasMedicosTest |
| PW-H01 a PW-H08 | Pairwise de habilitación | GestionAgendasMedicosTest |
| PW-B01 a PW-B10 | Pairwise de bloqueo | GestionAgendasMedicosTest |

##### Resultados de Surefire

| Indicador | Resultado |
|---|---:|
| Pruebas ejecutadas | 106 |
| Pruebas superadas | 106 |
| Fallos | 0 |
| Errores | 0 |
| Pruebas omitidas | 0 |
| Tiempo de ejecución acumulado de las tres clases de pruebas | 0,955 s |

Resultados por clase:

| Clase de pruebas | Ejecutadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| GestionAgendasMedicosTest | 86 | 0 | 0 | 0 |
| HuecoAgendaTest | 10 | 0 | 0 | 0 |
| RepositorioAgendasMedicosTest | 10 | 0 | 0 | 0 |
| **Total CU14** | **106** | **0** | **0** | **0** |

**Evidencia de Surefire:**

```text
HuecoAgendaTest: Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.529 s
RepositorioAgendasMedicosTest: Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.066 s
GestionAgendasMedicosTest: Tests run: 86, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.360 s
```

<img width="780" height="149" alt="Captura de pantalla 2026-12-02 104225" src="https://github.com/user-attachments/assets/79a59e17-a634-42f6-8d3b-3e393d963122" />

##### Resultados de JaCoCo

| Indicador | Elementos cubiertos | Cobertura |
|---|---:|---:|
| Líneas | 91/91 | 100 % |
| Ramas | 67/68 | 98,53 % |

Cobertura por clase:

| Clase | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| GestionAgendasMedicosImpl | 45/45 | 100 % | 43/44 | 97,73 % |
| HuecoAgenda | 22/22 | 100 % | 12/12 | 100 % |
| EstadoHueco | 4/4 | 100 % | No aplica | No aplica |
| RepositorioAgendasMedicos | 20/20 | 100 % | 12/12 | 100 % |
| **Total CU14** | **91/91** | **100 %** | **67/68** | **98,53 %** |

**Evidencia de JaCoCo — Servicio:**

<img width="1365" height="311" alt="Captura de pantalla 2026-12-02 103800" src="https://github.com/user-attachments/assets/019333cf-b063-4a25-9e35-2045cd1512cd" />

**Evidencia de JaCoCo — Modelo:**

<img width="1361" height="434" alt="Captura de pantalla 2026-12-02 103741" src="https://github.com/user-attachments/assets/02c9bfde-eb3e-42d3-8610-b035f9d0bb26" />

**Evidencia de JaCoCo — Persistencia:**

<img width="1365" height="252" alt="Captura de pantalla 2026-12-02 103814" src="https://github.com/user-attachments/assets/1d13892a-f648-4238-bd98-ad23bab203e5" />

##### Cumplimiento de los criterios de calidad

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---:|---:|---|
| Pruebas superadas | 100 % | 100 % | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Pruebas omitidas | 0 | 0 | Sí |
| Cobertura de líneas | 75 % | 100 % | Sí |
| Cobertura de ramas | 65 % | 98,53 % | Sí |
| Objetivo de cobertura de líneas | > 80 % | 100 % | Sí |
| Duplicación | < 3 % | No medida | Pendiente |

##### Observaciones

- Se ha sustituido el Mock del caso de uso por una implementación real del servicio.
- Se ha conservado el contrato original de GestionAgendasMedicos.
- Se han separado las responsabilidades en los paquetes modelo, servicio y persistencia.
- Se ha incorporado la inyección del repositorio mediante el constructor del servicio.
- No se necesitan Mocks adicionales, puesto que la implementación actual no dispone de dependencias externas directas.
- El repositorio comienza vacío y los datos ficticios se preparan en las pruebas.
- Se han conservado los escenarios de regresión anteriores.
- Se comprueba que las operaciones incorrectas no alteran los datos almacenados.
- El diseño de pruebas se ha documentado antes de implementar las nuevas pruebas JUnit.
- Se ha utilizado GitHub Copilot como herramienta de asistencia.
- Durante la primera ejecución se detectaron problemas de bloqueo de target y de incompatibilidad de datos de JaCoCo. La ejecución posterior de `mvn clean verify` con Java 21 se completó correctamente.
- La cobertura global del servidor alcanza el 91,21 % de líneas y el 84,75 % de ramas.
- No se ha comprobado la persistencia permanente en una base de datos.
- No se ha verificado la autorización administrativa ni la integración efectiva con CU00 y la gestión de citas.
- No se ha actualizado el modelo general de Visual Paradigm; queda pendiente su actualización por el equipo.

##### Estado

Pruebas unitarias del servicio superadas.

La ejecución de `mvn clean verify`, realizada el 02/12/2026 a las 10:35:17 con Java 21.0.4, ha finalizado con BUILD SUCCESS.

La verificación final del commit `e505efc`, realizada el 02/12/2026 a las 11:07:38 mediante `mvn clean verify`, también ha finalizado con BUILD SUCCESS y mantiene los mismos resultados de pruebas y cobertura global.

El CU14 alcanza el 100 % de cobertura de líneas y el 98,53 % de cobertura de ramas.

Refactorización del servicio del servidor revisada e integrada en develop mediante el PR #73 el 02/12/2026. La fusión independiente fue realizada por Lucía Villoldo Jiménez (commit `4b9f666`), con el control de integración continua superado. El Issue #72 está cerrado y figura como Done en el tablero. Queda pendiente registrar el esfuerzo real.

La parte cliente, la autorización administrativa, la persistencia permanente y las integraciones con otros componentes quedan fuera del alcance de esta verificación.

#### Cliente — 04/12/2026

##### Datos generales

| **Campo** | **Valor** |
|---|---|
| Fecha | 04/12/2026 |
| Requisito funcional | RF14 |
| Actor principal | Administrativo |
| Módulo | Cliente e integración cliente-servidor |
| Versión del cliente durante las pruebas definitivas | 1.6.0-SNAPSHOT |
| Versión del servidor durante las pruebas | 1.0.0-SNAPSHOT |
| Release objetivo | v0.1.0 |
| Fase | Elaboración |
| Iteración | 1 |
| Tipo de actuación | Implementación de nueva funcionalidad |
| Rama | `feature/CU14-cliente` |
| Decisiones arquitectónicas | D-0012 y D-0013 |
| Clases bajo prueba | `VistaGestionAgendas`, `ControladorGestionAgendas`, `EstadoGestionAgendas`, `NavegadorAplicacion`, `AplicacionCliente` y `GestionAgendasAdaptador` |
| Issue | [#85](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/85) |
| Commit de referencia de las pruebas | `aeedd3f` |
| Commit de documentación definitiva | `00521d9` |
| Pull Request | [#89](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/89) |

##### Objetivo

Verificar el funcionamiento del cliente de gestión de agendas diarias de los médicos, comprobando la validación de entradas, la delegación al servicio real del servidor, el tratamiento de errores y la integración con la sesión y la navegación común del CU00.

Se comprueban las siguientes operaciones realizadas por el personal administrativo:

- Consulta de la agenda diaria de un médico.
- Visualización de los huecos horarios y sus estados.
- Habilitación de nuevas franjas horarias.
- Bloqueo de huecos indicando un motivo.
- Desbloqueo de huecos previamente bloqueados.

##### Diseño de pruebas

El diseño del cliente se encuentra en:

`docs/diagramas/CU14-diseno-cliente.puml`

El diseño de pruebas y su trazabilidad se encuentran en:

`docs/pruebas/CU14-casos-prueba-cliente.md`

Se han utilizado las siguientes técnicas:

- Clases de equivalencia.
- Análisis de valores límite.
- Each-Use.
- Pairwise.
- Conjetura de errores.
- Transiciones de estado.
- Pruebas de asincronía y navegación.
- Pruebas de regresión.
- Cobertura de líneas y ramas.

Las combinaciones Pairwise se han aplicado a la consulta, habilitación y bloqueo de huecos horarios. En la habilitación se ha utilizado una matriz Pairwise binaria, complementada con casos individuales para comprobar las distintas clases de equivalencia.

##### Trazabilidad de las pruebas

| **Casos de prueba** | **Componente** | **Clase de pruebas** |
|---|---|---|
| CPE01 a CPE06 | Estado de presentación | `EstadoGestionAgendasTest` |
| CPV01 a CPV13 | Vista Swing | `VistaGestionAgendasTest` |
| CPC, CPH, CPP, CPB, CPD y CPS | Controlador, validación, operaciones y sesión | `ControladorGestionAgendasTest` |
| CPN01 a CPN10 | Navegación | `NavegadorGestionAgendasTest` |
| CPF01 a CPF06 | Configuración de la aplicación | `AplicacionClienteGestionAgendasTest` |
| CPA01 a CPA08 | Contrato y adaptador | `GestionAgendasAdaptadorTest` |
| CPI01 a CPI21 | Integración cliente-servidor | `GestionAgendasCu14IntegracionTest` |

La correspondencia detallada entre los identificadores de los casos de prueba y los métodos de JUnit se encuentra documentada en el diseño de pruebas del cliente.

##### Resultados de Surefire

| **Clase de pruebas** | **Ejecutadas** | **Fallos** | **Errores** | **Omitidas** |
|---|---:|---:|---:|---:|
| EstadoGestionAgendasTest | 6 | 0 | 0 | 0 |
| VistaGestionAgendasTest | 13 | 0 | 0 | 0 |
| ControladorGestionAgendasTest | 84 | 0 | 0 | 0 |
| NavegadorGestionAgendasTest | 10 | 0 | 0 | 0 |
| AplicacionClienteGestionAgendasTest | 6 | 0 | 0 | 0 |
| **Total cliente CU14** | **119** | **0** | **0** | **0** |
| GestionAgendasAdaptadorTest | 8 | 0 | 0 | 0 |
| GestionAgendasCu14IntegracionTest | 21 | 0 | 0 | 0 |
| **Total nuevas pruebas CU14** | **148** | **0** | **0** | **0** |

Pruebas nuevas superadas: 148/148, correspondientes a 127 pruebas unitarias y 21 pruebas de integración.

Junto con las 106 pruebas originales del servidor, el total de pruebas asociadas al CU14 asciende a 254.

Las pruebas del adaptador y de integración se ejecutan en el módulo servidor.

La ejecución global de `mvn clean verify` del 04/12/2026 ha finalizado con 1189 pruebas superadas, sin fallos, errores ni omisiones.

##### Resultados de JaCoCo

Los siguientes resultados específicos corresponden a la ejecución previa de `mvn verify`.

| **Clase** | **Líneas cubiertas** | **Cobertura de líneas** | **Ramas cubiertas** | **Cobertura de ramas** |
|---|---:|---:|---:|---:|
| EstadoGestionAgendas | 13/13 | 100 % | No aplica | No aplica |
| VistaGestionAgendas | 145/145 | 100 % | 30/30 | 100 % |
| ControladorGestionAgendas | 176/194 | 90,72 % | 60/76 | 78,95 % |
| **Total clases propias del cliente CU14** | **334/352** | **94,89 %** | **90/106** | **84,91 %** |
| GestionAgendasAdaptador | 20/20 | 100 % | 3/3 | 100 % |
| **Total cliente y adaptador CU14** | **354/372** | **95,16 %** | **93/109** | **85,32 %** |

Los resultados de la vista y del controlador incluyen sus clases anidadas.

La cobertura de las clases compartidas se recoge por separado, puesto que estas también contienen funcionalidades correspondientes a otros casos de uso.

| **Clase compartida** | **Líneas cubiertas** | **Cobertura de líneas** | **Ramas cubiertas** | **Cobertura de ramas** |
|---|---:|---:|---:|---:|
| NavegadorAplicacion | 212/212 | 100 % | 72/82 | 87,80 % |
| AplicacionCliente | 91/108 | 84,26 % | 13/20 | 65 % |

Los resultados globales definitivos de cobertura se recogen en el apartado de evidencias globales del CU14 Cliente del 04/12/2026.

##### Pruebas de integración cliente-servidor

Las pruebas se encuentran en `GestionAgendasCu14IntegracionTest`, dentro del directorio:

`servidor/src/test/java/es/uclm/esi/iso2/integracion/cu14/`

| **Caso** | **Descripción** | **Resultado** |
|---|---|---|
| CPI01 | Consulta de agenda con huecos | Superado |
| CPI02 | Consulta de agenda vacía | Superado |
| CPI03 | Habilitación de un nuevo hueco | Superado |
| CPI04 | Rechazo de solapamiento horario | Superado |
| CPI05 | Rechazo de horas de inicio y fin iguales | Superado |
| CPI06 | Rechazo de intervalo horario invertido | Superado |
| CPI07 | Habilitación de huecos contiguos | Superado |
| CPI08 | Bloqueo de hueco disponible | Superado |
| CPI09 | Rechazo del bloqueo de hueco ocupado | Superado |
| CPI10 | Desbloqueo de hueco bloqueado | Superado |
| CPI11 | Rechazo del desbloqueo de hueco disponible | Superado |
| CPI12 | Rechazo del desbloqueo de hueco ocupado | Superado |
| CPI13 | Rechazo de fecha inválida | Superado |
| CPI14 | Rechazo de motivo de bloqueo vacío | Superado |
| CPI15 | Filtrado por médico y fecha | Superado |
| CPI16 | Acceso del personal administrativo | Superado |
| CPI17 | Restricción de acceso desde otros roles | Superado |
| CPI18 | Rechazo del bloqueo de hueco inexistente | Superado |
| CPI19 | Rechazo del desbloqueo de hueco inexistente | Superado |
| CPI20 | Habilitación de hueco al inicio del día | Superado |
| CPI21 | Habilitación de hueco al final del día | Superado |

- Pruebas ejecutadas y superadas: 21/21.
- Fallos, errores y omitidas: 0.

Se utilizan los componentes reales de la vista, el controlador, el adaptador, el servicio de gestión de agendas y el repositorio en memoria.

La composición se realiza en una misma JVM mediante contratos Java compartidos y una dependencia Maven de alcance `test` desde servidor hacia cliente, conforme a D-0013.

Las 21 pruebas de integración están incluidas en las 772 ejecuciones del módulo servidor registradas en las evidencias globales.

##### Cumplimiento de los criterios de calidad del cliente

| **Criterio** | **Objetivo** | **Resultado** | **Cumplimiento** |
|---|---|---|---|
| Nuevas pruebas superadas | 100 % | 148/148 | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Pruebas omitidas | 0 | 0 | Sí |
| Cobertura de líneas del cliente CU14 | 75 % | 94,89 % | Sí |
| Cobertura de ramas del cliente CU14 | 65 % | 84,91 % | Sí |
| Objetivo de cobertura de líneas | > 80 % | 94,89 % | Sí |
| Duplicación global del módulo cliente | < 3 % | 1,15 % | Sí |
| Verificación global tras actualizar develop | BUILD SUCCESS | BUILD SUCCESS | Sí |
| Revisión humana independiente | Realizada | Pendiente | Pendiente |
| Integración continua | Correcta | Pendiente de comprobación | Pendiente |

La duplicación se ha medido localmente mediante PMD CPD. Los resultados de cobertura específicos corresponden a la ejecución previa de `mvn verify`, mientras que los resultados globales corresponden a la verificación definitiva.

##### Verificación gráfica

Se han implementado los lanzadores `DemoGestionAgendasCu14` y `DemoNavegacionAdministrativaCu14` para ejecutar la aplicación Swing en un entorno controlado de pruebas.

Se han realizado las siguientes comprobaciones:

- Acceso a la gestión de agendas desde el área administrativa.
- Consulta de la agenda diaria de un médico.
- Visualización de huecos disponibles, ocupados y bloqueados.
- Habilitación de nuevas franjas horarias.
- Bloqueo y desbloqueo de huecos.
- Presentación de mensajes de error.
- Regreso al área administrativa y nueva entrada al formulario.
- Restricción gráfica de acceso desde otros roles.
- Navegación conjunta de los casos de uso CU12 y CU14.

La prevención de operaciones simultáneas y el comportamiento durante la carga se han comprobado mediante pruebas automatizadas.

Los lanzadores de demostración quedan fuera de los artefactos de producción.

Las evidencias gráficas se encuentran disponibles en:

[Evidencias gráficas del CU14](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/00521d9/docs/pruebas/evidencias/CU14).

##### Defectos e incidencias

Durante el desarrollo se produjo una incidencia en la fase de limpieza de Maven relacionada con la eliminación de los directorios `target`.

La ejecución definitiva de `mvn clean verify` con Java 21 ha finalizado correctamente.

No se han identificado defectos funcionales pendientes en las pruebas ejecutadas. La incidencia de limpieza no corresponde a un defecto funcional del CU14.

##### Trazabilidad de commits

- `f36c83b`: documentación del diseño del cliente.
- `0ba45ec`: adaptación de contratos compartidos.
- `ca2726f`: implementación del cliente Swing y adaptador.
- `23853b8`: implementación de pruebas unitarias.
- `773bfbf`: pruebas de integración cliente-servidor.
- `fd66506`: documentación de resultados de pruebas.
- `aeedd3f`: incremento de la versión del cliente a 1.6.0-SNAPSHOT.
- `00521d9`: documentación de la verificación definitiva y métricas de calidad.

##### Observaciones y estado

El cliente del CU14 se encuentra implementado y verificado mediante pruebas unitarias, de integración y regresión.

Se ha utilizado ChatGPT como herramienta de asistencia durante el análisis, diseño, implementación, elaboración de pruebas, resolución de incidencias y documentación.

Se ha reutilizado la arquitectura común del CU00, manteniendo las reglas de negocio en el servidor y utilizando contratos compartidos para la comunicación entre módulos.

La integración simulada no acredita una comunicación real de red entre procesos independientes, la persistencia permanente en una base de datos ni la autorización efectiva en el servidor.

La verificación definitiva del 04/12/2026 mediante `mvn clean verify`, con Java 21.0.4 y Maven 3.9.16, ha finalizado con BUILD SUCCESS.

Quedan pendientes la actualización del modelo compartido de Visual Paradigm, la confirmación del versionado con el equipo, la revisión humana independiente, la comprobación de la integración continua y la fusión del PR #89 en develop.

No se considera cerrado el caso de uso hasta completar las comprobaciones pendientes.

**Actualización del estado de integración.** La PR #89 del cliente se integró en develop (d80b829). Las menciones anteriores a la fusión pendiente corresponden al momento de las pruebas.

### 7.15. CU15 — Gestionar listas de espera, prioridades y huecos de agenda

#### Servidor — 05/12/2026

##### Datos generales

| Campo | Valor |
|---|---|
| Fecha de verificación | 05/12/2026 |
| Requisito funcional | RF15 |
| Actor principal | Administrativo |
| Módulo | Servidor |
| Versión del servidor | 1.3.0-SNAPSHOT |
| Versión de contratos | 0.3.0-SNAPSHOT |
| Release objetivo | v0.3.0 |
| Fase | Construcción |
| Iteración | 3 |
| Tipo de actuación | Implementación de nueva funcionalidad |
| Rama | `feature/CU15-servidor` |
| Contrato | `GestionListasEspera` |
| Clases bajo prueba | `ServicioListasEspera`, `GestionListasEsperaAdaptador`, `ServicioSesiones` y `RepositorioSolicitudesEnMemoria` |
| Clases de pruebas | `ServicioListasEsperaTest` y `GestionListasEsperaCu15IntegracionTest` |
| Commit de referencia | `f98a25b` |
| Issue | [#22](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/22) |
| Pull Request | [#97](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/97) |
| Integración continua | Superada — GitHub Actions #94 |
| Estado | Implementado, verificado e integrado en develop |

##### Objetivo

Verificar el funcionamiento de la implementación real del servicio de gestión de listas de espera, prioridades y huecos de agenda, garantizando el cumplimiento del requisito funcional RF15.

Se pretende comprobar que el administrativo puede:

- Consultar las solicitudes pendientes de citación.
- Visualizar las solicitudes ordenadas por prioridad y, a igualdad de prioridad, por antigüedad.
- Modificar la prioridad de una solicitud pendiente.
- Consultar los huecos disponibles de la agenda de un médico para una fecha determinada.
- Asignar un hueco disponible a una solicitud pendiente.
- Comprobar la actualización de la lista de espera tras la asignación de una cita.

También se verifica el control de acceso administrativo, la conservación de los datos ante operaciones incorrectas y la integración con CU13.

##### Diseño de pruebas

El diseño del servidor se encuentra en:

`docs/diagramas/CU15-diseno-servidor.puml`

El diseño de pruebas y su trazabilidad se encuentran en:

`docs/pruebas/CU15-casos-prueba.md`

Se han utilizado las siguientes técnicas:

- Clases de equivalencia.
- Análisis de valores límite.
- Each-use.
- Pairwise.
- Escenarios normales y alternativos.
- Conjetura de errores.
- Pruebas de seguridad y autorización.
- Pruebas de integración.
- Pruebas de regresión.
- Cobertura de líneas y ramas.

Se han diseñado 34 casos de prueba, identificados desde CP-01 hasta CP-34, que se corresponden con 38 ejecuciones JUnit al considerar las pruebas parametrizadas.

##### Clases de equivalencia

| Parámetro | Clases válidas | Clases inválidas |
|---|---|---|
| Prioridad | URGENTE, PREFERENTE, ORDINARIO | Nula |
| Identificador de solicitud | Existente y pendiente | Nulo, vacío, inexistente, no pendiente |
| Sesión | Administrativa vigente | Ausente, expirada, revocada, otro rol |
| Hueco | Disponible | Ocupado, inexistente |
| Lista de espera | Vacía, una solicitud, varias solicitudes | Fallo del repositorio |

##### Análisis de valores límite

Se han comprobado listas con cero, uno y varios elementos, identificadores vacíos o en blanco y solicitudes con fechas iguales o consecutivas.

No se establece una capacidad máxima de la lista de espera, puesto que el requisito funcional no define dicho límite.

##### Each-use y Pairwise

Se ha aplicado Each-use para comprobar las clases de equivalencia identificadas.

Para el cambio de prioridad se han combinado el estado de la solicitud y la prioridad solicitada mediante la siguiente matriz Pairwise:

| Estado de solicitud | URGENTE | PREFERENTE | ORDINARIO | Nula |
|---|---|---|---|---|
| Pendiente | CP-06 | CP-07 | CP-08 | CP-09 |
| No pendiente | CP-10 | CP-11 | CP-12 | CP-13 |
| Inexistente | CP-14 | CP-15 | CP-16 | CP-17 |

Se han cubierto las 12 combinaciones de la matriz.

Las comprobaciones de autorización y vigencia de la sesión se realizan separadamente en el adaptador.

##### Trazabilidad de las pruebas

| Casos de prueba | Operación o componente | Clase de pruebas |
|---|---|---|
| CP-01 a CP-05 | Consulta y ordenación de solicitudes pendientes | `ServicioListasEsperaTest` |
| CP-06 a CP-17 | Cambio de prioridad y combinaciones Pairwise | `ServicioListasEsperaTest` |
| CP-18 y CP-19 | Validación de identificadores | `ServicioListasEsperaTest` |
| CP-20 y CP-21 | Consulta de huecos disponibles | `GestionListasEsperaCu15IntegracionTest` |
| CP-22 a CP-24 | Asignación de huecos y conservación de datos | `GestionListasEsperaCu15IntegracionTest` |
| CP-25 a CP-29 | Autorización y control de sesiones | `GestionListasEsperaCu15IntegracionTest` |
| CP-30 | Fallo del repositorio | `ServicioListasEsperaTest` |
| CP-31 | Reordenación tras modificar la prioridad | `ServicioListasEsperaTest` |
| CP-32 | Cancelación de cita mediante CU13 y retorno a la lista | `GestionListasEsperaCu15IntegracionTest` |
| CP-33 | Solicitudes con igual prioridad y fecha | `ServicioListasEsperaTest` |
| CP-34 | Respuesta nula del repositorio | `ServicioListasEsperaTest` |

##### Resultados de ejecución

| Indicador | Resultado |
|---|---:|
| Casos de prueba diseñados | 34 |
| Ejecuciones JUnit específicas | 38 |
| Pruebas superadas | 38 |
| Fallos | 0 |
| Errores | 0 |
| Omitidas | 0 |
| Pruebas globales del servidor | 1042 |
| Pruebas globales del cliente | 525 |
| Total de pruebas globales | 1567 |
| Resultado de Maven | BUILD SUCCESS |

##### Cobertura del servidor CU15

La cobertura específica se ha calculado a partir de las dos clases principales responsables del caso de uso: el servicio y el adaptador.

| Clase | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| ServicioListasEspera | 27/27 | 100 % | 12/12 | 100 % |
| GestionListasEsperaAdaptador | 37/37 | 100 % | 3/4 | 75 % |
| **Total CU15 servidor** | **64/64** | **100 %** | **15/16** | **93,75 %** |

**Evidencia JaCoCo — ServicioListasEspera:**

<img width="1370" height="467" alt="Captura de pantalla 2026-12-05 115754" src="https://github.com/user-attachments/assets/f719c940-58e8-4fb1-8a8d-783a4c203b90" />

**Evidencia JaCoCo — GestionListasEsperaAdaptador:**

<img width="1370" height="467" alt="Captura de pantalla 2026-12-05 115754" src="https://github.com/user-attachments/assets/0e2940c2-0774-439c-8eb1-f2f6ea4b8228" />

##### Cumplimiento de los criterios de calidad del servidor

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---:|---:|---|
| Pruebas superadas | 100 % | 38/38 | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Omitidas | 0 | 0 | Sí |
| Cobertura de líneas | 75 % | 100 % | Sí |
| Cobertura de ramas | 65 % | 93,75 % | Sí |
| Objetivo adicional de cobertura de líneas | > 80 % | 100 % | Sí |
| Duplicación específica del servidor | < 3 % | No medida | Pendiente |
| Verificación global | BUILD SUCCESS | BUILD SUCCESS | Sí |
| Integración continua | Correcta | SUCCESS | Sí |

##### Observaciones del servidor

- Se ha implementado el servicio real de gestión de listas de espera.
- La lista de espera se obtiene a partir de las solicitudes pendientes de citación, evitando mantener información duplicada.
- La ordenación se realiza por prioridad y antigüedad.
- Se ha utilizado la inyección de dependencias mediante el constructor.
- Se reutilizan las operaciones de gestión de citas de CU13 para consultar y asignar huecos.
- Se comprueba la autorización administrativa en las cuatro operaciones del adaptador.
- Se verifica que las operaciones rechazadas no alteran los datos.
- Se han conservado las pruebas de regresión existentes.
- El diseño de pruebas se ha documentado antes de implementar las pruebas JUnit.
- Se ha utilizado Codex como herramienta de asistencia al desarrollo.
- El servidor se encuentra integrado en develop mediante el PR #97.

#### Cliente — 05/12/2026

##### Datos generales

| Campo | Valor |
|---|---|
| Fecha de verificación | 05/12/2026 |
| Requisito funcional | RF15 |
| Actor principal | Administrativo |
| Módulo | Cliente |
| Versión durante la medición | 1.8.0-SNAPSHOT |
| Versión final del cliente | 1.9.0-SNAPSHOT |
| Versión del servidor | 1.3.0-SNAPSHOT |
| Versión de contratos | 0.3.0-SNAPSHOT |
| Release objetivo | v0.3.0 |
| Fase | Construcción |
| Iteración | 3 |
| Tipo de actuación | Implementación del cliente Swing |
| Rama | `feature/CU15-cliente` |
| Clases principales bajo prueba | `VistaGestionListasEspera`, `ControladorGestionListasEspera` y `EstadoGestionListasEspera` |
| Componentes compartidos | `AplicacionCliente`, `ControladorAutenticacion` y `NavegadorAplicacion` |
| Dependencia externa simulada | Proveedor SSO |
| Commit de implementación | `9f81c94` |
| Commit de pruebas unitarias | `761f5a6` |
| Commit de integración | `5e1bc9c` |
| Commit de documentación de pruebas | `49510e5` |
| Commit final de versionado | `e7b449b` |
| Issue | [#98](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/98) |
| Pull Request | [#100](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/100) |
| Integración continua | Superada — GitHub Actions #96 |
| Estado | Implementado, verificado e integrado en develop |

##### Objetivo

Verificar que el administrativo autenticado puede gestionar las listas de espera, modificar prioridades, consultar huecos disponibles y asignar citas mediante la interfaz gráfica Swing.

Se pretende garantizar la correcta comunicación con el servidor mediante el contrato compartido `GestionListasEspera`, la validación de las entradas, la presentación de los resultados y mensajes de error, la actualización de las tablas y la navegación segura.

También se comprueba que las operaciones asíncronas no bloquean la interfaz gráfica y que las respuestas correspondientes a sesiones o contextos anteriores no modifican indebidamente la vista actual.

##### Diseño de pruebas del cliente

El diseño del cliente se encuentra en:

`docs/diagramas/CU15-diseno-cliente.puml`

El diseño de pruebas, su trazabilidad y los resultados se encuentran en:

`docs/pruebas/CU15-casos-prueba-cliente.md`

Se han diseñado 76 casos de prueba correspondientes a:

- 70 pruebas específicas del módulo cliente.
- 6 pruebas de integración cliente-servidor.

Se han utilizado las siguientes técnicas:

- Clases de equivalencia.
- Análisis de valores límite.
- Each-use.
- Pairwise.
- Escenarios normales y alternativos.
- Conjetura de errores.
- Pruebas de navegación y autorización.
- Pruebas de concurrencia y operaciones asíncronas.
- Pruebas de integración y regresión.
- Cobertura de líneas y ramas.

##### Cobertura combinatoria Pairwise

| Matriz | Parejas cubiertas | Resultado |
|---|---:|---|
| Identificador de médico y fecha | 4/4 | Completa |
| Operación de escritura, resultado y estado del panel | 20/20 | Completa |
| Recarga de datos tras la asignación | 4/4 | Completa |

Las combinaciones Pairwise complementan las comprobaciones individuales de las clases de equivalencia mediante Each-use.

##### Resultados de las pruebas del cliente

| Clase de pruebas | Ejecuciones | Superadas |
|---|---:|---:|
| ControladorGestionListasEsperaTest | 53 | 53 |
| AplicacionClienteGestionListasEsperaTest | 6 | 6 |
| AutenticacionGestionListasEsperaTest | 3 | 3 |
| VistaGestionListasEsperaTest | 5 | 5 |
| EstadoGestionListasEsperaTest | 3 | 3 |
| **Total** | **70** | **70** |

No se han producido fallos, errores ni pruebas omitidas.

##### Pruebas de integración cliente-servidor

Las pruebas de integración se encuentran implementadas en:

`GestionListasEsperaClienteCu15IntegracionTest`

Se utilizan los componentes reales del cliente y del servidor, conectados mediante el contrato compartido, con repositorios en memoria y simulación del proveedor externo SSO.

La composición se realiza dentro de una misma JVM, sin comunicación entre procesos independientes.

Se comprueban las operaciones de consulta, modificación de prioridad, asignación de huecos, actualización de solicitudes, autorización y regresión con los servicios existentes.

| Indicador | Resultado |
|---|---:|
| Casos de integración diseñados | 6 |
| Casos ejecutados | 6 |
| Casos superados | 6 |
| Fallos | 0 |
| Errores | 0 |
| Omitidas | 0 |

Las pruebas IT-01 a IT-06 se encuentran documentadas en `CU15-casos-prueba-cliente.md`.

Estas seis ejecuciones se contabilizan dentro del módulo servidor.

##### Resultados globales tras implementar el cliente

| Módulo | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 595 | 595 | 0 | 0 | 0 |
| Servidor | 1048 | 1048 | 0 | 0 | 0 |
| **Total** | **1643** | **1643** | **0** | **0** | **0** |

El comando `mvn clean verify` ha finalizado con BUILD SUCCESS.

##### Cobertura específica del cliente CU15

La cobertura se ha calculado conjuntamente para el controlador, la vista y el modelo de estado, incluyendo sus clases anidadas.

| Indicador | Elementos cubiertos | Cobertura |
|---|---:|---:|
| Líneas | 380/388 | 97,94 % |
| Ramas | 129/144 | 89,58 % |

Cobertura por componente:

| Componente | Cobertura de líneas | Cobertura de ramas |
|---|---:|---:|
| ControladorGestionListasEspera y clases anidadas | 97,18 % | 87,93 % |
| VistaGestionListasEspera y clases anidadas | 98,76 % | 96,43 % |
| EstadoGestionListasEspera y clases anidadas | 100 % | No aplica |
| **Total CU15 cliente** | **97,94 %** | **89,58 %** |

**Evidencia JaCoCo — ControladorGestionListasEspera:**

<img width="1353" height="892" alt="Captura de pantalla 2026-12-05 141615" src="https://github.com/user-attachments/assets/357c0e17-304e-4915-bd15-a3ee41295630" />


**Evidencia JaCoCo — VistaGestionListasEspera:**

<img width="1362" height="895" alt="Captura de pantalla 2026-12-05 141710" src="https://github.com/user-attachments/assets/44f89a7b-f971-48b1-8432-600500bfe74c" />

**Evidencia JaCoCo — EstadoGestionListasEspera:**

<img width="1377" height="393" alt="Captura de pantalla 2026-12-05 141729" src="https://github.com/user-attachments/assets/91895d87-8412-4837-b779-309f2ff28b45" />

##### Integración continua y revisión humana

Se ha comprobado el resultado de la integración continua
correspondiente a las Pull Requests del servidor y del
cliente del CU15.

| Módulo | Pull Request | GitHub Actions | Resultado |
|---|---|---|---|
| Servidor | [#97](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/97) | Build con Maven #94 | SUCCESS |
| Cliente | [#100](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/100) | Build con Maven #96 | SUCCESS |

Ambas Pull Requests fueron integradas en develop el
05/12/2026 tras superar la integración continua.

No constan aprobaciones formales de revisión humana
independiente registradas en las Pull Requests consultadas,
por lo que este criterio permanece pendiente de acreditación.

##### Análisis de duplicación de código

Se ha realizado un análisis local mediante Maven PMD Plugin 3.26.0 y CPD, con un umbral de 100 tokens.

| Ámbito | Líneas contabilizadas | Líneas duplicadas | Duplicación |
|---|---:|---:|---:|
| Módulo cliente | 5263 | 38 | 0,72 % |
| Clases específicas del cliente CU15 | 613 | 0 | 0,00 % |

La duplicación detectada en el módulo cliente corresponde a código preexistente ajeno al CU15.

No se han detectado bloques duplicados en las tres clases principales del cliente CU15.

Los resultados cumplen el objetivo de duplicación inferior al 3 % según la métrica local utilizada. La comprobación oficial mediante SonarQube permanece pendiente.

##### Cumplimiento de los criterios de calidad del cliente

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---|---|---|
| Nuevas pruebas superadas | 100 % | 76/76 | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Omitidas | 0 | 0 | Sí |
| Cobertura de líneas | 75 % | 97,94 % | Sí |
| Cobertura de ramas | 65 % | 89,58 % | Sí |
| Objetivo adicional de cobertura de líneas | > 80 % | 97,94 % | Sí |
| Duplicación global del cliente | < 3 % | 0,72 % | Sí |
| Duplicación específica del cliente CU15 | < 3 % | 0,00 % | Sí |
| Integración cliente-servidor | 100 % | 6/6 | Sí |
| Verificación gráfica | 100 % | 11/11 | Sí |
| Verificación global | BUILD SUCCESS | BUILD SUCCESS | Sí |
| Revisión humana independiente | Realizada | No acreditada | Pendiente de confirmación |
| Integración continua | Correcta | SUCCESS | Sí |

##### Verificación gráfica

Se ha implementado el lanzador de demostración:

`DemoGestionListasEsperaCu15`

El lanzador permite ejecutar la aplicación Swing en un entorno controlado de pruebas, utilizando datos ficticios y los componentes reales del servidor y del cliente.

Se han realizado las siguientes comprobaciones manuales:

| Comprobación | Resultado |
|---|---|
| Autenticación con un usuario administrativo | Superada |
| Acceso a CU15 desde el área administrativa | Superada |
| Visualización y ordenación de la lista de espera | Superada |
| Cambio de prioridad y reordenación de solicitudes | Superada |
| Rechazo de una fecha inexistente | Superada |
| Consulta de huecos con médico y fecha válidos | Superada |
| Rechazo de una operación con datos no válidos | Superada |
| Actualización y recuperación de los datos de las tablas | Superada |
| Asignación de cita y actualización de solicitud y hueco | Superada |
| Regreso al área administrativa | Superada |
| Cierre de sesión | Superada |
| **Total** | **11/11** |

**Evidencia gráfica — Acceso al área administrativa:**

<img width="862" height="928" alt="Captura de pantalla 2026-12-05 140600" src="https://github.com/user-attachments/assets/e1019476-2d4f-490f-a6df-c5a79f9beeb4" />

**Evidencia gráfica — Consulta de la lista de espera:**

<img width="856" height="918" alt="Captura de pantalla 2026-12-05 140654" src="https://github.com/user-attachments/assets/84877e10-f18e-4947-81cc-cd09e5919b73" />

**Evidencia gráfica — Cambio de prioridad:**

<img width="862" height="923" alt="Captura de pantalla 2026-12-05 140754" src="https://github.com/user-attachments/assets/0b62e15d-9ae1-4ba3-93fa-13d82d86caf5" />

**Evidencia gráfica — Validación de fecha:**

<img width="860" height="917" alt="Captura de pantalla 2026-12-05 140850" src="https://github.com/user-attachments/assets/65c90982-fb42-4bd6-90df-918c5c7e3df8" />

**Evidencia gráfica — Consulta de huecos disponibles:**

<img width="862" height="928" alt="Captura de pantalla 2026-12-05 140922" src="https://github.com/user-attachments/assets/5b6361df-744c-47c0-9a72-31c5bc2a2828" />

**Evidencia gráfica — Rechazo de una asignación incorrecta:**

<img width="861" height="921" alt="Captura de pantalla 2026-12-05 140957" src="https://github.com/user-attachments/assets/dbf2aded-ed53-4597-bac2-b9dd14d7368f" />

**Evidencia gráfica — Recuperación de los listados tras el rechazo de la operación:**

<img width="857" height="917" alt="Captura de pantalla 2026-12-05 141032" src="https://github.com/user-attachments/assets/42a0714d-a53c-4826-868c-e4ca1783ca48" />

**Evidencia gráfica — Asignación satisfactoria de cita:**

<img width="860" height="927" alt="Captura de pantalla 2026-12-05 141059" src="https://github.com/user-attachments/assets/9ca3dcc3-30fd-4e6f-951a-a57077b6c196" />

**Evidencia gráfica — Cierre de sesión:**

<img width="862" height="923" alt="Captura de pantalla 2026-12-05 141130" src="https://github.com/user-attachments/assets/9516eb0b-dcce-4c91-928a-e8ef2c1aa8a7" />

El lanzador de demostración se encuentra en el código de pruebas y queda fuera de los artefactos de producción.

##### Defectos e incidencias

Durante la verificación se detectó una incidencia local relacionada con la generación de los archivos de ejecución de JaCoCo con extensión `.exe` en lugar de `.exec`.

Los informes se recuperaron utilizando explícitamente el fichero de datos generado y se verificaron posteriormente los controles de cobertura configurados en Maven.

No se han modificado los umbrales de calidad ni la configuración del proyecto para obtener los resultados.

No se han identificado defectos funcionales pendientes en los escenarios ejecutados. Durante la demostración se observó un detalle visual menor relacionado con el ancho de algunas columnas de las tablas, sin impedir la realización de las operaciones.

##### Trazabilidad de commits del cliente

- `9f81c94`: implementación del cliente Swing.
- `761f5a6`: implementación de las pruebas unitarias.
- `5e1bc9c`: pruebas de integración cliente-servidor y demostración gráfica.
- `49510e5`: documentación de resultados de pruebas.
- `e7b449b`: incremento de la versión del cliente a 1.9.0-SNAPSHOT.

#### Documentación del diseño y las pruebas

- [Diseño del servidor CU15](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/f98a25b/docs/diagramas/CU15-diseno-servidor.puml).
- [Diseño de pruebas del servidor CU15](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/f98a25b/docs/pruebas/CU15-casos-prueba.md).
- [Diseño del cliente CU15](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/e7b449b/docs/diagramas/CU15-diseno-cliente.puml).
- [Diseño y resultados de pruebas del cliente CU15](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/49510e5/docs/pruebas/CU15-casos-prueba-cliente.md).

#### Estado final del CU15

El servidor y el cliente de CU15 se encuentran implementados, verificados e integrados en develop mediante los PR #97 y #100, respectivamente.

| Indicador | Resultado |
|---|---:|
| Casos de prueba diseñados para el servidor | 34 |
| Casos de prueba diseñados para la etapa cliente | 76 |
| Total de casos de prueba automatizados diseñados | 110 |
| Ejecuciones específicas del servidor | 38 |
| Ejecuciones específicas del cliente | 70 |
| Ejecuciones de integración cliente-servidor | 6 |
| **Total de ejecuciones específicas superadas** | **114** |
| Pruebas globales superadas | 1643 |
| Comprobaciones gráficas superadas | 11/11 |
| Fallos, errores y omitidas | 0 |

Las coberturas globales y específicas superan los objetivos de calidad establecidos.

El análisis local de duplicación del cliente también cumple el objetivo establecido.

Los resultados corresponden a las verificaciones realizadas en las respectivas ramas de trabajo antes de su integración en develop.

La integración continua del servidor y del cliente está acreditada
mediante GitHub Actions #94 y #96, respectivamente.

Quedan pendientes de acreditación la revisión humana independiente
y la comprobación oficial mediante SonarQube.

La actualización de Visual Paradigm se ha aplazado por acuerdo
del equipo hasta el final del desarrollo.

**Actualización del estado de verificación del CU15**

El servidor y el cliente se encuentran implementados,
verificados e integrados en develop mediante las PR #97
y #100, respectivamente.

Se han superado 114 ejecuciones específicas del CU15
y 1643 pruebas globales, sin fallos, errores ni omisiones.

Se han incorporado las nueve capturas de la demostración
gráfica, las evidencias JaCoCo de las dos clases principales
del servidor, la cobertura global del servidor y las
evidencias de las tres clases principales del cliente.

La integración continua ha sido satisfactoria en ambas
Pull Requests, mediante las ejecuciones #94 y #96 de
GitHub Actions.

No consta una aprobación formal de revisión humana
independiente en las Pull Requests consultadas.

La actualización de Visual Paradigm se ha aplazado
hasta el final del desarrollo por acuerdo del equipo.

### 7.16. CU16 — Generar informes operativos

#### Servidor

El servicio y el adaptador consultan repositorios compartidos y protegen la operación con rol administrativo y permiso CU16_GENERAR_INFORMES. El catálogo documenta CP-01 a CP-16 y regresión CU18. En CI se observan 35 invocaciones propias tras el refuerzo. El JaCoCo acumulado del catálogo registra 39/39 líneas y 8/12 ramas de servicio, y 16/16 líneas del adaptador sin ramas contabilizadas. La PR señala límites para esperas sin extremos temporales y fechas históricas de asignación o cancelación.

##### Evidencias gráficas de cobertura (JaCoCo)

Las siguientes evidencias corresponden a la verificación
del servidor realizada el 13/12/2026.

**Evidencia JaCoCo — Cobertura global del servidor:**

<img width="1913" height="390" alt="Captura de pantalla 2026-12-13 202015" src="https://github.com/user-attachments/assets/c249829f-fc3f-495e-89fc-d9361d8265ea" />

**Evidencia JaCoCo — ServicioInformesOperativos:**

<img width="1912" height="647" alt="Captura de pantalla 2026-12-13 202135" src="https://github.com/user-attachments/assets/688e9c49-caa3-41be-a07a-ee1847d202bc" />

**Evidencia JaCoCo — GestionInformesOperativosAdaptador:**

<img width="1912" height="360" alt="Captura de pantalla 2026-12-13 202219" src="https://github.com/user-attachments/assets/11812619-769c-486b-8d6a-f8f720093031" />


| Ámbito | Cobertura de líneas | Cobertura de ramas |
|---|---:|---:|
| Servidor global | 97,40 % | 90,71 % |
| ServicioInformesOperativos | 100 % | 66,67 % |
| GestionInformesOperativosAdaptador | 100 % | No aplica |
| Total específico CU16 servidor | 100 % | 66,67 % |

##### Trazabilidad

[#165](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/165)

- [docs/diagramas/CU16-diseno-servidor.puml](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/diagramas/CU16-diseno-servidor.puml)
- [docs/pruebas/CU16-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a9cd393/docs/pruebas/CU16-casos-prueba.md)

#### Cliente

##### Datos generales

| Campo | Valor |
|---|---|
| Caso de uso | CU16 — Generar informes operativos |
| Requisito funcional | RF16 |
| Actor | Administrativo |
| Fecha de verificación | 13/12/2026 |
| Rama | feature/CU16-cliente |
| Versión del cliente | 1.19.0-SNAPSHOT |
| Versión del servidor | 1.11.0-SNAPSHOT |
| Pull Request del cliente | [#168](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/168) |
| Integración continua | Superada — GitHub Actions #173 |
| Revisión humana independiente | APPROVED |
| Arquitectura | Java Swing, MVC |
| Entorno | Java 21, Maven y JUnit Jupiter 6.1.3 |
| Resultado | BUILD SUCCESS |

##### Alcance de las pruebas

Se ha implementado y verificado el cliente Swing del CU16,
integrado con los mecanismos comunes de autenticación,
navegación y comunicación con el servidor.

La interfaz presenta tres bloques de información:

- Ocupación de agendas por médico.
- Disponibilidad de fechas para medir esperas por prioridad.
- Cancelaciones agrupadas por tipo de prueba.

Se han comprobado la presentación de los informes, los
estados vacíos, la actualización de datos, la autorización,
la recuperación ante errores técnicos y el cierre de sesión.

Las consultas se ejecutan fuera del EDT mediante SwingWorker.
Las actualizaciones de la interfaz se realizan en el EDT y
se descartan las respuestas que pertenecen a sesiones,
fachadas o activaciones anteriores.

##### Diseño de casos de prueba

El catálogo del cliente comprende los casos CPC01–CPC58,
aplicando técnicas Each-Use, Pairwise, valores límite,
particiones de equivalencia, transiciones de estado,
regresión, concurrencia e inyección de fallos.

| Ámbito | Casos diseñados | Ejecuciones superadas |
|---|---:|---:|
| Vinculación, vista y modelos (CPC01–CPC22) | 22 | 22 |
| Controlador (CPC23–CPC45) | 23 | 28 |
| Navegación común (CPC46–CPC52) | 7 | 10 |
| Integración cliente-servidor (CPC53–CPC58) | 6 | 9 |
| Total | 58 | 69 |

Las ejecuciones adicionales corresponden a las variantes
parametrizadas de los casos de prueba.

##### Resultados de ejecución (Surefire)

La verificación limpia del reactor finalizó el 13/12/2026
a las 23:15:09 mediante el comando:

`mvn -B -o -pl servidor -am clean verify`

| Ámbito | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| Cliente | 1861 | 1861 | 0 | 0 | 0 |
| Servidor | 2977 | 2977 | 0 | 0 | 0 |
| Total del reactor | 4838 | 4838 | 0 | 0 | 0 |

Las nueve ejecuciones de integración Swing del CU16 están
incluidas en las pruebas del módulo servidor.

##### Resultados de cobertura (JaCoCo)

| Ámbito | Líneas cubiertas | Ramas cubiertas |
|---|---:|---:|
| Cliente global | 7415/7870 (94,22 %) | 2586/3117 (82,96 %) |
| Servidor global | 3485/3577 (97,43 %) | 1651/1820 (90,71 %) |
| ServicioInformesOperativos | 39/39 (100 %) | 8/12 (66,67 %) |
| GestionInformesOperativosAdaptador | 16/16 (100 %) | No aplica |

Los resultados corresponden a la verificación conjunta
del 13/12/2026 y proceden de los informes XML de JaCoCo.

En la verificación específica de la etapa del controlador,
ControladorInformesOperativos y sus clases internas
alcanzaron 66/73 líneas (90,41 %) y 26/30 ramas (86,67 %).

Se superaron los controles de cobertura JaCoCo configurados.

No se dispone de capturas gráficas de cobertura del cliente,
pero los resultados numéricos están registrados en el
catálogo de pruebas del repositorio.

##### Trazabilidad

- [Catálogo de pruebas del cliente CU16](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU16-casos-prueba-cliente.md)

##### Limitaciones de la verificación

Las pruebas de integración utilizan el cliente Swing,
el adaptador y el servicio real del servidor dentro
de una misma JVM, con repositorios en memoria y un
proveedor SSO de pruebas.

No se acredita la comunicación mediante una red real
ni la integración con un proveedor SSO externo.

El bloque de esperas presenta la disponibilidad de fechas
necesarias para su medición, sin calcular duraciones
cuando no existen los extremos temporales requeridos.

##### Evidencias gráficas de la demostración funcional

La demostración gráfica se realizó el 13/12/2026.
Las siguientes capturas documentan la presentación de
informes operativos y distintos escenarios funcionales,
de error y de control de acceso.

**Evidencia 1 — Acceso al área administrativa:**

<img width="711" height="606" alt="Captura de pantalla 2026-12-13 232754" src="https://github.com/user-attachments/assets/c09b14b6-1018-4c22-a951-bf39ecf09826" />

**Evidencia 2 — Consulta satisfactoria de informes operativos:**

<img width="701" height="596" alt="Captura de pantalla 2026-12-13 232806" src="https://github.com/user-attachments/assets/a47bb675-a201-4c5c-8a91-1d2eae3c87d2" />

**Evidencia 3 — Visualización completa de los tres bloques del informe:**

<img width="1916" height="1015" alt="Captura de pantalla 2026-12-13 232906" src="https://github.com/user-attachments/assets/5649c9ce-de48-4d8c-8fc0-64fb22239cb7" />

**Evidencia 4 — Informe completamente vacío:**

<img width="698" height="595" alt="Captura de pantalla 2026-12-13 233300" src="https://github.com/user-attachments/assets/2d8e4699-3f3b-46fb-80ec-95f5c5d36762" />

**Evidencia 5 — Informe parcialmente vacío:**

<img width="702" height="596" alt="Captura de pantalla 2026-12-13 233422" src="https://github.com/user-attachments/assets/a2806b92-8209-4705-90f8-e9886a7751bc" />

**Evidencia 6 — Gestión de un error técnico durante la consulta:**

<img width="702" height="597" alt="Captura de pantalla 2026-12-13 233507" src="https://github.com/user-attachments/assets/27d48b17-1306-4b11-b70b-eb2d4e0da7f1" />

**Evidencia 7 — Recuperación de la consulta tras el error técnico:**

<img width="702" height="581" alt="Captura de pantalla 2026-12-13 233629" src="https://github.com/user-attachments/assets/cc3825ae-5d35-4bc9-85f3-87b8d5d32b53" />

**Evidencia 8 — Acceso denegado y bloqueo de la actualización:**

<img width="703" height="592" alt="Captura de pantalla 2026-12-13 233705" src="https://github.com/user-attachments/assets/e000c6e4-c940-47ca-82fe-014653b6aafc" />


Las evidencias muestran la presentación de resultados,
los avisos de ausencia de datos, la gestión de errores
técnicos y la denegación de acceso a los informes.

#### Integración continua y revisión humana

La implementación del CU16 se encuentra integrada en develop
tanto en el servidor como en el cliente.

| Módulo | Pull Request | GitHub Actions | Resultado | Revisión humana |
|---|---|---|---|---|
| Servidor | [#165](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/165) | [Build con Maven #171](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49154648225) | SUCCESS | No acreditada |
| Cliente | [#168](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/168) | [Build con Maven #173](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49179633678) | SUCCESS | APPROVED |

La PR #165 del servidor se fusionó el 13/12/2026.
La PR #168 del cliente se fusionó el 14/12/2026,
en horario de España.

La revisión humana independiente del cliente fue aprobada
por Ana-NH el 14/12/2026, en horario de España.

##### Documentación complementaria

La PR [#179](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/179)
incorporó cinco diagramas PlantUML adicionales:

- Análisis del servidor.
- Análisis del cliente.
- Diseño del cliente.
- Secuencias del servidor.
- Secuencias del cliente.

Esta PR se integró en develop el 14/12/2026.

##### Evaluación de los criterios de calidad

| Criterio | Resultado obtenido | Cumplimiento |
|---|---|---|
| Pruebas automatizadas | 4838 ejecuciones superadas | Sí |
| Fallos, errores y omisiones | 0 | Sí |
| Cobertura global de líneas del cliente | 94,22 % | Sí |
| Cobertura global de ramas del cliente | 82,96 % | Sí |
| Cobertura global de líneas del servidor | 97,43 % | Sí |
| Cobertura global de ramas del servidor | 90,71 % | Sí |
| Controles JaCoCo configurados | Superados | Sí |
| Demostración gráfica del cliente | 8 capturas documentadas | Acreditada |
| Integración continua del servidor | SUCCESS | Sí |
| Integración continua del cliente | SUCCESS | Sí |
| Revisión humana del cliente | APPROVED | Sí |
| Revisión humana del servidor | Revisión interna del código y las pruebas realizada el 13/12/2026 | Realizada |
| Análisis local PMD CPD | Medición posterior del 14/12/2026: cliente 1,689 % y servidor 0,270 % por tokens | Documentado con alcance temporal diferenciado |
| Análisis oficial SonarQube | Sin evidencia disponible | Pendiente de acreditación |

##### Análisis de duplicación de código (PMD CPD)

Se han diferenciado las verificaciones originales del CU16,
realizadas el 13/12/2026, de una medición posterior
recuperada del repositorio.

**Verificaciones originales del CU16 — 13/12/2026**

No se han recuperado informes CPD que permitan acreditar
el porcentaje de duplicación del servidor o del cliente
en las ejecuciones originales del CU16.

Por tanto, no se atribuyen a estas ejecuciones los
porcentajes obtenidos posteriormente.

**Medición posterior recuperada — 14/12/2026**

| Módulo | Versión del informe | Tokens duplicados / totales | Duplicación | Grupos CPD |
|---|---|---|---|---:|
| Cliente | 1.19.2-SNAPSHOT | 1370/81122 | 1,689 % | 12 |
| Servidor | 1.12.0-SNAPSHOT | 130/48201 | 0,270 % | 1 |

Los porcentajes se calcularon sobre tokens y no sobre
líneas físicas de código.

En el cliente se identifica una duplicación que afecta a
los tres modelos de tablas del CU16:
ModeloTablaCancelaciones, ModeloTablaDisponibilidadEspera
y ModeloTablaOcupacionAgendas. El informe muestra un
fragmento de 15 líneas.

En el servidor, el grupo detectado corresponde a la clase
compartida ComposicionCitasAdministrativas e incluye el
montaje ConInformesOperativos del CU16. El informe muestra
un fragmento de 44 líneas.

Las longitudes de los fragmentos no representan un total
global acreditado de líneas físicas duplicadas.

**Trazabilidad del análisis**

- [Resumen de evidencias de calidad](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/README.md)
- [Informe CPD del cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU17/cpd-cliente.html)
- [Informe CPD del servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU17/cpd-servidor.html)

La medición recuperada es posterior a las verificaciones
originales del CU16 y no debe interpretarse como su
resultado histórico.

No se dispone de una comprobación oficial de SonarQube
específica del CU16.

##### Observaciones finales

El CU16 dispone de implementación y pruebas del servidor
y del cliente, con integración continua satisfactoria.

La verificación conjunta del 13/12/2026 registró
4838 pruebas superadas, sin fallos, errores ni omisiones.

Se han incorporado tres capturas JaCoCo del servidor
y ocho capturas de la demostración funcional del cliente.

Quedan pendientes de acreditación la comprobación oficial
mediante SonarQube y la revisión independiente del servidor.

La actualización del modelo compartido de Visual Paradigm
se ha aplazado hasta el final del desarrollo por acuerdo
del equipo.

### 7.17. CU17 — Configurar parámetros del sistema

#### Servidor — Refactorización — 02/12/2026
- **Fecha:** 02/12/2026. **Módulo / versión:** `servidor` / `1.0.0-SNAPSHOT`.
- **Rama y commit:** `bugfix/CU17-refactor-servicio` (`3d15a3d`). **Issue/PR:** #68 (original #24) / [PR #69].
- **RF, decisión y diseño:** RF17 · D-0012 · `docs/diagramas/CU17-diseno-servidor.puml`.
- **Clases bajo prueba y tests:** `ParametroSistema` (`ParametroSistemaTest`), `RepositorioParametrosSistema` (`RepositorioParametrosSistemaTest`), `GestionParametrosSistemaImpl` (`GestionParametrosSistemaTest`).
- **Técnicas y trazabilidad:** `docs/pruebas/CU17-casos-prueba.md` (`CP-01` a `CP-13`).
- **Surefire (CU17):** 25 ejecutadas, 25 superadas, 0 fallos, 0 errores, 0 omitidas (Global módulo `servidor`: 403 ejecutadas, 403 superadas, 0 fallos, 0 errores, 0 omitidas).
- **JaCoCo (CU17):** `GestionParametrosSistemaImpl` 27/28 líneas y 22/24 ramas; `GestionParametrosSistemaAdaptador` 15/15 líneas; `ParametroSistema` 32/32 líneas y 20/20 ramas; `RepositorioParametrosSistema` 17/17 líneas y 10/10 ramas.
- **Evidencias:** CSV JaCoCo y CPD reproducibles se conservan en la Wiki; las capturas PNG siguen pendientes.
- **Test vacío:** eliminado `GestionParametrosSistemaMockTest.java`; no quedan archivos Java de 0 bytes.
- **Incidencias y limitaciones:** Persistencia en memoria sin BD real (D-006/D-012).
- **Estado:** Integrado en `develop`, alcance de servidor verificado.

#### Cliente — 03/12/2026

##### Datos generales

| Campo | Valor |
|---|---|
| Fecha | 03/12/2026 |
| Requisito funcional | RF17 |
| Módulo | Cliente e integración cliente-servidor (`contratos`, `cliente`, `servidor`) |
| Versión del cliente durante las pruebas | 1.2.0-SNAPSHOT |
| Versión del servidor durante las pruebas | 1.0.0-SNAPSHOT |
| Release objetivo | v0.1.0 |
| Fase / Iteración | Elaboración · Iteración 1 |
| Tipo de actuación | Implementación de nueva funcionalidad |
| Rama | `feature/CU17-cliente` |
| Decisiones arquitectónicas | D-0012 y D-0013 |
| Clases bajo prueba | `VistaConfiguracionParametros`, `ControladorConfiguracionParametros`, `NavegadorAplicacion` y `GestionParametrosSistemaAdaptador` |
| Issue | [#84](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/84) |
| Commit verificado | `b34d19f` |
| Pull Request | [PR #86] |

##### Diseño y trazabilidad de pruebas

El diseño de pruebas se encuentra en `docs/pruebas/CU17-casos-prueba-cliente.md` (partición de equivalencia, valores límite, Each-Use, Pairwise y conjetura de errores).

| Casos de prueba | Componente | Clase de pruebas | Ejecutadas | Resultado |
|---|---|---|---:|---|
| CP-AD-01 a CP-AD-04 | Adaptador servidor | `GestionParametrosSistemaAdaptadorTest` | 4 | 4/4 superadas |
| CP-VI-01 a CP-VI-04 | Vista Swing | `VistaConfiguracionParametrosTest` | 4 | 4/4 superadas |
| CP-CO-01 a CP-CO-10 | Controlador MVC | `ControladorConfiguracionParametrosTest` | 10 | 10/10 superadas |
| CP-NA-01 a CP-NA-03 | Navegación CU17 | `NavegadorConfiguracionParametrosTest` | 2 | 2/2 superadas |
| CP-IN-01 a CP-IN-02 | Integración cliente-servidor | `ConfiguracionParametrosCu17IntegracionTest` | 2 | 2/2 superadas |

##### Resultados de JaCoCo (clases propias de CU17)

| Clase | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| `VistaConfiguracionParametros` | 164/164 | 100 % | 22/24 | 91,67 % |
| `ControladorConfiguracionParametros` | 93/96 | 96,88 % | 37/48 | 77,08 % |
| `GestionParametrosSistemaAdaptador` | 15/15 | 100 % | No aplica | No aplica |
| **Total CU17 (cliente + adaptador)** | **272/275** | **98,91 %** | **59/72** | **81,94 %** |

##### Verificación gráfica, limitaciones y estado

- **Comando ejecutado:** `mvn clean verify` → **BUILD SUCCESS** (0 fallos, 0 errores, 0 omitidos).
- **Demostración gráfica:** implementada en `DemoConfiguracionParametrosCu17` (entorno de pruebas, fuera de producción).
- **Evidencias:** pendientes capturas de JaCoCo, Surefire, CPD y demostración gráfica `DemoConfiguracionParametrosCu17`.
- **Limitaciones:** comunicación cliente-servidor simulada dentro de la misma JVM (D-004 / D-0013).
- **CPD:** cliente 1,689 %; servidor 0,270 % sobre código de producción.
- **Estado:** implementado y verificado; pendiente de capturas manuales y revisión independiente formal.

**Actualización del estado de integración.** La PR #86 del cliente se integró en develop (714bf21). Las menciones anteriores a la fusión pendiente corresponden al momento de las pruebas.

#### Actualización de evidencias — 15/12/2026

Se incorporaron cuatro capturas JaCoCo específicas de CU17 y dos capturas Surefire que muestran los totales globales de los módulos cliente y servidor, no pruebas exclusivas del caso. Los informes CPD de cliente y servidor están disponibles como HTML, pero son mediciones de módulo y no capturas específicas de CU17. El archivo vacío `GestionParametrosSistemaMockTest.java` no existe en `develop`.

- [Inventario y alcance de las capturas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU17/README.md)
- [Capturas CU17](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/pruebas/evidencias/CU17/capturas)
- [CPD cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU17/cpd-cliente.html) · [CPD servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU17/cpd-servidor.html)

### 7.18. CU18 — Gestionar roles y permisos de usuarios

#### Datos generales

| Campo | Valor |
|---|---|
| Requisito funcional | RF18 |
| Actor principal | Administrador |
| Fecha de desarrollo y verificación | 09/12/2026 - 10/12/2026 |
| Fase | Construcción |
| Iteración original | 18 |
| Iteración replanificada | 6 |
| Release objetivo | v0.6.0 |
| Issue general | [#25](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/25) |
| Issue del servidor | [#149](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/149) |
| Issue del cliente | [#155](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/155) |
| Pull Request del servidor | [#154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154) |
| Pull Request del cliente | [#156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156) |
| Rama del servidor | `feature/CU18-servidor` |
| Rama del cliente | `feature/CU18-cliente` |
| Estado | Servidor y cliente integrados en develop |

#### Estado de implementación

| Actividad | Servidor | Cliente |
|---|---|---|
| Requisitos y análisis | Completados | Completados |
| Diseño | Completado | Completado |
| Implementación | Completada | Completada |
| Diseño e implementación de pruebas | Completados | Completados |
| Pruebas automatizadas específicas | 481/481 | 118/118, incluidas 13 de integración |
| Regresiones del cliente CU01 | 43/43 | — |
| Cobertura Each-Use | 90/90 (100 %) | 73/73 (100 %) |
| Cobertura Pairwise | 503/503 (100 %) | 240/240 (100 %) |
| Verificación y regresión | Superadas | Superadas |
| Cobertura específica de líneas | 96,90 % | 92,15 % |
| Cobertura específica de ramas | 85,34 % | 83,48 % |
| Diagramas PlantUML | Elaborados | Elaborados |
| Actualización de Visual Paradigm | Pendiente | Pendiente |
| Documentación de pruebas | Completada | Completada |
| Versionado Maven | 1.9.0-SNAPSHOT | 1.17.0-SNAPSHOT |
| Integración continua | Superada | Superada |
| Verificación gráfica | No aplica | 12/12 pruebas manuales registradas como superadas |
| Revisión humana independiente formal | Pendiente de acreditación | Pendiente de acreditación |
| Integración en develop | Completada mediante PR #154 | Completada mediante PR #156 |

Tras finalizar la implementación del servidor y del cliente,
se han superado 4165 pruebas globales, sin fallos, errores
ni omisiones.

La cobertura global ponderada alcanza el 94,96 % de líneas
y el 84,98 % de ramas. La duplicación de código medida
mediante PMD CPD es del 0,5771 %.

#### Servidor

##### Funcionalidades implementadas

- Consulta de usuarios autenticables.
- Consulta de roles existentes.
- Consulta del catálogo de permisos.
- Consulta de los permisos de un rol.
- Modificación del rol de un usuario.
- Concesión de permisos.
- Retirada de permisos.

##### Seguridad y autorización

Se reutilizan los cuatro roles existentes: PACIENTE,
MEDICO, ADMINISTRATIVO y ADMINISTRADOR.

Se implementa la autorización efectiva en servidor,
la protección del perfil administrador, la revocación
de sesiones, la gestión de revisiones, la consistencia
de las modificaciones y el control de concurrencia.

El catálogo contiene 26 permisos funcionales, cuatro
aplicados efectivamente y 22 pendientes de integración
transversal.

Se conservan las restricciones de titularidad existentes.

##### Resultados de pruebas

| Indicador | Resultado |
|---|---:|
| Nuevas invocaciones en servidor | 481/481 |
| Regresiones del cliente CU01 | 43/43 |
| Total de nuevas invocaciones | 524/524 |
| Regresión global | 4047/4047 |
| Fallos, errores y omitidas | 0 |
| Each-Use | 90/90 |
| Pairwise | 503/503 |
| Filas combinatorias | 120 |
| Cobertura específica del servidor — Líneas | 96,90 % |
| Cobertura específica del servidor — Ramas | 85,34 % |
| Duplicación global CPD | 0,4625 % |

##### Comprobaciones manuales

| ID | Escenario | Resultado comunicado |
|---|---|---|
| MAN-S01 | Cambio de rol y revocación de sesiones | Satisfactorio |
| MAN-S02 | Retirada y restitución de permisos | Satisfactorio |
| MAN-S03 | Catálogo de permisos y restricciones | Satisfactorio |
| MAN-C01 | Denegación de gestión y reentrada en Mis citas | Satisfactorio |
| MAN-C02 | Aislamiento entre sesiones Swing | Satisfactorio |

Las comprobaciones gráficas corresponden a las
adaptaciones del cliente CU01 y no al futuro
cliente propio de CU18.

#### Cliente

##### Datos generales

| Campo | Valor |
|---|---|
| Requisito y actor | RF18 · Administrador |
| Iteración y versión | 6 · v0.6.0 |
| Cierre y rama | 10/12/2026 · feature/CU18-cliente |
| Seguimiento | #25 · #155 · PR #156 |
| Versiones SNAPSHOT | Contratos 0.9.0 · Cliente 1.17.0 · Servidor 1.9.0 |

##### Diseño de pruebas y trazabilidad

El diseño ac4ea53 y la implementación cc7e9ee se contrastan con las matrices 48f0869 y las pruebas 4a1c031. El catálogo comprende 31 casos dirigidos y 87 combinatorios automatizados, más 12 verificaciones manuales. Las 130 comprobaciones de RF18 incluyen los recorridos gráficos.

| Clase o grupo | Módulo | Ejecuciones |
|---|---|---:|
| AplicacionClienteRolesPermisosTest | Cliente | 13 |
| ControladorRolesPermisosCambiosTest | Cliente | 27 |
| ControladorRolesPermisosConcurrenciaTest | Cliente | 20 |
| ControladorRolesPermisosConsultasTest | Cliente | 15 |
| ControladorRolesPermisosErroresTest | Cliente | 22 |
| EstadoRolesPermisosTest | Cliente | 4 |
| VistaRolesPermisosTest | Cliente | 4 |
| Cu18RolesPermisosSwingIntegracionTest | Servidor | 13 |

##### Each-Use y Pairwise

| Matriz | Filas | Niveles | Pares |
|---|---:|---:|---:|
| PW-N · acceso y composición | 12 | 9 | 21 |
| PW-C · presentación y lecturas | 14 | 10 | 29 |
| PW-R · cambio de rol | 12 | 13 | 42 |
| PW-P · edición de permisos | 15 | 14 | 46 |
| PW-E · errores de escritura | 19 | 16 | 65 |
| PW-S · concurrencia y vigencia | 15 | 11 | 37 |
| Total | 87 | 73/73 | 240/240 |

##### Resultados Surefire

Los totales incluyen la regresión de otros casos de uso. Las pruebas específicas ya están contabilizadas en su módulo.

| Ámbito | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| Cliente | 1633 | 0 | 0 | 0 |
| Servidor | 2532 | 0 | 0 | 0 |
| Total | 4165 | 0 | 0 | 0 |

##### Cobertura JaCoCo

| Ámbito | Líneas cubiertas | Ramas cubiertas |
|---|---:|---:|
| Cliente | 6918/7352 (94,10 %) | 2426/2939 (82,55 %) |
| Servidor | 2790/2871 (97,18 %) | 1274/1415 (90,04 %) |
| Global | 9708/10223 (94,96 %) | 3700/4354 (84,98 %) |
| VistaRolesPermisos | 198/231 | 67/94 |
| EstadoRolesPermisos | 57/58 | 49/56 |
| ControladorRolesPermisos | 285/297 | 167/189 |
| Conjunto de los tres archivos | 540/586 (92,15 %) | 283/339 (83,48 %) |

##### Pruebas de integración

Las 13 ejecuciones de integración de Swing se contabilizan en servidor. Junto con las 105 del módulo cliente explican el incremento de 4047 (§5.41) a 4165 (§5.42). Las verificaciones manuales quedan fuera de Surefire.

##### Duplicación CPD

Maven PMD CPD 3.26.0. Cliente 136/14445, servidor 0/7884 y contratos 0/1239. El global ponderado es 136/23568 (0,5771 %, inferior al 3 %). Los tres bloques eran preexistentes.

##### Verificación gráfica

Se ha implementado el lanzador de demostración:

`DemoGestionRolesPermisosCu18`

El lanzador permite ejecutar la aplicación Swing utilizando
los componentes reales del cliente y del servidor CU18,
con datos sintéticos y repositorios en memoria.

Se han registrado las siguientes comprobaciones manuales:

| Identificador | Comprobación | Resultado |
|---|---|---|
| MAN-01 | Inicio de sesión como administrador | Superada |
| MAN-02 | Acceso a CU18 desde el área administrativa | Superada |
| MAN-03 | Consulta y actualización de usuarios | Superada |
| MAN-04 | Identificación de cuentas con etiquetas duplicadas | Superada |
| MAN-05 | Cambio de rol y revocación de sesión | Superada |
| MAN-06 | Cancelación de modificaciones | Superada |
| MAN-07 | Consulta del catálogo de permisos | Superada |
| MAN-08 | Retirada de permisos | Superada |
| MAN-09 | Restitución de permisos | Superada |
| MAN-10 | Protección de permisos y perfiles | Superada |
| MAN-11 | Gestión de rechazos y conflictos | Superada |
| MAN-12 | Navegación y cierre de sesión | Superada |
| **Total** | | **12/12** |

Resultados registrados según confirmación humana
del 10/12/2026.

<img width="622" height="866" alt="Captura de pantalla 2026-12-10 000430" src="https://github.com/user-attachments/assets/1a39a401-1cb7-46e8-9cee-a1617a6301ab" />

<img width="607" height="831" alt="Captura de pantalla 2026-12-10 000509" src="https://github.com/user-attachments/assets/f81d257f-f81c-43c0-a8a7-9dff5e1f56d9" />
<img width="627" height="852" alt="Captura de pantalla 2026-12-10 000531" src="https://github.com/user-attachments/assets/800f4f48-b740-4d63-ae00-a70fa0ad0fb6" />

<img width="620" height="866" alt="Captura de pantalla 2026-12-10 000606" src="https://github.com/user-attachments/assets/02556b1f-aae8-4277-9f66-09a03099371b" />

<img width="620" height="852" alt="Captura de pantalla 2026-12-10 000621" src="https://github.com/user-attachments/assets/2c878e60-54af-405f-bf29-9f6208c874d2" />

<img width="628" height="858" alt="Captura de pantalla 2026-12-10 000715" src="https://github.com/user-attachments/assets/6b7e67b8-3c84-40f9-bfdb-1edbdcb3130e" />

El lanzador de demostración se encuentra en el entorno
de pruebas del servidor y queda fuera de los artefactos
de producción.

##### Integración continua

[Actions #161](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48430647537) finalizó correctamente sobre 3c8b34a, fusión temporal de comprobación. La [PR #156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156) integró la rama sincronizada bf7ffb4 mediante 8fe585a. No consta aprobación formal.

##### Defectos

Las pruebas de errores de escritura y concurrencia cubren escenarios de regresión. Los hallazgos A-01 a A-07 corresponden a la auditoría de la etapa servidor de CU18 (PR #154), no a la etapa cliente: A-01 y A-06 afectan al cliente CU01; A-02, A-03 y A-05 al servidor CU18; A-04 a los contratos CU18; y A-07 a las pruebas CU18. Véase el apartado 8.

##### Estado de implementación

Cliente integrado. La confirmación humana del 10/12/2026 acredita 12 de 12 verificaciones manuales. Las seis capturas ilustran el recorrido sin establecer una equivalencia de una captura por caso.

##### Observaciones y limitaciones

El [resumen de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/bf7ffb4/docs/pruebas/CU18-resumen-testing-cliente.md) se complementa con las matrices de diseño. Las dos imágenes generadas sin pantalla se distinguen de la ejecución manual. El seguimiento económico siguiente corresponde al CU completo. Las estimaciones de 43,1 h y 1078 € sin IA y 33,9 h y 848 € con IA no permiten aislar el coste real del cliente.


#### Seguimiento del esfuerzo y coste

| Campo | Resultado |
|---|---|
| Estimación original del CU18 sin IA | 43,1 h |
| Estimación original del CU18 con IA | 33,9 h |
| Coste estimado sin IA | 1078 € |
| Coste estimado con IA | 848 € |
| Esfuerzo real del servidor | Pendiente de registro |
| Esfuerzo real del cliente | Pendiente de registro |
| Esfuerzo real total | Pendiente de registro |
| Coste real total | Pendiente de registro |

Las estimaciones originales corresponden al caso de uso
completo, incluyendo servidor y cliente.

El coste real se calculará aplicando una tarifa de 25 €/hora.

Las estimaciones originales corresponden al caso
de uso completo, incluyendo servidor y cliente.

#### Observaciones

Se ha completado la implementación del servidor y del
cliente Swing del CU18, utilizando una arquitectura MVC
y reutilizando los contratos compartidos del proyecto.

Durante la etapa del servidor se han incorporado 481
pruebas específicas y 43 pruebas de regresión del cliente
CU01.

Durante la etapa del cliente se han incorporado 118
pruebas automatizadas, de las cuales 13 corresponden
a pruebas de integración con el servidor real.

En conjunto, ambas etapas han añadido 642 ejecuciones
automatizadas, alcanzando un total de 4165 pruebas
globales superadas.

Se ha alcanzado el 100 % de cobertura Each-Use y Pairwise
de los elementos factibles definidos en cada etapa.

Se han registrado 12 comprobaciones manuales del cliente
como satisfactorias mediante el lanzador
DemoGestionRolesPermisosCu18.

El servidor se encuentra integrado en develop mediante
la PR #154 y el cliente mediante la PR #156.
Ambas integraciones continuas han finalizado
satisfactoriamente.

Se mantiene la distinción entre los cuatro permisos
aplicados y los 22 pendientes de integración transversal.

Quedan pendientes la comprobación oficial mediante
SonarQube, la actualización de Visual Paradigm,
la acreditación de la revisión humana independiente
y la composición ejecutable final del producto (#106).

### 7.19. CU19 — Auditar actividades y accesos a datos clínicos

#### Servidor — 10/12/2026

##### Datos generales

| Campo | Resultado |
|---|---|
| Requisito funcional | RF19 |
| Actor principal | Administrador |
| Fase / iteración | Construcción / 6 |
| Release objetivo | v0.6.0 |
| Rama | `feature/CU19-servidor` |
| Issue original | #26 |
| Issue de implementación | [#157](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/157) |
| Pull Request | [#158](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/158) |
| Versión final del servidor | 1.10.0-SNAPSHOT |
| Versión de contratos | 0.10.0-SNAPSHOT |
| Responsable | Maria-2506 |
| Decisiones arquitectónicas | D-0012 y D-0013 |

##### Objetivo

Verificar que el sistema registra las operaciones críticas y los accesos a datos clínicos dentro del alcance instrumentado, conservando la identidad del actor, el instante de observación, la operación realizada, el resultado y la certeza de sus efectos.

Comprobar que únicamente los administradores autorizados pueden consultar el registro de auditoría y que los eventos no contienen credenciales, datos clínicos sensibles, imágenes ni textos libres procedentes de las operaciones auditadas.

El registro de auditoría permite consultar una instantánea ordenada por secuencia. La propia consulta genera un evento de auditoría que podrá observarse en una consulta posterior.

##### Diseño de pruebas

El diseño de pruebas se encuentra documentado en:

- `docs/pruebas/CU19-casos-prueba.md`.
- `docs/diagramas/CU19-diseno-servidor.md`.
- `docs/diagramas/CU19-diseno-servidor.puml`.

Se han aplicado las siguientes técnicas:

- Clases de equivalencia.
- Análisis de valores límite.
- Tablas de decisión.
- Each-Use.
- Pairwise.
- Conjetura de errores.
- Pruebas de concurrencia.
- Pruebas de integración entre servicios.
- Pruebas de regresión.

Se han diseñado 79 casos automatizados, dando lugar a 389 invocaciones JUnit, incluidas 381 invocaciones dirigidas y ocho invocaciones Pairwise.

Los escenarios contemplan:

- Validación de los contratos y del modelo de auditoría.
- Registro y recuperación de eventos.
- Secuencias crecientes e instantáneas inmutables.
- Identificación de usuarios y sistemas.
- Autorización, permisos y vigencia de sesiones.
- Registro de operaciones exitosas, rechazadas y fallidas.
- Operaciones sin cambios y efectos inciertos.
- Protección de información sensible.
- Integración con CU00, CU01, CU18, CU07 y CU09.
- Recuperación ante fallos de reloj o almacenamiento.
- Concurrencia y ausencia de duplicación de eventos.
- Auditoría de las propias consultas de CU19.

##### Matriz Pairwise del servidor

La matriz PW-01 comprueba fallos en el registro de auditoría después de confirmar una operación de negocio.

| Caso | Operación confirmada | Fallo de auditoría |
|---|---|---|
| PW-01.1 | Abrir sesión CU00 | Reloj |
| PW-01.2 | Abrir sesión CU00 | Anexado |
| PW-01.3 | Cerrar sesión CU00 | Reloj |
| PW-01.4 | Cerrar sesión CU00 | Anexado |
| PW-01.5 | Cambiar rol CU18 | Reloj |
| PW-01.6 | Cambiar rol CU18 | Anexado |
| PW-01.7 | Crear informe CU09 | Reloj |
| PW-01.8 | Crear informe CU09 | Anexado |

| Indicador | Resultado |
|---|---:|
| Niveles Each-Use | 6/6 |
| Pares factibles | 8/8 |
| Filas ejecutadas | 8/8 |
| Cobertura Each-Use | 100 % |
| Cobertura Pairwise | 100 % |
| Operaciones instrumentadas verificadas | 22/22 |

Las pruebas verifican que un fallo posterior de auditoría no altera una operación de negocio ya confirmada ni provoca su ejecución repetida.

La consulta específica de CU19 aplica una política más estricta: si no puede registrarse su propio evento, no entrega la instantánea al usuario.

##### Trazabilidad de las pruebas

La relación entre reglas de negocio, criterios de aceptación, operaciones auditadas, casos de prueba e invocaciones JUnit se encuentra en el catálogo del servidor.

Los identificadores de prueba se conservan en los métodos y en los informes Surefire.

Se han contrastado las 389 invocaciones con los informes XML y el CSV de trazabilidad.

##### Resultados de Surefire

| Indicador | Resultado |
|---|---:|
| Casos automatizados | 79 |
| Invocaciones ejecutadas | 389 |
| Invocaciones superadas | 389 |
| Fallos | 0 |
| Errores | 0 |
| Omitidas | 0 |
| Pruebas globales del cliente | 1633 |
| Pruebas globales del servidor | 2923 |
| Total global | 4556 |

**Resultado:** BUILD SUCCESS.

Las evidencias globales de Surefire se recogen en el apartado 5.43.

##### Resultados de JaCoCo

| Clase / alcance | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| EstadoAuditoria | 1/1 | 100 % | — | — |
| EventoAuditoria | 5/5 | 100 % | 2/2 | 100 % |
| GestionAuditoriaAdaptador | 29/29 | 100 % | 12/12 | 100 % |
| HechoAuditoria | 77/78 | 98,72 % | 77/78 | 98,72 % |
| RepositorioEventosAuditoriaEnMemoria | 12/12 | 100 % | — | — |
| ServicioAuditoria | 24/24 | 100 % | 4/4 | 100 % |
| **Nuevas clases del servidor CU19** | **148/149** | **99,33 %** | **95/96** | **98,96 %** |
| Clases existentes modificadas del servidor | 1103/1137 | 97,01 % | 469/521 | 90,02 % |

Las interfaces RegistradorAuditoria y RepositorioEventosAuditoria no contienen código ejecutable propio que deba medirse.

**Evidencia de JaCoCo — Servicio:**

<img width="780" height="184" alt="Captura de pantalla 2026-12-11 011521" src="https://github.com/user-attachments/assets/f3f7a9e9-a69c-4b51-b0c6-400adfce59bb" />

**Evidencia de JaCoCo — Adaptador:**

<img width="850" height="168" alt="Captura de pantalla 2026-12-11 011516" src="https://github.com/user-attachments/assets/db791bf3-393f-4009-8c67-f142b242a847" />

**Evidencia de JaCoCo — Modelo:**

<img width="957" height="151" alt="image" src="https://github.com/user-attachments/assets/5994dbf7-a419-4c2c-ade3-009fa36d5c4a" />

**Evidencia de JaCoCo — Persistencia:**

<img width="746" height="123" alt="image" src="https://github.com/user-attachments/assets/e729bd04-6afa-4c53-9875-b863da24046e" />

La cobertura específica de CU19 supera los objetivos de líneas y ramas establecidos.

Las clases compartidas modificadas se presentan por separado debido a su utilización por otros casos de uso.

##### Correcciones realizadas durante la revisión

| Identificador | Hallazgo | Acción realizada |
|---|---|---|
| D-01 | Identificadores opcionales de dominio fuera del formato admitido | Omitir selectivamente dichos identificadores en la frontera de auditoría, conservando la validación estricta del modelo y el resultado original de negocio |
| D-02 | Necesidad de distinguir la creación efectiva de un informe de la recuperación de uno equivalente | Obtener el resultado de la decisión sincronizada del repositorio y ajustar la certeza del efecto auditado |
| IM-02 | La cuenta utilizada en una prueba de acceso ajeno pertenecía al solicitante | Corregir la preparación de datos de la prueba utilizando una identidad realmente ajena |

Las correcciones D-01 y D-02 se implementaron en `a5fbcc7`.

La corrección de IM-02 corresponde a la preparación del escenario de prueba, no a un defecto demostrado del servicio.

D-02 se encuentra pendiente de ratificación formal por el equipo.

##### Observaciones y limitaciones del servidor

El servidor utiliza servicios y repositorios reales en memoria y dependencias externas controladas.

La auditoría se integra con las operaciones instrumentadas de CU00, CU01, CU07, CU09, CU18 y CU19.

No se registran contraseñas, tokens, datos clínicos completos, imágenes DICOM ni textos libres procedentes de los datos de negocio.

La secuencia identifica el orden de anexado al registro, no necesariamente el orden de confirmación de las operaciones de negocio.

La operación clínica y el registro de auditoría no constituyen una única transacción atómica.

Los datos del registro se pierden al reiniciar el montaje en memoria.

La persistencia duradera, el transporte entre procesos y la aplicación transversal de la auditoría a los restantes casos de uso quedan fuera del alcance actual. Su integración general se encuentra recogida en #106.

##### Estado del servidor

Servidor implementado, verificado e integrado en develop el 10/12/2026 mediante el PR #158.

Integración continua superada mediante Build con Maven #163.

---

#### Cliente — 11/12/2026

##### Datos generales

| Campo | Resultado |
|---|---|
| Rama | `feature/CU19-cliente` |
| Issue | [#159](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/159) |
| Pull Request | [#160](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/160) |
| Versión final del cliente | 1.18.0-SNAPSHOT |
| Versión del servidor | 1.10.0-SNAPSHOT |
| Arquitectura | Java 21, Swing y MVC |
| Contrato compartido | GestionAuditoria |
| Responsable | Maria-2506 |

##### Objetivo

Verificar que el administrador puede acceder al registro de auditoría desde el área común de administración, consultar los eventos y actualizar explícitamente la información.

La interfaz debe presentar los doce campos de cada evento de manera legible, respetar el orden de secuencia y permanecer en modo de solo lectura.

Se debe comprobar que las consultas no bloquean el hilo de eventos de Swing y que las respuestas correspondientes a activaciones anteriores se descartan correctamente.

##### Diseño de pruebas

El diseño se encuentra documentado en:

- `docs/pruebas/CU19-casos-prueba-cliente.md`.
- `docs/diagramas/CU19-diseno-cliente.md`.
- `docs/diagramas/CU19-diseno-cliente.puml`.

Se han diseñado 33 casos automatizados, con 173 invocaciones JUnit, y cinco recorridos manuales.

| Grupo de pruebas | Casos automatizados | Invocaciones |
|---|---:|---:|
| Composición | 3 | 14 |
| Controlador y concurrencia | 7 | 51 |
| Autenticación | 3 | 7 |
| Modelo | 6 | 9 |
| Navegación | 3 | 9 |
| Vista | 6 | 78 |
| Integración cliente-servidor | 5 | 5 |
| **Total** | **33** | **173** |

Las técnicas utilizadas incluyen clases de equivalencia, valores límite, Each-Use, Pairwise, pruebas de concurrencia, integración, regresión y comprobación gráfica.

##### Matrices Each-Use y Pairwise del cliente

| Matriz | Ámbito | Filas superadas | Niveles cubiertos | Pares factibles cubiertos |
|---|---|---:|---:|---:|
| NAV | Composición y navegación | 10/10 | 9/9 | 19/19 |
| PRE | Presentación de los datos | 6/6 | 9/9 | 30/30 |
| ASI | Ejecución asíncrona | 35/35 | 14/14 | 59/59 |
| **Total** | | **51/51** | **32/32** | **108/108** |

- Cobertura Each-Use ejecutada: 100 %.
- Cobertura Pairwise ejecutada: 100 %.

Las matrices, sus factores, restricciones y variantes se encuentran definidos en el catálogo de pruebas del cliente.

Las 51 invocaciones correspondientes a las matrices están incluidas en las 173 invocaciones totales.

##### Trazabilidad de las pruebas

| Requisito | Invocaciones superadas | Criterio de aceptación | Invocaciones superadas |
|---|---:|---|---:|
| CL-01 | 30 | CA-C01 | 28 |
| CL-02 | 55 | CA-C02 | 55 |
| CL-03 | 117 | CA-C03 | 117 |
| CL-04 | 59 | CA-C04 | 58 |
| CL-05 | 53 | CA-C05 | 53 |
| | | CA-C06 | 16 |

Una misma invocación puede acreditar varios requisitos y criterios de aceptación. Por tanto, las filas no se suman para calcular el número total de pruebas.

##### Resultados de Surefire

| Clase de pruebas | Ejecutadas | Superadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|---:|
| AplicacionClienteCu19Test | 14 | 14 | 0 | 0 | 0 |
| ControladorAuditoriaTest | 51 | 51 | 0 | 0 | 0 |
| ControladorAutenticacionCu19Test | 7 | 7 | 0 | 0 | 0 |
| ModeloTablaAuditoriaTest | 9 | 9 | 0 | 0 | 0 |
| NavegadorAuditoriaTest | 9 | 9 | 0 | 0 | 0 |
| VistaAuditoriaTest | 78 | 78 | 0 | 0 | 0 |
| **Total módulo cliente CU19** | **168** | **168** | **0** | **0** | **0** |
| Cu19AuditoriaSwingIntegracionTest | 5 | 5 | 0 | 0 | 0 |
| **Total etapa cliente** | **173** | **173** | **0** | **0** | **0** |

Junto con las 389 invocaciones correspondientes a la etapa servidor, se obtienen 562 invocaciones automatizadas asociadas a CU19.

La regresión final del sistema registra 4729 pruebas superadas, sin fallos, errores ni omisiones.

Las evidencias globales de Surefire se recogen en el apartado 5.44.

##### Resultados de JaCoCo

| Clase / alcance | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas | Cobertura de ramas |
|---|---:|---:|---:|---:|
| ModeloTablaAuditoria | 29/29 | 100 % | 13/13 | 100 % |
| VistaAuditoria | 73/73 | 100 % | 13/13 | 100 % |
| ControladorAuditoria | 65/76 | 85,53 % | 37/46 | 80,43 % |
| **MVC nuevo CU19** | **167/178** | **93,82 %** | **63/72** | **87,50 %** |
| AplicacionCliente | 245/303 | 80,86 % | 43/56 | 76,79 % |
| ControladorAutenticacion | 228/263 | 86,69 % | 150/176 | 85,23 % |
| NavegadorAplicacion | 543/567 | 95,77 % | 195/250 | 78,00 % |
| Clases compartidas | 1016/1133 | 89,67 % | 388/482 | 80,50 % |
| Código ejecutable cambiado en clases compartidas | 62/62 | 100 % | 25/26 | 96,15 % |

La cobertura específica del cliente CU19 se calcula sobre las tres clases nuevas del modelo, vista y controlador.

Las clases compartidas se presentan por separado.

**Evidencia de JaCoCo — Modelo:**

<img width="668" height="260" alt="Captura de pantalla 2026-12-11 011319" src="https://github.com/user-attachments/assets/0c85f221-1466-48fe-90bf-bb0fc01f0d69" />

**Evidencia de JaCoCo — Vista:**

<img width="789" height="231" alt="Captura de pantalla 2026-12-11 011304" src="https://github.com/user-attachments/assets/9b32bb08-49c8-4e6c-9da4-22603c9daf6a" />

**Evidencia de JaCoCo — Controlador:**

<img width="880" height="251" alt="Captura de pantalla 2026-12-11 011238" src="https://github.com/user-attachments/assets/1ceab3e9-e28d-408b-ae0f-27ee0ec2e518" />

##### Pruebas de integración cliente-servidor

Las pruebas de integración utilizan el montaje auditado real del servidor y los componentes Swing del cliente en una misma JVM.

| Caso | Escenario verificado | Resultado |
|---|---|---|
| IN-01 | Consulta de los doce campos y actualización de instantáneas | Superado |
| IN-02 | Revocación real de sesión y denegación de acceso | Superado |
| IN-03 | Coexistencia de CU18 y CU19 con una misma sesión | Superado |
| IN-04 | Flujo común de cierre y descarte de una respuesta retenida | Superado |
| IN-05 | Fallo de anexado del evento y recuperación mediante Actualizar | Superado |

Durante la revisión de IN-03 se eliminó una invocación directa al contrato que podía ocultar un funcionamiento incorrecto de la interfaz.

La prueba corregida abre CU18, espera la carga real de sus cuatro roles y comprueba posteriormente la existencia de un único evento exitoso CU18_CONSULTAR_ROLES en CU19.

Se mantuvo intacto el código de producción.

##### Verificación gráfica

Se ha ejecutado la demostración mediante el lanzador DemoAuditoriaCu19, utilizando datos sintéticos, el cliente Swing y los servicios reales del servidor.

La responsable ha confirmado los cinco recorridos manuales el 11/12/2026.

| Caso | Comprobación | Resultado |
|---|---|---|
| MAN-01 | Inicio de sesión, acceso desde el área administrativa y consulta inicial | Superado |
| MAN-02 | Actualización del registro y aparición del evento correspondiente a la consulta anterior | Superado |
| MAN-03 | Presentación de los doce campos, desplazamiento horizontal, UTC y ayudas contextuales | Superado |
| MAN-04 | Vuelta al menú, reentrada en auditoría y cierre de sesión | Superado |
| MAN-05 | Cierre de la ventana durante una respuesta retenida y liberación posterior sin reapertura | Superado |

**Resultado:** 5/5 recorridos manuales superados según confirmación de la responsable.

**Evidencia MAN-01 — Área inicial del administrador:**

<img width="956" height="505" alt="MAN01" src="https://github.com/user-attachments/assets/c3543542-2029-4eb1-9126-4d48ce912f4a" />

**Evidencia MAN-01 — Consulta inicial del registro:**

<img width="959" height="505" alt="MAN01 2" src="https://github.com/user-attachments/assets/9e8edf72-fcce-48da-a9f0-3384e85ff088" />

En la consulta inicial aparecen cuatro eventos correspondientes a la preparación del entorno de demostración y al inicio de sesión del administrador.

**Evidencia MAN-02 — Actualización del registro:**

<img width="959" height="503" alt="MAN02" src="https://github.com/user-attachments/assets/3cf73cf2-e760-4dbf-92ec-9f8b273671f2" />

Al actualizar aparece el quinto evento, correspondiente a la consulta anterior de CU19.

El evento generado por la propia actualización queda disponible en una consulta posterior.

**Evidencias MAN-03 — Presentación de los datos y ayudas contextuales:**

<img width="959" height="506" alt="MAN03" src="https://github.com/user-attachments/assets/db59e3dc-376b-40ad-a1a5-571dd750d573" />

<img width="958" height="197" alt="MAN03 2" src="https://github.com/user-attachments/assets/1b899fb4-1c7d-467f-8b8c-93d966e20364" />

Los doce campos se pueden consultar mediante desplazamiento horizontal. Los instantes se representan en UTC y conservan la precisión disponible. Los campos ausentes se muestran mediante un guion y las ayudas contextuales permiten consultar los valores completos.

Los identificadores utilizados en la demostración tienen 36 caracteres. La presentación de identificadores de 128 caracteres se verifica mediante la prueba automatizada VI-04.

**Evidencias MAN-04 — Navegación y cierre de sesión:**

<img width="959" height="506" alt="MAN04" src="https://github.com/user-attachments/assets/025e2ab5-a0ae-48d0-bb0e-4c8e588c68df" />

**Evidencias MAN-05 — Cierre durante una consulta:**

<img width="959" height="501" alt="MAN05" src="https://github.com/user-attachments/assets/2d06e842-0ff2-474b-9a2c-71706c5c7132" />

<img width="363" height="34" alt="MAN05terminal" src="https://github.com/user-attachments/assets/8b95481c-fb61-47e5-b70d-29144935c325" />

El lanzador permite retener temporalmente la entrega de una respuesta para comprobar que la ventana puede cerrarse sin esperar a que finalice la consulta.

Tras liberar la respuesta, la interfaz no vuelve a abrirse.

##### Cumplimiento de los criterios de calidad

| Indicador | Objetivo | Resultado | Cumplimiento |
|---|---:|---:|---|
| Pruebas automatizadas CU19 | 100 % | 562/562 | Sí |
| Pruebas globales | 100 % | 4729/4729 | Sí |
| Fallos | 0 | 0 | Sí |
| Errores | 0 | 0 | Sí |
| Omitidas | 0 | 0 | Sí |
| Cobertura específica de líneas del servidor | > 80 % | 99,33 % | Sí |
| Cobertura específica de ramas del servidor | ≥ 65 % | 98,96 % | Sí |
| Cobertura específica de líneas del cliente | > 80 % | 93,82 % | Sí |
| Cobertura específica de ramas del cliente | ≥ 65 % | 87,50 % | Sí |
| Cobertura global de líneas del cliente | > 80 % | 94,18 % | Sí |
| Cobertura global de ramas del cliente | ≥ 65 % | 82,88 % | Sí |
| Cobertura global de líneas del servidor | > 80 % | 97,38 % | Sí |
| Cobertura global de ramas del servidor | ≥ 65 % | 90,79 % | Sí |
| Each-Use y Pairwise aplicables | 100 % | 100 % | Sí |
| Pruebas de integración cliente-servidor | 100 % | 5/5 | Sí |
| Pruebas manuales | 100 % | 5/5 | Sí |
| Duplicación mediante PMD CPD | < 3 % | 0,690 % global | Sí |
| Integración continua | SUCCESS | SUCCESS | Sí |
| Verificación mediante SonarQube | Completada | Pendiente | Pendiente |

##### Trazabilidad de commits

Servidor:

| Commit | Contenido |
|---|---|
| 36ecd42 | Requisitos, análisis y diseño |
| a9e6faf | Núcleo de auditoría |
| e5a7c57 | Integración con seguridad |
| 32c7dbf | Integración con operaciones clínicas |
| b975990 | Revisión del diseño y catálogo de pruebas |
| a5fbcc7 | Correcciones D-01 y D-02 |
| 25810a9 | Primer bloque de pruebas |
| 1a466d1 | Pruebas restantes e integración |
| d69ca5c | Documentación de resultados |
| 23737a2 | Versionado del servidor y contratos |

Cliente:

| Commit | Contenido |
|---|---|
| e2eb306 | Requisitos, análisis y diseño |
| 0bc6a85 | Implementación MVC e integración con CU00 |
| d8ff8ff | Diseño de pruebas y matrices combinatorias |
| 0e7d157 | Implementación de pruebas e integración real |
| 661313b | Documentación de resultados |
| 37fed87 | Versionado del cliente |

##### Limitaciones

La integración se realiza dentro de una misma JVM y no acredita una comunicación de red entre procesos independientes.

La sustitución artificial del contrato durante una misma activación se contempla mediante una prueba defensiva. El resultado obsoleto se descarta y la recuperación se realiza mediante salida y reentrada.

La cancelación local de un SwingWorker no garantiza la interrupción de una operación ya iniciada en el servidor.

La auditoría se limita a las operaciones instrumentadas. Queda pendiente su integración transversal en #106.

D-0014 permanece pendiente de ratificación.

La medición de duplicación mediante PMD CPD no sustituye la comprobación oficial mediante SonarQube.

##### Estado final

El servidor y el cliente se encuentran implementados, verificados e integrados en develop mediante las PR #158 y #160.

Ambas Pull Requests fueron fusionadas por adrianarodriguez22, integrante distinta de la responsable del desarrollo.

La integración continua de ambas ramas ha finalizado satisfactoriamente.

No consta una aprobación formal registrada mediante el mecanismo de revisión de Pull Requests de GitHub.

La funcionalidad se encuentra incluida en la release v0.6.0, publicada el 12/12/2026.

Se ha utilizado ChatGPT y Codex como herramientas de asistencia durante el desarrollo, pruebas y documentación, bajo supervisión humana.

Quedan pendientes la consolidación del esfuerzo y coste reales, la actualización del modelo compartido de Visual Paradigm y los controles generales de calidad e integración indicados anteriormente.

### 7.20. CU20 — Integrar el sistema con otros sistemas hospitalarios

#### Datos generales

| Campo | Resultado |
|---|---|
| Caso de uso | CU20 |
| Requisito funcional | RF20 |
| Actor | Administrador |
| Fase | Elaboración |
| Iteración | 1 (replanificada) |
| Release objetivo | v0.1.0 |
| Decisiones arquitectónicas | D-0012 y D-0013 |
| Issue original | #27 |
| Issue de refactorización | #67 |
| Issue del cliente | #83 |
| Estado | Servidor y cliente integrados en develop |

#### Servidor — Refactorización — 01/12/2026

##### Datos de identificación

| Campo | Resultado |
|---|---|
| Módulo | servidor |
| Tipo de actuación | Refactorización del servicio |
| Versión | 1.0.0-SNAPSHOT |
| Clase principal | ServicioIntegracionHospitalaria |
| Dependencia externa | IntegracionHospitalaria |
| Doble de pruebas | IntegracionHospitalariaDoble |
| Issue | [#67](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/67) |
| Pull Request | [#71](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/71) |
| Fecha de fusión | 01/12/2026 |

##### Objetivo

Verificar el funcionamiento del servicio de integración
con otros sistemas hospitalarios, garantizando la separación
de responsabilidades y el cumplimiento de los requisitos
del CU20.

La refactorización sustituye la implementación simulada
de la lógica de negocio por un servicio real, manteniendo
la simulación únicamente en las dependencias externas.

##### Clases implementadas

**Modelo:**

- ConfiguracionIntegracion.
- ResultadoIntegracion.
- TipoSistemaHospitalario.
- EstandarInteroperabilidad.
- EstadoIntegracion.

**Servicio:**

- ServicioIntegracionHospitalaria.

**Integración externa:**

- IntegracionHospitalaria.

**Pruebas:**

- ServicioIntegracionHospitalariaTest.
- IntegracionHospitalariaDoble.

##### Funcionalidades verificadas

- Registro de configuraciones de integración.
- Consulta de integraciones registradas.
- Activación y verificación de conexiones.
- Sincronización de datos.
- Deshabilitación de integraciones.
- Validación del rol ADMINISTRADOR.
- Validación de identificadores y datos obligatorios.
- Control de identificadores duplicados.
- Tratamiento de integraciones inexistentes.
- Gestión de estados y errores de conexión.
- Protección de los datos mediante copias defensivas.

##### Diseño de pruebas

Se han aplicado las técnicas de clases de equivalencia,
valores límite, Each-Use y Pairwise cuando procede.

Se contemplan tanto los recorridos normales como los
alternativos y las situaciones de error.

El diseño y la trazabilidad de las pruebas se encuentran
en el siguiente documento:

[CU20-casos-prueba.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU20-casos-prueba.md).

##### Resultados de la refactorización inicial

| Indicador | Resultado |
|---|---|
| Pruebas ejecutadas | 34 |
| Pruebas superadas | 34 |
| Fallos | 0 |
| Errores | 0 |
| Cobertura del servicio declarada en el PR #71 | 100 % |

Los resultados corresponden a la refactorización inicial
registrada en el PR #71.

##### Adaptaciones posteriores del servidor

El PR #77, fusionado el 02/12/2026, adaptó el control
de acceso del servicio para utilizar el enumerado
común Rol de CU00.

La verificación global registrada en dicho PR obtuvo
499 pruebas superadas.

Posteriormente, el enumerado Rol fue trasladado al
módulo contratos, provocando un error de compilación
en el servicio y sus pruebas.

La incidencia se resolvió mediante el PR #80,
fusionado el 03/12/2026, actualizando las importaciones
correspondientes.

La verificación posterior mediante `mvn clean verify`
finalizó con BUILD SUCCESS.

#### Evidencias gráficas de cobertura (JaCoCo)

Las siguientes capturas corresponden a la ejecución de pruebas documentada para CU20 y muestran la cobertura global de los módulos cliente y servidor.

**Figura 1. Cobertura global del módulo cliente.**

Se alcanzó una cobertura del 95,95 % de líneas (1562/1628) y del 84,74 % de ramas (422/498).

<img width="1905" height="337" alt="image" src="https://github.com/user-attachments/assets/45b955c3-0001-49cd-9ef3-a721581d1ecb" />


**Figura 2. Cobertura global del módulo servidor.**

Se alcanzó una cobertura del 92,40 % de líneas (681/737) y del 86,20 % de ramas (331/384).

<img width="1910" height="345" alt="image" src="https://github.com/user-attachments/assets/269606c2-ff16-4826-945a-8099ce366d6e" />

Estas métricas corresponden a la totalidad de cada módulo y no exclusivamente a las clases implementadas para CU20.

#### Cliente — 03/12/2026

##### Datos generales

| Campo | Resultado |
|---|---|
| Módulo | cliente |
| Versión durante las pruebas | 1.2.0-SNAPSHOT |
| Versión entregada | 1.5.0-SNAPSHOT |
| Versión del servidor | 1.0.0-SNAPSHOT |
| Tipo de actuación | Implementación de nueva funcionalidad |
| Rama | feature/CU20-cliente |
| Arquitectura | Java 21, Swing, MVC, SOLID e inyección de dependencias |
| Issue | [#83](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/83) |
| Pull Request | [#88](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/88) |
| Fecha de ejecución | 03/12/2026 |
| Fecha de fusión | 03/12/2026 |
| Integración continua | Superada mediante GitHub Actions (commit ffaf2c3) |

##### Objetivo

Verificar el funcionamiento del cliente de CU20,
permitiendo al administrador gestionar las configuraciones
de integración hospitalaria mediante una interfaz gráfica
Swing integrada en la aplicación común.

Se pretende garantizar:

- La consulta de las integraciones existentes.
- El registro de nuevas configuraciones.
- La activación y verificación de conexiones.
- La deshabilitación de integraciones.
- La validación de los campos obligatorios.
- La actualización del listado y de los estados.
- El tratamiento de errores.
- La navegación restringida al administrador.
- La comunicación con el servicio real del servidor.
- La ejecución asíncrona sin bloquear la interfaz gráfica.

La sincronización de datos permanece como operación
del servidor, sin incorporar una funcionalidad manual
adicional no justificada por los requisitos.

##### Clases bajo prueba

**Cliente:**

- EstadoGestionIntegraciones.
- VistaGestionIntegraciones.
- ControladorGestionIntegraciones.
- NavegadorAplicacion.
- AplicacionCliente.

**Servidor:**

- ServicioIntegracionHospitalaria.
- GestionIntegracionesAdaptador.

**Contratos compartidos:**

- GestionIntegraciones.
- ConfiguracionIntegracionDto.
- IntegracionDto.
- ResultadoIntegracionDto.
- TipoSistemaHospitalarioDto.
- EstandarInteroperabilidadDto.
- EstadoIntegracionDto.

##### Diseño de pruebas

El diseño de pruebas se realizó antes de implementar
las clases de prueba.

Se han definido 38 casos de prueba, distribuidos
de la siguiente manera:

| Identificadores | Ámbito | Casos |
|---|---|---:|
| MOD-01 a MOD-05 | Modelo de presentación | 5 |
| VIS-01 a VIS-05 | Vista Swing | 5 |
| CTL-01 a CTL-15 | Controlador | 15 |
| ADP-01 a ADP-05 | Adaptador | 5 |
| INT-01 a INT-05 | Integración cliente-servidor | 5 |
| NAV-01 a NAV-03 | Navegación y composición | 3 |
| **Total** | | **38** |

Se han aplicado las siguientes técnicas:

- Clases de equivalencia.
- Valores límite cuando procede.
- Each-Use.
- Pairwise.
- Recorridos normales y alternativos.
- Pruebas de errores y regresión.

Se han considerado entradas válidas, nulas y vacías,
diferentes roles, estados de integración, tipos de
sistemas hospitalarios y estándares de interoperabilidad.

##### Pruebas Each-Use y Pairwise

Las pruebas contemplan los siguientes tipos de
sistemas hospitalarios:

- SSO.
- HCE.
- ADMISION.
- RIS_PACS.

Y los siguientes estándares:

- DICOM.
- HL7.
- FHIR.
- OIDC_SAML.

La matriz del caso ADP-01 incluye las 16 combinaciones
entre los cuatro tipos de sistemas y los cuatro
estándares de interoperabilidad.

También se verifican los diferentes estados de
integración:

- PENDIENTE.
- ACTIVA.
- ERROR_CONEXION.
- DESHABILITADA.

El diseño completo, las entradas, precondiciones,
resultados esperados y correspondencia con JUnit
se encuentran documentados en:

[CU20-casos-prueba-cliente.md](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU20-casos-prueba-cliente.md).

##### Clases de prueba implementadas

| Módulo | Clase de prueba |
|---|---|
| Cliente | EstadoGestionIntegracionesTest |
| Cliente | VistaGestionIntegracionesTest |
| Cliente | ControladorGestionIntegracionesTest |
| Cliente | NavegadorGestionIntegracionesTest |
| Cliente | AplicacionClienteTest |
| Servidor | GestionIntegracionesAdaptadorTest |
| Servidor | GestionIntegracionesCu20IntegracionTest |

Las pruebas de Swing se ejecutan respetando el Event
Dispatch Thread (EDT), utilizando mecanismos de
sincronización y esperas controladas.

##### Resultados de Surefire

| Tipo de prueba | Ejecutadas | Superadas | Fallos | Errores |
|---|---:|---:|---:|---:|
| Pruebas preexistentes del servicio | 31 | 31 | 0 | 0 |
| Pruebas del módulo cliente | 41 | 41 | 0 | 0 |
| Pruebas del adaptador | 20 | 20 | 0 | 0 |
| Pruebas de integración | 5 | 5 | 0 | 0 |
| **Total CU20** | **97** | **97** | **0** | **0** |

Los 38 casos de prueba diseñados para la etapa cliente
se encuentran implementados y verificados.

La parametrización y las diferentes comprobaciones
dan lugar a 66 nuevas ejecuciones de pruebas.

Las 31 pruebas preexistentes del servicio se incluyen
en el resultado final del CU20, sin volver a contabilizar
las 34 ejecuciones históricas de la refactorización inicial.

No se registraron pruebas omitidas.

##### Cobertura JaCoCo específica del CU20

| Ámbito | Líneas cubiertas/total | Cobertura de líneas | Ramas cubiertas/total | Cobertura de ramas |
|---|---:|---:|---:|---:|
| Cliente CU20 | 414/444 | 93,24 % | 117/154 | 75,97 % |
| Servidor CU20 | 161/161 | 100 % | 50/50 | 100 % |
| Contratos CU20 | 18/18 | 100 % | No aplicable | — |
| **Total CU20** | **593/623** | **95,18 %** | **167/204** | **81,86 %** |

La cobertura se calcula mediante la suma de los
contadores de las clases asociadas al CU20.

Las clases compartidas NavegadorAplicacion y
AplicacionCliente se incluyen en la cobertura global,
pero no en el cálculo específico del CU20.

Las pruebas de navegación y composición correspondientes
al CU20 sí se incluyen en el recuento de pruebas.

Los resultados superan el objetivo conjunto de cobertura
de líneas superior al 80 % y el mínimo de cobertura
de ramas del 65 %.

##### Pruebas de integración cliente-servidor

Las pruebas de integración utilizan:

- VistaGestionIntegraciones.
- ControladorGestionIntegraciones.
- GestionIntegraciones.
- GestionIntegracionesAdaptador.
- ServicioIntegracionHospitalaria.
- IntegracionHospitalariaDoble.

Se comprueba el funcionamiento conjunto de la vista,
el controlador, el contrato compartido, el adaptador
y el servicio real del servidor.

La dependencia hospitalaria externa se sustituye por
un doble de pruebas.

La comunicación se realiza mediante contratos Java
dentro de la misma JVM, sin conexiones reales con
sistemas hospitalarios.

| Indicador | Resultado |
|---|---|
| Pruebas ejecutadas | 5 |
| Pruebas superadas | 5 |
| Fallos | 0 |
| Errores | 0 |
| Resultado | Satisfactorio |

##### Demostración gráfica

**Fecha de ejecución:** 03/12/2026.

**Clase de demostración:** `DemoGestionIntegracionesCu20`.

La demostración se encuentra implementada en el entorno
de pruebas del servidor, fuera del código de producción.

Se reutiliza la aplicación común de CU00, el servicio
real de autenticación con su proveedor simulado y el
servicio real de integración hospitalaria.

| Caso | Descripción | Resultado |
|---|---|---|
| MAN01 | Inicio de sesión y acceso al área de administrador | Superado |
| MAN02 | Acceso a la gestión de integraciones y visualización del listado inicial | Superado |
| MAN03 | Registro de una integración hospitalaria | Superado |
| MAN04 | Activación y verificación de la integración | Superado |
| MAN05 | Deshabilitación de la integración | Superado |
| MAN06 | Consulta y actualización del listado de integraciones | Superado |
| MAN07 | Validación de campos obligatorios del formulario | Superado |
| **Total** | **7 recorridos de demostración gráfica** | **7/7 superados** |

Para la demostración se utilizaron los siguientes
datos ficticios:

| Campo | Valor |
|---|---|
| Identificador | HCE-PRUEBA-01 |
| Tipo de sistema | HCE |
| Estándar | FHIR |
| Endpoint | https://hce.test/api |

Se verificó la transición entre los estados PENDIENTE,
ACTIVA y DESHABILITADA.

Los siete recorridos se han realizado utilizando la
aplicación gráfica y los servicios reales del servidor,
con datos sintéticos y dobles para las dependencias
externas.

##### Evidencias gráficas

**MAN01 — Acceso al área de administrador:**

<img width="633" height="956" alt="Captura de pantalla 2026-12-03 232852" src="https://github.com/user-attachments/assets/5eca0b68-7fbd-416e-978c-3b3d5f520bdb" />


Se muestra el área inicial correspondiente al rol
ADMINISTRADOR y la opción Gestionar integraciones.

**MAN02 — Pantalla inicial de gestión de integraciones:**

<img width="625" height="956" alt="Captura de pantalla 2026-12-03 232924" src="https://github.com/user-attachments/assets/0e034bcf-1f05-4b8c-badc-608218902d6b" />

Se visualiza el formulario de registro, el listado
inicial vacío y las operaciones disponibles.

Las acciones de activación y deshabilitación permanecen
deshabilitadas mientras no existe una integración
seleccionada.

**MAN03 — Registro de una integración hospitalaria:**

<img width="621" height="958" alt="Captura de pantalla 2026-12-03 233014" src="https://github.com/user-attachments/assets/69a590f8-79e1-4998-9c4b-5146c17a375b" />

Se registra una integración de tipo HCE con estándar
FHIR. La integración aparece en el listado con estado
PENDIENTE y se muestra el mensaje de confirmación
del registro.

**MAN04 — Activación y verificación de la integración:**

<img width="620" height="956" alt="Captura de pantalla 2026-12-03 233056" src="https://github.com/user-attachments/assets/241de2f9-fb2c-40f0-bc83-2fb4088b4186" />

Se verifica la conexión mediante la dependencia externa
simulada y se actualiza el estado de la integración
a ACTIVA.

La interfaz muestra el mensaje de confirmación:
«Conexión verificada y activada».

**MAN05 — Deshabilitación de la integración:**

<img width="612" height="947" alt="Captura de pantalla 2026-12-03 233122" src="https://github.com/user-attachments/assets/5322de3d-920d-4048-a2aa-5a0e8a1045db" />

Se deshabilita la integración seleccionada y se
actualiza su estado a DESHABILITADA.

La interfaz muestra el mensaje de confirmación:
«Integración deshabilitada y listado actualizado».

**MAN06 — Consulta y actualización del listado:**

<img width="610" height="932" alt="Captura de pantalla 2026-12-03 233154" src="https://github.com/user-attachments/assets/e05b62bf-aa4d-4e72-822e-d3f66ee8b4a3" />

Se consulta nuevamente el listado de integraciones,
comprobando que se mantiene el estado DESHABILITADA.

La interfaz muestra el mensaje:
«Listado de integraciones actualizado».

**MAN07 — Validación de campos obligatorios:**

<img width="607" height="940" alt="Captura de pantalla 2026-12-03 233212" src="https://github.com/user-attachments/assets/799b21e8-9d04-4297-9cd0-1febd53e6b41" />

Se intenta registrar una integración sin completar
los campos obligatorios del formulario.

La interfaz muestra un mensaje de validación en rojo
y no incorpora una nueva integración al listado.

##### Resultado de la demostración

| Indicador | Resultado |
|---|---|
| Recorridos manuales realizados | 7 |
| Recorridos superados | 7 |
| Recorridos fallidos | 0 |
| Capturas de evidencias gráficas | 7 |
| Resultado | Satisfactorio |

Las capturas corresponden a la demostración original
realizada el 03/12/2026.

No se realizan conexiones reales con sistemas
hospitalarios ni se utilizan datos personales reales.

##### Verificación global y regresión

La ejecución de las pruebas globales obtuvo:

| Módulo | Pruebas superadas |
|---|---:|
| Cliente | 298/298 |
| Servidor | 743/743 |
| **Total** | **1041/1041** |

Fallos, errores y omisiones: 0.

La verificación final mediante `mvn clean verify`
con Java 21 obtuvo BUILD SUCCESS.

Los resultados globales, las evidencias de cobertura
JaCoCo del cliente y del servidor y la incidencia
relacionada con la instrumentación se detallan
en el apartado 5.11.

##### Incidencias detectadas

Durante el desarrollo se detectó una incidencia de
compilación relacionada con el traslado del enumerado
Rol al módulo contratos.

La incidencia quedó resuelta mediante el PR #80.

Durante la verificación de cobertura se detectó
la ausencia de datos de ejecución de JaCoCo.

Se realizó una ejecución instrumentada adicional
para obtener los informes, sin modificar los POM
ni reducir los controles establecidos.

La medición de duplicación no se realizó durante
esta verificación y queda vinculada a la Issue #61.

##### Limitaciones

- Integración cliente-servidor dentro de la misma JVM.
- Configuraciones almacenadas en memoria.
- Dependencias hospitalarias externas simuladas.
- Ausencia de conexiones reales con SSO, HCE,
  ADMISION o RIS_PACS.
- La autorización se valida mediante el rol de la sesión
  en el contexto de la arquitectura actual.
- No se ha acreditado la duplicación inferior al 3 %
  durante la ejecución histórica.
- Actualización de Visual Paradigm aplazada por
  acuerdo del equipo.

##### Documentación y trazabilidad

- [Diseño de pruebas del servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU20-casos-prueba.md).
- [Diagrama de diseño del servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU20-diseno-servidor.puml).
- [Diseño y resultados de pruebas del cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU20-casos-prueba-cliente.md).
- [Issue de refactorización #67](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/67).
- [Issue del cliente #83](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/83).
- [PR del servidor #71](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/71).
- [PR de adaptación del rol #77](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/77).
- [PR de corrección #80](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/80).
- [PR del cliente #88](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/88).

##### Observaciones y estado

Se ha utilizado GitHub Copilot como asistencia para
la implementación, las pruebas y la documentación,
con revisión humana del diseño, del código generado
y de los resultados obtenidos.

El servidor y el cliente se encuentran implementados,
verificados localmente e integrados en develop.

Se han superado los objetivos conjuntos de cobertura
de líneas y ramas, con 97 pruebas específicas del
CU20 y 1041 pruebas globales superadas.

Se han incorporado las siete capturas originales
de la demostración gráfica del 03/12/2026, así como
las evidencias de cobertura global JaCoCo del cliente
y del servidor.

La integración continua del cliente ha sido superada
mediante GitHub Actions en el commit `ffaf2c3`.

El PR #88 fue fusionado en develop por Maria-2506.

El servidor y el cliente se encuentran implementados,
verificados e integrados en develop.

Se han incorporado las evidencias de Surefire, JaCoCo,
demostración gráfica e integración continua.

El esfuerzo real de la refactorización del servidor
ha sido de 2 horas y el de la implementación del
cliente de 4 horas, con un coste total de 150 €.

El PR #88 fue fusionado por Maria-2506, con integración
continua satisfactoria y sin aprobación formal registrada.

La medición de duplicación no se ha acreditado para
esta ejecución histórica.

La actualización de Visual Paradigm se aplazó hasta
el final del desarrollo por acuerdo del equipo.

#### Evidencias gráficas de la demostración funcional del CU20

La demostración gráfica del cliente Swing del CU20 se realizó el 03/12/2026 mediante el lanzador `DemoGestionIntegracionesCu20`, utilizando datos ficticios y dobles de prueba para simular la conexión con los sistemas hospitalarios externos.

**1. Acceso al área de administrador**

Se muestra el área inicial del usuario con rol ADMINISTRADOR, desde la que se permite acceder a la funcionalidad de gestión de integraciones hospitalarias.

<img width="633" height="956" alt="Captura de pantalla 2026-12-03 232852" src="https://github.com/user-attachments/assets/894949d8-f3af-4a5b-98de-c9bb26614011" />

**2. Consulta inicial sin integraciones registradas**

Se comprueba la representación del listado vacío, el mensaje informativo correspondiente y la deshabilitación de las acciones que requieren seleccionar una integración.

<img width="625" height="956" alt="Captura de pantalla 2026-12-03 232924" src="https://github.com/user-attachments/assets/8ea883c9-3eeb-46ea-afb7-be51c02920d3" />

**3. Registro de una integración hospitalaria**

Se registra correctamente una integración de tipo HCE con estándar de interoperabilidad FHIR. La integración aparece en el listado con estado PENDIENTE y se muestra el mensaje de confirmación del registro.

<img width="621" height="958" alt="Captura de pantalla 2026-12-03 233014" src="https://github.com/user-attachments/assets/ca2165f8-f532-4af9-83a1-e091a80546a0" />

**4. Verificación y activación de la integración**

Se selecciona la integración registrada y se ejecuta la operación de activación y verificación. El sistema simula una conexión satisfactoria, actualiza el estado a ACTIVA y muestra el mensaje de confirmación.

<img width="620" height="956" alt="Captura de pantalla 2026-12-03 233056" src="https://github.com/user-attachments/assets/0d25feed-15f6-4ea8-87b9-38ea2149704e" />

**5. Deshabilitación de la integración**

Se ejecuta la operación de deshabilitación sobre la integración seleccionada. El sistema actualiza su estado a DESHABILITADA y refresca el listado.

<img width="612" height="947" alt="Captura de pantalla 2026-12-03 233122" src="https://github.com/user-attachments/assets/1633f3e2-3c18-4593-ba24-6b771322405a" />

**6. Consulta y actualización del listado de integraciones**

Se comprueba que la consulta posterior mantiene la integración registrada con su estado actualizado y muestra el mensaje informativo correspondiente.

<img width="610" height="932" alt="Captura de pantalla 2026-12-03 233154" src="https://github.com/user-attachments/assets/46adcb96-07b5-4fc2-a3db-0af0a3c337c7" />

**7. Validación de campos obligatorios**

Se intenta registrar una integración sin completar los campos obligatorios. El cliente rechaza la operación y muestra un mensaje de validación, manteniendo el listado existente.

<img width="607" height="940" alt="Captura de pantalla 2026-12-03 233212" src="https://github.com/user-attachments/assets/2c6ddc71-69cb-4596-9af0-dca24aff3062" />


Las evidencias gráficas muestran el funcionamiento del flujo principal del CU20, la actualización de los estados, la consulta de integraciones y la validación de entradas incorrectas.

La demostración se realiza en un entorno controlado de pruebas, sin establecer conexiones reales con sistemas hospitalarios externos.

### 7.21. CU11 — Consultar estadísticas de uso de recursos y tiempos de espera para sus solicitudes

#### Datos generales

| Campo | Valor |
|---|---|
| Fecha de verificación local | 14/12/2026 |
| Rama y corte local | `develop`, `2b4a944` |
| Último corte remoto consultado | `develop`, `9a78501` |
| Entorno de verificación | Windows 11, Java 21.0.12.1, Maven 3.9.16 |
| POM padre / contratos / cliente / servidor | `0.6.0-SNAPSHOT` / `0.12.0-SNAPSHOT` / `1.19.2-SNAPSHOT` / `1.12.0-SNAPSHOT` |
| Verificación | `mvn "-Djava.awt.headless=true" clean verify` — `BUILD SUCCESS` |
| Actor | Médico |
| Release | [v0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0) publicada para CU11; incluida posteriormente en la release final [v1.0.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.0) |

#### Objetivo, alcance y diseño de pruebas

Se verifica la consulta de estadísticas agregadas de las solicitudes del médico autenticado, incluyendo tiempos de espera, uso de recursos y adherencia al seguimiento. El cliente envía filtros a través del contrato compartido; el adaptador servidor valida sesión, rol e identidad profesional antes de invocar el servicio.

Las pruebas cubren filtros y límites, sesión/rol, identidad profesional propia, errores, ejecución asíncrona, bloqueo de consultas simultáneas y descarte de respuestas obsoletas. La integración compone cliente y servidor en la misma JVM; no acredita transporte por red.

No se ha localizado una matriz formal Each-Use o Pairwise ni un cálculo de pares factibles. No se asigna porcentaje de cobertura combinatoria.

#### Trazabilidad de las pruebas automatizadas

| Componente | Clase de prueba | Ejecuciones | Resultado |
|---|---|---:|---|
| Cliente — vista | [VistaEstadisticasMedicoTest](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/cliente/src/test/java/es/uclm/esi/iso2/cliente/vista/VistaEstadisticasMedicoTest.java) | 4 | 4 superadas |
| Cliente — controlador | [ControladorEstadisticasMedicoTest](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/cliente/src/test/java/es/uclm/esi/iso2/cliente/controlador/ControladorEstadisticasMedicoTest.java) | 15 | 15 superadas |
| Cliente — navegación y composición | [NavegacionEstadisticasMedicoTest](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/cliente/src/test/java/es/uclm/esi/iso2/cliente/configuracion/NavegacionEstadisticasMedicoTest.java) | 4 | 4 superadas |
| Servidor — servicio | [ServicioEstadisticasMedicoTest](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/servidor/src/test/java/es/uclm/esi/iso2/servicio/ServicioEstadisticasMedicoTest.java) | 6 | 6 superadas |
| Servidor — adaptador y autorización | [GestionEstadisticasMedicoAdaptadorTest](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/servidor/src/test/java/es/uclm/esi/iso2/controlador/GestionEstadisticasMedicoAdaptadorTest.java) | 6 | 6 superadas |
| Servidor — integración cliente-servidor | [EstadisticasMedicoClienteIntegracionTest](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/servidor/src/test/java/es/uclm/esi/iso2/integracion/cu11/EstadisticasMedicoClienteIntegracionTest.java) | 4 | 4 superadas |
| **Total CU11** | | **39** | **39 superadas; 0 fallos, errores u omitidas** |

#### Cobertura JaCoCo específica

| Módulo y clases CU11 identificadas | Instrucciones | Líneas | Ramas | Métodos |
|---|---:|---:|---:|---:|
| Servidor — servicio y adaptador | 99,18 % (1092/1101) | 98,27 % (227/231) | 87,84 % (130/148) | 100 % (33/33) |
| Cliente — vista y controlador | 98,87 % (1660/1679) | 98,67 % (371/376) | 89,22 % (91/102) | 100 % (50/50) |

Los resultados globales por módulo y la ponderación se muestran en 5.47. Contratos no aporta un CSV JaCoCo independiente. Las clases compartidas de composición y navegación no se atribuyen íntegramente a CU11.

#### Concurrencia, autorización, fallos e integración

El controlador cliente comprueba que no se inicie una segunda consulta mientras hay una activa y descarta resultados si cambia el contexto de sesión. El adaptador servidor rechaza sesiones inválidas, roles distintos de médico, identidades no resolubles y consultas de otro profesional. La integración verifica también la revocación de sesión.

No se ha localizado una prueba CU11 específica de expiración temporal de sesión ni de restauración ante fallo del repositorio. No se declara cobertura de esos escenarios.

#### Evidencia de CI y trazabilidad

- Servidor: [PR #171](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/171) · [Actions run #175, job 151337695082](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49194665885/job/151337695082).
- Cliente: [PR #172](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/172) · [Actions run #177, job 151510370393](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49247903652/job/151510370393).
- CI con desglose global: [Actions run #182, job 151627005835](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49282016010/job/151627005835), commit `042cf25`; 4931 pruebas, sin fallos, errores ni omisiones.
- Último push a develop consultado: [Actions run #189, job 151670522248](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49294590144/job/151670522248), commit `9a78501`; `success`.
- Las PR #171 y #172 están fusionadas, pero sus endpoints públicos de revisiones no contienen registros `APPROVED`. Se deja constancia de la ausencia de evidencia de aprobación independiente previa.
- Issues [#169](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/169) y [#170](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/170) cerradas.

#### Diagramas y verificación manual

- [Diseño servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/docs/diagramas/CU11-diseno-servidor.puml) · [Diseño cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/docs/diagramas/CU11-diseno-cliente.puml)
- [Secuencia servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/docs/diagramas/CU11-secuencias-servidor.puml) · [Secuencia cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/9a78501f5a89cdca6371a9c551b25e42749cb0b9/docs/diagramas/CU11-secuencias-cliente.puml)

Existe el lanzador `DemoEstadisticasMedicoCu11`, pero no se ha localizado evidencia de ejecución manual ni acta MAN-XX. No se declara superada la verificación gráfica.

Las capturas actuales bajo `docs/pruebas/evidencias/CU11/` muestran clases de `EstadisticasGlobales` y `ListasEspera`; no acreditan cobertura de las estadísticas individuales por médico. Las 39 ejecuciones específicas de CU11 son un resultado distinto de los totales globales. Las capturas JaCoCo de las clases de CU11 y las capturas Surefire correspondientes siguen pendientes de incorporación. No atribuir el total del módulo ni las capturas de otros componentes a CU11. Véanse el [inventario](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/evidencias/CU11/README.md) y las [capturas disponibles](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/pruebas/evidencias/CU11/capturas).

Los informes locales de Maven están en `cliente/target/surefire-reports/`, `servidor/target/surefire-reports/` y los respectivos `target/site/jacoco/`; son artefactos generados y no enlaces permanentes de GitHub.

#### Cierre técnico actualizado — 14/12/2026

| Área | Resultado |
|---|---|
| Surefire específico | 39/39 invocaciones CU11 superadas |
| JaCoCo servidor — servicio | 204/208 líneas, 122/138 ramas |
| JaCoCo servidor — adaptador | 21/21 líneas, 8/10 ramas |
| JaCoCo cliente — vista | 227/227 líneas, 36/42 ramas |
| JaCoCo cliente — controlador | 134/139 líneas, 55/60 ramas |
| PMD CPD | Medición de módulo: cliente 1,689 %; servidor 0,270 % sobre código de producción; no es una métrica exclusiva de CU11 |
| Reactor | `BUILD SUCCESS` |
| Evidencia gráfica | Pendientes las capturas JaCoCo de las clases específicas de CU11 y las capturas Surefire de sus pruebas |

### 7.22. CU21 — Generar estadísticas globales y reportes de uso

#### Datos generales

| Campo | Valor |
|---|---|
| Fecha de verificación | 14/12/2026 |
| Caso de uso | CU21 |
| Requisito funcional | RF21 |
| Actor principal | Administrador |
| Fase | Construcción |
| Iteración | 7 |
| Release objetivo | v0.7.0 |
| Rama del servidor | feature/CU21-servidor |
| Rama del cliente | feature/CU21-cliente |
| Versión de contratos | 0.12.0-SNAPSHOT |
| Versión del servidor | 1.12.0-SNAPSHOT |
| Versión del cliente entregada | 1.20.0-SNAPSHOT |
| Issue principal | #28 |
| Issue del servidor | #173 |
| Issue del cliente | #176 |

#### Objetivo y alcance de las pruebas

Verificar que el administrador puede consultar las estadísticas globales del sistema, incluyendo solicitudes, citas, pruebas realizadas, ocupación de agendas, distribución de solicitudes por prioridad y pruebas realizadas por tipo.

Se comprueba la exactitud de los indicadores calculados por el servidor, su presentación en el cliente y el cumplimiento de las restricciones de acceso mediante sesión, rol y permiso funcional.

#### Técnicas de diseño de pruebas

- Clases de equivalencia.
- Análisis de valores límite.
- Each-Use.
- Pairwise.
- Conjetura de errores.
- Cobertura estructural de líneas y ramas.
- Pruebas de integración cliente-servidor.
- Verificación manual de la interfaz gráfica.

Los diseños de pruebas y su trazabilidad se encuentran documentados en:

- `docs/pruebas/CU21-casos-prueba.md`.
- `docs/pruebas/CU21-casos-prueba-cliente.md`.

#### Resultados de las pruebas del servidor

| Componente | Ejecutadas | Superadas |
|---|---:|---:|
| Servicio de estadísticas globales | 33 | 33 |
| Adaptador | 6 | 6 |
| Seguridad y autorización | 13 | 13 |
| **Total** | **52** | **52** |

No se han registrado fallos, errores ni pruebas omitidas.

Las pruebas verifican el cálculo de los indicadores, las agrupaciones por prioridad y tipo de prueba, el tratamiento de conjuntos vacíos y la autorización de las consultas.

#### Cobertura específica del servidor

| Clase | Líneas | Ramas |
|---|---:|---:|
| ServicioEstadisticasGlobales | 98,21 % | 80,00 % |
| GestionEstadisticasGlobalesAdaptador | 100 % | No aplicable |
| ComposicionSeguridad | 100 % | 100 % |
| ComposicionCitasAdministrativas | 98,67 % | 83,33 % |

Las mediciones de las clases compartidas de composición corresponden a su cobertura completa y no exclusivamente al CU21.

#### Resultados de las pruebas del cliente

| Clase de prueba | Ejecutadas | Superadas |
|---|---:|---:|
| VistaEstadisticasGlobalesTest | 24 | 24 |
| ControladorEstadisticasGlobalesTest | 22 | 22 |
| NavegadorEstadisticasGlobalesTest | 12 | 12 |
| AplicacionClienteEstadisticasGlobalesTest | 10 | 10 |
| **Total** | **68** | **68** |

No se han registrado fallos, errores ni pruebas omitidas.

Las pruebas comprueban:

- Presentación de los indicadores globales.
- Visualización de estadísticas vacías y parcialmente pobladas.
- Actualización de los resultados.
- Restricción de acceso a usuarios no autorizados.
- Gestión de errores técnicos y denegaciones de acceso.
- Prevención de consultas simultáneas.
- Ejecución de las consultas fuera del EDT.
- Descarte de respuestas correspondientes a sesiones anteriores.
- Navegación, retorno al menú y cierre de sesión.

#### Cobertura específica del cliente

| Clase | Cobertura de líneas | Objetivo | Cumplimiento |
|---|---:|---:|---|
| VistaEstadisticasGlobales | 100 % | > 80 % | Sí |
| ControladorEstadisticasGlobales | 98,39 % | > 80 % | Sí |

#### Pruebas de integración cliente-servidor

La clase `Cu21EstadisticasGlobalesSwingIntegracionTest` contiene ocho ejecuciones de prueba que verifican la interacción entre la interfaz Swing, la autenticación, los servicios reales del servidor y los repositorios en memoria.

| Indicador | Resultado |
|---|---:|
| Pruebas ejecutadas | 8 |
| Pruebas superadas | 8 |
| Fallos | 0 |
| Errores | 0 |
| Omitidas | 0 |

#### Resumen de resultados específicos del CU21

| Etapa | Pruebas ejecutadas | Pruebas superadas |
|---|---:|---:|
| Servidor | 52 | 52 |
| Cliente | 68 | 68 |
| Integración cliente-servidor | 8 | 8 |
| **Total** | **128** | **128** |

El 100 % de las ejecuciones específicas del CU21 ha sido superado.

#### Verificación manual

Se ha utilizado el lanzador `DemoEstadisticasGlobalesCu21` para comprobar el funcionamiento de la interfaz gráfica con datos ficticios y servicios reales del servidor.

| Identificador | Escenario | Resultado esperado | Resultado obtenido |
|---|---|---|---|
| MAN-CU21-01 | Estadísticas pobladas | Mostrar los indicadores y agrupaciones correspondientes a los datos registrados | Superado |
| MAN-CU21-02 | Estadísticas vacías | Mostrar indicadores a cero y mensajes de ausencia de datos | Superado |
| MAN-CU21-03 | Estadísticas parcialmente pobladas | Mostrar los datos disponibles y los mensajes correspondientes a las secciones vacías | Superado |

##### MAN-CU21-01 — Estadísticas pobladas

<img width="663" height="503" alt="CU21-estadisticas-pobladas" src="https://github.com/user-attachments/assets/91b8bd9b-ef3b-4912-8478-230c9b61d076" />

Se comprueba la presentación de cuatro solicitudes, tres citas, una prueba realizada, una ocupación del 66,67 % y una tasa de cancelación del 33,33 %.

##### MAN-CU21-02 — Estadísticas vacías
<img width="665" height="505" alt="CU21-estadisticas-vacias" src="https://github.com/user-attachments/assets/cf73767d-6a77-46f0-b2f5-48f4f3a754e8" />


Se comprueba que la interfaz muestra valores a cero y mensajes informativos cuando no existen solicitudes, citas ni pruebas realizadas.

##### MAN-CU21-03 — Estadísticas parcialmente pobladas
<img width="661" height="504" alt="CU21-estadisticas-parciales" src="https://github.com/user-attachments/assets/4a70f598-8e94-4c03-a508-593f8e39131c" />


Se comprueba la presentación de una solicitud pendiente de prioridad ordinaria, manteniendo a cero los indicadores restantes y mostrando la ausencia de pruebas realizadas.

#### Trazabilidad y documentación

- [Issue principal CU21 #28](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/28).
- [Issue del servidor #173](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/173).
- [Issue del cliente #176](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/176).
- [Pull Request del servidor #175](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/175).
- `docs/diagramas/CU21-diseno-servidor.puml`.
- `docs/diagramas/CU21-diseno-cliente.puml`.
- `docs/pruebas/CU21-casos-prueba.md`.
- `docs/pruebas/CU21-casos-prueba-cliente.md`.

#### Limitaciones

La funcionalidad permite consultar y actualizar estadísticas agregadas. No incorpora exportación de informes a archivos ni filtros por intervalos temporales.

No se declara verificada específicamente la expiración temporal de la sesión ni la recuperación ante fallos de los repositorios.

La medición de duplicación de la nueva versión y la acreditación de la revisión independiente se completarán con las evidencias correspondientes.

#### Conclusiones

El CU21 ha superado las 128 ejecuciones automatizadas específicas y las tres comprobaciones gráficas realizadas.

Las clases principales del servidor y del cliente superan el objetivo adicional de cobertura de líneas del 80 %. La verificación mediante Maven ha finalizado correctamente, manteniendo la separación entre cliente, contratos y servidor.

### 7.23. Transición — Lanzador ejecutable (v1.0.1)

**Objetivo.** Comprobar que el nuevo módulo `aplicacion` compone los 22 casos de uso en un único programa y que la regresión completa se mantiene.

**Pruebas automatizadas del módulo `aplicacion` (8):**

| Clase de prueba | Qué comprueba |
|---|---|
| `EntornoTest` (5) | Que los servicios de los 22 casos de uso comparten los datos: un flujo clínico entre roles (solicitud → cita → confirmación), el registro de realización y el historial, y la imagen de prueba de CU09 |
| `NavegacionTest` (1) | El inicio y el cierre de sesión, y que cada rol ve exactamente sus opciones de menú, en un panel Swing sin pantalla |
| `SimuladoresTest` (2) | Los simuladores de SSO, notificaciones e integraciones hospitalarias incluidos en el JAR |

**Regresión.** 5.016 pruebas superadas (1.953 cliente, 3.055 servidor y 8 aplicación), sin fallos, errores ni omisiones. Cobertura global del 94,81 % de líneas y 85,80 % de ramas. Detalle en el [informe de transición](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v1.0.1/docs/Informe-1.0.1.md).

**Aceptación manual (15/12/2026).** Se descargó `radiodiagnostico-1.0.1.jar` de la release [v1.0.1](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.1) y se ejecutó con `java -jar`, siguiendo la [matriz de aceptación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v1.0.1/docs/pruebas/Transicion-1.0.1.md): se rechazó una contraseña errónea, se entró con las cuatro cuentas de demostración y se comprobó el recorrido principal entre roles (el médico solicita, el administrativo asigna la cita y el paciente la ve en *Mis citas*).

## 8. Defectos detectados y acciones correctivas

Los defectos e incidencias detectados durante las pruebas deberán registrarse mediante Issues de GitHub.

Cada defecto deberá vincularse con su rama de corrección y su Pull Request correspondiente, manteniendo la trazabilidad entre su detección, resolución, verificación e integración.

| Fecha | Módulo | Defecto o incidencia | Acción correctiva | Issue | PR | Estado |
|---|---|---|---|---|---|---|
| 01/12/2026 | Servidor | Cobertura global inferior a los objetivos | Ampliación de las pruebas durante la refactorización de los casos de uso y ejecución de pruebas de regresión | Sin Issue específica confirmada | Diversas PR de refactorización | Resuelto y verificado en las ejecuciones posteriores |
| 01/12/2026 | Configuración | Control de cobertura no bloqueante y ausencia de umbral automático de ramas | Configuración de JaCoCo con haltOnFailure=true, cobertura mínima de líneas del 75 % y de ramas del 65 % | Sin Issue específica confirmada | Sin PR específica identificada | Resuelto; configuración verificada en develop |
| 02/12/2026 | Servidor | Bloqueo de target e incompatibilidad de datos de ejecución de JaCoCo durante la verificación inicial de CU14 | Configurar Java 21 y ejecutar `mvn clean verify` desde la raíz del proyecto | [#72](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/72) | [#73](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/73) | Resuelto |
| 02/12/2026 | Cliente | CU00: mensaje residual de autenticación en curso tras un acceso correcto | Limpiar el mensaje al crear la sesión; prueba de regresión CPC46; rama `feature/CU00-cliente`, commit `a85fe71` | [#74](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/74) | [#75](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/75) | Corregido, verificado e integrado. Pendiente de confirmar el cierre administrativo de la Issue |
| 02/12/2026 | Servidor | CU20: error de compilación por importación de `es.uclm.esi.iso2.modelo.Rol` tras incorporar el PR #77 | Actualizar la importación de Rol al módulo contratos en el servicio y sus pruebas; ejecutar `mvn clean verify` | Sin Issue específica confirmada | [#80](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/80) | Resuelto e integrado en develop el 03/12/2026; BUILD SUCCESS |
| 03/12/2026 | Cliente | CU20: posibilidad de solapamiento de operaciones asíncronas al salir y volver a entrar en la pantalla | Mantener el control de la tarea en ejecución, invalidar resultados obsoletos y evitar operaciones simultáneas; pruebas de regresión | [#83](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/83) | [#88](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/88) | Corregido, verificado e integrado |
| 03/12/2026 | Pruebas cliente | CU20: acceso a componentes Swing fuera del EDT durante una comprobación de CTL-04 | Ejecutar la aserción dentro del EDT y repetir las pruebas | [#83](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/83) | [#88](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/88) | Corregido y verificado |
| 03/12/2026 | Configuración | CU20: ausencia de datos de ejecución de JaCoCo tras `mvn clean verify` | Ejecutar las pruebas con instrumentación explícita del agente JaCoCo 0.8.16, sin modificar los POM | [#61](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/61) (seguimiento general) | [#88](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/88) | Informes obtenidos; regularización general pendiente en el momento de la ejecución |
| 03/12/2026 | Calidad | CU20: duplicación de código no medida durante la verificación | Incorporar la medición de duplicación y comprobar el objetivo inferior al 3 % | [#61](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/61) | [#88](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/88) | Pendiente de acreditar en la verificación histórica |
| 04/12/2026 | Servidor | CU13/CU14: referencias mutables expuestas por RepositorioAgendasMedicos | Copias defensivas al guardar y consultar; adaptación de la preparación de la prueba de CU14; regresión y pruebas específicas superadas | [#90](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/90) | [#91](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/91) | Corregido en `f618b72`; integrado mediante #91 |
| 04/12/2026 | Servidor | CU13: restauración de citas con clave distinta del ID | Validación previa a la escritura en RepositorioCitas.restaurar; pruebas específicas y regresión superadas | [#90](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/90) | [#91](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/91) | Corregido en `f618b72`; integrado mediante #91 |
| 04/12/2026 | Cliente | CU13: fallo de un refresco descartaba también el listado recuperado correctamente | Refrescos independientes, conservación de resultados y avisos específicos; pruebas de regresión | [#92](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/92) | [#93](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/93) | Corregido en `e388e78`; verificado e integrado mediante #93 |
| 04/12/2026 | Cliente | CU13: mensaje residual al cambiar el DNI | Limpiar mensaje, datos y selecciones; prueba de regresión | [#92](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/92) | [#93](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/93) | Corregido en `e388e78`; verificado e integrado mediante #93 |
| 04/12/2026 | Pruebas cliente | CU13: aserciones incompletas NAV-02 y NAV-03 | Verificar destinos de salida y compatibilidad de las diez composiciones anteriores | [#92](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/92) | [#93](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/93) | Corregido en `e865072`; pruebas superadas |
| 04/12/2026 | Servidor | CU01: expiración de sesiones dependiente del reloj de pared | Incorporar una fuente temporal monotónica y pruebas de regresión | [#82](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/82) | [#94](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/94) | Corregido e integrado |
| 05/12/2026 | Configuración | CU15: generación de archivos de ejecución JaCoCo con extensión `.exe` en lugar de `.exec` | Generar los informes indicando explícitamente el fichero de datos y recuperar la extensión esperada para verificar los controles configurados en Maven | #22 y #98 (referencias de desarrollo) | #97 y #100 | Verificación superada mediante solución local; causa pendiente de determinar |
| 05/12/2026 | Cliente | CU15: visualización parcial de identificadores y fechas debido al ancho de algunas columnas de las tablas Swing | Documentar como mejora visual no bloqueante | Pendiente de registrar | — | Pendiente; sin impacto funcional en los escenarios comprobados |
| 05–06/12/2026 | Cliente | Duplicación preexistente entre VistaGestionIntegraciones y VistaGestionPacientes detectada mediante PMD CPD y observada nuevamente durante CU08 | Documentar la incidencia, comunicarla al equipo y valorar la extracción de componentes comunes en una refactorización posterior, sin modificar clases ajenas al alcance de los CU desarrollados | Pendiente de registrar como incidencia independiente | — | Duplicación documentada; refactorización pendiente |
| 05/12/2026 | Servidor | CU10: comparación temporal en cambios de horario y fallos de proveedores | Comparar instantes, rechazar horas locales ambiguas o inexistentes y tratar fallos antes de escribir | [#107](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/107) | [#108](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/108) | Corregido y verificado; integrado |
| 05/12/2026 | Cliente | CU10: fallo al abrir confirmación deja estado bloqueado | Liberar confirmación vigente y conservar borrador | [#109](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/109) | [#110](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/110) | Corregido en `f84130b`; verificado |
| 05/12/2026 | Cliente | CU10: respuesta de consulta incoherente | Rechazar respuesta completa antes de presentarla | [#109](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/109) | [#110](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/110) | Corregido en `f84130b`; verificado |
| 05/12/2026 | Cliente | CU10: interpretación HTML de valores recibidos | Mostrar valores como texto plano | [#109](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/109) | [#110](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/110) | Corregido en `f84130b`; verificado |
| 05/12/2026 | Cliente | CU10: clasificación incorrecta del fallo local al lanzar worker | Distinguir fallo local y liberar pendiente | [#109](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/109) | [#110](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/110) | Corregido en `f84130b`; verificado |
| 05/12/2026 | Cliente | CU10: excepción de factoría interpretada como error de campos | Tratar como fallo de composición y revocar referencia emitida | [#109](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/109) | [#110](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/110) | Corregido en `f84130b`; verificado |
| 06/12/2026 | Pruebas cliente | CU10: espera de login dependiente de etiqueta cambiante | Corregir sincronización de la prueba | [#109](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/109) | [#110](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/110) | Resuelto; regresión superada |
| 06/12/2026 | Compilación | CU10: resolución de tipos en compilación incremental del lanzador | Ejecutar `mvn -pl servidor -am clean test-compile` | [#109](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/109) | [#110](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/110) | Resuelto; BUILD SUCCESS |
| 06/12/2026 | Servidor | CU09: aceptación de longitudes incoherentes en la metainformación DICOM Part 10 | Reforzar la validación e incorporar dos regresiones | [#112](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/112) | [#113](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/113) | Corregido e integrado |
| 06/12/2026 | Servidor | CU09: ordenación de pruebas con fechas iguales | Incorporar desempate por identificador y prueba de regresión | [#112](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/112) | [#113](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/113) | Corregido e integrado |
| 06/12/2026 | Cliente | CU09: riesgo de repetir una escritura incierta tras salir y reentrar | Mantener el bloqueo hasta reconciliar el estado mediante una lectura completa; incorporar regresión | [#114](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/114) | [#115](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/115) | Corregido e integrado |
| 06/12/2026 | Cliente | CU09: mejoras de legibilidad y accesibilidad del visor | Mejorar fechas, tooltips, ordenación, origen y mnemónicos; incorporar regresión | [#114](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/114) | [#115](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/115) | Corregido e integrado |
| 06/12/2026 | Cliente | CU08: modificación de componentes Swing durante la notificación de un DocumentListener | Diferir la actualización mediante SwingUtilities.invokeLater y comprobar la vigencia del contexto | [#117](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/117) | [#121](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/121) | Corregido y verificado |
| 06/12/2026 | Cliente | CU08: fallo al iniciar una consulta mediante SwingWorker | Liberar el estado de consulta, invalidar la operación y mostrar el mensaje correspondiente | [#117](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/117) | [#121](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/121) | Corregido y verificado |
| 06/12/2026 | Pruebas cliente | CU08: comprobación del fallo de lanzamiento de consultas asíncronas | Incorporar un mecanismo de ejecución inyectable y pruebas de regresión | [#117](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/117) | [#121](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/121) | Pruebas superadas |
| 06/12/2026 | Compilación | CU08: incidencias en la compilación incremental del entorno VS Code | Compilar mediante Maven y ejecutar el lanzador desde la terminal con las clases compiladas | [#117](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/117) | [#121](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/121) | Verificación Maven y demostración superadas |
| 06/12/2026 | Pruebas | CU01: advertencia relacionada con el uso de System.in en la demostración | Documentar la propiedad del recurso y limitar la supresión de la advertencia | [#95](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/95) | [#111](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/111) | Corregido e integrado |
| 08/12/2026 | Cliente | CU05 ERR03: pérdida del aviso de información desactualizada | Separar vigencia de página y fase de interfaz; prueba de regresión superada | [#143](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/143) | [#144](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/144) | Corregido en `e08157a`; verificado |
| 08/12/2026 | Cliente | CU05 ERR04: mensaje incorrecto tras salto directo fallido | Indicar Ir para repetir el salto; prueba de regresión superada | [#143](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/143) | [#144](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/144) | Corregido en `e08157a`; verificado |
| 08/12/2026 | Cliente CU04 | DEF-CU04-CLI-01: tratamiento incorrecto de IllegalArgumentException durante la consulta de incidencias y encuestas | Diferenciación de las fases de consulta y registro en el controlador e incorporación de la prueba de regresión REG01. Tras la corrección se superaron las 87 pruebas del controlador | [#146](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/146) | [#148](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/148) | Corregido, verificado e integrado en develop |
| 09/12/2026 | Cliente CU01 | A-01: pérdida de la denegación de gestión al reentrar en Mis citas | Conservar la restricción durante la misma sesión e incorporar pruebas de regresión | [#149](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/149) | [#154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154) | Corregido y verificado |
| 09/12/2026 | Servidor CU18 | A-02: posible discrepancia entre permisos declarados y aplicados | Verificar las rutas ejecutables mediante el despacho protegido | [#149](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/149) | [#154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154) | Corregido y verificado |
| 09/12/2026 | Servidor CU18 | A-03: accesores redundantes sin consumidores | Eliminar métodos innecesarios conservando las validaciones | [#149](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/149) | [#154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154) | Corregido |
| 09/12/2026 | Contratos CU18 | A-04: interpretación insuficiente de la editabilidad del perfil | Documentar las condiciones de aplicación, elegibilidad y edición | [#149](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/149) | [#154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154) | Documentado y verificado |
| 09/12/2026 | Servidor CU18 | A-05: renovación de actividad en mutaciones administrativas | Renovar la actividad de forma atómica en operaciones confirmadas y SIN_CAMBIO | [#149](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/149) | [#154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154) | Corregido y verificado |
| 09/12/2026 | Cliente CU01 | A-06: tratamiento de respuestas correspondientes a activaciones anteriores | Preservar las denegaciones relevantes para la misma sesión y descartar respuestas obsoletas | [#149](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/149) | [#154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154) | Corregido y verificado |
| 09/12/2026 | Pruebas CU18 | A-07: limitaciones de testabilidad de las sesiones protegidas | Permitir dependencias controladas de ámbito interno para comprobar expiración y concurrencia | [#149](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/149) | [#154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154) | Mejora incorporada y verificada |
| 10/12/2026 | Servidor CU19 | D-01: identificadores opcionales fuera del formato admitido | Omitir selectivamente los identificadores inválidos en la frontera de auditoría, conservando el resultado de negocio y la validación estricta del modelo | [#157](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/157) | [#158](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/158) | Corregido en `a5fbcc7` y verificado |
| 10/12/2026 | Servidor CU19 | D-02: necesidad de diferenciar la creación de un informe de su recuperación equivalente | Incorporar el resultado de la decisión sincronizada del repositorio y ajustar la certeza del efecto auditado | [#157](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/157) | [#158](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/158) | Implementado en `a5fbcc7` y verificado; pendiente de ratificación formal |
| 10/12/2026 | Pruebas servidor CU19 | IM-02: identidad de prueba incorrecta para comprobar un acceso ajeno | Utilizar una identidad realmente ajena al solicitante y al realizador de la prueba | [#157](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/157) | [#158](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/158) | Preparación de la prueba corregida y regresión superada |
| 11/12/2026 | Pruebas cliente CU19 | IN-03: una llamada directa al contrato podía ocultar un fallo de consulta desde la interfaz de CU18 | Eliminar la llamada directa y esperar la carga de los cuatro roles desde la interfaz real; verificar posteriormente el evento de auditoría | [#159](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/159) | [#160](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/160) | Oráculo corregido; pendiente de confirmar documentalmente el resultado de la regresión |

### 8.1. Seguimiento y cierre de incidencias

Las incidencias registradas permiten mantener la trazabilidad entre los defectos detectados durante el desarrollo, las acciones correctivas aplicadas y las pruebas de regresión realizadas.

Se distingue entre:

- Incidencias corregidas y verificadas mediante pruebas.
- Incidencias integradas en develop.
- Mejoras de mantenibilidad pendientes de implementación.
- Incidencias pendientes de cierre administrativo o ratificación formal.
- Limitaciones pendientes de comprobación en la versión final.

La corrección de un defecto no implica necesariamente el cierre administrativo de su Issue. Asimismo, la superación de las pruebas de regresión debe quedar respaldada por las correspondientes evidencias de ejecución.

Antes de la entrega definitiva se deberá revisar el estado de las incidencias pendientes, justificar las mejoras no bloqueantes y comprobar que las correcciones se encuentran incorporadas en la línea base final del producto.

El seguimiento complementario de las acciones correctivas, preventivas y perfectivas puede consultarse en la página [Gestión del mantenimiento](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Gestión-del-mantenimiento).

## 9. Seguimiento de la calidad

Los informes se actualizarán tras cada implementación,
refactorización o corrección relevante de un caso de uso.

Se conservará el histórico de resultados para poder
comprobar la evolución de la calidad del producto
durante las distintas iteraciones.

Antes de integrar los cambios se realizará una revisión
humana del código, las pruebas y las evidencias obtenidas.

**Actualización del 04/12/2026 — CU13:** servidor integrado; cliente verificado en su rama con 1363 pruebas globales superadas, cobertura y duplicación dentro de los objetivos y CI #89 satisfactoria. Pendientes las comprobaciones manuales y la revisión independiente y fusión del cliente.

**Actualización del 06/12/2026 — CU10:** servidor integrado mediante #108; cliente verificado con 2130 pruebas globales, 123 nuevas de la etapa cliente, cobertura y duplicación dentro de los objetivos y CI #106 satisfactoria. MAN-01 a MAN-05 confirmados. PR #110 abierto para revisión; fusión y aceptación independientes pendientes.

**Actualización del 07/12/2026 — CU01:** servidor y cliente integrados mediante las PR #94 y #96. Se han superado 166 ejecuciones nuevas entre ambas etapas y 1529 pruebas globales. El incremento forma parte de v0.2.0. La corrección posterior de advertencias mediante la PR #111 se incluye en v0.4.0.

**Actualización del 07/12/2026 — CU09:** servidor y cliente Swing implementados, verificados e integrados mediante las PR #113 y #115.
Se han superado 194 ejecuciones nuevas entre ambas etapas: 114 del servidor, 77 del cliente y 3 de integración cliente-servidor.

La verificación definitiva de la etapa cliente obtuvo 2324 pruebas superadas, sin fallos, errores ni omisiones.

La cobertura específica histórica del servidor CU09 alcanza el 92,20 % de líneas y el 82,06 % de ramas. Las fuentes nuevas del cliente CU09 alcanzan el 89,82 % de líneas y el 73,84 % de ramas.

La duplicación global medida mediante PMD CPD es del 0,258 %. La integración continua ha sido satisfactoria.

CU09 forma parte de la release oficial v0.4.0, publicada el 07/12/2026.

**Actualización del 07/12/2026 — CU08:** servidor y cliente
implementados, verificados e integrados en develop mediante
las PR #120 y #121, fusionadas el 06/12/2026 por Ana-NH.

Se han superado 287 pruebas específicas y 2611 pruebas globales,
sin fallos, errores ni omisiones. Ambos módulos superan los
objetivos de cobertura establecidos. Los ocho recorridos de
demostración gráfica han sido superados y documentados mediante
diez capturas de pantalla.

El análisis CPD del servidor no ha detectado duplicaciones.
En el cliente se ha identificado una duplicación preexistente
ajena al CU08, con una duplicación estimada del 0,45 %,
documentada en el informe de pruebas.

**Actualización del 07/12/2026 — CU15:** servidor y cliente
implementados, verificados e integrados en develop mediante
las PR #97 y #100, respectivamente.

Se han diseñado 110 casos de prueba automatizados y se han
superado 114 ejecuciones específicas del CU15, incluyendo
38 ejecuciones del servidor, 70 del cliente y 6 pruebas
de integración cliente-servidor.

La verificación global del 05/12/2026 ha finalizado con
1643 pruebas superadas, sin fallos, errores ni omisiones.

La cobertura específica del servidor alcanza el 100 %
de líneas y el 93,75 % de ramas, considerando el servicio
y el adaptador del CU15.

La cobertura específica del cliente alcanza el 97,94 %
de líneas y el 89,58 % de ramas, considerando la vista,
el controlador, el modelo de estado y sus clases anidadas.

Ambos módulos superan los objetivos de cobertura establecidos
en el Plan de Gestión de la Calidad.

Se han superado las 11 comprobaciones manuales de la
demostración gráfica del cliente, documentadas mediante
9 capturas de pantalla en el apartado 7.15.

El análisis local mediante PMD CPD ha obtenido una duplicación
global del módulo cliente del 0,72 % y una duplicación del
0,00 % en las tres clases principales del cliente CU15.

La duplicación detectada es preexistente y corresponde
a clases ajenas al desarrollo del CU15.

Durante la verificación se ha resuelto mediante una solución
local la incidencia de generación de los archivos de
ejecución de JaCoCo, sin modificar los controles de calidad
configurados en el proyecto.

Las versiones finales correspondientes al desarrollo del CU15
son servidor 1.3.0-SNAPSHOT, cliente 1.9.0-SNAPSHOT y
contratos 0.3.0-SNAPSHOT, dentro de la iteración 3 y con
release objetivo v0.3.0.

Quedan pendientes la actualización del modelo compartido
de Visual Paradigm, el registro del esfuerzo y coste reales
en la planificación, la comprobación oficial mediante
SonarQube, la confirmación de la revisión humana independiente
y la acreditación de la integración continua de ambos PR.

La integración continua ha sido superada en ambas Pull Requests.
El esfuerzo real aproximado ha sido de 3 horas, con un coste
estimado de 75 €, registrado en la planificación del proyecto.

Quedan pendientes la confirmación de la revisión humana
independiente, el análisis oficial mediante SonarQube,
la actualización de Visual Paradigm, la acreditación de
la fuente real de identidad profesional y la coordinación
definitiva del versionado con el equipo.

**Actualización del 07/12/2026 — Release v0.2.0:** publicada oficialmente tras la integración de la PR #130 en main.

Se han superado las 1529 pruebas del incremento histórico antes y después del versionado y tras la conciliación con main. Las ejecuciones CI #131 y #132 confirmaron los resultados.

La cobertura conjunta es del 94,02 % de líneas y del 84,65 % de ramas. La duplicación global mediante PMD CPD es del 0,4218 %.

Se conserva la trazabilidad entre la planificación, las versiones Maven, los commits históricos y la etiqueta definitiva v0.2.0.

**Actualización del 08/12/2026 — CU05:** servidor integrado mediante el PR [#142](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/142) tras revisión formal aprobada; cliente verificado mediante el PR [#144](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/144), con CI #147 satisfactoria y aprobación independiente y merge pendientes. Se registran 354 ejecuciones JUnit nuevas entre ambas etapas (177 de servidor y 177 de cliente, incluidas las 13 de integración de la etapa cliente). La última regresión local y remota alcanza 3125 ejecuciones superadas, sin fallos, errores ni omisiones. Los nueve recorridos manuales del cliente fueron confirmados por la ingeniera el 08/12/2026. Los defectos ERR03 y ERR04 están corregidos. La cobertura global del cliente es 94,51 % de líneas y 82,20 % de ramas; la del servidor, 96,07 % y 88,51 %, respectivamente. La duplicación ponderada CPD es 0,6385 % por líneas y 0,6393 % por tokens, sin bloques nuevos detectados. Véanse los apartados 5.36, 5.37 y 7.6. Quedan pendientes las capturas de CU05 en esta página, la revisión independiente y fusión del cliente, SonarQube y los registros finales de planificación.

**Actualización del 09/12/2026 — CU04:** servidor y cliente
implementados, verificados e integrados en develop mediante
las PR #147 y #148, fusionadas el 08/12/2026 y el 09/12/2026,
respectivamente.

Se han superado 398 pruebas automatizadas específicas del CU04,
correspondientes a 208 pruebas del servidor, 170 pruebas unitarias
del cliente y 20 pruebas de integración cliente-servidor.

La última verificación global ha finalizado con 3523 pruebas
superadas, sin fallos, errores ni omisiones.

La cobertura específica del servidor CU04 alcanza el 100 %
de líneas y el 98,61 % de ramas. La cobertura de las clases
principales MVC del cliente alcanza el 95,29 % de líneas
y el 84,16 % de ramas.

La cobertura global del cliente es del 94,32 % de líneas
y del 82,46 % de ramas, mientras que la del servidor es
del 97,22 % y del 90,84 %, respectivamente.

Se han superado las 10 pruebas manuales del cliente,
incorporando 11 capturas de la aplicación y 6 capturas
de los resultados de calidad.

El análisis local mediante PMD CPD no ha detectado
duplicaciones en el servidor. En el cliente se han identificado
dos bloques duplicados preexistentes, ajenos al CU04.

El defecto DEF-CU04-CLI-01 ha sido corregido y verificado
mediante la prueba de regresión REG01.

La integración continua ha sido superada en ambas Pull Requests.

El esfuerzo real aproximado ha sido de 3 horas, correspondientes
a 1 hora del servidor y 2 horas del cliente, con un coste
total estimado de 75 €.

Quedan pendientes la validación oficial mediante SonarQube,
la actualización de Visual Paradigm, la confirmación documental
de la revisión independiente, la coordinación definitiva del
versionado con el equipo y la actualización de la planificación.

**Actualización del 09/12/2026 — Release v0.5.0 (Iteración 5):** publicada oficialmente en `main` tras la integración de la [PR #151](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/151) (issue [#150](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/150)), cerrando el incremento de la Iteración 5 con los casos de uso CU02, CU05 y CU04 y las versiones definitivas sin `-SNAPSHOT` (`padre 0.5.0`, `contratos 0.8.0`, `cliente 1.16.0` y `servidor 1.8.0`).

La verificación global en `release/0.5.0` (`9d20e69`) ha confirmado **3523 pruebas superadas** (`1485` en cliente y `2038` en servidor), con cero fallos, errores ni omisiones. La cobertura global JaCoCo alcanza el **94,32 % de líneas y 82,46 % de ramas** en el cliente, y el **97,22 % de líneas y 90,84 % de ramas** en el servidor (`95,10 %` de líneas y `85,13 %` de ramas en el reactor).

El análisis local de duplicación mediante PMD CPD 3.26.0 registra un **0,49 % global** (`0,00 %` en `contratos` y `servidor`, y `0,78 %` en `cliente` debido a dos bloques preexistentes), cumpliendo el objetivo inferior al 3 %. Tras publicar la etiqueta `v0.5.0`, se ha ejecutado el retorno a `develop` mediante los dos Pull Requests reglamentarios ([PR #152](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/152) y [PR #153](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/153)), dejando `develop` preparada en `0.6.0-SNAPSHOT` para el inicio de la Iteración 6 y conservando las ramas sin borrar.

**CU02 — RF02: Recibir notificaciones y recordatorios del paciente**

Estado: informe individual disponible. Implementación del servidor y del cliente integrada en `develop` mediante las PR #138 y #140.

Informes de pruebas:
- [CU02 — Servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU02-casos-prueba.md).
- [CU02 — Cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU02-casos-prueba-cliente.md).

Resultados documentados: 168 ejecuciones específicas superadas (96 del servidor y 72 correspondientes al cliente y su integración). La regresión global registrada el 08/12/2026 fue de 2771 pruebas superadas, sin fallos, errores ni omisiones.

Estado de las evidencias: completado. Se han incorporado las capturas de cobertura JaCoCo del servidor y del cliente, así como las evidencias funcionales de la aplicación Swing, en el apartado 7.3.

**Actualización del 09/12/2026 — CU18:** servidor
implementado y verificado mediante la
[PR #154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154),
correspondiente a la iteración 6 y release objetivo v0.6.0.

Se han superado 524 nuevas invocaciones JUnit,
correspondientes a 481 ejecuciones en servidor
y 43 regresiones del cliente CU01.

La verificación global ha finalizado con 4047 pruebas
superadas, sin fallos, errores ni omisiones.

La cobertura específica de las 15 nuevas fuentes
del servidor alcanza el 96,90 % de líneas y el
85,34 % de ramas.

La cobertura global del cliente es del 94,32 %
de líneas y del 82,67 % de ramas, mientras que
la del servidor alcanza el 97,18 % y el 90,04 %,
respectivamente.

Se ha acreditado el 100 % de cobertura Each-Use
(90/90 niveles) y Pairwise (503/503 pares factibles).

La duplicación global medida mediante PMD CPD
es del 0,4625 %, inferior al objetivo del 3 %.

Se han tratado los hallazgos de auditoría A-01 a A-07
y se han comunicado resultados satisfactorios para
los cinco escenarios manuales definidos.

La rama se ha sincronizado con develop, incorporando
las versiones Maven correspondientes a la iteración 6.

La integración continua ha finalizado correctamente
mediante el flujo Build con Maven #159.

En el corte del 09/12/2026 quedaban pendientes la fusión del servidor y el desarrollo del cliente. El estado se actualiza a continuación.

**Actualización del 10/12/2026 — CU18 Cliente:** servidor y cliente integrados en develop mediante las PR [#154](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/154) y [#156](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/156), respectivamente. La etapa cliente añadió 118 ejecuciones (105 del cliente y 13 de integración en el servidor), con 4165/4165 pruebas globales superadas y sin fallos, errores ni omisiones.

Each-Use: 73/73 niveles; Pairwise: 240/240 pares factibles. La cobertura específica del MVC cliente alcanza el 92,15 % de líneas y el 83,48 % de ramas. La cobertura ponderada global es del 94,96 % de líneas y 84,98 % de ramas. PMD CPD registra 0,5771 % de duplicación global. [Build con Maven #161](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/48430647537) finalizó satisfactoriamente. Las 12/12 verificaciones manuales se registraron como superadas según confirmación humana del 10/12/2026. Véanse los apartados 5.42 y 7.18.

Quedan pendientes la acreditación de la revisión humana independiente formal, la aplicación transversal de los permisos restantes, la coordinación transversal con CU19 (#106), SonarQube, Visual Paradigm y el registro del esfuerzo y coste reales.

**Actualización del 11/12/2026 — CU19:** servidor y cliente implementados, verificados e integrados en develop mediante las PR #158 y #160, correspondientes a la iteración 6 de la fase de Construcción.

Se han superado 562 nuevas invocaciones JUnit asociadas a CU19: 389 correspondientes a la etapa servidor, 168 ejecutadas en el módulo cliente y cinco de integración cliente-servidor.

La regresión final ha obtenido 4729 pruebas superadas, sin fallos, errores ni omisiones.

La cobertura específica de las nuevas clases del servidor alcanza el 99,33 % de líneas y el 98,96 % de ramas. La cobertura específica del nuevo MVC del cliente alcanza el 93,82 % de líneas y el 87,50 % de ramas.

La cobertura global del cliente es del 94,18 % de líneas y del 82,88 % de ramas. La cobertura global del servidor es del 97,38 % de líneas y del 90,79 % de ramas.

La cobertura ponderada conjunta alcanza el 95,18 % de líneas y el 85,81 % de ramas.

Se ha acreditado el 100 % de cobertura Each-Use y Pairwise de las matrices definidas, así como la ejecución satisfactoria de los cinco recorridos manuales.

La duplicación global medida mediante PMD CPD alcanza el 0,690 %, inferior al objetivo del 3 %.

El servidor y el cliente superaron la integración continua mediante los flujos Build con Maven #163 y #165, respectivamente.

La funcionalidad se encuentra incluida en la release oficial [v0.6.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.6.0), publicada el 12/12/2026.

Quedan pendientes la aplicación transversal de la auditoría en #106, la ratificación de D-0014, la comprobación mediante SonarQube, la acreditación de la revisión independiente formal, la actualización del modelo compartido de Visual Paradigm y el registro del esfuerzo y costes reales.

**Integraciones acreditadas a 13/12/2026**

El historial de develop hasta a9cd393 acredita las siguientes fusiones. Cada columna identifica la etapa de desarrollo. Las fusiones no certifican la revisión independiente ni la aceptación manual. El guion indica que no se atribuye una integración en este corte.

| CU | Servidor · PR y fusión | Cliente · PR y fusión |
|---|---|---|
| CU00 | #62 · 476cb7a | #75 · 813314f |
| CU01 | #94 · a63a629 | #96 · 553f1d7 |
| CU02 | #138 · dc37dd2 | #140 · dfa5df4 |
| CU03 | #124 · 2287640 | #125 · ea14dcd |
| CU04 | #147 · b3f323c | #148 · 807110b |
| CU05 | #142 · 10aa4a3 | #144 · d37c4b8 |
| CU06 | #70 · 72ef483 | #87 · 94b796b |
| CU07 | #101 · bab1e09 | #103 · 996627c |
| CU08 | #120 · 0a2dde0 | #121 · c3d5adc |
| CU09 | #113 · e01e60e | #115 · 1ac80fd |
| CU10 | #108 · 3e0871d | #110 · 1b48cfa |
| CU12 | #65 · d0fb41a | #81 · c353c8f |
| CU13 | #91 · 7728b53 | #93 · 760bda9 |
| CU14 | #73 · 4b9f666 | #89 · d80b829 |
| CU15 | #97 · 9ded76e | #100 · 300a78d |
| CU16 | #165 · a9cd393 | — |
| CU17 | #69 · 829ef56 | #86 · 714bf21 |
| CU18 | #154 · 745cf9a | #156 · 8fe585a |
| CU19 | #158 · 242b676 | #160 · 0aff4b8 |
| CU20 | #71 · 5fdca30 | #88 · c65f32e |

**Actualización del 14/12/2026 — CU21:**

El servidor de CU21 se ha integrado en develop mediante el PR #175. El cliente Swing ha sido implementado y verificado en la rama feature/CU21-cliente.

Se han superado 128 ejecuciones automatizadas específicas: 52 del servidor, 68 del cliente y 8 de integración cliente-servidor, sin fallos, errores ni omisiones.

El servicio de estadísticas globales alcanza el 98,21 % de cobertura de líneas y el 80 % de ramas. La vista del cliente alcanza el 100 % de cobertura de líneas y el controlador el 98,39 %.

La cobertura global del cliente alcanza el 94,43 % de líneas y el 83,04 % de ramas.

Se han superado las tres comprobaciones gráficas correspondientes a estadísticas pobladas, vacías y parcialmente pobladas.

La verificación mediante mvn clean verify ha finalizado con BUILD SUCCESS.

El CU21 forma parte del incremento previsto para la release v0.7.0, correspondiente a la Iteración 7.
