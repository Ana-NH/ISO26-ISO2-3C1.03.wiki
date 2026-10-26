## 1. Estrategia de Ramificación con Git Flow y Protección de Ramas
Para la gestión del código fuente del sistema de radiodiagnóstico e imagen médica del SESCAM, se usa la metodología de ramificación Git Flow. Esto permite aislar el desarrollo de nuevas funcionalidades, asegurando que las ramas estables no se vean comprometidas.
Las ramas del repositorio se estructuran de la siguiente forma:   
* **main (Rama de Producción):** Almacena únicamente código maduro, probado y listo para su entrega final al servicio de radiodiagnóstico. Cada integración en esta rama se asocia a una etiqueta (tag) de versión oficial (ej. v0.1.0).
* **develop (Rama de Integración Principal):** Es la rama por defecto del repositorio donde convergen todos los desarrollos validados. Representa la línea base de trabajo sobre la que se construyen las iteraciones del Proceso Unificado de Desarrollo (PUD).
* **feature/CUxx-nombre (Ramas de Funcionalidad):** Cada Caso de Uso o tarea específica se desarrolla en su propia rama nacida a partir de develop (ej. feature/CU00-estructura-inicial o feature/CU01-alta-paciente). Una vez finalizada y aprobada la tarea, se fusiona de nuevo en develop y la rama se mantiene en el historial para preservar la trazabilidad.
* **bugfix/ / release/ / hotfix/:** Ramas auxiliares utilizadas para la corrección de errores en desarrollo, la preparación de entregas estabilizadas y la resolución urgente de fallos en producción, respectivamente.  
### Reglas de Protección de Ramas (Rulesets):
Se han configurado reglas estrictas de protección en GitHub sobre las ramas main y develop:
1. Se prohíbe el push directo y el borrado de estas ramas (Block force pushes y Restrict deletions).
2. Se exige obligatoriamente un Pull Request (PR) con al menos 1 aprobación humana (Required approvals: 1) antes de que cualquier cambio pueda ser fusionado. 

##  2. Gobernanza y Aprobación de Pull Requests
El control de la integración de componentes se rige por un principio estricto de revisión por pares (peer review) e inspección del ingeniero (Human-in-the-Loop):   
* **Prohibición de Auto-Aprobación:** El autor o autora de una rama feature/ tiene prohibido aprobar su propio Pull Request. La revisión debe ser ejecutada por otro miembro del equipo.
* **Verificación Automática de Integración Continua (CI):** Todo Pull Request dispara automáticamente un flujo de trabajo en GitHub Actions (.github/workflows/maven.yml) que compila la solución en Java 21 y ejecuta la suite de pruebas mediante el goal mvn verify.   
* **Criterio de Fusión (Definition of Done):** Un Pull Request solo puede ser fusionado en develop cuando cumple dos condiciones indispensables:   
> 1. El check automático de GitHub Actions está en verde ($\checkmark$), garantizando que el código no rompe la construcción multimódulo ni las pruebas unitarias en JUnit.
> 2. Cuenta con al menos una revisión formal con estado Approved por parte de una compañera del equipo.

## 3. Estructura e Infraestructura Multimódulo con Apache Maven
Para cumplir con el requisito de arquitectura cliente-servidor exigido en el sistema del SESCAM y garantizar un bajo acoplamiento y alta cohesión (principios SOLID), el repositorio se ha configurado como un proyecto Maven multimódulo:
> * `ISO26-ISO2-3C1.03/`
* > `├── pom.xml                  (POM Padre / Agregador y Herencia)`
* > `├── servidor/                (Módulo Backend - Lógica y Persistencia)`
* > `│   └── pom.xml
* > `└── cliente/                 (Módulo Frontend - Vistas y Controladores)`
* >  `   └── pom.xml`
Funciones de los componentes:
1. POM Padre (pom.xml en la raíz):
> * Configurado con empaquetamiento <packaging>pom</packaging>.   
> * Agregación: Unifica la construcción de los módulos <module>servidor</module> y <module>cliente</module>, permitiendo ejecutar la compilación y pruebas globales de todo el sistema con un único comando (mvn verify).  
> * Herencia y Centralización: Define la versión de Java objetivo (<maven.compiler.release>21</maven.compiler.release>), la codificación UTF-8 y gestiona las dependencias comunes (como junit-jupiter) en el bloque <dependencyManagement> para asegurar que todos los módulos compartan las mismas versiones sin duplicar código.   
2. Módulo servidor: Contiene la lógica de negocio, los servicios del dominio radiológico, la persistencia de datos y la simulación de contratos con sistemas hospitalarios externos (SSO, HCE, RIS/PACS).   
3. Módulo cliente: Alberga las interfaces de usuario y los controladores de presentación para permitir la interacción de pacientes, médicos, administrativos y administradores.

4. Plan de Versionado mediante Semantic Versioning (SemVer)
La gestión de versiones de los artefactos construidos sigue el estándar Semantic Versioning (MAJOR.MINOR.PATCH), coordinado en dos niveles de granularidad dentro de los archivos pom.xml:   
* Nivel 1: Versión del Producto Global (POM Padre):
> * Representa el estado global de la entrega del proyecto radiodiagnostico.   
> * Durante las iteraciones de desarrollo, el padre utiliza una versión inestable identificada con el sufijo -SNAPSHOT (ej. 0.1.0-SNAPSHOT).   
> * Al completar un hito entregable en la rama main (por ejemplo, al finalizar la Fase de Elaboración o Construcción), se retira el sufijo -SNAPSHOT, publicando la versión estable 0.1.0.   
* Nivel 2: Versión Independiente de Módulos (servidor y cliente):
> * Cada módulo hijo hereda las coordenadas del padre (<parent>), pero gestiona su propio ciclo de vida y versionado funcional:   
> > * Versión Inicial: Se establece en 1.0.0-SNAPSHOT al arrancar el módulo con su primer Caso de Uso.   
> > * Incremento MINOR (Nuevas funcionalidades): Se incrementa el segundo dígito cada vez que se completa un nuevo Caso de Uso o funcionalidad en dicho módulo (ej. evolución de 1.0.0 a 1.1.0-SNAPSHOT).   
> > * Incremento PATCH (Corrección de errores): Se incrementa el tercer dígito cuando se realiza una corrección de un fallo puntual (bugfix) sobre un componente sin añadir nueva funcionalidad (ej. 1.1.1).