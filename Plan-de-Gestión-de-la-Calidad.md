Este documento define la estrategia y los controles que seguiremos para asegurar que el sistema que desarrollemos para el Servicio de Salud de Castilla-La Mancha (SESCAM) cumpla con los estándares de calidad necesarios, utilizando la norma ISO/IEC 25010 como base para evaluar y controlar la calidad del sistema.

---

## 1. Selección y Justificación de Características ISO/IEC 25010

Dado que estamos creando un sistema para un hospital y el ámbito sanitario, hemos priorizado cinco aspectos clave de la norma:

### 1.1. Seguridad
* **Por qué es importante:** El programa va a manejar datos personales e historias clínicas de pacientes que son muy confidenciales. Tenemos que cumplir a rajatabla con las leyes de protección de datos y asegurar que nadie no autorizado acceda a la información.
* **Cómo lo controlaremos:**
  * Control de accesos según el rol de cada usuario (Pacientes, Médicos, Administrativos y Administradores).
  * Cifrado de la información tanto al enviarla por la red como al guardarla.
  * Un registro histórico (logs) de quién entra a ver cada dato o imagen médica.

### 1.2. Interoperabilidad
* **Por qué es importante:** El sistema tiene que poder comunicarse sin problemas con otros sistemas del hospital, como la Historia Clínica Electrónica (HCE) o las plataformas de radiología RIS/PACS.
* **Cómo lo controlaremos:**
  * Usaremos estándares médicos oficiales como **HL7 / FHIR** para los datos de los pacientes y admisiones.
  * Usaremos el estándar **DICOM** para guardar y abrir las imágenes de radiodiagnóstico (como radiografías, TACs o resonancias).

### 1.3. Adecuación Funcional
* **Por qué es importante:** Queremos estar seguros de que el programa hace exactamente lo que los médicos y el personal necesitan para su día a día (pedir pruebas, dar citas, hacer informes).
* **Cómo lo controlaremos:**
  * Mantendremos una relación directa entre lo que pide el enunciado (Requisitos Funcionales), nuestros Casos de Uso y las tareas que cerramos en GitHub.
  * Comprobaremos que todas las pruebas diagnósticas del SESCAM funcionan de principio a fin.

### 1.4. Fiabilidad y Disponibilidad
* **Por qué es importante:** En un hospital, el servicio médico no puede pararse. Si el programa falla, puede retrasar urgencias o diagnósticos importantes.
* **Cómo lo controlaremos:**
  * Programando bien el manejo de errores para que el sistema no se quede colgado.
  * Haciendo pruebas de rendimiento para ver cómo responde cuando se manejan muchas imágenes DICOM a la vez.

### 1.5. Usabilidad
* **Por qué es importante:** El programa debe ser fácil de usar tanto para los médicos como para los administrativos, ya sea desde un ordenador o desde otros dispositivos, evitando que se cometan errores por culpa de una mala pantalla.
* **Cómo lo controlaremos:**
  * Diseñando interfaces claras y sencillas.
  * Integrando un visor web que permita ver las imágenes médicas de forma cómoda.

---

## 2. Herramientas y Métricas para el Control de Calidad

Para comprobar que todo esto se cumple, vamos a usar las siguientes herramientas y medidas:

| Qué vamos a medir | Herramienta | Objetivo mínimo |
| :--- | :--- | :--- |
| **Calidad del código** | SonarQube / Linters | Tener más del $80\%$ de pruebas unitarias hechas y menos de un $3\%$ de código repetido. |
| **Seguridad del código** | OWASP Dependency-Check / Snyk | Cero fallos graves de seguridad en las librerías que utilicemos. |
| **Interoperabilidad (HL7/FHIR/DICOM)** | JUnit / Postman | Que el $100\%$ de los mensajes y ficheros médicos pasen las validaciones sin errores. |
| **Organización del proyecto** | GitHub Projects & Issues | Tener todas las tareas bien asignadas, con sus roles y horas claras. |

---