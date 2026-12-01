# Contribuciones individuales y uso de IA

## Integrantes y alias en GitHub

| Nombre completo | Usuario / Alias en GitHub | Rol principal en el proyecto |
|---|---|---|
| Chim Canche Omar Sebastián | `KERMITH79` / `Omar Chim Canche` | Núcleo del dominio, punto de entrada `Main`, CI y documentación base |
| Chi Polanco Iván Alejandro | `ivn-chipo` / `Ivan Chi` | Persistencia binaria con integridad SHA-256 y análisis inicial |
| Caamal Tencle Mateo Alejandro | `MateoAlejandroCaamalTencle` | Interfaz gráfica Swing, integración de persistencia y validación de cierre |
| Tello Mancilla Braulio | `BraulioTelloMancilla` | Pruebas de transición/rechazos, rendimiento (200 turnos) y evidencias CV |

---

## Tabla de contribuciones técnicas

| Módulo / Issue | Descripción del trabajo realizado y participación por integrante |
|---|---|
| **Análisis inicial y entorno CI** (PR #1, #6) | **Iván (`ivn-chipo`):** Redactó la especificación inicial de requisitos funcionales, no funcionales y reglas de negocio en `Analisis/` (`RF.md`, `RFN.md`, `ReglasDeNegocio.md`).<br>**Omar (`KERMITH79`):** Configuró el pipeline de integración continua en `.github/workflows/ci.yml` y depuró los archivos plantilla del repositorio. |
| **Modelos base y cola FIFO** (Issues #2, #3) | **Omar (`KERMITH79`):** Implementó la primera versión de las entidades `EstadoTurno`, `Turno` y `Ventanilla`, junto con la base de `SistemaGestionTurnos` para registrar turnos con secuencia incremental y consultar la fila en orden FIFO.<br>**Mateo (`MateoAlejandroCaamalTencle`):** Desarrolló una propuesta paralela de los modelos del dominio (PR #18), la cual se descartó tras unificar el diseño sobre la versión principal del núcleo. |
| **Asignación, finalización y cancelación** (Issues #4, #5) | **Omar (`KERMITH79`), Braulio (`BraulioTelloMancilla`) e Iván (`ivn-chipo`):** Implementaron en `SistemaGestionTurnos` las operaciones para asignar el turno más antiguo a una ventanilla libre (`V01`–`V03`), finalizar la atención, cancelar turnos únicamente desde `EN_ESPERA` y consultar el historial completo. |
| **Pruebas unitarias del dominio** (Issues #14, #15, #20) | **Omar (`KERMITH79`):** Estructuró y programó las suites de pruebas para registro, orden FIFO, cancelación e historial (`RegistroTurnosTest`, `ColaFifoTest`, `CancelacionTurnosTest`, `HistorialTurnosTest`).<br>**Braulio (`BraulioTelloMancilla`):** Desarrolló las pruebas unitarias de asignación múltiple, transiciones de estado y rechazos en `SistemaGestionTurnosTest`, además de documentar las evidencias de ejecución en `Analisis/Pruebas_de_Testeo/`. |
| **Persistencia local e integridad de datos** (Issues #16, #17, PR #24) | **Iván (`ivn-chipo`):** Diseñó la interfaz `PersistenciaTurnos` e implementó `AlmacenamientoArchivoTurnos` (commit `e435cc3`), utilizando formato binario con encabezado mágico, huella SHA-256 para detectar corrupción y escritura atómica mediante archivos temporales; además adaptó `SistemaGestionTurnos` y `Turno` para reconstruir el estado al reiniciar y depuró métodos sin uso (`3874395`).<br>**Mateo (`MateoAlejandroCaamalTencle`):** Continuó sobre esa base agregando validación de reloj no nulo y constructores por defecto sin `Clock`, y corrigió `cancelarTurno` (commit `cb53bcb`, PR #24) para validar el estado `EN_ESPERA` *antes* de escribir en disco (evitando corromper el archivo ante cancelaciones inválidas), blindándolo con la prueba `cancelacionInvalidaNoAlteraArchivoPersistido`. |
| **Punto de entrada `Main` e interfaz gráfica** (Issues #9, #10, #11) | **Omar (`KERMITH79`):** Implementó `Main.java` (commits `00376cb` y `3f08164`) con carga segura ante archivos dañados (`RD-03`), soporte *headless* para CI, `MainTest` y configuración de plugins en `pom.xml`.<br>**Iván (`ivn-chipo`):** Inició el planteamiento de los controles de registro, cancelación e historial (Issue #10).<br>**Mateo (`MateoAlejandroCaamalTencle`):** Construyó la interfaz completa en Java Swing en `VentanaPrincipal.java` (commit `90a42eb`, PR #31) con tarjetas de ventanillas (`V01`–`V03`), tabla FIFO, tabla de historial con distinción por texto y color de los 4 estados, confirmación explícita antes de cancelar y alertas de error en español; posteriormente integró `VentanaPrincipal` dentro de `Main.abrirVista` y eliminó el `main` duplicado (PRs #34 y #35). |
| **Verificación integral, desempeño y seguridad** (Issue #12) | **Braulio (`BraulioTelloMancilla`):** Ejecutó los 10 casos de verificación (`CV-01` a `CV-10`) documentando capturas en `Analisis/Comprobacion CV/`, implementó `RendimientoTurnosTest` (200 turnos en $\le 2$ s) y realizó la auditoría de seguridad del repositorio. |
| **Documentación final y cierre** (Issue #13) | **Los cuatro integrantes:** Elaboraron y revisaron `README.md`, `MatrizCumplimiento.md`, `RevisionFinal.md` (documentando oportunidades de refactorización sin implementarlas) y este registro de contribuciones. |

---

## Registro de uso y validación de IA

Reglas de uso acordadas por el equipo: la IA se utiliza como apoyo para generar borradores de código, pruebas o documentación en ramas de trabajo; **cada integrante** revisa manualmente la propuesta, verifica la compilación y las pruebas automatizadas (`mvn test` / `mvn verify`) y abre el Pull Request correspondiente.

### Claude Code (usado por Chim Canche Omar Sebastián — `KERMITH79`)

| Tarea | Aporte de la IA | Verificación humana |
|---|---|---|
| Issues #2 y #3 | Clases `EstadoTurno`, `Turno`, `Ventanilla`, `SistemaGestionTurnos` (registro y fila) y sus pruebas | Ejecución de `mvn test`; revisión y aprobación del PR #7 por Iván |
| Issue #4 | Asignación y finalización, `consultarVentanillas` y pruebas | Ejecución de `mvn test`; PR #9 aprobado por Iván |
| Issue #5 | Cancelación e historial con sus pruebas | Ejecución de `mvn test`; PR #13 aprobado por Iván |
| Issue #14 | Reorganización de pruebas en `RegistroTurnosTest`, `ColaFifoTest`, `CancelacionTurnosTest` y `HistorialTurnosTest` | Ejecución de `mvn test` con `BUILD SUCCESS`; PR #19 aprobado por Iván |
| Issue #11 | `Main`, configuración de `exec-maven-plugin` y `maven-jar-plugin`, `MainTest` | Ejecución de `mvn test`, prueba de la aplicación y del JAR; ajuste de cobertura tras fallo inicial del *quality gate* antes de fusionar el PR #30 |
| Issue #13 | Borrador inicial del `README.md`, matriz de cumplimiento, revisión final y estructura base de contribuciones | Revisión y ajuste por todos los integrantes del equipo |

### Gemini (usado por Caamal Tencle Mateo Alejandro — `MateoAlejandroCaamalTencle`)

| Tarea | Aporte de la IA | Verificación humana |
|---|---|---|
| Planificación y descomposición de la ERS (ADA-08 / inicio ADA-09) | Estructuración de la matriz comparativa de herramientas (JUnit 5, VS Code, GitHub Actions) y desglose de `ERS-SGTU-001` en issues por módulo | Revisión con el equipo y creación de los issues en el tablero de GitHub |
| Propuesta inicial de entidades (Issue #2 / PR #18) | Borrador inicial de `EstadoTurno`, `Turno` y `Ventanilla` | Compilación local en VS Code y contraste con el núcleo unificado del equipo (se cerró PR #18 para evitar duplicación) |
| Auditoría de persistencia y corrección en `cancelarTurno` (Issue #16 / commit `cb53bcb` / PR #24) | Detección de escritura prematura en disco antes de validar el estado `EN_ESPERA`, propuesta de constructores sin `Clock` y prueba `cancelacionInvalidaNoAlteraArchivoPersistido` | Ejecución de `mvn verify` comprobando que las pruebas de persistencia y regresión pasan sin corromper el archivo `.dat` |
| Interfaz gráfica Swing `VentanaPrincipal` (Issues #9 y #10 / commit `90a42eb` / PR #31) | Implementación de `VentanaPrincipal.java` (tarjetas de ventanillas `V01`–`V03`, tablas FIFO e historial de 4 estados, confirmación al cancelar y mensajes de error en español) | Ejecución de suite completa con `mvn test` (52 pruebas ejecutadas, 0 fallos) y pruebas manuales de cada operación en la ventana |
| Integración de `VentanaPrincipal` en `Main` (PRs #34 y #35) | Conexión de `VentanaPrincipal` en `Main.abrirVista` manteniendo modo *headless*, eliminación de `main` duplicado y protección de `ex.getCause()` en diálogos de error | Ejecución de `mvn test` y arranque directo desde `Main` en VS Code comprobando la carga y persistencia entre reinicios |
| Auditoría final y registro de contribuciones (Issue #13) | Revisión de cumplimiento del repositorio frente a `ERS-SGTU-001`, detección del archivo residual `a.out` y redacción de la tabla de contribuciones por integrante | Inspección manual de los archivos `.md`, limpieza de raíz y validación final del repositorio |

### Copilot (usado por Chi Polanco Iván Alejandro — `ivn-chipo`)

| Tarea | Aporte de la IA | Verificación humana |
|---|---|---|
| Análisis inicial y entorno del repositorio (PR #6) | Redacción asistida de `Analisis/RF.md`, `Analisis/RFN.md` y `Analisis/ReglasDeNegocio.md`, además de actualizar el `README.md` con el resumen de la especificación | Revisión de los documentos por Iván y el equipo; aprobación e integración en el PR #6 |
| Issues #16 y #17 | Implementó `PersistenciaTurnos` y `AlmacenamientoArchivoTurnos`, integró el guardado y la recuperación en `SistemaGestionTurnos` y `Turno`, y añadió `PersistenciaTurnosTest` para comprobar la persistencia y los datos dañados | Ejecución de las pruebas de persistencia y revisión del código; integración mediante los PR #22 y #32 |
| Persistencia, integridad y errores (commits `e435cc3`, `3874395` y `414e0c0`) | Eliminó métodos inutilizados en `SistemaGestionTurnos`, aclaró los mensajes de error de persistencia y añadió una prueba específica en `PersistenciaTurnosTest` | Ejecución de `mvn test` y revisión de la solución antes de integrarla en el PR #32 |
| Issue #10 | Participó en el planteamiento inicial de los controles de registro, cancelación e historial y revisó su integración en la interfaz | Revisión de la ventana final de Mateo en el PR #31 y pruebas manuales de las operaciones |
| Issue #13 | Revisó y ajustó la documentación final junto con el equipo para mantenerla coherente con el repositorio | Validación conjunta del `README.md`, la matriz, la revisión final y el registro de contribuciones |

### Otros integrantes (`BraulioTelloMancilla`)

| Integrante | Tarea | Aporte de la IA | Verificación humana |
|---|---|---|---|
| Tello Mancilla Braulio (`BraulioTelloMancilla`) | _Completar con su herramienta/tarea o indicar si no usó IA_ | _Por completar_ | _Por completar_ |
