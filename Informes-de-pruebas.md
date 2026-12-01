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

## 3. Criterios de calidad

| Indicador | Objetivo |
|---|---:|
| Pruebas superadas | 100 % |
| Fallos | 0 |
| Errores | 0 |
| Pruebas omitidas sin justificación | 0 |
| Cobertura de líneas | 75 % |
| Cobertura de ramas | 65 % |

### 3.1. Configuración actual de los controles

Actualmente, JaCoCo tiene configurado un umbral
mínimo de cobertura de líneas del 75 %.

- Elemento: `BUNDLE`.
- Contador: `LINE`.
- Valor: `COVEREDRATIO`.
- Mínimo: `0.75`.
- `haltOnFailure`: `false`.

Esta configuración permite que Maven finalice
correctamente aunque no se alcance el umbral.

Está pendiente incorporar el control automático
de cobertura de ramas y regularizar el comportamiento
de la construcción ante el incumplimiento de los
criterios de calidad.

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
de los módulos en cada ejecución relevante.

| Fecha | Módulo | Versión | Rama | Pruebas | Fallos | Errores | Omitidas | Líneas | Ramas |
|---|---|---|---|---:|---:|---:|---:|---:|---:|
| 01/12/2026 | Servidor | 1.0.0-SNAPSHOT | bugfix/CU00-refactor-servicio | 284 | 0 | 0 | 0 | 69,60 % | 54,55 % |
| 01/12/2026 | Cliente | 1.0.0-SNAPSHOT | bugfix/CU00-refactor-servicio | — | — | — | — | — | — |

### 5.1. Evidencias globales del 01/12/2026

#### Surefire — Servidor
<img width="1022" height="620" alt="image" src="https://github.com/user-attachments/assets/1f2e15fb-049d-4bee-9e78-af9750c06fac" />

#### JaCoCo — Servidor
<img width="1370" height="347" alt="Captura de pantalla 2026-12-01 171052" src="https://github.com/user-attachments/assets/a54f18b2-8cf1-4fbe-9a6a-c5c6f32eb845" />

#### Cliente

Sin evidencias de pruebas disponibles en esta ejecución.

### Cobertura global del servidor — 01/12/2026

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

## 6. Resumen de cobertura por caso de uso

Los resultados se actualizarán conforme avance la
implementación y refactorización de los casos de uso.

La cobertura corresponde a las clases identificadas
como responsables de cada caso de uso.

| CU | Líneas servidor | Ramas servidor | Pruebas servidor | Líneas cliente | Ramas cliente | Pruebas cliente | Estado |
|---|---:|---:|---:|---:|---:|---:|---|
| CU00 | 100 % | 100 % | 28/28 | — | — | — | Servicio servidor verificado |
| CU12 | — | — | — | — | — | — | Pendiente de verificar |
| CU17 | — | — | — | — | — | — | Pendiente de verificar |
| CU06 | — | — | — | — | — | — | Pendiente de verificar |
| CU20 | — | — | — | — | — | — | Pendiente de verificar |
| CU14 | — | — | — | — | — | — | Pendiente de verificar |
| CU13 | — | — | — | — | — | — | Pendiente de verificar |
| CU01 | — | — | — | — | — | — | Pendiente de verificar |
| CU15 | — | — | — | — | — | — | Pendiente de verificar |
| CU07 | — | — | — | — | — | — | Pendiente de verificar |
| CU10 | — | — | — | — | — | — | Pendiente de verificar |
| CU09 | — | — | — | — | — | — | Pendiente de verificar |
| CU08 | — | — | — | — | — | — | Pendiente de verificar |
| CU03 | — | — | — | — | — | — | Pendiente de verificar |
| CU02 | — | — | — | — | — | — | Pendiente de verificar |
| CU05 | — | — | — | — | — | — | Pendiente de verificar |
| CU04 | — | — | — | — | — | — | Pendiente de verificar |
| CU18 | — | — | — | — | — | — | Pendiente de verificar |
| CU19 | — | — | — | — | — | — | Pendiente de verificar |
| CU16 | — | — | — | — | — | — | Pendiente de verificar |
| CU11 | — | — | — | — | — | — | Pendiente de verificar |
| CU21 | — | — | — | — | — | — | Pendiente de verificar |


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

#### Diseño de pruebas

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

#### Resultados de Surefire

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

#### Resultados de JaCoCo

| Indicador | Elementos cubiertos | Cobertura |
|---|---:|---:|
| Instrucciones | 30/30 | 100 % |
| Líneas | 6/6 | 100 % |
| Ramas | 8/8 | 100 % |
| Métodos | 2/2 | 100 % |

**Evidencia de JaCoCo:**

<img width="1341" height="250" alt="C00-JaCoCo-servicio" src="https://github.com/user-attachments/assets/ec7fb515-f340-4ac0-8548-147264ec432e" />

#### Cumplimiento de los criterios de calidad

| Criterio | Objetivo | Resultado | Cumplimiento |
|---|---:|---:|---|
| Pruebas superadas | 100 % | 100 % | Sí |
| Cobertura de líneas | 75 % | 100 % | Sí |
| Cobertura de ramas | 65 % | 100 % | Sí |

#### Observaciones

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

#### Estado

Pruebas unitarias del servicio superadas.

Pendiente de revisión humana e integración en develop.

La parte cliente y la integración efectiva con el
SSO hospitalario quedan fuera del alcance de esta
verificación.

## 8. Defectos detectados y acciones correctivas

Los defectos e incidencias detectados durante las pruebas
deberán registrarse mediante Issues de GitHub.

Cada defecto deberá vincularse con su rama de corrección
y su Pull Request correspondiente.

| Fecha | Módulo | Defecto o incidencia | Acción correctiva | Issue | PR | Estado |
|---|---|---|---|---|---|---|
| 01/12/2026 | Servidor | Cobertura global inferior a los objetivos | Ampliar las pruebas durante la refactorización | Pendiente de registrar | — | Pendiente |
| 01/12/2026 | Configuración | Control de cobertura no bloqueante y ausencia de umbral automático de ramas | Regularizar la configuración JaCoCo | Pendiente de registrar | — | Pendiente |

## 9. Seguimiento de la calidad

Los informes se actualizarán tras cada implementación,
refactorización o corrección relevante de un caso de uso.

Se conservará el histórico de resultados para poder
comprobar la evolución de la calidad del producto
durante las distintas iteraciones.

Antes de integrar los cambios se realizará una revisión
humana del código, las pruebas y las evidencias obtenidas.