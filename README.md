# Sistema de Gestión de Turnos Universitarios (SGT)

Aplicación de escritorio en Java para gestionar una cola única FIFO de turnos universitarios con tres ventanillas lógicas predefinidas (`V01`, `V02`, `V03`), cuatro estados (`En espera`, `En atención`, `Atendido` y `Cancelado`), cancelación desde `En espera`, historial simple y persistencia local.

## Estructura del proyecto

```text
ConstruccionDeSoftware/
├── Analisis/
│   ├── RF.md                      # Requisitos funcionales (RF-01 a RF-12)
│   ├── RFN.md                     # Requisitos no funcionales (RNF-*)
│   ├── ReglasDeNegocio.md         # Reglas de negocio (RN-01 a RN-10)
│   └── EvidenciasEntrega.md       # Matriz de cumplimiento, pruebas, revisión final y aportaciones
├── .github/workflows/ci.yml       # Pipeline CI (Maven, JUnit 5, JaCoCo, SonarQube)
├── src/main/java/com/construccion/software/
│   ├── EstadoTurno.java           # Enum de los 4 estados del turno
│   ├── Turno.java                 # Entidad de dominio y transiciones válidas de estado
│   ├── Ventanilla.java            # Ventanillas predefinidas V01, V02 y V03
│   ├── PersistenciaTurnos.java    # Interfaz de persistencia local
│   ├── AlmacenamientoArchivoTurnos.java # Archivo binario con SHA-256 y escritura atómica
│   ├── SistemaGestionTurnos.java  # Lógica de negocio, cola FIFO e historial
│   ├── VentanaPrincipal.java      # Interfaz gráfica Swing
│   └── Main.java                  # Punto de entrada y arranque seguro
├── src/test/java/com/construccion/software/
│   └── *Test.java                 # Suite de pruebas unitarias (JUnit 5)
├── pom.xml                        # Configuración de Maven, JUnit 5 y JaCoCo
├── CLAUDE.md                      # Reglas de uso del agente de IA
└── README.md                      # Este archivo
```

## Requisitos del entorno

- JDK 17 o superior
- Apache Maven 3.8+
- Git

## Ejecución y pruebas

```bash
mvn test                # Ejecuta todas las pruebas unitarias (JUnit 5 en modo headless)
mvn verify              # Compila, ejecuta pruebas y genera reporte de cobertura JaCoCo
mvn compile exec:java   # Inicia la aplicación gráfica (Swing)
```

Los turnos se guardan en `datos/turnos.dat` (relativo al directorio de ejecución; ignorado por Git). Se puede indicar otra ruta con `-Dturnos.archivo=<ruta>`:

```bash
mvn compile exec:java -Dturnos.archivo=datos/demo.dat
```

Si el archivo de persistencia está dañado o es inválido, la aplicación informa el error al usuario y finaliza sin sobrescribir ni alterar el archivo existente.

## Decisiones técnicas relevantes

- **Separación de capas (RNF-M01):** La lógica de negocio (`SistemaGestionTurnos`, `Turno`, `Ventanilla`) no depende de Swing ni de `java.nio.file`, lo que permite probar todas las reglas en modo headless.
- **Inyección de `Clock` y `PersistenciaTurnos`:** Facilita pruebas deterministas de fechas/horas, simulación de fallos de escritura y verificación sin archivos reales cuando no se requieren.
- **Persistencia binaria con integridad y atomicidad:** `AlmacenamientoArchivoTurnos` escribe un encabezado (`MAGIC` + `VERSION`), los registros y una huella `SHA-256` al final. Al guardar, escribe primero en un archivo temporal, fuerza el volcado a disco (`FileChannel.force(true)`) y reemplaza el archivo destino con `StandardCopyOption.ATOMIC_MOVE`.
- **Confirmación antes de mutar en memoria:** Cada operación de escritura (`registrarTurno`, `asignarSiguiente`, `finalizarAtencion`, `cancelarTurno`) persiste primero el estado candidato; si falla la escritura en disco, la memoria no cambia.

## Estándar de codificación

El proyecto sigue las convenciones estándar de Java (estilo Google/Oracle Java):
- Clases y enums en `PascalCase`, métodos y variables en `camelCase`, constantes y valores de enum en `UPPER_SNAKE_CASE`.
- Indentación de 4 espacios y codificación `UTF-8`.
- Comentarios Javadoc concisos en clases, interfaces y métodos públicos.
- Reglas de negocio centralizadas en la capa de dominio sin duplicación en la interfaz gráfica.

## Documentación y evidencias

- [Requisitos Funcionales (RF)](Analisis/RF.md)
- [Requisitos No Funcionales (RNF)](Analisis/RFN.md)
- [Reglas de Negocio (RN)](Analisis/ReglasDeNegocio.md)
- [Evidencias de Entrega (Matriz, Pruebas, Revisión Final y Aportaciones)](Analisis/EvidenciasEntrega.md)
- [Reglas de uso del agente (CLAUDE.md)](CLAUDE.md)
