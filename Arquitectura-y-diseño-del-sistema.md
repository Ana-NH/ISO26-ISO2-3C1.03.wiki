
## Alcance y decisiones arquitectónicas

El sistema organiza solicitudes, citas, pruebas, imágenes e informes de radiodiagnóstico del SESCAM. Una operación debe conservar la relación entre profesional, paciente y prueba. Por ello, la presentación recoge la intención del usuario, los servicios aplican reglas y permisos y los repositorios mantienen el estado.

Esta separación permite cambiar una vista sin trasladar reglas clínicas al cliente y sustituir un proveedor externo durante las pruebas.

A fecha de 14/12/2026, los 22 casos de uso disponen de implementación de cliente y servidor integrada en `develop`.

La referencia de código utilizada para esta actualización es el [commit 287148e](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/287148eafab5f2b6d8c8f259e0c017350652e6b9).

El proyecto utiliza Java 21, Maven y codificación UTF-8. El [POM raíz](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/pom.xml), con versión 1.1.0-SNAPSHOT, agrega tres módulos.

La frontera cliente-servidor es lógica. Las demostraciones integran objetos Java en una JVM, con persistencia en memoria. No se acredita todavía un transporte REST, sockets ni un despliegue distribuido completo.

| Elemento | Versión en develop | Producción | Pruebas |
|---|---|---|---|
| POM padre (`radiodiagnostico`) | 1.1.0-SNAPSHOT | Agrega los módulos Maven | Configuración y controles comunes del reactor |
| [Contratos](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/pom.xml) | 0.15.0-SNAPSHOT | Interfaces, DTO, enumerados y errores. Sin dependencia de los otros dos módulos | Verificación de compatibilidad mediante las pruebas de los módulos consumidores |
| [Cliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/cliente/pom.xml) | 1.23.0-SNAPSHOT | Swing MVC, contratos y dcm4che-imageio 5.34.3 | JUnit Jupiter y modo headless |
| [Servidor](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/pom.xml) | 1.15.0-SNAPSHOT | Contratos, servicios y dcm4che-core 5.34.3 | JUnit, cliente en ámbito test y fuentes src/mock/java mediante Build Helper |

El grafo de producción entre módulos es acíclico. El servidor incorpora el cliente para pruebas y el cliente de producción no importa el módulo servidor.

**Módulo `aplicacion` (desde [v1.0.1](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.1)).** Es un cuarto módulo de composición que depende de `contratos`, `servidor` y `cliente`. Ninguno de ellos depende de él, así que el grafo sigue siendo acíclico. Contiene:

| Clase | Responsabilidad |
|---|---|
| `Lanzador` | Punto de entrada (`main`) del JAR `radiodiagnostico-1.0.1.jar` |
| `Entorno` | Crea una sola vez los repositorios en memoria, los simuladores de sistemas externos y los servicios reales de los 22 casos de uso, compartiendo los datos entre ellos |
| `Datos` | Carga los datos sintéticos de demostración |
| `SesionEscritorio` | Vincula la sesión autenticada con los servicios del cliente |

El cliente recibe los servicios a través de la fábrica `AplicacionCliente.completa(...)` y solo conoce los contratos, así que se mantiene la separación cliente-servidor de D-0013. Cliente y servidor se ejecutan en la misma JVM, sin comunicación entre procesos (decisión D-0015).

Las versiones independientes obligan a revisar ambos consumidores cuando cambia una firma.

Véanse las decisiones [D-002, D-004 y D-0013](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/DECISIONS.md) y el [histórico de versiones del Plan de Gestión de la Configuración](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gesti%C3%B3n-de-la-Configuraci%C3%B3n).

### Actualización correspondiente al CU21 (14/12/2026)

La incorporación del CU21 amplía la arquitectura existente mediante un servicio de estadísticas globales, un adaptador protegido y una interfaz gráfica específica para el administrador.

| Módulo | Versión en v0.7.0 | Cambios |
|---|---|---|
| POM padre (`radiodiagnostico`) | 0.7.0 | Agrega los módulos de la release |
| Contratos | 0.13.0 | Contrato de estadísticas globales, DTO y permiso funcional |
| Cliente | 1.21.0 | Vista, controlador, autenticación y navegación del CU21 |
| Servidor | 1.13.0 | Servicio de estadísticas globales, adaptador y autorización |

La implementación del servidor y del cliente se encuentra integrada en `develop`.

El cliente del CU21 se ha incorporado mediante el [PR #180](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/180).

La verificación mediante Maven ha finalizado correctamente, manteniendo la separación entre cliente y servidor y la compatibilidad con los casos de uso anteriores.

Los modelos de análisis, diseño y secuencias del CU21 también se encuentran disponibles en el repositorio.

## Estructura y composición

Las flechas continuas representan uso o dependencia. Las discontinuas indican montaje de pruebas y demostraciones. El montaje proporciona implementaciones de los contratos al cliente.

```mermaid
flowchart TD
    A["Paciente, médico, administrativo y administrador"] --> V["Cliente Swing · Vistas"]
    V --> C["Controladores MVC y navegación"]
    C --> M["Modelo de presentación y sesión"]
    C --> K["Contratos · interfaces y DTO"]
    D["Servidor · adaptadores"] --> K
    D --> S["Servicios del servidor"]
    S --> E["Entidades de dominio"]
    S --> R["Repositorios"]
    R --> E
    S --> I["Interfaces de integración"]
    X["SSO y conectores hospitalarios simulados"] --> I
    P["Montaje de prueba en una JVM"] -.-> C
    P -.-> D
    P -.-> X
```

### Servidor

- **Dominio y persistencia.** El paquete modelo contiene, por ejemplo, SolicitudPrueba. [RepositorioSolicitudes](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/persistencia/RepositorioSolicitudes.java) separa las lecturas y escrituras de su [implementación en memoria](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/persistencia/RepositorioSolicitudesEnMemoria.java). El estado de una demostración no se comparte entre procesos.

- **Servicios e integración.** [AutenticacionSSOService](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/servicio/AutenticacionSSOService.java) recibe un [ProveedorSSO](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/integracion/ProveedorSSO.java). [ServicioInformesImagenes](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/servicio/ServicioInformesImagenes.java) trabaja con pruebas realizadas y verifica el acceso mediante la [política de CU09](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/servicio/PoliticaAccesoInformesImagenes.java). La vista no decide qué estudio pertenece a cada médico.

- **Adaptadores.** [CitasPacienteAdaptador](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/controlador/CitasPacienteAdaptador.java) y [GestionEstadisticasMedicoAdaptador](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/controlador/GestionEstadisticasMedicoAdaptador.java) exponen operaciones a través de contratos. En CU11 hay pruebas para sesión inválida, rol indebido, filtros invertidos y restricciones por médico.

- **Identidad y autorización.** [ServicioSesiones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/servicio/ServicioSesiones.java) controla vigencia y revocación en memoria. [RutaProtegida](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/servicio/RutaProtegida.java) relaciona operaciones con roles y permisos en diferentes casos de uso. Otras rutas tienen controles específicos. Queda por acreditar la autorización uniforme y la auditoría transversal de todas las operaciones clínicas.

- **Estadísticas globales (CU21).** [ServicioEstadisticasGlobales](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/servicio/ServicioEstadisticasGlobales.java) calcula los indicadores globales de solicitudes, citas, pruebas realizadas y ocupación de agendas mediante la lectura coordinada de los repositorios existentes. [GestionEstadisticasGlobalesAdaptador](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/controlador/GestionEstadisticasGlobalesAdaptador.java) expone la operación mediante el contrato compartido. El acceso está protegido mediante la sesión del administrador y el permiso funcional `CU21_GENERAR_ESTADISTICAS_GLOBALES`. Los resultados contienen información agregada sin exponer identificadores de pacientes.

### Cliente y contratos

CU00 fue la primera aplicación prevista de D-0013.

[AplicacionCliente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/cliente/src/main/java/es/uclm/esi/iso2/cliente/configuracion/AplicacionCliente.java) conecta dependencias, [ControladorAutenticacion](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/cliente/src/main/java/es/uclm/esi/iso2/cliente/controlador/ControladorAutenticacion.java) procesa el acceso y [NavegadorAplicacion](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/cliente/src/main/java/es/uclm/esi/iso2/cliente/navegacion/NavegadorAplicacion.java) organiza el cambio de pantalla.

[SesionUsuario](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/cliente/src/main/java/es/uclm/esi/iso2/cliente/modelo/SesionUsuario.java) representa el estado de presentación. El servidor conserva la autoridad sobre el acceso.

| Ejemplo | Frontera pública | Comprobación |
|---|---|---|
| CU00 | AutenticacionSSO.autenticar devuelve Rol. [GestionSesiones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionSesiones.java) separa apertura y cierre | D-0014 documenta la propuesta de gestión de sesiones, aunque exista implementación |
| CU01 | CitasPaciente.consultarCitas devuelve una lista de CitaPacienteDto. confirmarCita, solicitarCambioCita y cancelarCita identifican la cita | [Vista](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/cliente/src/main/java/es/uclm/esi/iso2/cliente/vista/VistaCitasPaciente.java) y [controlador](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/cliente/src/main/java/es/uclm/esi/iso2/cliente/controlador/ControladorCitasPaciente.java) mantienen la interacción fuera de la persistencia |
| CU09 | ContenidoImagenDicomDto transporta el contenido y ErrorInformesImagenes identifica errores del contrato | Se comprueban datos incompatibles, autorización y lectura del contenido DICOM |
| CU11 | GestionEstadisticasMedico.consultarEstadisticasMedico consume filtros y devuelve EstadisticasSolicitudesMedicoDto | El [controlador](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/cliente/src/main/java/es/uclm/esi/iso2/cliente/controlador/ControladorEstadisticasMedico.java) usa SwingWorker para la consulta y gestiona ausencia de sesión y fallo de servicio |
| CU21 | [GestionEstadisticasGlobales](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionEstadisticasGlobales.java). La operación generarEstadisticas devuelve EstadisticasGlobalesDto | VistaEstadisticasGlobales presenta los indicadores y ControladorEstadisticasGlobales realiza las consultas mediante SwingWorker, gestiona los estados de la interfaz y descarta respuestas de sesiones no vigentes. La autorización efectiva se realiza en el servidor |

En CU21, `AplicacionCliente` incorpora una composición específica mediante `conEstadisticasGlobales`. `ControladorAutenticacion` vincula la fachada a la sesión autenticada del administrador y `NavegadorAplicacion` registra la pantalla y controla su disponibilidad.

La interfaz permite actualizar las estadísticas, volver al menú y cerrar sesión, sin acceder directamente a los repositorios del servidor.

Los DTO evitan transferir directamente el estado interno del dominio. Al evolucionarlos se debe comparar firmas, tipos, errores y semántica con los consumidores, recompilar los tres módulos y ejecutar regresión de las versiones afectadas.

## Principios SOLID observados

| Principio | Aplicación | Ejemplo | Evidencia | Límite |
|---|---|---|---|---|
| Responsabilidad única (SRP) | Separar interfaz, orquestación y cálculo | CU11 | [Vista](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/cliente/src/main/java/es/uclm/esi/iso2/cliente/vista/VistaEstadisticasMedico.java) y [servicio](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/servicio/ServicioEstadisticasMedico.java) | La clase de composición reúne numerosos casos de uso |
| Abierto/cerrado (OCP) | Cambiar el proveedor que recibe el servicio | SSO de CU00 | Constructor de AutenticacionSSOService | Un protocolo con otros resultados podría exigir cambios de contrato |
| Sustitución de Liskov (LSP) | Distintos objetos se consumen como CitasPaciente | Adaptador y [variante protegida](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/servicio/CitasPacienteProtegida.java) | [Regresión CU18–CU01](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU18-casos-prueba-regresion-cliente-CU01.md) | La firma común no prueba equivalencia ante todas las denegaciones |
| Segregación de interfaces (ISP) | Separar autenticación de gestión de sesiones | CU00 y CU01 | D-0014 y GestionSesiones | Coexisten diferentes formas de acceso |
| Inversión de dependencias (DIP) | El servicio depende de una abstracción inyectada | ProveedorSSO | [Servicio CU00](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/servidor/src/main/java/es/uclm/esi/iso2/servicio/AutenticacionSSOService.java) | Hay que verificar el montaje de producción |

CU21 constituye otro ejemplo de aplicación de estos principios. La responsabilidad del cálculo se concentra en ServicioEstadisticasGlobales, mientras que VistaEstadisticasGlobales se encarga de la presentación y ControladorEstadisticasGlobales coordina la interacción.

La dependencia del cliente respecto a la interfaz GestionEstadisticasGlobales permite sustituir la implementación durante las pruebas sin modificar la lógica de presentación.

## Interoperabilidad y evolución

En [CU20](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU20-casos-prueba.md) se prueban configuraciones SSO, HCE, admisión y RIS/PACS y respuestas de conectores simulados.

OIDC/SAML, FHIR, HL7 y DICOM aparecen como opciones de interoperabilidad. No se acredita un intercambio completo con sistemas hospitalarios reales.

En CU09 sí existe un [decodificador DICOM](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/cliente/src/main/java/es/uclm/esi/iso2/cliente/modelo/DecodificadorImagenDicom.java) para Secondary Capture, Explicit VR Little Endian, MONOCHROME2, 8 bits sin signo, un fotograma y dimensiones de 1 a 2048 por eje.

El [visor Swing](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/cliente/src/main/java/es/uclm/esi/iso2/cliente/vista/VisorImagenDicom.java) no acredita lectura universal ni archivo PACS.

### Evolución de la arquitectura

1. El [estado previo](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/7f03df2) tenía POM raíz, servidor y cliente. Parte de la lógica estaba en dobles, por lo que las pruebas podían validar la simulación sin ejercer el servicio previsto.

2. El [acta 08](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Actas-de-reuniones) del 30/11 y D-0012 separan servicios, persistencia y dependencias externas. Ejemplo en [CU00](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/d55eee2) y [PR #62](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/62). La [regresión](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Gesti%C3%B3n-del-mantenimiento) acompaña la refactorización.

3. D-0013 establece contratos compartidos y MVC. El [PR #75](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/75) integra el cliente de referencia.

4. Las iteraciones posteriores amplían progresivamente los servicios, contratos, interfaces gráficas, mecanismos de autorización y pruebas de integración.

5. La incorporación de CU18 introduce la gestión de roles y permisos, reforzando la separación entre la presentación y las decisiones de autorización del servidor.

6. La integración de CU16, CU11 y CU21 completa la implementación de cliente y servidor de los 22 casos de uso previstos.

7. El [PR #185](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/185) incorpora los modelos PlantUML de CU06.

8. El [PR #186](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/186) amplía las evidencias documentales y de pruebas de CU03, CU11 y CU17 y actualiza los controles automáticos de calidad.

9. El [PR #187](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/187) actualiza el README general del proyecto para la entrega final.

El [README](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/README.md) registra la composición disponible y la [issue #106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106) aparece cerrada administrativamente como completada el 14/12/2026. No obstante, conserva seis tareas sin marcar y no acredita por sí sola un lanzador único ni la comunicación entre procesos.

Antes de un uso real también habría que verificar persistencia duradera, cifrado, interoperabilidad y seguridad clínica.

## Catálogo de modelos por caso de uso

Los [diagramas generales de requisitos](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso) identifican los actores y casos de uso del sistema.

Los modelos UML se encuentran disponibles en el directorio [docs/diagramas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas).

También se conserva el proyecto de Visual Paradigm [diagramaServidpr.vpp](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/diagramaServidpr.vpp), cuyo contenido individual por caso de uso no se ha certificado en esta revisión.

Los modelos PlantUML permiten documentar las perspectivas del cliente y del servidor mediante diagramas de clases, análisis BCE y secuencias.

En la siguiente tabla:

- S corresponde al servidor.
- C corresponde al cliente.
- Análisis identifica los archivos individuales que contienen modelos de análisis.
- Diseño identifica los archivos de diseño disponibles.
- Los diagramas de secuencia pueden estar incluidos dentro de los archivos de análisis o diseño, o almacenados en archivos independientes.
- El símbolo — indica que no se ha localizado un archivo individual de análisis en el árbol revisado. No implica necesariamente la inexistencia del modelo.
- Cada contrato enlaza la interfaz principal del caso de uso.

| CU | Análisis S | Diseño S | Análisis C | Diseño C | Contrato | Ubicación y complementos | Estado |
|---|---|---|---|---|---|---|---|
| CU00 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU00-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU00-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU00-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU00-diseno-cliente.puml) | [AutenticacionSSO](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/AutenticacionSSO.java) | [MD S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU00-diseno-servidor.md) · [MD C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU00-diseno-cliente.md) | 14 diagramas. Análisis y diseño documentados |
| CU01 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU01-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU01-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU01-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU01-diseno-cliente.puml) | [CitasPaciente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/CitasPaciente.java) | [MD S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU01-diseno-servidor.md) · [MD C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU01-diseno-cliente.md) | 21 diagramas. Análisis y diseño documentados |
| CU02 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU02-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU02-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU02-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU02-diseno-cliente.puml) | [NotificacionesPaciente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/NotificacionesPaciente.java) | [Mockup C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU02-mockup-cliente.puml) · [Informe](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas#73-cu02--recibir-notificaciones-y-recordatorios) · Secuencias incluidas en análisis y diseño | 15 diagramas. Análisis, diseño, secuencias y mockup integrados |
| CU03 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-diseno-cliente.puml) | [HistorialPruebasPaciente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/HistorialPruebasPaciente.java) | [Secuencias S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-secuencias-servidor.puml) · [Secuencias C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU03-secuencias-cliente.puml) | Ampliación documental retrospectiva. No sustituye los modelos originales |
| CU04 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU04-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU04-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU04-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU04-diseno-cliente.puml) | [IncidenciasEncuestasPaciente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/IncidenciasEncuestasPaciente.java) | [Secuencias S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU04-secuencias-servidor.puml) · [Secuencias C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU04-secuencias-cliente.puml) | Análisis, diseño y secuencias integrados |
| CU05 | — | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU05-diseno-servidor.puml) | — | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU05-diseno-cliente.puml) | [ConsultaSeguimientoPaciente](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/ConsultaSeguimientoPaciente.java) | [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas) | Diseños S/C integrados. Análisis individual pendiente de comprobar |
| CU06 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU06-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU06-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU06-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU06-diseno-cliente.puml) | [SolicitudPruebaDiagnostica](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/SolicitudPruebaDiagnostica.java) | [Secuencias S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU06-secuencias-servidor.puml) · [Secuencias C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU06-secuencias-cliente.puml) · [PR #185](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/185) | 16 diagramas según el registro documental. Análisis, diseño y secuencias integrados |
| CU07 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU07-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU07-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU07-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU07-diseno-cliente.puml) | [GestionSeguimientoPeriodico](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionSeguimientoPeriodico.java) | [Informe](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas) · Secuencias incluidas en análisis y diseño | 13 diagramas. Análisis, diseño y secuencias documentados |
| CU08 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU08-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU08-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU08-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU08-diseno-cliente.puml) | [ConsultaSolicitudesAgendas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/ConsultaSolicitudesAgendas.java) | [Secuencias S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU08-secuencias-servidor.puml) · [Secuencias C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU08-secuencias-cliente.puml) | Análisis, diseño y secuencias integrados |
| CU09 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU09-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU09-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU09-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU09-diseno-cliente.puml) | [GestionInformesImagenes](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionInformesImagenes.java) | [MD S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU09-diseno-servidor.md) · [MD C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU09-diseno-cliente.md) | 26 diagramas. Análisis y diseño documentados |
| CU10 | — | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU10-diseno-servidor.puml) | — | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU10-diseno-cliente.puml) | [GestionRealizacionPruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionRealizacionPruebas.java) | [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas) | Diseños S/C integrados. Análisis individual pendiente de comprobar |
| CU11 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU11-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU11-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU11-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU11-diseno-cliente.puml) | [GestionEstadisticasMedico](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionEstadisticasMedico.java) | [Secuencias S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU11-secuencias-servidor.puml) · [Secuencias C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU11-secuencias-cliente.puml) · [MD S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU11-diseno-servidor.md) · [MD C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU11-diseno-cliente.md) | Ampliación documental retrospectiva. No sustituye los modelos originales |
| CU12 | — | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU12-diseno-servidor.puml) | — | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU12-diseno-cliente.puml) | [GestionPacientes](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionPacientes.java) | [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas) | Diseños S/C integrados. Análisis individual pendiente de comprobar |
| CU13 | — | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU13-diseno-servidor.puml) | — | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU13-diseno-cliente.puml) | [GestionCitasAdministrativas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionCitasAdministrativas.java) | [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas) | Diseños S/C integrados. Análisis individual pendiente de comprobar |
| CU14 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU14-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU14-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU14-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU14-diseno-cliente.puml) | [GestionAgendas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionAgendas.java) | [Secuencias S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU14-secuencias-servidor.puml) · [Secuencias C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU14-secuencias-cliente.puml) | Análisis, diseño y secuencias integrados |
| CU15 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU15-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU15-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU15-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU15-diseno-cliente.puml) | [GestionListasEspera](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionListasEspera.java) | [Mockup C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU15-mockup-cliente.puml) · [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas) · Secuencias incluidas en análisis y diseño | 18 diagramas. Análisis, diseño, secuencias y mockup integrados |
| CU16 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU16-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU16-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU16-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU16-diseno-cliente.puml) | [GestionInformesOperativos](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionInformesOperativos.java) | [Secuencias S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU16-secuencias-servidor.puml) · [Secuencias C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU16-secuencias-cliente.puml) | Análisis, diseño y secuencias integrados |
| CU17 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU17-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU17-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU17-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU17-diseno-cliente.puml) | [GestionParametrosSistema](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionParametrosSistema.java) | [Secuencias S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU17-secuencias-servidor.puml) · [Secuencias C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU17-secuencias-cliente.puml) | Ampliación documental retrospectiva. No sustituye los modelos originales |
| CU18 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU18-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU18-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU18-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU18-diseno-cliente.puml) | [GestionRolesPermisos](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionRolesPermisos.java) | [MD S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU18-diseno-servidor.md) · [MD C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU18-diseno-cliente.md) | 28 diagramas. Análisis y diseño documentados |
| CU19 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU19-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU19-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU19-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU19-diseno-cliente.puml) | [GestionAuditoria](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionAuditoria.java) | [Informe](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas) · [MD S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU19-diseno-servidor.md) · [MD C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU19-diseno-cliente.md) | 18 diagramas. Análisis, diseño y secuencias documentados |
| CU20 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU20-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU20-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU20-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU20-diseno-cliente.puml) | [GestionIntegraciones](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionIntegraciones.java) | [Secuencias S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU20-secuencias-servidor.puml) · [Secuencias C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU20-secuencias-cliente.puml) | Análisis, diseño y secuencias integrados |
| CU21 | [Análisis S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU21-analisis-servidor.puml) | [Diseño S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU21-diseno-servidor.puml) | [Análisis C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU21-analisis-cliente.puml) | [Diseño C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU21-diseno-cliente.puml) | [GestionEstadisticasGlobales](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/contratos/src/main/java/es/uclm/esi/iso2/contratos/GestionEstadisticasGlobales.java) | [Secuencias S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU21-secuencias-servidor.puml) · [Secuencias C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/diagramas/CU21-secuencias-cliente.puml) · [Pruebas S](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU21-casos-prueba.md) · [Pruebas C](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/docs/pruebas/CU21-casos-prueba-cliente.md) | Implementación, análisis, diseño y secuencias integrados |

## Estado de la documentación UML

A fecha de 15/12/2026, tras comprobar `develop`, el árbol `develop/docs/diagramas/` contiene los seis archivos individuales de análisis BCE de CU03, CU11 y CU17. Son ampliaciones documentales retrospectivas: no sustituyen los modelos originales de diseño/secuencia ni modifican las releases de implementación ni los otros 19 casos de uso.

Un archivo PlantUML puede contener varios bloques UML, por lo que el número de archivos no equivale al número total de diagramas.

| Indicador | Estado |
|---|---|
| Casos de uso previstos | 22 |
| Casos de uso con implementación de servidor integrada | 22/22 |
| Casos de uso con implementación de cliente integrada | 22/22 |
| Casos de uso con archivo individual de diseño del servidor | 22/22 |
| Casos de uso con archivo individual de diseño del cliente | 22/22 |
| Casos de uso con archivo individual de análisis del servidor | 22/22 |
| Casos de uso con archivo individual de análisis del cliente | 22/22 |
| Archivos PlantUML disponibles | 112 |
| Proyecto Visual Paradigm | Disponible en el repositorio |
| Integración continua | Correcta |
| Revisión integral de todos los modelos y mockups | En proceso de consolidación |

La documentación UML de CU00, CU01, CU09 y CU18 recoge un total de 89 diagramas según los registros de elaboración y revisión de dichos casos de uso.

Los casos CU04, CU06, CU08, CU14, CU16, CU20 y CU21 disponen de archivos individuales de análisis, diseño y secuencias para cliente y servidor.
Los casos CU02 y CU15 disponen de documentación de análisis BCE, diseño, secuencias de análisis y diseño y mockups del cliente, integrada en `develop` el 14/12/2026.

La ampliación documental incorpora 4 diagramas de clases de análisis BCE, 12 secuencias de análisis, 1 secuencia de diseño y 2 mockups. En total, CU02 dispone de 15 diagramas y CU15 de 18 diagramas.

Los 33 diagramas han sido validados sintácticamente mediante PlantUML 1.2024.3 y renderizados correctamente en SVG y PNG. La ampliación documental se ha realizado retrospectivamente con asistencia de IA y revisión independiente, sin modificar la implementación ni las pruebas existentes.

Los casos CU03, CU11 y CU17 disponen de modelos de diseño y secuencias integrados, ampliados mediante el [PR #186](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/186).

Los modelos representan la estructura de clases, las responsabilidades de los componentes, las interacciones entre cliente y servidor y los principales escenarios de ejecución.

Parte de la documentación de análisis y diseño se ha ampliado retrospectivamente durante las actividades de preparación de la entrega final, tomando como referencia los requisitos, contratos, modelos existentes, implementación y pruebas.

Estas ampliaciones permiten mejorar la trazabilidad y la coherencia documental, sin atribuirles una fecha de elaboración anterior a la implementación cuando no existe evidencia de ello.

## Trazabilidad entre requisitos, análisis, diseño e implementación

La documentación del sistema se organiza siguiendo las disciplinas del Proceso Unificado de Desarrollo.

| Disciplina | Elementos documentales | Evidencia |
|---|---|---|
| Requisitos | Requisitos funcionales, actores, casos de uso, precondiciones y flujos | [Requisitos y casos de uso](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso) |
| Análisis | Clases frontera, control y entidad (BCE) y secuencias de análisis | [Modelos UML](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas) |
| Diseño | Diagramas de clases, interfaces, DTO, secuencias de diseño y mockups disponibles | [Modelos UML](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas) |
| Implementación | Código Java organizado en módulos, capas y paquetes | [Repositorio develop](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop) |
| Pruebas | Catálogos de casos de prueba, pruebas JUnit, regresión e integración | [Catálogos](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/pruebas) · [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas) |
| Configuración | Issues, ramas, commits, Pull Requests, versiones y releases | [Plan de Gestión de la Configuración](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gesti%C3%B3n-de-la-Configuraci%C3%B3n) |
| Evaluación | Cumplimiento de requisitos, evidencias y limitaciones | [Entrega final y evaluación del cumplimiento](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Entrega-final-y-evaluaci%C3%B3n-del-cumplimiento) |

La trazabilidad permite relacionar los requisitos funcionales con sus correspondientes casos de uso, modelos, contratos, implementación y pruebas.

La presencia de archivos de diseño para los 22 casos de uso no sustituye la comprobación individual de todos los diagramas de análisis, secuencias y mockups exigidos.

## Verificación arquitectónica y controles de calidad

La arquitectura se verifica mediante la compilación conjunta de los módulos, las pruebas unitarias, las pruebas de integración y los controles automáticos incorporados al proyecto Maven.

El comando principal de verificación es:

```bash
mvn -B clean verify
```

Para la ejecución local de pruebas en modo headless puede utilizarse:

```bash
mvn -Djava.awt.headless=true clean verify
```

Los controles automáticos incluyen:

- Compilación de los módulos Maven.
- Ejecución de pruebas JUnit mediante Maven Surefire.
- Generación de informes de cobertura mediante JaCoCo.
- Comprobación de los umbrales de cobertura configurados.
- Configuración de PMD CPD para el análisis de duplicación.
- Ejecución de pruebas de regresión e integración entre cliente y servidor.
- Integración continua mediante GitHub Actions.

### Actualización de los umbrales de cobertura

El [PR #186](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/186) actualiza los umbrales de JaCoCo establecidos en el POM raíz.

| Control | Umbral anterior | Umbral actual |
|---|---:|---:|
| Cobertura mínima de líneas | 75 % | 80 % |
| Cobertura mínima de ramas | 65 % | 80 % |

Los nuevos valores se encuentran configurados en el [POM raíz](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/pom.xml).

Los informes históricos mantienen los valores y criterios vigentes en el momento de cada ejecución, sin modificar retrospectivamente las mediciones realizadas.

La configuración de PMD CPD incorpora un mínimo de 100 tokens para la detección de duplicaciones. Los resultados concretos y su interpretación se documentan en los informes de calidad correspondientes.

### Última evidencia de integración continua

| Elemento | Evidencia |
|---|---|
| Fecha de referencia | 14/12/2026 |
| Rama | develop |
| Commit | [287148e](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/commit/287148eafab5f2b6d8c8f259e0c017350652e6b9) |
| Ejecución | [GitHub Actions #49318310385](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49318310385) |
| Resultado | SUCCESS |
| Estado de implementación | 22/22 casos de uso integrados en cliente y servidor |

El resultado satisfactorio de integración continua acredita la superación de las comprobaciones ejecutadas por el workflow en dicho commit.

Los valores detallados de cobertura, el número total de pruebas y los resultados de duplicación deben obtenerse de sus informes correspondientes, evitando mezclar mediciones de diferentes commits.

## Versionado y evolución de los módulos

La arquitectura se ha desarrollado de manera incremental mediante iteraciones y releases.

| Iteración | Casos de uso | Release | Contratos | Servidor | Cliente | Estado |
|---|---|---|---|---|---|---|
| It1 | CU00, CU12, CU17, CU06, CU20, CU14 | [v0.1.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.1.0) | 0.1.0 | 1.0.0 | 1.6.0 | Publicada |
| It2 | CU13, CU01 | [v0.2.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.2.0) | 0.2.0 | 1.2.0 | 1.8.0 | Publicada |
| It3 | CU15, CU07 | [v0.3.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.3.0) | 0.4.0 | 1.4.0 | 1.10.0 | Publicada |
| It4 | CU10, CU09, CU08, CU03 | [v0.4.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.4.0) | 0.6.0 | 1.6.0 | 1.12.0 | Publicada |
| It5 | CU02, CU05, CU04 | [v0.5.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.5.0) | 0.8.0 | 1.8.0 | 1.16.0 | Publicada |
| It6 | CU18, CU19 | [v0.6.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.6.0) | 0.10.0 | 1.10.0 | 1.18.0 | Publicada |
| It7 | CU16, CU11, CU21 | [v0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0) | 0.13.0 | 1.13.0 | 1.21.0 | Publicada el 14/12/2026 |
| It8 | Transición y entrega final | [v1.0.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.0) | 0.14.0 | 1.14.0 | 1.22.0 | Publicada el 14/12/2026 |

La información de las releases corresponde a las versiones definitivas sin `-SNAPSHOT`; en `develop`, tras el retorno de las releases, se mantiene el estado `SNAPSHOT`.

El histórico completo puede consultarse en [Releases](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases) y en la página de [Planificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificaci%C3%B3n).

## Alcance y limitaciones de la arquitectura

El sistema constituye un producto académico que implementa los 22 casos de uso previstos mediante una arquitectura modular, contratos compartidos y separación entre presentación, servicios y persistencia.

Las principales limitaciones identificadas son:

- Persistencia principalmente en memoria.
- Integraciones hospitalarias externas simuladas.
- Frontera cliente-servidor lógica, sin acreditación de un despliegue distribuido completo.
- Composición ejecutable definitiva y ciclo de vida de tareas pendientes de cierre mediante la issue #106.
- Soporte DICOM limitado al subconjunto documentado en CU09.
- Necesidad de verificar de forma transversal todos los controles de autorización, auditoría y seguridad clínica.
- Consolidación final de los modelos UML y sus correspondientes mockups.

Estas limitaciones se documentan expresamente para diferenciar el alcance académico implementado de los requisitos que serían necesarios para un sistema hospitalario real en producción.

## Conclusiones

La arquitectura del proyecto ha evolucionado desde una estructura inicial de cliente y servidor hasta una organización modular basada en contratos compartidos, servicios de dominio, repositorios, adaptadores y una interfaz gráfica Swing MVC.

La integración de los 22 casos de uso permite disponer de una base funcional común, respaldada por pruebas automatizadas, controles de calidad e integración continua.

La documentación UML se ha ampliado progresivamente para representar las responsabilidades de los componentes, las relaciones entre clases y los escenarios de interacción del sistema.

Las actividades finales se centran en consolidar la documentación, comprobar la coherencia entre modelos e implementación, completar la transición y publicar las versiones pendientes.

## Documentación relacionada

- [README del proyecto](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/README.md)
- [Requisitos y casos de uso](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Requisitos-y-casos-de-uso)
- [Planificación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Planificaci%C3%B3n)
- [Decisiones arquitectónicas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/develop/DECISIONS.md)
- [Directorio de diagramas UML](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/diagramas)
- [Catálogos de casos de prueba](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/tree/develop/docs/pruebas)
- [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas)
- [Plan de Gestión de la Configuración](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gesti%C3%B3n-de-la-Configuraci%C3%B3n)
- [Gestión del mantenimiento](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Gesti%C3%B3n-del-mantenimiento)
- [Entrega final y evaluación del cumplimiento](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Entrega-final-y-evaluaci%C3%B3n-del-cumplimiento)
- [Histórico de releases](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases)
- [Integración continua](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions)

---

**Última actualización:** 14 de diciembre de 2026.

**Referencia de código:** `287148eafab5f2b6d8c8f259e0c017350652e6b9`.

**Estado:** 22 casos de uso integrados en cliente y servidor, integración continua satisfactoria y actividades finales de consolidación documental y transición en curso.
