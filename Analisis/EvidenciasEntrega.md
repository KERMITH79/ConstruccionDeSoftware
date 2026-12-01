# Evidencias de Entrega — Sistema de Gestión de Turnos Universitarios (SGT)

## 1. Producto ejecutable

- **Código fuente:** `src/main/java/com/construccion/software/`
- **Punto de entrada:** [`Main.java`](../src/main/java/com/construccion/software/Main.java) (configurado como `main.class` en [`pom.xml`](../pom.xml))
- **Interfaz gráfica:** [`VentanaPrincipal.java`](../src/main/java/com/construccion/software/VentanaPrincipal.java)
- **Persistencia local:** [`AlmacenamientoArchivoTurnos.java`](../src/main/java/com/construccion/software/AlmacenamientoArchivoTurnos.java) (archivo por defecto `datos/turnos.dat`, configurable con `-Dturnos.archivo=<ruta>`)
- **Ejecución:** `mvn compile exec:java`

---

## 2. Matriz de cumplimiento de requisitos

### Requisitos Funcionales (RF)

| ID | Requisito | Componente(s) | Evidencia de verificación | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **RF-01** | Consultar ventanillas (`V01`–`V03`) | `Ventanilla`, `SistemaGestionTurnos.consultarVentanillas`, `VentanaPrincipal` | `SistemaGestionTurnosTest.ventanillasMuestranTurnoActualOLibre`, `VentanillaTest` | Cumple |
| **RF-02** | Registrar turno `En espera` al final | `Turno`, `SistemaGestionTurnos.registrarTurno`, `VentanaPrincipal` | `RegistroTurnosTest` (5 pruebas) | Cumple |
| **RF-03** | Consultar fila FIFO por secuencia | `SistemaGestionTurnos.consultarFila`, `VentanaPrincipal` | `ColaFifoTest` (6 pruebas) | Cumple |
| **RF-04** | Asignar siguiente turno a ventanilla libre | `SistemaGestionTurnos.asignarSiguiente`, `Ventanilla`, `Turno` | `SistemaGestionTurnosTest.asignaTurnosEnOrdenFifoSinImportarLaVentanilla` | Cumple |
| **RF-05** | Rechazar asignaciones imposibles | `SistemaGestionTurnos.asignarSiguiente`, `Ventanilla.ocupar` | `SistemaGestionTurnosTest.rechazaAsignarSobreVentanillaOcupadaSinCambios`, `rechazaAsignarConFilaVaciaSinCambios`, `conTresVentanillasOcupadasNoHayCuartaAtencion` | Cumple |
| **RF-06** | Finalizar atención y liberar ventanilla | `SistemaGestionTurnos.finalizarAtencion`, `Ventanilla.liberar`, `Turno.finalizar` | `SistemaGestionTurnosTest.finalizarAtencionLiberaLaVentanillaYMarcaAtendido` | Cumple |
| **RF-07** | Rechazar finalización inválida | `SistemaGestionTurnos.finalizarAtencion` | `SistemaGestionTurnosTest.rechazaFinalizarVentanillaLibreSinCambios`, `rechazaVentanillaInexistenteOInvalida` | Cumple |
| **RF-08** | Cancelar turno pendiente (`En espera`) | `SistemaGestionTurnos.cancelarTurno`, `Turno.cancelar`, `VentanaPrincipal` | `CancelacionTurnosTest.cancelarTurnoEnEsperaLoRetiraDeLaFilaYLoConservaEnHistorial` | Cumple |
| **RF-09** | Rechazar cancelación inválida | `SistemaGestionTurnos.cancelarTurno`, `SistemaGestionTurnos.buscarTurno` | `CancelacionTurnosTest.cancelarIdInexistenteOInvalidoSeRechaza`, `cancelarTurnoEnAtencionAtendidoOCanceladoSeRechazaSinCambios` | Cumple |
| **RF-10** | Consultar historial simple (4 estados) | `SistemaGestionTurnos.consultarHistorial`, `VentanaPrincipal` | `HistorialTurnosTest` (4 pruebas) | Cumple |
| **RF-11** | Persistir y recuperar estados | `AlmacenamientoArchivoTurnos`, `SistemaGestionTurnos.cargarEstado` | `PersistenciaTurnosTest.recuperaTurnosEstadosYAsignacionesAlReiniciar`, `MainTest.recuperaTurnosSecuenciaYVentanillasOcupadasAlReiniciar` | Cumple |
| **RF-12** | Retroalimentación y rollback ante fallo de escritura | `SistemaGestionTurnos.guardar`, `VentanaPrincipal.mostrarError` | `PersistenciaTurnosTest.falloAlRegistrarNoConsumeSecuenciaNiAgregaTurno`, `fallosDeAsignarFinalizarOCancelarConservanEstadoEnMemoria` | Cumple |

### Reglas de Negocio (RN)

| ID | Regla | Implementación | Verificación | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **RN-01** | Cola única FIFO sin prioridades | `SistemaGestionTurnos.consultarFila` | `ColaFifoTest` | Cumple |
| **RN-02** | Orden por secuencia creciente (`long`), no alfabético ni reloj | `Turno.secuencia`, `Comparator.comparingLong` | `ColaFifoTest.ordenFifoNoDependeDelOrdenAlfabeticoDelId`, `RegistroTurnosTest.secuenciaEsIncrementalDesdeUno` | Cumple |
| **RN-03** | Ventanillas predefinidas `V01`, `V02`, `V03` | `Ventanilla.IDS_VALIDOS` | `VentanillaTest`, `SistemaGestionTurnosTest.rechazaVentanillaInexistenteOInvalida` | Cumple |
| **RN-04 / RN-05** | 1 turno por ventanilla; 1 ventanilla por turno | `Ventanilla.ocupar`, `Turno.iniciarAtencion`, `validarEstadoPersistido` | `SistemaGestionTurnosTest`, `PersistenciaTurnosTest` | Cumple |
| **RN-06** | Asignar inicia atención inmediatamente | `SistemaGestionTurnos.asignarSiguiente` | `SistemaGestionTurnosTest.asignaTurnosEnOrdenFifoSinImportarLaVentanilla` | Cumple |
| **RN-07** | Solo `En espera` es cancelable | `SistemaGestionTurnos.cancelarTurno`, `Turno.cancelar` | `CancelacionTurnosTest`, `TurnoTest` | Cumple |
| **RN-08** | Solo `En atención` es finalizable | `SistemaGestionTurnos.finalizarAtencion`, `Turno.finalizar` | `SistemaGestionTurnosTest`, `TurnoTest` | Cumple |
| **RN-09** | `Atendido` y `Cancelado` permanecen en historial | `SistemaGestionTurnos` (lista inmutable en historial) | `HistorialTurnosTest`, `CancelacionTurnosTest.turnoCanceladoNuncaVuelveALaFila` | Cumple |
| **RN-10** | Sin pendientes, asignación no altera datos | `SistemaGestionTurnos.asignarSiguiente` | `SistemaGestionTurnosTest.rechazaAsignarConFilaVaciaSinCambios` | Cumple |

### Requisitos No Funcionales (RNF)

| ID | Requisito | Evidencia / Implementación | Estado |
| :--- | :--- | :--- | :--- |
| **RNF-U01** | Operabilidad desde GUI | `VentanaPrincipal` con botones de registro, asignación, finalización y cancelación; lanzado desde `Main.abrirVista` | Cumple |
| **RNF-U02** | Mensajes útiles con causa e ID | `SistemaGestionTurnos` y `VentanaPrincipal.mostrarError` | Cumple |
| **RNF-U03** | Estados distinguibles con texto y color | `VentanaPrincipal.formatearEstado` + `RenderizadorEstado` | Cumple |
| **RNF-U04** | Confirmación explícita al cancelar | `JOptionPane.showConfirmDialog` en `VentanaPrincipal.cancelarTurno` | Cumple |
| **RNF-S01** | Validación en lógica de negocio | Reglas en `SistemaGestionTurnos`, `Turno` y `Ventanilla` | Cumple |
| **RNF-S02** | Sin secretos embebidos | CI usa `${{ secrets.SONAR_TOKEN }}` y `${{ secrets.SONAR_HOST_URL }}`; código sin credenciales | Cumple |
| **RNF-S03** | Alcance local sin red | Persistencia local en `datos/turnos.dat` sin sockets ni llamadas externas | Cumple |
| **RNF-S04** | Manejo seguro de entradas | Validación de IDs nulos/vacíos/inexistentes y verificación SHA-256 / tamaño máximo en archivo | Cumple |
| **RNF-M01** | Separación de responsabilidades | Dominio (`SistemaGestionTurnos`), persistencia (`PersistenciaTurnos`) y vista (`VentanaPrincipal`) desacoplados | Cumple |
| **RNF-M02** | Estándar y legibilidad | Convenciones estándar Java documentadas en `README.md` y verificadas con SonarQube en CI | Cumple |
| **RNF-M03** | Pruebas automatizadas | 9 clases JUnit 5 (53 pruebas) ejecutables con `mvn test` | Cumple |
| **RNF-M04** | Documentación mínima | `README.md` con preparación, ejecución, pruebas y decisiones técnicas | Cumple |
| **RNF-M05** | Revisión final | Sección 4 de este documento (sin aplicar refactorizaciones) | Cumple |
| **RNF-R01** | Recuperación tras reinicio | `PersistenciaTurnosTest`, `MainTest` | Cumple |
| **RNF-R02** | Integridad ante rechazos | `SistemaGestionTurnosTest`, `CancelacionTurnosTest`, `PersistenciaTurnosTest` | Cumple |
| **RNF-P01** | Respuesta ≤ 2 s con 200 turnos | `PersistenciaTurnosTest.operacionesCon200TurnosRespondenEnMenosDeDosSegundos` | Cumple |

---

## 3. Pruebas

- **Instrucciones de ejecución:** `mvn test` (o `mvn verify` para generar reporte JaCoCo en `target/site/jacoco/`).
- **Cobertura por suite (JUnit 5):**
  - `RegistroTurnosTest`: secuencia incremental, unicidad de 50 IDs/secuencias, estado inicial y conservación del historial.
  - `ColaFifoTest`: fila vacía, orden FIFO independiente de orden alfabético (`T1..T12`), exclusión de no pendientes, inmutabilidad.
  - `SistemaGestionTurnosTest`: asignación múltiple en `V01`–`V03`, rechazo por ventanilla ocupada/fila vacía/ventanilla inválida, finalización.
  - `CancelacionTurnosTest`: cancelación válida, omisión en siguiente asignación, rechazo de ID inexistente/vacío/nulo/malformado y estados inválidos.
  - `HistorialTurnosTest`: presencia de los 4 estados, permanencia de atendidos, inmutabilidad.
  - `TurnoTest` y `VentanillaTest`: invariantes de entidad y transiciones de estado.
  - `PersistenciaTurnosTest`: recuperación tras reinicio, archivo corrupto sin sobrescritura, fallos simulados de escritura y prueba de rendimiento con **200 turnos** (`RNF-P01`, todas las operaciones < 2000 ms).
  - `MainTest`: arranque sin archivo, recuperación de estado, archivo corrupto y propiedad `-Dturnos.archivo`.

---

## 4. Revisión final de calidad y oportunidades de refactorización (RNF-M05)

Hallazgos reales identificados sobre la versión final **sin modificar el código para satisfacer esta revisión**:

1. **Validación de tamaño duplicada en `AlmacenamientoArchivoTurnos.cargar()`:** Se valida el rango `[CHECKSUM_BYTES, MAX_FILE_BYTES]` sobre `Files.size(archivo)` (líneas 49–52) y nuevamente sobre `contenido.length` tras `Files.readAllBytes(archivo)` (líneas 54–56). Se podría consolidar en una sola verificación tras leer o antes de leer.
2. **Consultas y búsquedas lineales en `SistemaGestionTurnos`:** `buscarTurno()` recorre la lista `turnos` de forma lineal y `consultarFila()` filtra y ordena en cada llamada. Para el alcance de hasta 200 turnos (`RNF-P01`) el impacto es despreciable, pero si creciera el volumen convendría indexar por `id` en un `LinkedHashMap<String, Turno>`.
3. **Pruebas de interfaz gráfica (`VentanaPrincipal`):** La lógica de dominio está cubierta al 100 % en JUnit 5, pero las interacciones de Swing en `VentanaPrincipal` se validan mediante recorrido manual; como mejora futura se podrían añadir pruebas de UI con AssertJ Swing o extraer un presentador (MVP).

---

## 5. Proceso, contribuciones y uso de IA

- **Control de versiones e integración:** Trabajo organizado mediante ramas por issue (`feature/*`, `ci/*`) y Pull Requests integrados a `main` (#1, #6, #7, #8, #9, #10, #12, #13, #19, #22, #24, #30), con verificación automática en GitHub Actions (JUnit 5 + JaCoCo + SonarQube).
- **Cambios respecto a ADA-08:** *(Completar si el equipo realizó algún ajuste respecto a las herramientas definidas en la ADA-08; si no hubo cambios, indicar "Sin cambios respecto a la ADA-08").*

### Tabla de aportaciones (basada en historial de Git)

| Integrante | Commits / PRs principales | Componentes y tareas |
| :--- | :--- | :--- |
| **Omar Chim Canche** | PRs #1, #7, #8, #9, #12, #13, #19, #30 | Configuración CI/CD (GitHub Actions + SonarQube + JaCoCo), `CLAUDE.md`, modelos base (`Turno`, `Ventanilla`), asignación y finalización, cancelación e historial, suite de pruebas JUnit 5, `Main` y `MainTest`. |
| **Ivan Chi** | PRs #6, #10, #22 + revisiones/merges (#8, #9, #13, #19, #24) | Especificación de requisitos en `Analisis/` (`RF.md`, `RFN.md`, `ReglasDeNegocio.md`), `PersistenciaTurnos`, `AlmacenamientoArchivoTurnos`, `PersistenciaTurnosTest`, limpieza y revisión de PRs. |
| **Mateo Alejandro Caamal Tencle** | PR #24 + rama `feature/issue-10-gui-controles-historial` | Validación de reloj nulo y mejora en lógica de cancelación, implementación completa de la interfaz gráfica Swing (`VentanaPrincipal`). |

### Uso y validación de IA

| Tarea | Aporte utilizado | Verificación realizada por el equipo |
| :--- | :--- | :--- |
| Asistencia en implementación y pruebas (sesiones previas con Claude Code según `CLAUDE.md`) | Generación/ajuste de código y casos de prueba unitarios | Revisión en Pull Requests, ejecución de `mvn test` y Quality Gate de SonarQube. |
| Revisión final e integración `Main`–`VentanaPrincipal` | Diagnóstico de cumplimiento contra ERS/rúbrica, enlace de `VentanaPrincipal` en `Main`, prueba de 200 turnos (`RNF-P01`) y redacción de evidencias | Compilación y ejecución de las 53 pruebas con `mvn test` tras los cambios. |
