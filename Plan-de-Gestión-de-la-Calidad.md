Este documento define la estrategia y los controles que seguiremos para asegurar que el sistema que desarrollemos para el Servicio de Salud de Castilla-La Mancha (SESCAM) cumpla con los estándares de calidad necesarios, utilizando la norma ISO/IEC 25010 como base para evaluar y controlar la calidad del sistema.

## 1. Selección y Justificación de Características ISO/IEC 25010

Dado que estamos creando un sistema para un hospital y el ámbito sanitario, hemos priorizado cinco aspectos clave de la norma: 

### 1.1 Seguridad
- Por qué es importante: el programa va a manejar datos personales e historias críticas de pacientes que son muy confidenciales. Tenemos que cumplir con las leyes de protección de datos y asegurar que nadie no autorizado acceda a la información.
- Cómo lo vamos a controlar:
  - Control de accesos según el tipo de usuario.
  - Cifrado de la información tanto al enviarla por la red como al guardarla.
  - Registro histórico de quién entra a consultar cada dato clínico. 

### 1.2 Adecuación Funcional
- Por qué es importante: queremos asegurarnos de que el programa hace exactamente lo que los médicos y el personal necesitan para su día a día.
- Cómo lo vamos a controlar:
  - Mantendremos una relación directa entre lo que pide el enunciado, nuestros casos de uso y las tareas que cerramos en GitHub.
  - Comprobaremos que todas las pruebas diagnósticas del SESCAM funcionan. 

### 1.3 Compatibilidad (interoperabilidad)
- Por qué es importante: el sistema tiene que poder comunicarse con otros sistemas del hospital sin problemas.
- Cómo lo vamos a controlar:
  - Usaremos estándares médicos oficiales para los datos de los pacientes.
  - Usaremos el estándar DICOM para guardar y abrir las imágenes de radiodiagnóstico 

### 1.4 Fiabilidad (disponibilidad y tolerancia a fallos)
- Por qué es importante: en un hospital el servicio médico no puede detenerse. Si el programa falla, puede retrasar urgencias o diagnósticos importantes.
- Cómo lo vamos a controlar:
  - Programando bien el manejo de errores para que el sistema no se quede colgado.
  - Comprobando con pruebas que, si un sistema externo (simulado) deja de responder, el servidor sigue funcionando. 

### 1.5 Mantenibilidad ¿incluir o no?
- Por qué es importante: el sistema se construye en 22 iteraciones, está dividido en módulos y gran parte del código lo genera un agente de IA. Hay que poder entenderlo, modificarlo y probarlo con facilidad.
- Cómo lo vamos a controlar:
   - Módulos Maven que solo se comunican a través de interfaces.
   - Pruebas unitarias y análisis estático del código.
   - Revisión humana obligatoria de cada pull request.

### 1.6 Capacidad de uso
- Por qué es importante: el programa tiene que ser fácil de usar tanto para los médicos como para los administrativos.
- Cómo lo vamos a controlar:
  - Diseñando interfaces claras y sencillas.
  - Integrando un visor web que permita ver las imágenes médicas de forma cómoda.

## 2. Herramientas y Métricas para el Control de Calidad

Para comprobar que esto se cumple, vamos a usar las siguientes herramientas y medidas:

| Qué vamos a medir | Herramientas | Objetivo mínimo |
| :--- | :--- | :--- |
| **Calidad del código** | Pruebas unitarias y análisis estático | Cobertura de código superior al 80% y menos del 3% de código duplicado. |
| **Seguridad del sistema** | Analizadores automáticos de vulnerabilidades | Cero fallos de seguridad críticos en la aplicación y sus dependencias. |
| **Control de accesos** | Verificación de perfiles de usuario | Acceso restringido y validado según los permisos de cada rol. |
| **Interoperabilidad y datos** | Pruebas de integración de formatos | El 100% de los intercambios de datos e imágenes deben validarse sin errores. |
| **Gestión del proyecto** | Control de tareas en GitHub | Seguimiento completo de tareas, roles asignados y horas estimadas. |