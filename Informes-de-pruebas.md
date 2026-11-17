# Informes de pruebas

## 1. Objetivo

El objetivo de esta práctica es automatizar la generación de informes
de pruebas del sistema de gestión del Servicio de Radiodiagnóstico
mediante Maven, utilizando Surefire para obtener los resultados de
las pruebas JUnit y JaCoCo para medir la cobertura del código.

Además, se ha configurado Maven Site para generar un sitio conjunto
que permita consultar los informes de los módulos servidor y cliente.

## 2. Configuración realizada

La configuración se ha incorporado al archivo `pom.xml` padre del
proyecto, de manera que los módulos heredan la configuración y
utilizan las mismas versiones de los plugins.

### Paso 1. Surefire y Maven Site

Se han incorporado los siguientes plugins en la sección `build`:

- **Maven Surefire :** ejecución de las pruebas JUnit.
- **Maven Site :** generación del sitio de informes del proyecto.

### Paso 2. JaCoCo

Se ha incorporado el plugin `jacoco-maven-plugin`,
con tres ejecuciones:

- `prepare-agent`: prepara la medición de cobertura durante
  la ejecución de las pruebas.
- `report`: genera el informe de cobertura.
- `check`: comprueba si se alcanza el umbral de cobertura establecido.

Se ha configurado un objetivo mínimo del 75 % de cobertura de
líneas mediante los siguientes parámetros:

- Elemento: `BUNDLE`.
- Contador: `LINE`.
- Valor: `COVEREDRATIO`.
- Mínimo: `0.75`.
- `haltOnFailure`: `false`.

Esta última propiedad permite continuar la ejecución de Maven
aunque no se alcance el porcentaje mínimo de cobertura.

### Paso 3. Sección reporting

Se ha configurado la sección `reporting` del POM padre para
incorporar los informes al sitio Maven.

Los plugins utilizados son:

- Maven Project Info Reports: versión 3.9.0.
- Maven Surefire Report: versión 3.5.6.
- JaCoCo: versión 0.8.16.

Esta configuración permite consultar la información general
del proyecto, los resultados de las pruebas y los informes
de cobertura disponibles.

### Paso 4. Generación del sitio conjunto

Se han incorporado las secciones `url` y `distributionManagement`
siguiendo las indicaciones de la práctica.

Las URL utilizadas son de ejemplo y no implican la publicación
de los informes en Internet.

Para generar los informes se ejecuta desde la raíz del proyecto:

    mvn clean install site site:stage

Una vez finalizada la ejecución, el sitio conjunto se encuentra en:

    target/staging/index.html

Se ha comprobado que el sitio permite acceder a las páginas
de los módulos servidor y cliente.

## 3. Informe de pruebas Surefire

Surefire permite consultar el número de pruebas ejecutadas,
los fallos, los errores y las pruebas omitidas.

### Resultados

- **Pruebas ejecutadas:** pendiente de registrar.
- **Fallos:** pendiente de registrar.
- **Errores:** pendiente de registrar.
- **Pruebas omitidas:** pendiente de registrar.

<img width="1567" height="882" alt="image" src="https://github.com/user-attachments/assets/9eb656d2-63f8-451e-ab44-40ba73a070b4" />
<img width="1427" height="762" alt="image" src="https://github.com/user-attachments/assets/94b43880-2267-4dec-a35a-c7fe0fb3fe03" />

## 4. Informe de cobertura JaCoCo

JaCoCo permite identificar qué partes del código han sido
ejecutadas durante las pruebas y qué partes requieren
pruebas adicionales.

### Resultados

- **Cobertura mínima establecida:** 75 %.
- **Cobertura de líneas del servidor:** pendiente de registrar.
- **Cumplimiento del objetivo:** pendiente de comprobar
  en la versión integrada.
<img width="1282" height="212" alt="image" src="https://github.com/user-attachments/assets/a98e515c-27c7-410f-95a5-cd2bc62d30f7" />
<img width="1390" height="256" alt="image" src="https://github.com/user-attachments/assets/73406f26-fc12-458f-af50-bc536462efd0" />
<img width="1165" height="212" alt="image" src="https://github.com/user-attachments/assets/950e5512-95de-489f-9b80-ab51fcc3f439" />
<img width="720" height="632" alt="image" src="https://github.com/user-attachments/assets/75b736f3-e29d-4353-ada8-85439457a6f8" />

## 5. Gestión de la configuración

Los cambios se han realizado siguiendo el flujo de trabajo
establecido en el proyecto.

- **Rama de trabajo:** `feature/informes-pruebas`.
- **Rama de destino:** `develop`.
- **Archivo modificado:** `pom.xml`.
- **Integración continua:** correcta.
- **Revisión por otro miembro del equipo:** aprobada.
- **Integración en develop:** realizada.

Los cambios se han incorporado mediante una Pull Request,
tras superar las comprobaciones de GitHub Actions y obtener
la aprobación de otro miembro del equipo.

## 6. Conclusiones

La configuración permite automatizar la ejecución de pruebas
y la generación de informes mediante Maven.

Los informes de Surefire y JaCoCo facilitan el seguimiento
de los resultados de las pruebas y la identificación de las
partes del código que necesitan pruebas adicionales.

A medida que avance el desarrollo de los casos de uso,
se deberán ampliar las pruebas y actualizar los informes
para comprobar el cumplimiento de los objetivos de cobertura
y calidad del producto.