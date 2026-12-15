> **Manual de instalación y usuario · Actualización del 15/12/2026.** La release [v1.0.1](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.1) incorpora un **lanzador ejecutable** de la aplicación completa con los 22 casos de uso. Descarga `radiodiagnostico-1.0.1.jar` de la release y, con Java 21 y un escritorio gráfico, ejecuta `java -jar radiodiagnostico-1.0.1.jar`. Las cuentas de demostración y los recorridos de prueba están en el [README](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v1.0.1/README.md#ejecutar-la-aplicación-de-escritorio) y en la [matriz de aceptación](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v1.0.1/docs/pruebas/Transicion-1.0.1.md). Las demostraciones individuales del apartado 6 se conservan. Los recorridos no requieren sistemas hospitalarios reales ni deben utilizar datos personales reales.

## 1. Preparar una copia

Se necesita Git, JDK 21 con JAVA_HOME y PATH coherentes, Maven y acceso a los repositorios de dependencias, incluido dcm4che. Las instrucciones usan PowerShell en Windows. Las pruebas de CI usan Ubuntu y Temurin 21. Para Swing se requiere un escritorio gráfico. No se ha certificado una lista de sistemas operativos compatibles.

En una carpeta de trabajo donde no exista ya el directorio de destino:

```powershell
git --version
java -version
mvn -version
git clone https://github.com/Ana-NH/ISO26-ISO2-3C1.03.git radiodiagnostico-demo
Set-Location radiodiagnostico-demo
git tag --list "v*" --sort=-version:refname
git switch --detach v1.0.0
git rev-parse HEAD
git show HEAD:pom.xml
Select-String -Path cliente/pom.xml,servidor/pom.xml,contratos/pom.xml -Pattern '<version>'
```

La versión final publicada es [v1.0.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.0). La release incorpora los 22 casos de uso integrados.

| Módulo | Versión en v1.0.0 |
|---|---:|
| Proyecto padre | 1.0.0 |
| Contratos | 0.14.0 |
| Cliente | 1.22.0 |
| Servidor | 1.14.0 |

El primer número de versión dentro de cada POM hijo corresponde a la versión del proyecto padre. El historial de versiones puede consultarse en el [Plan de Gestión de la Configuración](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración).

## 2. Construcción y resultados

Ejecutar desde la raíz, donde están los tres módulos. Los objetivos se solapan. Para una comprobación completa basta la fila de verificación.

| Finalidad | Comando | Resultado esperado |
|---|---|---|
| Compilar | `mvn clean compile` | Clases de producción por módulo |
| Probar | `mvn test` | Resultados Surefire |
| Empaquetar | `mvn clean package` | JAR de módulos en target, sin acreditar un lanzador conjunto |
| Verificar | `mvn clean verify -B` | Pruebas, empaquetado y controles JaCoCo |
| Verificar sin pantalla | `mvn "-Djava.awt.headless=true" clean verify` | Pruebas automatizadas, sin inspección visual |
| Generar informes docentes | `mvn clean install site site:stage` | Instalación en el repositorio Maven local, sitio e informes preparados para inspección |

Las notas de las releases v0.7.0 y v1.0.0 publican estos resultados globales. Esta documentación no afirma que se haya repetido una ejecución independiente sobre cada tag.

| Módulo | Pruebas ejecutadas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| Cliente | 1952 | 0 | 0 | 0 |
| Servidor | 3055 | 0 | 0 | 0 |
| **Total** | **5007** | **0** | **0** | **0** |

La cobertura de líneas JaCoCo alcanza el 94,43 % en el cliente y el 97,37 % en el servidor. La duplicación global de código medida mediante PMD CPD es del 2,28 %.

Los resultados detallados se encuentran disponibles en la [release v0.7.0](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.7.0) y en los [Informes de pruebas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Informes-de-pruebas).

Tras ejecutar Maven, comprobar que aparece BUILD SUCCESS y consultar los siguientes directorios:

- `cliente/target/surefire-reports/`
- `servidor/target/surefire-reports/`
- `cliente/target/site/jacoco/index.html`
- `servidor/target/site/jacoco/index.html`

La generación y preparación del sitio Maven permite consultar los informes docentes. Se debe comprobar el directorio efectivo de staging en la salida de Maven.

## 3. Ejecutar demostraciones Swing

Los lanzadores están en fuentes de prueba. La [guía original de CU18](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-guia-verificacion-manual.md) usa las clases compiladas de los tres módulos. Para incluir también JUnit, utilizado por el [entorno de CU16](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/test/java/es/uclm/esi/iso2/integracion/cu16/EntornoInformesCu16.java), se propone este procedimiento con dependencias de prueba. Se han contrastado las clases, argumentos y POM. La secuencia completa de consola y ventanas no se ha ejecutado en esta revisión.

```powershell
mvn -B clean install
if ($LASTEXITCODE -ne 0) { throw "Revisar el módulo que falló antes de continuar" }
$archivoCp = Join-Path $PWD "servidor/target/demo-classpath.txt"
mvn -B -f servidor/pom.xml dependency:build-classpath "-DincludeScope=test" "-Dmdep.outputFile=$archivoCp"
if ($LASTEXITCODE -ne 0) { throw "No se han resuelto las dependencias de prueba" }
$deps = (Get-Content -Raw -LiteralPath $archivoCp).Trim()
$cp = @("servidor/target/test-classes","servidor/target/classes","cliente/target/classes","contratos/target/classes",$deps) -join [IO.Path]::PathSeparator
```

Ejecutar una línea cada vez en la misma consola. Cerrar las ventanas antes de iniciar la siguiente demostración.

```powershell
java "-Djava.awt.headless=false" -cp $cp es.uclm.esi.iso2.integracion.cu18.DemoGestionRolesPermisosCu18
java "-Djava.awt.headless=false" -cp $cp es.uclm.esi.iso2.integracion.cu03.DemoHistorialPruebasCu03
java "-Djava.awt.headless=false" -cp $cp es.uclm.esi.iso2.integracion.cu11.DemoEstadisticasMedicoCu11
java "-Djava.awt.headless=false" -cp $cp es.uclm.esi.iso2.integracion.cu17.DemoConfiguracionParametrosCu17
java "-Djava.awt.headless=false" -cp $cp es.uclm.esi.iso2.integracion.cu16.DemoInformesOperativosCu16 poblado
java "-Djava.awt.headless=false" -cp $cp es.uclm.esi.iso2.integracion.cu21.DemoEstadisticasGlobalesCu21 poblado
```

Cada proceso monta sus servicios y datos en memoria. Al reiniciarlo se restaura la semilla. Las opciones del menú dependen del perfil y de las funciones conectadas por el lanzador. No hay un único menú que demuestre todos los CU.

### Ejecución alternativa de la demostración CU21 mediante Maven

Desde la raíz del proyecto, ejecutar:

```powershell
mvn -pl servidor -am install "-DskipTests"
mvn -pl servidor exec:java "-Dexec.mainClass=es.uclm.esi.iso2.integracion.cu21.DemoEstadisticasGlobalesCu21" "-Dexec.classpathScope=test" "-Dexec.args=poblado"
```

La demostración permite comprobar tres escenarios mediante el argumento de ejecución:

| Argumento | Escenario |
|---|---|
| `poblado` | Estadísticas con datos completos. |
| `vacio` | Estadísticas sin datos registrados. |
| `vacio-parcial` | Estadísticas con datos parciales. |

Para cambiar de escenario, cerrar la ventana y ejecutar nuevamente el comando con el argumento correspondiente.

La demostración utiliza servicios del servidor y datos sintéticos almacenados en memoria. No requiere conexión con sistemas hospitalarios externos.

## 4. Recorridos por perfil

Usar solo las cuentas ficticias públicas indicadas para cada demo. Introducir el identificador y la clave y pulsar **Iniciar sesión**. Ante «No se ha podido iniciar sesión. Compruebe sus credenciales.», verificar que se ha abierto la demo correcta. No reutilizar claves personales.

### Paciente · citas y seguimiento

1. En [CU18](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/test/java/es/uclm/esi/iso2/integracion/cu18/DemoGestionRolesPermisosCu18.java) se abren tres ventanas. Elegir la tercera e iniciar sesión como `p02` con `cu18-demo`.
2. Abrir **Mis citas**. Comprobar que aparece C02 y pulsar **Actualizar**. La [vista de citas](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/cliente/src/main/java/es/uclm/esi/iso2/cliente/vista/VistaCitasPaciente.java) permite confirmar, solicitar cambio y cancelar. Revisar la selección y la confirmación antes de alterar datos.
3. Si una operación ya no está disponible, actualizar la lista. Si se retira un permiso, seguir la [regresión CU01](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/CU18-casos-prueba-regresion-cliente-CU01.md) sin asumir que una operación fallida se guardó.
4. Usar **Volver al área del paciente** o **Cerrar sesión**. Las notificaciones, historial, incidencias, encuestas y seguimiento se documentan en los CU02–05. [Ejemplo real de validación CU04](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/docs/pruebas/evidencias/CU04-cliente/PM04-validacion-incidencia.png).

### Médico · estadísticas

1. Abrir [CU11](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/test/java/es/uclm/esi/iso2/integracion/cu11/DemoEstadisticasMedicoCu11.java) y usar la cuenta ficticia `87654321B` y la clave `clave-cu11` que muestra la consola.
2. En **Consultar estadísticas**, dejar inicialmente las fechas vacías y pulsar **Consultar**. La semilla contiene solicitudes en diferentes estados. Acotar después por fechas AAAA-MM-DD. **Limpiar** restablece los filtros.
3. Si aparece «La fecha desde no puede ser posterior a la fecha hasta.», corregir el intervalo. Una sesión médica activa es necesaria. Volver al área del médico y cerrar sesión desde la navegación disponible.
4. Solicitudes, seguimiento, agendas, imágenes y realización corresponden a CU06–10. Para CU09, consultar la [captura del informe](evidencias/CU09/CU09-cliente-consulta-informe.webp) y el [visor DICOM](evidencias/CU09/CU09-cliente-visor-dicom.png). Son evidencias de CU09, no pantallas de la demo CU11.

### Administrativo · informes operativos

1. Ejecutar [CU16](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/servidor/src/test/java/es/uclm/esi/iso2/integracion/cu16/DemoInformesOperativosCu16.java) con el argumento `poblado`. Usar `11223344C` y `administrativo123` del entorno sintético.
2. Abrir **Generar informes operativos**, revisar los resultados y usar **Actualizar**. **Volver** regresa al área y **Cerrar sesión** termina el acceso.
3. Para comprobar otros estados, cerrar la demo y sustituir `poblado` por `vacio`, `vacio-parcial`, `fallo` o `denegado`. Diferenciar «No se han podido consultar los informes operativos» de «No tienes acceso a los informes operativos». Un fallo o una denegación no significan ocupación cero.
4. Los flujos de pacientes, citas, agendas y listas de espera corresponden a CU12–15 y requieren su propia composición.

### Administrador · roles y permisos

1. En una de las dos primeras ventanas CU18, acceder como `a01` con `cu18-demo` y abrir **Gestionar roles y permisos**.
2. Distinguir cuentas homónimas por identificador. Seleccionar usuario y rol, revisar permisos y usar **Cambiar rol**, **Conceder permiso** o **Retirar permiso** según el recorrido. Intentar cambiar el propio rol debe rechazarse. La cuenta `p04` está deshabilitada.
3. Para observar el efecto en citas, seguir los pasos MAN-08 y MAN-09 de la guía sin reiniciar entre ambos. Actualizar ante conflictos. Cerrar sesión y cerrar las tres ventanas para salir.
4. CU17, CU19 y CU20 cubren la configuración del sistema, la auditoría y las integraciones hospitalarias en sus respectivos entornos. CU21 permite consultar las estadísticas globales del sistema mediante su demostración específica.

### Administrador · estadísticas globales y reportes de uso

1. Ejecutar la demostración [DemoEstadisticasGlobalesCu21](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v0.7.0/servidor/src/test/java/es/uclm/esi/iso2/integracion/cu21/DemoEstadisticasGlobalesCu21.java) con el argumento `poblado`.
2. Iniciar sesión con las credenciales ficticias del administrador:
   - Identificador: `44332211D`.
   - Contraseña: `administrador123`.
3. Seleccionar **Estadísticas globales** en el menú del administrador.
4. Consultar el resumen de solicitudes, citas, pruebas realizadas, ocupación de agendas y cancelaciones.
5. Revisar las tablas de solicitudes agrupadas por prioridad y pruebas realizadas agrupadas por tipo.
6. Pulsar **Actualizar** para volver a consultar las estadísticas.
7. Utilizar **Volver** para regresar al área del administrador o **Cerrar sesión** para finalizar el acceso.

El acceso a esta funcionalidad está restringido al administrador mediante la sesión autenticada y los controles de autorización del servidor.

Para comprobar el comportamiento ante la ausencia total o parcial de información, repetir la demostración utilizando los argumentos `vacio` y `vacio-parcial`.

#### Evidencias de funcionamiento

**Estadísticas con datos completos**

![Estadísticas globales con datos completos](https://raw.githubusercontent.com/Ana-NH/ISO26-ISO2-3C1.03/v0.7.0/docs/pruebas/evidencias/CU21/CU21-estadisticas-pobladas.png)

**Estadísticas sin datos**

![Estadísticas globales sin datos](https://raw.githubusercontent.com/Ana-NH/ISO26-ISO2-3C1.03/v0.7.0/docs/pruebas/evidencias/CU21/CU21-estadisticas-vacias.png)

**Estadísticas con datos parciales**

![Estadísticas globales con datos parciales](https://raw.githubusercontent.com/Ana-NH/ISO26-ISO2-3C1.03/v0.7.0/docs/pruebas/evidencias/CU21/CU21-estadisticas-parciales.png)

Los casos de prueba, resultados y comprobaciones manuales se encuentran documentados en el [catálogo de pruebas del cliente CU21](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v0.7.0/docs/pruebas/CU21-casos-prueba-cliente.md).

## 5. Diagnóstico y resolución de problemas

| Problema | Posible causa | Solución |
|---|---|---|
| Maven no reconoce Java | JAVA_HOME o PATH incorrectos | Comprobar `java -version` y `mvn -version`. Utilizar JDK 21. |
| Error al resolver dependencias | Dependencias no disponibles localmente o problemas de conexión | Comprobar la conexión y repetir la construcción. |
| No se encuentra la clase principal | Fuentes de prueba sin compilar o revisión incorrecta | Comprobar la versión seleccionada y reconstruir el proyecto. |
| NoClassDefFoundError | Classpath incompleto | Regenerar el classpath con las dependencias de prueba. |
| La interfaz gráfica no se abre | Ausencia de entorno gráfico | Utilizar un escritorio compatible con Swing. |
| Error de autenticación | Credenciales incorrectas o demo diferente | Comprobar las cuentas ficticias de la demostración correspondiente. |
| No aparecen todas las funcionalidades | Composición específica de cada demostración | Ejecutar el lanzador correspondiente al caso de uso. |

Al comunicar una incidencia, conservar la salida de Maven, la versión utilizada y el identificador del commit.

## 6. Estado de la composición ejecutable final

A fecha de 14/12/2026, los 22 casos de uso disponen de implementación de servidor y cliente integrada y la release final v1.0.0 se encuentra publicada.

Sin embargo, la composición ejecutable definitiva del producto continúa pendiente, tal como se recoge en la [issue #106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106) y en el [README de la release](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v1.0.0/README.md).

| Elemento | Estado |
|---|---|
| Construcción del proyecto mediante Maven | Disponible |
| Implementación de los 22 casos de uso | Integrada |
| Pruebas automatizadas | 5007 superadas |
| Demostraciones gráficas Swing | Disponibles |
| Integración de servicios en una misma JVM | Disponible en los entornos de prueba |
| Lanzador único del producto completo | Disponible desde [v1.0.1](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v1.0.1): `java -jar radiodiagnostico-1.0.1.jar` |
| Composición común de servicios y repositorios | Integrada en el módulo `aplicacion` (`Entorno`), con datos compartidos por los 22 casos de uso |
| Comunicación entre procesos independientes | No acreditada |
| Arranque y cierre del programador CU07 en la composición final | Integrado en el lanzador; al cerrar la ventana termina la aplicación |
| Validación de la instalación y aceptación definitiva | Pruebas automatizadas del módulo `aplicacion` (EntornoTest, NavegacionTest y SimuladoresTest) y [matriz de aceptación manual](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/v1.0.1/docs/pruebas/Transicion-1.0.1.md) |

Las demostraciones permiten comprobar las funcionalidades desarrolladas utilizando servicios reales del servidor y dependencias externas simuladas. Los datos se almacenan en memoria y se restablecen al reiniciar cada demostración.

La [issue #106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106) se resolvió en la release **v1.0.1** mediante el [PR #202](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/pull/202): el nuevo módulo `aplicacion` compone en una misma JVM los servicios reales del servidor, los simuladores de los sistemas externos y el cliente Swing, y se distribuye como JAR ejecutable (decisión D-0015). Sigue sin acreditarse la comunicación entre procesos independientes, porque cliente y servidor se ejecutan en el mismo programa.

## 7. Conclusión

El presente manual permite reproducir la construcción, las verificaciones automatizadas y las demostraciones disponibles en la release v1.0.0.

La implementación funcional se encuentra integrada, mientras que la composición ejecutable definitiva y la aceptación del producto completo corresponden a las actividades pendientes de la fase de Transición.

El estado detallado del cumplimiento puede consultarse en [Entrega final y evaluación del cumplimiento](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Entrega-final-y-evaluación-del-cumplimiento).