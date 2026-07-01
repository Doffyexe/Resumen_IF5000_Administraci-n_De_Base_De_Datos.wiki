# 📘 Alta Disponibilidad y Replicación en PostgreSQL
### Guía de estudio y cuestionario de autoevaluación
*IF-5100 Administración de Bases de Datos — Material de apoyo*

---

## 🎯 Objetivo de aprendizaje

Al finalizar este material, el estudiante será capaz de **explicar, comparar y aplicar** los distintos mecanismos de alta disponibilidad (HA) y replicación disponibles en PostgreSQL, así como identificar la técnica más adecuada según el escenario planteado.

---

## 🗺️ Mapa de ruta del tema

```
1. ¿Qué es la Alta Disponibilidad?
        ↓
2. Estrategias generales de HA (almacenamiento compartido vs. replicación)
        ↓
3. El motor interno: los ficheros WAL
        ↓
4. Formas de transmisión: Síncrona vs. Asíncrona
        ↓
5. Técnicas de replicación física: WAL Shipping → Streaming Replication
        ↓
6. Optimización: Hot Standby (balanceo de carga de lectura)
        ↓
7. Replicación lógica (Publish/Subscribe)
        ↓
8. Herramientas del ecosistema (nativas vs. externas)
        ↓
9. Riesgos y la arquitectura recomendada ("combo ganador")
```

---

## 1. 🧩 ¿Qué es la Alta Disponibilidad (HA)?

> **Definición:** conjunto de protocolos, instrumentos y mecanismos que garantizan la **protección completa de los datos** y su disponibilidad continua.

- **Propósito principal:** garantizar la **continuidad del negocio** en momentos de crisis (caídas de servidor, fallos de red, errores humanos).
- **Meta numérica de referencia:** disponibilidad del **99.9% anual**.
- No es solo "tener un software instalado": es un **ecosistema** de redundancia, monitoreo y recuperación.

---

## 2. 🏗️ Espectro de estrategias de HA

PostgreSQL ofrece dos grandes caminos para lograr HA:

| Estrategia | Descripción | Uso típico |
|---|---|---|
| **Almacenamiento compartido** | Dos servidores comparten un mismo disco físico. Si uno falla, el otro toma el control. | Clústeres con hardware especializado (SAN) |
| **Redundancia por replicación** | Dos (o más) servidores mantienen **copias independientes** de los mismos datos, sincronizadas por red. | **Estándar de la industria** — es el enfoque que estudiaremos en profundidad |

> 💡 **Idea clave:** la *replicación* es la transmisión de las operaciones **DML** (`INSERT`, `UPDATE`, `DELETE`) de una base de datos "maestra" hacia una o varias bases "esclavas", de modo que ambas terminen con la misma información.

Dentro de la redundancia por replicación existen dos topologías:

- **Maestro – Esclavo**: un único nodo escribe, los demás replican (solo lectura).
- **Multi – Maestro**: varios nodos pueden escribir y se sincronizan entre sí.

---

## 3. 🔐 El motor de la integridad: los ficheros WAL

**WAL = Write-Ahead-Log** (registro de escritura anticipada).

- Cada fichero WAL pesa por defecto **16 MB** y tiene un nombre único.
- **Regla de oro:** ninguna operación se aplica a la base de datos sin quedar **registrada primero** en el WAL.

### Tres funciones críticas del WAL

| Función | ¿Qué hace? |
|---|---|
| 🔒 **Integridad transaccional** | Garantiza que toda operación quede registrada antes de aplicarse. |
| 🛠️ **Auto-reparación (REDO)** | Permite la *recuperación progresiva* tras una caída súbita del servidor. |
| ⏱️ **Restauración histórica (PITR)** | Los WAL archivados sirven como copia de seguridad para *Point in Time Recovery*. |

---

## 4. 🔄 Formas de transmisión: Síncrona vs. Asíncrona

| Aspecto | 🟠 Asíncrona | 🟢 Síncrona (desde PG 9.1) |
|---|---|---|
| **Mecánica** | El maestro **no espera** el "acuse de recibo" del esclavo. | El maestro **retiene el `COMMIT`** hasta recibir confirmación de los esclavos. |
| **Ventaja** | Máximo rendimiento y velocidad de escritura. | Consistencia absoluta: datos 100% sincronizados. |
| **Riesgo** | Pequeña pérdida de datos si el maestro cae súbitamente (latencia < 1 seg). | Depende críticamente de la latencia/estabilidad de la red. |

---

## 5. 📡 Evolución de la transferencia de datos

```
El Respaldo (Legado)        El Estándar (Actual)         La Vanguardia
─────────────────────       ──────────────────────       ─────────────────────
Archivado Continuo    →     Streaming Replication   →    Logical Replication
(WAL Shipping)               (PG 9.0+)                    (PG 10+)

Envía ficheros WAL           Envía registros WAL          Envía cambios
completos (16MB)             "al vuelo" por red,           transaccionales
ya rotados.                  sin esperar a llenar          granulares, basados
                              el bloque.                    en Primary Key.
```

### 5.1 Archivado Continuo (WAL Shipping)
- Envío de **ficheros WAL completos** entre maestro y esclavo.
- Se puede configurar por **directorio común** (WAL Archiving) o **por red** (Streaming).
- ⚠️ **Inconveniente:** el tiempo de pérdida de datos = tiempo de rotación del WAL + tiempo de copia/transmisión.

### 5.2 Streaming Replication (desde PG 9.0)
- Envía los **registros WAL** de forma continua, "al vuelo", sin esperar a que el fichero se llene.
- Bajo *overhead*: el esclavo se comporta como una conexión más a la base de datos.
- ⚠️ **Inconveniente:** si la red se cae y el maestro **recicla** sus ficheros WAL mientras el esclavo está desconectado, este **no podrá reconectarse** y se requiere un backup base desde cero (*el ciclo fatal*).

### 5.3 Logical Replication (desde PG 10)
- Replica **cambios transaccionales** identificados por **Primary Key**, no bloques físicos.
- Modelo **Publish & Subscribe**: el *publisher* expone tablas/publicaciones; los *subscribers* se suscriben y extraen solo lo que necesitan.
- Es **multiplataforma** y **multiversión** (p. ej. de Linux a Windows, de PG 12 a PG 15).

---

## 6. ⚡ Hot Standby: escalabilidad de lectura

- Se activa en los servidores **esclavos**, sin importar el método de replicación usado (compatible con WAL Shipping y Streaming Replication).
- Permite ejecutar sentencias de **solo lectura** (`SELECT`) en los nodos Standby.

**Beneficio arquitectónico — Balanceo de carga:**

```
                Capa de Aplicación
        ┌─────────┬─────────┬─────────┬─────────┐
     Lectura    Lectura   Escritura   Lectura   Lectura
    (SELECT)   (SELECT)    (DML)     (SELECT)  (SELECT)
        ↓          ↓          ↓          ↓          ↓
   Esclavo     Esclavo     MAESTRO     Esclavo    Esclavo
  (Standby)   (Standby)  (Escritura)  (Standby)  (Standby)
```

> El servidor Maestro se libera de la carga de consultas y se dedica exclusivamente a la escritura, mientras los esclavos gestionan las lecturas de los usuarios.

---

## 7. 🔀 Replicación Lógica en profundidad (Publish & Subscribe)

- Se basa en la **identidad del dato** (Primary Key), no en bloques físicos.
- El *snapshot* inicial se copia del *publisher* al *subscriber*; luego los cambios se aplican **en el mismo orden** en que ocurrieron (coherencia transaccional).
- También se conoce como **replicación transaccional**.

### Casos de uso avanzados

| Caso de uso | Descripción |
|---|---|
| **Consolidación analítica** | Varias bases de datos (DB1, DB2, DB3) alimentan un *Data Warehouse* central. |
| **Upgrades sin downtime** | Replicar entre versiones mayores distintas (ej. v12 → v15). |
| **Agilidad multiplataforma** | Sincronizar entre distintos sistemas operativos (Linux ↔ Windows). |
| **Fragmentación segura** | Compartir solo ciertas tablas con distintos grupos de usuarios/segmentos. |

---

## 8. ⚖️ Matriz definitiva: Física (Streaming) vs. Lógica

| Criterio | Física (Streaming) | Lógica |
|---|---|---|
| **Granularidad** | Toda la instancia completa | Nivel de tabla única o subconjunto |
| **Tecnología base** | Bloques físicos y ficheros WAL completos | Cambios transaccionales por Primary Key |
| **Modelo de operación** | Clon exacto de solo lectura | Publish & Subscribe interactivo |
| **Soporte multi-versión/SO** | Requiere versiones y SO idénticos ❌ | Soporta múltiples versiones y plataformas ✅ |

---

## 9. 🧰 Ecosistema de herramientas de replicación

### Nativas de PostgreSQL (recomendadas)
- WAL Archiving / Shipping
- Streaming Replication
- Logical Replication

### Externas (gratuitas)
| Herramienta | Tipo | Especialidad |
|---|---|---|
| **Slony** | Basada en *Triggers* | Arquitecturas tradicionales Maestro–Esclavo |
| **Bucardo** | Basada en *Triggers* | Topologías complejas **Multi-Maestro** |

### Clasificación según el tipo
- **Basada en Triggers (disparadores):** cada operación DML dispara una acción; usa una cola para enviar los cambios de forma asíncrona. Ventaja: permite replicar un **subconjunto** de tablas.
- **Basada en ficheros WAL:** registro nativo de todas las operaciones DML.

---

## 10. ⚠️ El riesgo oculto: desincronización de red

**El ciclo fatal**, paso a paso:

1. **Caída de red** → el esclavo deja de recibir datos por Streaming.
2. **Reciclaje** → el maestro sigue operando y **sobrescribe** sus WAL más antiguos.
3. **Desconexión irreversible** → al volver la red, los WAL que el esclavo necesita **ya no existen**.

> 💥 **Resultado:** se requiere un costoso reinicio, creando un *backup base* desde cero.

---

## 11. 🏆 La solución óptima: "El combo ganador"

**Combinar Streaming Replication + WAL Shipping (Archivado Continuo).**

| Componente | Rol |
|---|---|
| **Streaming Replication** | Transferencia **inmediata** de los cambios en tiempo real. |
| **Archivado Continuo (directorio común)** | Respaldo **histórico** de los WAL, disponible si el esclavo se desconecta. |

> ✅ **Resultado final:** si la red cae, el esclavo **no se desconecta permanentemente**; simplemente recupera los WAL faltantes desde el archivo histórico al volver en línea. Esto logra **cero ventanas de pérdida de datos** y una redundancia perfecta acorde al **99.9%** de disponibilidad.

---

## 📌 Resumen ejecutivo (para repasar en 60 segundos)

1. HA = continuidad del negocio → meta 99.9%.
2. La **replicación** (transmisión de DML) es el estándar de la industria.
3. Los **WAL** son el corazón de la integridad y recuperación.
4. Transmisión: **síncrona** (consistencia) vs. **asíncrona** (rendimiento).
5. Evolución: **WAL Shipping → Streaming Replication → Logical Replication**.
6. **Hot Standby** habilita lectura en esclavos y balancea la carga.
7. La **replicación lógica** trabaja a nivel de tabla/Primary Key y es multiplataforma.
8. Riesgo real: **desincronización de red** y reciclaje de WAL.
9. Mejor práctica: **combinar Streaming + Archivado Continuo**.

---
---

# 📝 Cuestionario de Autoevaluación
### Estilo examen de certificación — Selección única (marque con X)

> Instrucciones: seleccione la opción correcta marcando con una **X** dentro de los corchetes `[ ]`. Cada pregunta tiene una sola respuesta correcta.

---

**1.** ¿Cuál es el propósito principal de la Alta Disponibilidad (HA) en PostgreSQL?

[ ] a) Reducir el tamaño de las bases de datos
[ ] b) Garantizar la continuidad del negocio en momentos de crisis
[ ] c) Aumentar la velocidad de las consultas SELECT
[ ] d) Eliminar la necesidad de copias de seguridad

**2.** ¿Qué porcentaje de disponibilidad anual se menciona como meta estándar de la industria?

[ ] a) 90.0%
[ ] b) 95.5%
[ ] c) 99.9%
[ ] d) 100%

**3.** ¿Qué significa DML?

[ ] a) Data Management Language
[ ] b) Data Manipulation Language / Lenguaje de Manipulación de Datos
[ ] c) Database Master Log
[ ] d) Direct Memory Load

**4.** ¿Cuáles son las tres operaciones DML que se replican entre bases de datos?

[ ] a) SELECT, JOIN, WHERE
[ ] b) CREATE, ALTER, DROP
[ ] c) INSERT, UPDATE, DELETE
[ ] d) COMMIT, ROLLBACK, SAVEPOINT

**5.** ¿Qué significa la sigla WAL?

[ ] a) Write-Ahead-Log
[ ] b) Weekly Archive Log
[ ] c) Web Application Layer
[ ] d) Write-After-Load

**6.** ¿Cuál es el tamaño por defecto de un fichero WAL en PostgreSQL?

[ ] a) 8 MB
[ ] b) 16 MB
[ ] c) 32 MB
[ ] d) 64 MB

**7.** El proceso de reparación automática de inconsistencias tras una caída súbita del servidor se denomina:

[ ] a) ROLLBACK
[ ] b) VACUUM
[ ] c) REDO (recuperación progresiva)
[ ] d) CHECKPOINT forzado

**8.** ¿Para qué sirve el archivado de ficheros WAL, además de servir de base para la replicación?

[ ] a) Para comprimir la base de datos
[ ] b) Para PITR (Point in Time Recovery)
[ ] c) Para generar reportes analíticos
[ ] d) Para indexar tablas automáticamente

**9.** En un esquema de almacenamiento compartido para HA:

[ ] a) Cada servidor tiene su propio disco independiente
[ ] b) Dos equipos comparten el mismo disco físico
[ ] c) Solo se usa en replicación lógica
[ ] d) Requiere replicación multi-maestro obligatoriamente

**10.** ¿Cuál es el "estándar de la industria" para lograr redundancia operativa según el material?

[ ] a) Almacenamiento compartido únicamente
[ ] b) Replicación (transmisión de operaciones DML)
[ ] c) Copias de seguridad manuales diarias
[ ] d) Uso exclusivo de RAID en disco

**11.** En una topología Maestro–Esclavo:

[ ] a) Todos los nodos pueden escribir simultáneamente
[ ] b) Solo el nodo maestro procesa escrituras; el esclavo replica
[ ] c) No existe redundancia de datos
[ ] d) Se requiere un tercer nodo obligatorio

**12.** En una topología Multi-Maestro:

[ ] a) Solo un nodo puede recibir consultas de lectura
[ ] b) Varios nodos pueden escribir y se sincronizan entre sí
[ ] c) Es idéntica a Maestro-Esclavo
[ ] d) No es compatible con PostgreSQL

**13.** En la replicación **asíncrona**, el maestro:

[ ] a) Espera siempre el acuse de recibo del esclavo antes del COMMIT
[ ] b) No espera el acuse de recibo del esclavo
[ ] c) Bloquea todas las escrituras hasta sincronizar
[ ] d) Nunca permite pérdida de datos

**14.** ¿Cuál es la principal ventaja de la replicación **síncrona**?

[ ] a) Máximo rendimiento de escritura
[ ] b) Menor uso de red
[ ] c) Consistencia absoluta: los datos están 100% sincronizados
[ ] d) No requiere configuración de red

**15.** ¿Cuál es el principal riesgo de la replicación **síncrona**?

[ ] a) Pérdida garantizada de datos
[ ] b) Depende críticamente de la latencia y estabilidad de la red
[ ] c) No permite hacer backups
[ ] d) Es incompatible con Hot Standby

**16.** ¿Desde qué versión de PostgreSQL está disponible el modo síncrono de Streaming Replication?

[ ] a) PostgreSQL 8.4
[ ] b) PostgreSQL 9.0
[ ] c) PostgreSQL 9.1
[ ] d) PostgreSQL 10

**17.** ¿Desde qué versión de PostgreSQL se introdujo Streaming Replication?

[ ] a) PostgreSQL 8.0
[ ] b) PostgreSQL 9.0
[ ] c) PostgreSQL 9.5
[ ] d) PostgreSQL 11

**18.** La técnica de "Archivado Continuo" también se conoce como:

[ ] a) Hot Standby
[ ] b) WAL Shipping
[ ] c) Logical Replication
[ ] d) Multi-Master Sync

**19.** ¿Cuál es el principal inconveniente del Archivado Continuo (WAL Shipping)?

[ ] a) No permite recuperación PITR
[ ] b) El tiempo de pérdida de datos por rotación y transmisión del fichero
[ ] c) Requiere replicación lógica obligatoriamente
[ ] d) No es compatible con Hot Standby

**20.** ¿Cuáles son los dos modos de enviar ficheros WAL en el Archivado Continuo?

[ ] a) Trigger y Vacuum
[ ] b) Directorio común (WAL Archiving) y a través de la red (Streaming)
[ ] c) Publish y Subscribe
[ ] d) Síncrono y Multi-Maestro

**21.** ¿Qué mecanismo de transferencia usa Streaming Replication para enviar los cambios?

[ ] a) Transferencia de ficheros WAL completos una vez rotados
[ ] b) Transferencia de registros WAL "al vuelo", sin esperar a llenar el bloque
[ ] c) Copia manual mediante rsync cada 24 horas
[ ] d) Exportación en formato CSV

**22.** ¿Cuál es el único inconveniente principal de Streaming Replication según el material?

[ ] a) Alto overhead en el maestro
[ ] b) La estabilidad de la propia red (desincronización)
[ ] c) No soporta modo asíncrono
[ ] d) No es compatible con PITR

**23.** Si el esclavo se desconecta y el maestro recicla (sobrescribe) los WAL necesarios, ¿qué sucede?

[ ] a) El esclavo se reconecta automáticamente sin problema
[ ] b) Es necesario hacer un backup base nuevo y restaurar desde cero
[ ] c) Los datos se recuperan desde la caché de la aplicación
[ ] d) PostgreSQL genera los WAL faltantes automáticamente

**24.** ¿Cuál es la "solución óptima" o "combo ganador" para minimizar la ventana de pérdida de datos?

[ ] a) Usar solo Logical Replication
[ ] b) Combinar Streaming Replication con Archivado Continuo (WAL Shipping)
[ ] c) Usar solo almacenamiento compartido
[ ] d) Desactivar el modo Hot Standby

**25.** ¿Qué parámetro se activa en los servidores esclavos para permitir consultas de solo lectura?

[ ] a) Read Only Mode
[ ] b) Hot Standby
[ ] c) Cold Backup
[ ] d) Auto Failover

**26.** El beneficio arquitectónico principal de Hot Standby es:

[ ] a) Permitir escrituras simultáneas en todos los nodos
[ ] b) El balanceo de carga de consultas (SELECT) liberando al maestro
[ ] c) Eliminar la necesidad de replicación
[ ] d) Aumentar el tamaño de los ficheros WAL

**27.** Con Hot Standby, ¿qué tipo de operaciones puede ejecutar la aplicación en los nodos esclavos?

[ ] a) INSERT y DELETE
[ ] b) Únicamente sentencias SELECT (solo lectura)
[ ] c) DROP TABLE
[ ] d) Cualquier operación DML

**28.** ¿En qué versión de PostgreSQL se implementó la Replicación Lógica (Logical Replication)?

[ ] a) PostgreSQL 9.1
[ ] b) PostgreSQL 9.6
[ ] c) PostgreSQL 10
[ ] d) PostgreSQL 13

**29.** La Replicación Lógica identifica los cambios de datos principalmente en función de:

[ ] a) La marca de tiempo (timestamp)
[ ] b) La identidad del dato (generalmente una Primary Key)
[ ] c) El tamaño del bloque físico
[ ] d) El número de conexión activa

**30.** A diferencia de la replicación física, la Replicación Lógica:

[ ] a) Replica bloques byte por byte
[ ] b) Replica los cambios de una tabla específica (granularidad más fina)
[ ] c) Solo funciona en el mismo sistema operativo
[ ] d) No soporta múltiples versiones de PostgreSQL

**31.** El modelo "Publish and Subscribe" en Logical Replication funciona así:

[ ] a) Los publishers extraen datos de los subscribers
[ ] b) Los suscriptores extraen datos únicamente de las publicaciones a las que están vinculados
[ ] c) No requiere ningún tipo de suscripción
[ ] d) Solo permite un único suscriptor por publicación

**32.** ¿Cómo se garantiza la coherencia en la Replicación Lógica?

[ ] a) Aplicando los cambios en orden aleatorio
[ ] b) El suscriptor aplica los datos en el mismo orden que el editor (publisher)
[ ] c) Ignorando el orden de las transacciones
[ ] d) Usando únicamente triggers externos

**33.** ¿Cuál de las siguientes NO es una ventaja de la Replicación Lógica?

[ ] a) Replicar entre diferentes versiones principales de PostgreSQL
[ ] b) Replicar entre distintas plataformas (Linux a Windows)
[ ] c) Requiere versiones y sistemas operativos idénticos
[ ] d) Consolidar múltiples bases de datos en una sola

**34.** En la Matriz Física vs. Lógica, ¿cuál es la granularidad de la replicación **física**?

[ ] a) Nivel de fila individual
[ ] b) Toda la instancia completa de base de datos
[ ] c) Solo el esquema, sin datos
[ ] d) Solo índices

**35.** ¿Cuál herramienta externa gratuita está especializada en topologías Multi-Maestro?

[ ] a) Slony
[ ] b) Bucardo
[ ] c) pgpool
[ ] d) Patroni

**36.** ¿Cuál herramienta externa gratuita está optimizada para arquitecturas Maestro-Esclavo basadas en triggers?

[ ] a) Bucardo
[ ] b) Slony
[ ] c) WAL-G
[ ] d) Barman

**37.** La replicación basada en Triggers tiene como ventaja principal:

[ ] a) Ser más rápida que el WAL en todos los casos
[ ] b) Permitir seleccionar un subconjunto de una o varias tablas para replicar
[ ] c) No requerir conexión de red
[ ] d) Ser el método nativo recomendado desde PG 10

**38.** ¿Cuál de las siguientes opciones corresponde a las técnicas "nativas" del ecosistema de PostgreSQL (según el manual técnico)?

[ ] a) Slony, Bucardo y pgAdmin
[ ] b) WAL Archiving/Shipping, Streaming Replication y Logical Replication
[ ] c) MySQL Replication y Oracle Data Guard
[ ] d) Backup manual y restauración por CSV

**39.** ¿Cuál es la consecuencia final del "ciclo fatal" de desincronización de red descrito en el manual técnico?

[ ] a) El esclavo se actualiza automáticamente sin intervención
[ ] b) Se requiere un costoso reinicio creando un backup base desde cero
[ ] c) El maestro deja de aceptar escrituras
[ ] d) Se activa automáticamente el modo Multi-Maestro

**40.** Con la arquitectura combinada (Streaming + Archivado Continuo), si la red cae temporalmente:

[ ] a) El esclavo pierde toda la información de forma irreversible
[ ] b) El esclavo recupera los WAL faltantes del archivo histórico al reconectarse
[ ] c) Es obligatorio reinstalar PostgreSQL
[ ] d) Se pierde automáticamente la configuración de Hot Standby

---

## 🔑 Hoja de respuestas

| # | Resp. | # | Resp. | # | Resp. | # | Resp. |
|---|---|---|---|---|---|---|---|
| 1 | b | 11 | b | 21 | b | 31 | b |
| 2 | c | 12 | b | 22 | b | 32 | b |
| 3 | b | 13 | b | 23 | b | 33 | c |
| 4 | c | 14 | c | 24 | b | 34 | b |
| 5 | a | 15 | b | 25 | b | 35 | b |
| 6 | b | 16 | c | 26 | b | 36 | b |
| 7 | c | 17 | b | 27 | b | 37 | b |
| 8 | b | 18 | b | 28 | c | 38 | b |
| 9 | b | 19 | b | 29 | b | 39 | b |
| 10 | b | 20 | b | 30 | b | 40 | b |

---

### 📊 Escala de resultados sugerida

| Aciertos (de 40) | Nivel |
|---|---|
| 36 – 40 | 🏆 Dominio experto |
| 28 – 35 | ✅ Aprobado con buen manejo |
| 20 – 27 | ⚠️ Requiere repaso de secciones específicas |
| < 20 | 🔁 Se recomienda repasar todo el material antes de continuar |

---

*Material elaborado con base en las presentaciones "Alta Disponibilidad y Replicación PostgreSQL" (IF-5100, Prof. MSc. Andrés Alberto Cortés Fuentes) y el manual de arquitectura técnica complementario.*
