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

# PARTE 2 · Cuestionario tipo certificación
## Alta Disponibilidad y Replicación en PostgreSQL

> **Instrucciones:** marca con una **`X`** una sola opción por pregunta. Las respuestas están en la *Clave de respuestas* al final. Responde primero, corrige después.

**1. ¿Cuál es el propósito principal de la Alta Disponibilidad (HA) en PostgreSQL?**
- [ ] A) Reducir el tamaño de las bases de datos
- [ ] B) Garantizar la continuidad del negocio en momentos de crisis
- [ ] C) Aumentar la velocidad de las consultas SELECT
- [ ] D) Eliminar la necesidad de copias de seguridad

**2. ¿Qué porcentaje de disponibilidad anual se menciona como meta estándar de la industria?**
- [ ] A) 90.0%
- [ ] B) 95.5%
- [ ] C) 99.9%
- [ ] D) 100%

**3. ¿Qué significa DML?**
- [ ] A) Data Management Language
- [ ] B) Data Manipulation Language / Lenguaje de Manipulación de Datos
- [ ] C) Database Master Log
- [ ] D) Direct Memory Load

**4. ¿Cuáles son las tres operaciones DML que se replican entre bases de datos?**
- [ ] A) SELECT, JOIN, WHERE
- [ ] B) CREATE, ALTER, DROP
- [ ] C) INSERT, UPDATE, DELETE
- [ ] D) COMMIT, ROLLBACK, SAVEPOINT

**5. ¿Qué significa la sigla WAL?**
- [ ] A) Write-Ahead-Log
- [ ] B) Weekly Archive Log
- [ ] C) Web Application Layer
- [ ] D) Write-After-Load

**6. ¿Cuál es el tamaño por defecto de un fichero WAL en PostgreSQL?**
- [ ] A) 8 MB
- [ ] B) 16 MB
- [ ] C) 32 MB
- [ ] D) 64 MB

**7. El proceso de reparación automática de inconsistencias tras una caída súbita del servidor se denomina:**
- [ ] A) ROLLBACK
- [ ] B) VACUUM
- [ ] C) REDO (recuperación progresiva)
- [ ] D) CHECKPOINT forzado

**8. ¿Para qué sirve el archivado de ficheros WAL, además de servir de base para la replicación?**
- [ ] A) Para comprimir la base de datos
- [ ] B) Para PITR (Point in Time Recovery)
- [ ] C) Para generar reportes analíticos
- [ ] D) Para indexar tablas automáticamente

**9. En un esquema de almacenamiento compartido para HA:**
- [ ] A) Cada servidor tiene su propio disco independiente
- [ ] B) Dos equipos comparten el mismo disco físico
- [ ] C) Solo se usa en replicación lógica
- [ ] D) Requiere replicación multi-maestro obligatoriamente

**10. ¿Cuál es el "estándar de la industria" para lograr redundancia operativa según el material?**
- [ ] A) Almacenamiento compartido únicamente
- [ ] B) Replicación (transmisión de operaciones DML)
- [ ] C) Copias de seguridad manuales diarias
- [ ] D) Uso exclusivo de RAID en disco

**11. En una topología Maestro–Esclavo:**
- [ ] A) Todos los nodos pueden escribir simultáneamente
- [ ] B) Solo el nodo maestro procesa escrituras; el esclavo replica
- [ ] C) No existe redundancia de datos
- [ ] D) Se requiere un tercer nodo obligatorio

**12. En una topología Multi-Maestro:**
- [ ] A) Solo un nodo puede recibir consultas de lectura
- [ ] B) Varios nodos pueden escribir y se sincronizan entre sí
- [ ] C) Es idéntica a Maestro-Esclavo
- [ ] D) No es compatible con PostgreSQL

**13. En la replicación asíncrona, el maestro:**
- [ ] A) Espera siempre el acuse de recibo del esclavo antes del COMMIT
- [ ] B) No espera el acuse de recibo del esclavo
- [ ] C) Bloquea todas las escrituras hasta sincronizar
- [ ] D) Nunca permite pérdida de datos

**14. ¿Cuál es la principal ventaja de la replicación síncrona?**
- [ ] A) Máximo rendimiento de escritura
- [ ] B) Menor uso de red
- [ ] C) Consistencia absoluta: los datos están 100% sincronizados
- [ ] D) No requiere configuración de red

**15. ¿Cuál es el principal riesgo de la replicación síncrona?**
- [ ] A) Pérdida garantizada de datos
- [ ] B) Depende críticamente de la latencia y estabilidad de la red
- [ ] C) No permite hacer backups
- [ ] D) Es incompatible con Hot Standby

**16. ¿Desde qué versión de PostgreSQL está disponible el modo síncrono de Streaming Replication?**
- [ ] A) PostgreSQL 8.4
- [ ] B) PostgreSQL 9.0
- [ ] C) PostgreSQL 9.1
- [ ] D) PostgreSQL 10

**17. ¿Desde qué versión de PostgreSQL se introdujo Streaming Replication?**
- [ ] A) PostgreSQL 8.0
- [ ] B) PostgreSQL 9.0
- [ ] C) PostgreSQL 9.5
- [ ] D) PostgreSQL 11

**18. La técnica de "Archivado Continuo" también se conoce como:**
- [ ] A) Hot Standby
- [ ] B) WAL Shipping
- [ ] C) Logical Replication
- [ ] D) Multi-Master Sync

**19. ¿Cuál es el principal inconveniente del Archivado Continuo (WAL Shipping)?**
- [ ] A) No permite recuperación PITR
- [ ] B) El tiempo de pérdida de datos por rotación y transmisión del fichero
- [ ] C) Requiere replicación lógica obligatoriamente
- [ ] D) No es compatible con Hot Standby

**20. ¿Cuáles son los dos modos de enviar ficheros WAL en el Archivado Continuo?**
- [ ] A) Trigger y Vacuum
- [ ] B) Directorio común (WAL Archiving) y a través de la red (Streaming)
- [ ] C) Publish y Subscribe
- [ ] D) Síncrono y Multi-Maestro

**21. ¿Qué mecanismo de transferencia usa Streaming Replication para enviar los cambios?**
- [ ] A) Transferencia de ficheros WAL completos una vez rotados
- [ ] B) Transferencia de registros WAL "al vuelo", sin esperar a llenar el bloque
- [ ] C) Copia manual mediante rsync cada 24 horas
- [ ] D) Exportación en formato CSV

**22. ¿Cuál es el único inconveniente principal de Streaming Replication según el material?**
- [ ] A) Alto overhead en el maestro
- [ ] B) La estabilidad de la propia red (desincronización)
- [ ] C) No soporta modo asíncrono
- [ ] D) No es compatible con PITR

**23. Si el esclavo se desconecta y el maestro recicla (sobrescribe) los WAL necesarios, ¿qué sucede?**
- [ ] A) El esclavo se reconecta automáticamente sin problema
- [ ] B) Es necesario hacer un backup base nuevo y restaurar desde cero
- [ ] C) Los datos se recuperan desde la caché de la aplicación
- [ ] D) PostgreSQL genera los WAL faltantes automáticamente

**24. ¿Cuál es la "solución óptima" o "combo ganador" para minimizar la ventana de pérdida de datos?**
- [ ] A) Usar solo Logical Replication
- [ ] B) Combinar Streaming Replication con Archivado Continuo (WAL Shipping)
- [ ] C) Usar solo almacenamiento compartido
- [ ] D) Desactivar el modo Hot Standby

**25. ¿Qué parámetro se activa en los servidores esclavos para permitir consultas de solo lectura?**
- [ ] A) Read Only Mode
- [ ] B) Hot Standby
- [ ] C) Cold Backup
- [ ] D) Auto Failover

**26. El beneficio arquitectónico principal de Hot Standby es:**
- [ ] A) Permitir escrituras simultáneas en todos los nodos
- [ ] B) El balanceo de carga de consultas (SELECT) liberando al maestro
- [ ] C) Eliminar la necesidad de replicación
- [ ] D) Aumentar el tamaño de los ficheros WAL

**27. Con Hot Standby, ¿qué tipo de operaciones puede ejecutar la aplicación en los nodos esclavos?**
- [ ] A) INSERT y DELETE
- [ ] B) Únicamente sentencias SELECT (solo lectura)
- [ ] C) DROP TABLE
- [ ] D) Cualquier operación DML

**28. ¿En qué versión de PostgreSQL se implementó la Replicación Lógica (Logical Replication)?**
- [ ] A) PostgreSQL 9.1
- [ ] B) PostgreSQL 9.6
- [ ] C) PostgreSQL 10
- [ ] D) PostgreSQL 13

**29. La Replicación Lógica identifica los cambios de datos principalmente en función de:**
- [ ] A) La marca de tiempo (timestamp)
- [ ] B) La identidad del dato (generalmente una Primary Key)
- [ ] C) El tamaño del bloque físico
- [ ] D) El número de conexión activa

**30. A diferencia de la replicación física, la Replicación Lógica:**
- [ ] A) Replica bloques byte por byte
- [ ] B) Replica los cambios de una tabla específica (granularidad más fina)
- [ ] C) Solo funciona en el mismo sistema operativo
- [ ] D) No soporta múltiples versiones de PostgreSQL

**31. El modelo "Publish and Subscribe" en Logical Replication funciona así:**
- [ ] A) Los publishers extraen datos de los subscribers
- [ ] B) Los suscriptores extraen datos únicamente de las publicaciones a las que están vinculados
- [ ] C) No requiere ningún tipo de suscripción
- [ ] D) Solo permite un único suscriptor por publicación

**32. ¿Cómo se garantiza la coherencia en la Replicación Lógica?**
- [ ] A) Aplicando los cambios en orden aleatorio
- [ ] B) El suscriptor aplica los datos en el mismo orden que el editor (publisher)
- [ ] C) Ignorando el orden de las transacciones
- [ ] D) Usando únicamente triggers externos

**33. ¿Cuál de las siguientes NO es una ventaja de la Replicación Lógica?**
- [ ] A) Replicar entre diferentes versiones principales de PostgreSQL
- [ ] B) Replicar entre distintas plataformas (Linux a Windows)
- [ ] C) Requiere versiones y sistemas operativos idénticos
- [ ] D) Consolidar múltiples bases de datos en una sola

**34. En la Matriz Física vs. Lógica, ¿cuál es la granularidad de la replicación física?**
- [ ] A) Nivel de fila individual
- [ ] B) Toda la instancia completa de base de datos
- [ ] C) Solo el esquema, sin datos
- [ ] D) Solo índices

**35. ¿Cuál herramienta externa gratuita está especializada en topologías Multi-Maestro?**
- [ ] A) Slony
- [ ] B) Bucardo
- [ ] C) pgpool
- [ ] D) Patroni

**36. ¿Cuál herramienta externa gratuita está optimizada para arquitecturas Maestro-Esclavo basadas en triggers?**
- [ ] A) Bucardo
- [ ] B) Slony
- [ ] C) WAL-G
- [ ] D) Barman

**37. La replicación basada en Triggers tiene como ventaja principal:**
- [ ] A) Ser más rápida que el WAL en todos los casos
- [ ] B) Permitir seleccionar un subconjunto de una o varias tablas para replicar
- [ ] C) No requerir conexión de red
- [ ] D) Ser el método nativo recomendado desde PG 10

**38. ¿Cuál de las siguientes opciones corresponde a las técnicas "nativas" del ecosistema de PostgreSQL?**
- [ ] A) Slony, Bucardo y pgAdmin
- [ ] B) WAL Archiving/Shipping, Streaming Replication y Logical Replication
- [ ] C) MySQL Replication y Oracle Data Guard
- [ ] D) Backup manual y restauración por CSV

**39. ¿Cuál es la consecuencia final del "ciclo fatal" de desincronización de red?**
- [ ] A) El esclavo se actualiza automáticamente sin intervención
- [ ] B) Se requiere un costoso reinicio creando un backup base desde cero
- [ ] C) El maestro deja de aceptar escrituras
- [ ] D) Se activa automáticamente el modo Multi-Maestro

**40. Con la arquitectura combinada (Streaming + Archivado Continuo), si la red cae temporalmente:**
- [ ] A) El esclavo pierde toda la información de forma irreversible
- [ ] B) El esclavo recupera los WAL faltantes del archivo histórico al reconectarse
- [ ] C) Es obligatorio reinstalar PostgreSQL
- [ ] D) Se pierde automáticamente la configuración de Hot Standby

---

## Clave de respuestas

| # | R | # | R | # | R | # | R |
|---|---|---|---|---|---|---|---|
| 1 | B | 11 | B | 21 | B | 31 | B |
| 2 | C | 12 | B | 22 | B | 32 | B |
| 3 | B | 13 | B | 23 | B | 33 | C |
| 4 | C | 14 | C | 24 | B | 34 | B |
| 5 | A | 15 | B | 25 | B | 35 | B |
| 6 | B | 16 | C | 26 | B | 36 | B |
| 7 | C | 17 | B | 27 | B | 37 | B |
| 8 | B | 18 | B | 28 | C | 38 | B |
| 9 | B | 19 | B | 29 | B | 39 | B |
| 10 | B | 20 | B | 30 | B | 40 | B |

**Escala de resultados:** 36–40 🏆 Dominio experto · 28–35 ✅ Aprobado · 20–27 ⚠️ Repasar secciones · <20 🔁 Repasar todo el material.

---

*Material elaborado con base en las presentaciones "Alta Disponibilidad y Replicación PostgreSQL" (IF-5100, Prof. MSc. Andrés Alberto Cortés Fuentes) y el manual de arquitectura técnica complementario.*
