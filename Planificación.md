
# Planificación del Proyecto

## 1. Parámetros iniciales y planificación
## 1.1 Restricciones iniciales del proyecto
- **Coste Iteración 0 (Fase de Inicio):** 1.000 €
- **Coste Iteración N (Fase de Transición):** 2.000 €
- **Dedicación semanal:** 40 horas/semana (coste base consultor: 25 €/h).
- **Hitos clave:** Entrega Trabajo Teoría 1 (13/11/2026) y Fecha de terminación del proyecto (15/12/2026).

## 1.2 Planificación
<img width="935" height="466" alt="image" src="https://github.com/user-attachments/assets/bc4b2de7-91be-452a-abd3-b6ebbd303fe2" />




## 2. Calendario de releases
<img width="727" height="222" alt="image" src="https://github.com/user-attachments/assets/8baf6d6e-4e49-4651-8130-1a0306503c72" />

## 3. Nueva planificación: incorporación de los requisitos de calidad

Una vez establecida la planificación inicial, hemos realizado una revisión teniendo en cuenta el Plan de Gestión de la Calidad y las características de calidad de la norma **ISO/IEC 25010**.

Gracias a esta revisión hemos identificado algunos requisitos adicionales que debemos tener en cuenta durante el desarrollo. No se trata de cambiar la estructura general del proyecto, sino de incorporar nuevos controles y requisitos que permitan garantizar que el sistema, además de funcionar, cumple las condiciones de calidad necesarias para un entorno sanitario.

Para realizar esta actualización hemos mantenido las **3 características prioritarias**: **seguridad, compatibilidad y fiabilidad**. Así, la nueva planificación sigue los criterios establecidos anteriormente. Además, hemos incorporado requisitos relacionados con la **adecuación funcional**, la **mantenibilidad** y la **capacidad de uso** como aspectos que también se tendrán en cuenta durante el desarrollo.

### 3.1 Petición de cambio y nuevos requisitos de calidad

Después de analizar las características de calidad seleccionadas, hemos identificado la necesidad de incorporar nuevos requisitos al proyecto mediante la siguiente petición de cambio:

> **PC-01: Incorporación de requisitos de calidad**
> * **Motivo:** Garantizar que el sistema cumple las condiciones de calidad necesarias para gestionar información sanitaria.
> * **Cambio solicitado:** Incorporar requisitos relacionados con la protección de los datos, la continuidad del servicio ante posibles fallos y la interoperabilidad con otros sistemas.
> * **Impacto:** Añadir tareas de implementación, revisión y pruebas a las iteraciones existentes.
> * **Resultado esperado:** Garantizar que las funcionalidades cumplen los requisitos funcionales y los objetivos de calidad establecidos.

Los nuevos requisitos identificados son:

* **Seguridad**
  * *Subcaracterísticas:* Confidencialidad y responsabilidad.
  * *Requisito funcional:* Restringir la consulta y modificación de información clínica según los permisos del usuario.
  * *Requisito no funcional:* Cifrar los datos sensibles y registrar las operaciones críticas con la identidad del usuario, fecha y hora.
* **Adecuación funcional y Compatibilidad**
  * *Subcaracterísticas:* Completitud y corrección funcionales; interoperabilidad.
  * *Requisito funcional:* Permitir completar correctamente los procesos de gestión de pacientes, solicitudes, citas, pruebas e informes.
  * *Requisito no funcional:* Utilizar formatos y protocolos estándar para garantizar la correcta comunicación entre sistemas.
* **Fiabilidad**
  * *Subcaracterística:* Tolerancia a fallos.
  * *Requisito funcional:* Permitir que el sistema continúe ofreciendo sus funcionalidades principales cuando alguno de los subsistemas externos deje de responder.
  * *Requisito no funcional:* Gestionar las excepciones y recuperar el funcionamiento normal sin provocar caídas del servidor ni bloqueos de sesión.

Además, se tendrán en cuenta requisitos complementarios de adecuación funcional, mantenibilidad y capacidad de uso durante las revisiones y pruebas del sistema. No consideramos necesario crear nuevos casos de uso funcionales independientes, ya que estos requisitos pueden incorporarse a los casos de uso existentes mediante tareas técnicas específicas para su implementación y comprobación.

### 3.2 Organización de los controles de calidad por releases

Hemos utilizado el calendario de releases definido anteriormente para establecer distintos puntos de control. De esta manera, al terminar cada versión se comprobará que las funcionalidades desarrolladas cumplen los requisitos previstos y que no introducen problemas en las partes anteriores.

<img width="712" height="572" alt="Captura de pantalla 2026-11-30 173335" src="https://github.com/user-attachments/assets/23eb84b4-856d-491f-b117-62495943170e" />


### 3.3 Actividades de calidad durante el desarrollo

Además de los controles específicos de cada release, hemos establecido una serie de actividades que se repetirán durante el proyecto:

* **Revisión del código:** Cada cambio generado con la IA será revisado por una persona del equipo antes de integrarse en el proyecto, comprobando que cumple la arquitectura y las interfaces establecidas.
* **Pruebas unitarias:** Se utilizará **JUnit 6** para comprobar el funcionamiento de los métodos y componentes de forma individual, buscando alcanzar una cobertura de código superior al **80%** medida mediante **JaCoCo**.
* **Pruebas de integración:** Se comprobará que los distintos módulos se comunican correctamente y que los intercambios de información no producen errores.
* **Control de seguridad:** Se revisarán los permisos de acceso, prestando atención a la información clínica y a los perfiles de usuario.
* **Análisis estático:** Se utilizarán herramientas de análisis para detectar problemas de código y mantener la duplicación por debajo del **3%**, utilizando **SonarQube** para su medición.
* **Pruebas de usabilidad:** Se comprobará que las interfaces permiten realizar las operaciones habituales de forma clara y sencilla.
* **Trazabilidad de requisitos:** Se comprobará que cada requisito está relacionado con su caso de uso y sus pruebas correspondientes.
* **Pruebas de interoperabilidad:** Se comprobará que los datos intercambiados con los sistemas externos respetan los formatos y protocolos establecidos.

Estas actividades se realizarán de forma continua, sin esperar a que finalice una fase concreta. Los resultados se registrarán en **GitHub** para poder consultar las revisiones, pruebas realizadas y errores detectados.

### 3.4 Criterios de aceptación de las releases

Para considerar que una release está terminada, será necesario comprobar que todas las funcionalidades previstas funcionan correctamente y que se han superado los siguientes criterios generales de aceptación:

* Conseguir una cobertura de pruebas **superior al 80%**, medida mediante JaCoCo sobre el código incluido en las pruebas unitarias.
* Mantener el código duplicado **por debajo del 3%**, medido mediante SonarQube.
* No presentar vulnerabilidades detectadas en los análisis de seguridad y validar el **100%** de los casos de prueba definidos en los permisos para comprobar que cada perfil pueda acceder únicamente a las operaciones autorizadas.
* Garantizar que los datos clínicos únicamente son accesibles por usuarios autorizados y que las operaciones críticas quedan registradas con la identidad de usuario, fecha y hora.
* Validar correctamente el **100%** de los escenarios de intercambio de datos e imágenes.
* Conseguir que el servidor no sufra ninguna caída ante las desconexiones de los subsistemas externos y que el tiempo de recuperación sea **inferior a 5 segundos** desde que se detecta el fallo hasta que se restablece el servicio.
* Verificar que el **100%** de las funcionalidades incluidas en cada release cumplen los requisitos y casos de uso previstos y superan sus pruebas correspondientes.
* Comprobar que todos los requisitos seleccionados para la release están relacionados con sus casos de uso y pruebas correspondientes.

Los resultados de las comprobaciones quedarán registrados junto con las tareas correspondientes en GitHub.

### 3.5 Seguimiento del calendario actualizado

Tras incorporar los requisitos y actividades de calidad, hemos revisado la planificación inicial para comprobar su impacto en el esfuerzo, los costes y la duración del proyecto:

* **Mantenimiento de plazos y costes:** Se mantienen las fechas de inicio y finalización, las horas estimadas (**1.093,5 h** sin agente / **877 h** con agente) y los costes (**27.338 €** sin agente / **21.925 €** con agente), ya que las actividades de calidad se integran dentro de las tareas de desarrollo de cada iteración en lugar de plantearse como fases independientes.
* **Distribución del esfuerzo:** La incorporación de los controles de calidad no añade nuevas iteraciones, sino tareas de verificación dentro del trabajo para cada release.
* **Hitos clave de calidad:** La release **v0.1.0** sentará las bases de calidad de la arquitectura; en las versiones intermedias se validará progresivamente la integración; en la **v0.6.0** se pondrá atención en la seguridad; y en la **v1.0.0** se ejecutarán las pruebas globales de aceptación.

Por tanto, el calendario original se mantiene como referencia temporal y económica del proyecto, pero cada release incorpora controles de calidad obligatorios antes de dar por finalizada su entrega.
