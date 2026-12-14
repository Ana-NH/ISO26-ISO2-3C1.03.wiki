> **Manual provisional · 14/12/2026.** Permite construir el proyecto y explorar demostraciones con datos sintéticos. El [README](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/blob/a4301d450dbaf66deb1c3ad7ae290849b9aa325b/README.md) y [#106](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/issues/106) mantienen pendiente el arranque del producto completo. Estos recorridos no requieren sistemas del hospital ni deben utilizar datos reales.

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
git switch --detach v0.6.0
git rev-parse HEAD
git show HEAD:pom.xml
Select-String -Path cliente/pom.xml,servidor/pom.xml,contratos/pom.xml -Pattern '<version>'
```

La última [release publicada](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/releases/tag/v0.6.0) corresponde a `f363534`. Debe leerse padre 0.6.0, cliente 1.18.0, servidor 1.10.0 y contratos 0.10.0. El primer número de versión dentro de cada hijo corresponde al padre. El historial está en [Configuración § 6](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Plan-de-Gestión-de-la-Configuración#6-versiones-y-líneas-base).

**Elección para las demostraciones.** CU18 está incluido en v0.6.0. CU11 y CU16 requieren el siguiente corte de desarrollo. Para reproducir los tres recorridos, cambiar a esta revisión antes de compilar. No es una release.

```powershell
git switch --detach a4301d450dbaf66deb1c3ad7ae290849b9aa325b
git status -sb
```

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

En [CI del 14/12](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/actions/runs/49248602097/job/151512697896) se acreditó `mvn -B verify`. La secuencia de generación y preparación del sitio queda como procedimiento previsto. Revisar BUILD SUCCESS, `cliente/target/surefire-reports`, `servidor/target/surefire-reports` y `target/site/jacoco/index.html` de cada módulo evaluado. El POM declara un destino local para Site. Comprobar el directorio efectivo de staging en la salida de Maven antes de entregar.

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
java "-Djava.awt.headless=false" -cp $cp es.uclm.esi.iso2.integracion.cu11.DemoEstadisticasMedicoCu11
java "-Djava.awt.headless=false" -cp $cp es.uclm.esi.iso2.integracion.cu16.DemoInformesOperativosCu16 poblado
```

Cada proceso monta sus servicios y datos en memoria. Al reiniciarlo se restaura la semilla. Las opciones del menú dependen del perfil y de las funciones conectadas por el lanzador. No hay un único menú que demuestre todos los CU.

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
4. CU17, CU19 y CU20 cubren configuración, auditoría e integraciones en sus entornos respectivos. CU21 queda pendiente de incorporación al producto.

## 5. Diagnóstico y cierre provisional

Si falta la clase principal, comprobar la revisión y `servidor/target/test-classes`. Ante NoClassDefFoundError, reconstruir el classpath tras cambiar de versión. Si no hay pantalla disponible, ejecutar solo la verificación sin interfaz. Conservar la salida de Maven y el SHA al notificar incidencias.

Al resolver #106, sustituir el montaje de pruebas como vía principal por las instrucciones verificadas de instalación del paquete definitivo, configuración, arranque, parada y conservación de datos. Repetir los recorridos por perfil y enlazar su evidencia en la [evaluación provisional](https://github.com/Ana-NH/ISO26-ISO2-3C1.03/wiki/Entrega-final-y-evaluación-del-cumplimiento).
