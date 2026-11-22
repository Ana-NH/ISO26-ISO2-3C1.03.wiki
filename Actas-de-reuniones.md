## Acta 01 - 05/10/2026 (Arranque del proyecto - Iteración 0)
**Asistentes:** Todo el equipo.

### Orden del día:
1. Creación del repositorio, configuración de Git Flow y protección de ramas (main y develop).
2. Configuración de la Wiki, plantilla de Issues y tablero.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se establece la estructura base del repositorio siguiendo Git Flow con develop como rama por defecto y con las reglas de protección activas (Pull Request y una aprobación).
- Para estructurar, la documentación se va a ir creando en las 7 páginas de la Wiki.
- Se incorpora la plantilla de issue llamada Caso de uso que vamos a usar para el resto de issues.


### Compromisos y tareas (Issues asociados):
- Ejecución y cierre de las tareas de configuración y planificación inicial de la Iteración 0 (ver Issue de la It0 en el tablero del proyecto).

---

## Acta 02 - 19/10/2026 (Definición de Requisitos y Planificación - Iteración 0)
**Asistentes:** Todo el equipo.

### Orden del día:
1. Cierre de la lista definitiva de Requisitos Funcionales.
2. Elaboración de los diagramas UML de Casos de Uso.

### Decisiones tomadas (enlazadas a `DECISIONS.md`):
- Se redactan los RF y se mapean 1:1 con los Casos de Uso (1 requisito es 1 caso de uso). 
- Se establece la separación de la arquitectura mediante dos diagramas de Casos de Uso, uno para la parte del Cliente y otro para la del Servidor.
- Se decide que vamos a hacer uso de GitHub Copilot (VS Code) para la implementación técnica, el equipo se centrará en el diseño de contratos e interfaces y también en la comprobación del código durante los Pull Requests.

### Compromisos y tareas (Issues asociados):
- Subir la tabla con los requisitos funcionales y los dos diagramas a la página de *Requisitos y casos de uso* de la Wiki.
- Subir la tabla de priorización de fases a la página de *Planificación*.

---

# Acta de Reunión — 19/11/2026

**Proyecto:** Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica (`ISO26-ISO2-3C1.03`)  
**Asistentes:** Equipo completo (6 integrantes)  

## 1. Temas tratados
1. **Protocolo de desarrollo de Casos de Uso:**  
   Ana Navamuel ha elaborado y compartido con el equipo la *Guía Completa Paso a Paso para Resolver un Caso de Uso (ISO2)* para estandarizar el flujo de trabajo en todo el grupo (gestión de Issues, ramas `feature/` en Git Flow, diseño humano de contratos e interfaces, implementación de Mocks en `src/mock/java`, generación de tablas de casos de prueba con Copilot en modo *Ask*, tests en JUnit 6 y actualización de `DECISIONS.md`).
2. **Revisión del estado de avance:**
   - **CU00 (Iniciar sesión en el sistema):** Mejorado, verificado con Maven y cerrado en `Done`.
   - **CU01 (Consultar y gestionar citas programadas):** Mejorado, verificado con pruebas unitarias y cerrado en `Done`.
   - **CU02 (Recibir notificaciones y recordatorios):** Implementado y validado con su tabla de casos de prueba y tests JUnit 6.
   - **CU03 (Consultar su historial de pruebas realizadas):** Actualmente en desarrollo (*In Progress*).
3. **Planificación y reparto de los casos de uso restantes (CU04 – CU21):**  
   Se acuerda repartir los 18 casos de uso pendientes (del CU04 al CU21) de forma equitativa entre las 6 integrantes del equipo (3 casos de uso por persona) para avanzar en paralelo manteniendo la trazabilidad en el tablero Kanban.

## 2. Acuerdos y compromisos
- **Protocolo oficial:** Todo el equipo aplicará la guía paso a paso en sus respectivos casos de uso para mantener uniformidad en código, pruebas, Issues y `DECISIONS.md`.
- **Cierre de CU03:** Finalizar la implementación del Mock, las pruebas unitarias y la integración en `develop` mediante Pull Request (Issue `#10`).
- **Asignación de CU04 a CU21:** Cada integrante se asignará sus 3 Issues correspondientes en GitHub (sin asignar al agente de Copilot) y trabajará en ramas aisladas `feature/CUXX-...` a partir de `develop`.
- **Control de calidad:** Todos los Pull Requests requerirán el check automático de Maven en verde y la aprobación de al menos una compañera antes del merge, sin borrar las ramas fusionadas.
