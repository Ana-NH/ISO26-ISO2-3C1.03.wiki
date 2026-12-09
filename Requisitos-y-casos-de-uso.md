# Requisitos y Casos de Uso

## Matriz de trazabilidad

| RF | Descripción | Actor | CdU | Iteración | Release |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **RF00** | Iniciar sesión en el sistema | Todos | CU00 | It1 | v0.1.0 |
| **RF01** | Consultar y gestionar sus citas programadas | Paciente | CU01 | It8 | v0.2.0 |
| RF02 | **CU02** | Consultar notificaciones del paciente | Paciente | It5 | Construcción | Implementado (`v0.5.0`) · [Diseño servidor](../blob/main/docs/diagramas/CU02-diseno-servidor.puml) · [Diseño cliente](../blob/main/docs/diagramas/CU02-diseno-cliente.puml) || **RF03** | Consultar su historial de pruebas realizadas | Paciente | CU03 | It14 | v0.4.0 |
| RF04 | **CU04** | Registrar incidencias y encuestas de satisfacción del paciente | Paciente | It5 | Construcción | Implementado (`v0.5.0`) · [Diseño servidor](../blob/main/docs/diagramas/CU04-diseno-servidor.puml) · [Diseño cliente](../blob/main/docs/diagramas/CU04-diseno-cliente.puml) · [Secuencias servidor](../blob/main/docs/diagramas/CU04-secuencias-servidor.puml) · [Secuencias cliente](../blob/main/docs/diagramas/CU04-secuencias-cliente.puml) |
| RF05 | **CU05** | Consultar seguimiento periódico del paciente | Paciente | It5 | Construcción | Implementado (`v0.5.0`) · [Diseño servidor](../blob/main/docs/diagramas/CU05-diseno-servidor.puml) · [Diseño cliente](../blob/main/docs/diagramas/CU05-diseno-cliente.puml) |
| **RF06** | Solicitar pruebas diagnósticas justificadas indicando prioridad | Médico | CU06 | It4 | v0.1.0 |
| **RF07** | Prescribir pruebas de seguimiento periódico | Médico | CU07 | It10 | v0.3.0 |
| **RF08** | Consultar estado de solicitudes y agendas disponibles | Médico | CU08 | It13 | v0.4.0 |
| **RF09** | Crear y consultar informes e imágenes médicas | Médico | CU09 | It12 | v0.4.0 |
| **RF10** | Registrar la realización de la prueba e incidencias | Médico | CU10 | It11 | v0.4.0 |
| **RF11** | Consultar estadísticas de uso de recursos y tiempos de espera para sus solicitudes | Médico | CU11 | It21 | v0.7.0 |
| **RF12** | Gestionar la modificación, alta y baja de los pacientes | Administrativo | CU12 | It2 | v0.1.0 |
| **RF13** | Asignar, reprogramar y cancelar citas | Administrativo | CU13 | It7 | v0.2.0 |
| **RF14** | Gestionar las agendas diarias de los médicos | Administrativo | CU14 | It6 | v0.2.0 |
| **RF15** | Gestionar listas de espera, prioridades y huecos de agenda | Administrativo | CU15 | It9 | v0.3.0 |
| **RF16** | Generar informes sobre la ocupación de las agendas, esperas y cancelaciones | Administrativo | CU16 | It20 | v0.7.0 |
| **RF17** | Configurar parámetros del sistema | Administrador | CU17 | It3 | v0.1.0 |
| **RF18** | Gestionar roles y permisos de usuarios | Administrador | CU18 | It18 | v0.6.0 |
| **RF19** | Auditar actividades y accesos a datos clínicos | Administrador | CU19 | It19 | v0.6.0 |
| **RF20** | Integrar el sistema con otros sistemas hospitalarios | Administrador | CU20 | It5 | v0.1.0 |
| **RF21** | Generar estadísticas globales y reportes de uso | Administrador | CU21 | It22 | v0.7.0 |

## Diagramas de casos de uso

### Cliente
<img width="1411" height="790" alt="image" src="https://github.com/user-attachments/assets/2260c5a2-01d0-4bfd-8226-353baf564872" />

### Servidor
<img width="962" height="780" alt="image" src="https://github.com/user-attachments/assets/fca6380b-be04-428a-b90d-884d800e22d7" />


