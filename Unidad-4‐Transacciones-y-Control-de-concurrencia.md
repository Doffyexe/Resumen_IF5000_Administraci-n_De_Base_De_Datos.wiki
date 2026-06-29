# Guía de Estudio — Transacciones y Control de Concurrencia en PostgreSQL

**IF-5100 Administración de Bases de Datos · Universidad de Costa Rica, Sede Liberia**
**Unidad 4 · Transacciones y Control de Concurrencia (COMMIT, ROLLBACK, SAVEPOINT, ACID)**

> Esta guía cubre tres bloques: (1) un **resumen ordenado** de la materia, (2) un **cuestionario tipo certificación** de selección única, y (3) un **examen práctico** con dos escenarios reales (banco y e-commerce), para ejecutar en tu máquina virtual con psql/pgAdmin.

---

# PARTE 1 · Resumen de la Materia

## Idea central: la "burbuja de seguridad"

Fija esta intuición antes de los comandos. Una **transacción** es una **burbuja** que envuelve varias sentencias SQL y las trata como **una sola unidad de trabajo**: o se cumplen **todas**, o no se cumple **ninguna**.

```
   BEGIN  →  [ UPDATE ... ; UPDATE ... ; INSERT ... ]  →  COMMIT  (todo se guarda)
                              │
                              └──────────────────────→  ROLLBACK (todo se descarta)
```

### El problema que resuelve: la transferencia a medias

En una transferencia bancaria, el dinero **no puede desaparecer**. Si se descuenta de la cuenta de Ana pero el sistema falla **antes** de depositarlo en la de Luis, se pierde la integridad del sistema (los $200 se evaporan en el "vacío digital"). La transacción garantiza que **ambos** pasos ocurran, o **ninguno**.

> **La regla absoluta — "Todo o Nada":** o la operación cruza completa hasta su destino, o el sistema la devuelve intacta a su punto de origen. No hay estados intermedios persistentes.

---

## 1. Las cuatro propiedades ACID

Para que un sistema sea confiable frente a fallos, cortes de energía o errores humanos, cada transacción se sostiene sobre estas cuatro leyes:

| Propiedad | Significado | Frase clave |
|-----------|-------------|-------------|
| **A**tomicidad | Todo el proceso se realiza correctamente o no se hace nada | "Todo o nada" |
| **C**onsistencia | Los datos siempre cumplen las reglas y restricciones de la BD | "Siempre válido" |
| **A**islamiento (Isolation) | Las transacciones en curso no interfieren entre sí | "No se estorban" |
| **D**urabilidad | Una vez confirmados, los cambios son permanentes y no se pierden | "Para siempre" |

> Truco para recordar: **A-C-I-D** = Atomicidad, Consistencia, Isolation (Aislamiento), Durabilidad.

---

## 2. Los tres comandos de control

| Comando | Qué hace | Analogía |
|---------|----------|----------|
| **BEGIN** | Punto de partida: inicia formalmente una nueva transacción | Abrir el contenedor |
| **COMMIT** | Guarda permanentemente todos los cambios; acción **irreversible** | Guardar documento |
| **ROLLBACK** | Revierte todos los cambios desde el último `BEGIN` | Deshacer (Ctrl+Z) |

### Características de COMMIT

- **Permanencia:** hace todos los cambios permanentes.
- **Irreversible:** no se pueden deshacer una vez ejecutado.
- **Confirmación:** se usa cuando se tiene **plena confianza** en la transacción.
- **Consistencia:** mantiene la coherencia de los datos.

### Características de ROLLBACK

- **Revertir:** cancela todos los cambios realizados pero **aún no confirmados**.
- **Gestión de errores:** ayuda cuando se comete un error durante la transacción.
- **Fiabilidad:** mantiene la base estable y confiable.
- **Limitado:** solo deshace acciones realizadas **después del último COMMIT** (lo ya confirmado no se puede deshacer con ROLLBACK).

> **Resolución binaria:** el final de toda transacción se decide de forma binaria. ¿Hubo error durante la ejecución? **Sí → ROLLBACK** (datos descartados, estado restaurado). **No → COMMIT** (datos guardados permanentemente).

---

## 3. El aislamiento en acción: "el muro de cristal"

Esta es una de las ideas que más se evalúa. **Hasta que no se ejecute COMMIT, los cambios de una transacción son invisibles para las demás sesiones.** Viven en una "dimensión paralela".

```
   Sesión 1 (Ejecutor)                 Sesión 2 (Observador)
   BEGIN;                              SELECT * FROM cuentas;
   UPDATE cuentas SET saldo=900
     WHERE nombre='Ana';
   → ve: Ana = 900                     → ve: Ana = 1000   (¡todavía!)
   (falta el COMMIT)
```

> Para el mundo exterior, las alteraciones **simplemente no existen aún**. Solo tras el `COMMIT` de la Sesión 1, la Sesión 2 verá `Ana = 900`. Este es el aislamiento (la "I" de ACID) en la práctica.

---

## 4. SAVEPOINT: el "punto de control" intermedio

En transacciones complejas, no siempre quieres perder **todo** el progreso por un solo error. `SAVEPOINT` crea un punto de control intermedio que permite un **rollback parcial**: deshace los errores recientes mientras conserva las operaciones iniciales.

```sql
BEGIN;
  INSERT INTO cuentas (nombre, saldo) VALUES ('Pedro', 300);
  SAVEPOINT punto1;                       -- ancla
  UPDATE cuentas SET saldo = saldo - 50 WHERE nombre = 'Pedro';
  UPDATE cuentas SET saldo = saldo + 50 WHERE nombre = 'MariaX';  -- error
  ROLLBACK TO punto1;                     -- deshace solo lo posterior al savepoint
COMMIT;
```

| Instrucción | Efecto |
|-------------|--------|
| `SAVEPOINT nombre;` | Marca un punto de control dentro de la transacción |
| `ROLLBACK TO nombre;` | Regresa la transacción a ese punto, deshaciendo solo lo **posterior** |

> **Resultado del ejemplo:** se mantiene la inserción de Pedro (anterior al savepoint), pero se deshacen las dos operaciones `UPDATE` (posteriores). Luego el `COMMIT` confirma lo que quedó. **Clave:** `ROLLBACK TO` solo revierte lo ejecutado **después** del savepoint; lo anterior permanece.

---

## 5. El modo Autocommit

Por defecto, PostgreSQL opera en **modo autocommit**: cada sentencia individual se ejecuta y se guarda **inmediatamente**. Es una opción **a nivel de cliente** y está **activada por defecto**.

### En la consola (psql)

```sql
\set AUTOCOMMIT off      -- deshabilitar: ahora requiere COMMIT explícito
\set AUTOCOMMIT on       -- habilitar: volver al comportamiento por defecto
\echo :AUTOCOMMIT        -- verificar el estado actual (on/off)
```

> Con autocommit **apagado**, en cuanto ejecutas un `INSERT`/`UPDATE` se inicia **automáticamente** una transacción; debes escribir `COMMIT;` para guardar o `ROLLBACK;` para cancelar.

### En pgAdmin 4

- **Temporal (pestaña actual):** en la barra del *Query Tool* hay un botón **"Auto-commit?"** (icono de rayo/candado). Clic para apagar o encender.
- **Permanente:** menú **File → Preferences → Query Tool → Options**, casilla **"Auto-commit?"**, marcar/desmarcar y **Save**.

### El "truco universal": transacciones explícitas

La forma más segura y portable de "apagar" el autocommit temporalmente es **abrir una transacción a mano** con `BEGIN`:

```sql
BEGIN;                                       -- aquí se "apaga" el autocommit
  UPDATE usuarios SET estado = 'activo';
COMMIT;                                       -- o ROLLBACK; si te equivocaste
```

> Al usar `BEGIN`, PostgreSQL **ignora el autocommit** hasta que se cierre la transacción con `COMMIT` o `ROLLBACK`. Funciona en cualquier entorno aunque no recuerdes los comandos específicos.

---

## 6. Ciclo de vida completo (mapa mental)

```
        BEGIN
          │
          ▼
   Operaciones SQL  ←──┐
          │           │ (opcional)
          │       SAVEPOINT
          ▼
   ¿Error durante la ejecución?
       │              │
      Sí             No
       ▼              ▼
   ROLLBACK        COMMIT
 (descartado)   (guardado permanente)
```

> Todo ecosistema relacional opera bajo este flujo: el viaje de los datos inicia con la **apertura** del contenedor (`BEGIN`) y culmina en una **decisión binaria** de persistencia (`COMMIT`) o descarte (`ROLLBACK`).

---

# PARTE 2 · Cuestionario tipo certificación

> **Instrucciones:** marca con una **`X`** una sola opción por pregunta. Las respuestas están en la *Clave de respuestas* al final. Responde primero, corrige después.

**1. ¿Qué es una transacción en una base de datos?**
- [ ] A) Una copia de seguridad
- [ ] B) Un conjunto de sentencias SQL que se ejecutan como una única unidad lógica de trabajo
- [ ] C) Un tipo de índice
- [ ] D) Un usuario con permisos especiales

**2. El principio fundamental de una transacción es:**
- [ ] A) "Lo más rápido posible"
- [ ] B) "Todo o nada"
- [ ] C) "Solo lectura"
- [ ] D) "Primero en entrar, primero en salir"

**3. ¿Qué comando inicia formalmente una transacción?**
- [ ] A) START
- [ ] B) OPEN
- [ ] C) BEGIN
- [ ] D) COMMIT

**4. ¿Qué comando guarda permanentemente los cambios de una transacción?**
- [ ] A) SAVE
- [ ] B) COMMIT
- [ ] C) ROLLBACK
- [ ] D) PERSIST

**5. ¿Qué comando revierte todos los cambios desde el inicio de la transacción?**
- [ ] A) UNDO
- [ ] B) CANCEL
- [ ] C) ROLLBACK
- [ ] D) RESET

**6. La 'A' de ACID corresponde a:**
- [ ] A) Acceso
- [ ] B) Atomicidad
- [ ] C) Autenticación
- [ ] D) Autorización

**7. La propiedad de Consistencia garantiza que:**
- [ ] A) Las transacciones sean rápidas
- [ ] B) Los datos siempre cumplan las reglas y restricciones de la base de datos
- [ ] C) Solo un usuario acceda a la vez
- [ ] D) Los índices estén actualizados

**8. La propiedad de Aislamiento (Isolation) significa que:**
- [ ] A) Los datos se cifran
- [ ] B) Las transacciones en curso no interfieren entre sí
- [ ] C) La base se respalda automáticamente
- [ ] D) Solo el superusuario puede escribir

**9. La propiedad de Durabilidad asegura que:**
- [ ] A) Una vez confirmados, los cambios son permanentes y no se pierden
- [ ] B) Las transacciones duran poco tiempo
- [ ] C) Los datos caducan tras 24 horas
- [ ] D) Se puede deshacer cualquier COMMIT

**10. Una característica clave de COMMIT es que:**
- [ ] A) Es reversible en cualquier momento
- [ ] B) Es irreversible una vez ejecutado
- [ ] C) Solo afecta a la sesión actual sin guardar
- [ ] D) Borra la base de datos

**11. ROLLBACK está "limitado" porque:**
- [ ] A) Solo funciona en pgAdmin
- [ ] B) Solo puede deshacer acciones realizadas después del último COMMIT
- [ ] C) Solo deshace un comando a la vez
- [ ] D) No funciona con UPDATE

**12. En el "muro de cristal" (aislamiento), si la Sesión 1 hace `UPDATE` sin COMMIT y la Sesión 2 consulta la tabla, la Sesión 2 ve:**
- [ ] A) El valor ya modificado
- [ ] B) El valor original (los cambios aún no son visibles)
- [ ] C) Un error
- [ ] D) La tabla vacía

**13. ¿Cuándo se vuelven visibles para otras sesiones los cambios de una transacción?**
- [ ] A) Inmediatamente al ejecutar el UPDATE
- [ ] B) Al ejecutar BEGIN
- [ ] C) Solo después de ejecutar COMMIT
- [ ] D) Nunca

**14. ¿Qué permite SAVEPOINT?**
- [ ] A) Guardar la base de datos en disco
- [ ] B) Hacer un rollback parcial dentro de una misma transacción
- [ ] C) Crear un respaldo
- [ ] D) Cerrar la sesión

**15. Tras `ROLLBACK TO punto1;`, ¿qué operaciones se deshacen?**
- [ ] A) Todas las de la transacción
- [ ] B) Solo las ejecutadas después del SAVEPOINT punto1
- [ ] C) Solo las ejecutadas antes del SAVEPOINT
- [ ] D) Ninguna

**16. En el ejemplo de SAVEPOINT con Pedro, tras `ROLLBACK TO punto1` y `COMMIT`, el resultado es:**
- [ ] A) Se pierde todo
- [ ] B) Se mantiene la inserción de Pedro y se deshacen las operaciones posteriores al savepoint
- [ ] C) Se deshace la inserción de Pedro
- [ ] D) Nada se guarda

**17. Por defecto, PostgreSQL opera en modo:**
- [ ] A) Autocommit (cada sentencia se guarda inmediatamente)
- [ ] B) Transacción manual obligatoria
- [ ] C) Solo lectura
- [ ] D) Sin commit

**18. ¿Qué comando de psql deshabilita el autocommit?**
- [ ] A) `SET autocommit = false;`
- [ ] B) `\set AUTOCOMMIT off`
- [ ] C) `DISABLE AUTOCOMMIT;`
- [ ] D) `\autocommit off`

**19. ¿Qué comando de psql verifica el estado del autocommit?**
- [ ] A) `\echo :AUTOCOMMIT`
- [ ] B) `\show autocommit`
- [ ] C) `SELECT autocommit;`
- [ ] D) `\status`

**20. El autocommit en PostgreSQL es una opción a nivel de:**
- [ ] A) Servidor, para todos los usuarios
- [ ] B) Cliente, y está activada por defecto
- [ ] C) Tabla
- [ ] D) Columna

**21. El "truco universal" para apagar el autocommit temporalmente es:**
- [ ] A) Reiniciar el servidor
- [ ] B) Abrir una transacción explícita con BEGIN
- [ ] C) Borrar la tabla
- [ ] D) Cerrar pgAdmin

**22. Al usar `BEGIN`, PostgreSQL:**
- [ ] A) Activa el autocommit
- [ ] B) Ignora el autocommit hasta que se cierre la transacción
- [ ] C) Reinicia la base de datos
- [ ] D) Bloquea a todos los usuarios

**23. En pgAdmin 4, el autocommit se controla a nivel de:**
- [ ] A) La ventana de consultas (Query Tool)
- [ ] B) El sistema operativo
- [ ] C) Cada tabla individual
- [ ] D) El archivo de configuración del servidor

**24. ¿Qué decisión binaria cierra toda transacción?**
- [ ] A) SELECT o INSERT
- [ ] B) COMMIT (sin error) o ROLLBACK (con error)
- [ ] C) BEGIN o END
- [ ] D) GRANT o REVOKE

**25. En la transacción exitosa del caso bancario (Ana → Luis, $200), tras el COMMIT:**
- [ ] A) Ana queda con 1000 y Luis con 500
- [ ] B) Ana queda con 800 y Luis con 700
- [ ] C) Se pierden los $200
- [ ] D) No cambia nada

**26. En la transacción fallida (UPDATE a 'LuisX' inexistente seguido de ROLLBACK), el resultado es:**
- [ ] A) Ana pierde $200
- [ ] B) No se realiza ningún cambio; las cuentas quedan intactas
- [ ] C) Se crea la cuenta LuisX
- [ ] D) La base se corrompe

**27. La analogía de COMMIT en la vida real es:**
- [ ] A) Deshacer (Ctrl+Z)
- [ ] B) Guardar documento
- [ ] C) Cerrar sin guardar
- [ ] D) Imprimir

**28. La analogía de ROLLBACK en la vida real es:**
- [ ] A) Guardar documento
- [ ] B) Deshacer (Ctrl+Z)
- [ ] C) Abrir archivo
- [ ] D) Copiar

**29. Si cierras la conexión antes de ejecutar COMMIT, los cambios de la transacción:**
- [ ] A) Se guardan igual
- [ ] B) No afectan a ninguna relación de la base de datos
- [ ] C) Se guardan a la mitad
- [ ] D) Generan un respaldo automático

**30. En el ejercicio de e-commerce, `ROLLBACK TO cobro;` se ejecuta porque:**
- [ ] A) El cliente canceló el pedido
- [ ] B) El banco rechazó la tarjeta por fondos insuficientes
- [ ] C) Se acabó el inventario
- [ ] D) El servidor se apagó

**31. La restricción `CHECK (saldo >= 0)` en la tabla `clientes` es un ejemplo de la propiedad ACID de:**
- [ ] A) Atomicidad
- [ ] B) Consistencia
- [ ] C) Aislamiento
- [ ] D) Durabilidad

**32. Una transacción "empaqueta varios pasos en una operación" de forma que:**
- [ ] A) Se ejecute el más rápido primero
- [ ] B) Se completen todos o ninguno
- [ ] C) Cada paso se guarde por separado
- [ ] D) Solo se ejecute el último paso

**33. Los estados intermedios entre los pasos de una transacción:**
- [ ] A) Son visibles para todas las sesiones
- [ ] B) No son visibles para otras transacciones simultáneas
- [ ] C) Se guardan en disco inmediatamente
- [ ] D) Se publican en un log público

**34. ¿Cuál de estas NO es una característica clave de COMMIT?**
- [ ] A) Permanencia
- [ ] B) Irreversibilidad
- [ ] C) Reversibilidad en cualquier momento
- [ ] D) Consistencia de datos

**35. En el caso bancario, el comando `GRANT SELECT, INSERT ON cuentas TO a_cortes;` indica que el usuario a_cortes:**
- [ ] A) Es superusuario
- [ ] B) Puede leer e insertar en la tabla cuentas, pero no actualizar ni borrar
- [ ] C) Puede hacer cualquier cosa
- [ ] D) No tiene ningún permiso

**36. En el flujo del ciclo de vida, SAVEPOINT es:**
- [ ] A) Obligatorio en toda transacción
- [ ] B) Un paso opcional dentro de las operaciones SQL
- [ ] C) Lo mismo que COMMIT
- [ ] D) El primer comando de toda transacción

**37. ¿Por qué los cambios de una transacción sin COMMIT "viven en una dimensión paralela"?**
- [ ] A) Por la propiedad de Durabilidad
- [ ] B) Por la propiedad de Aislamiento
- [ ] C) Por la propiedad de Atomicidad
- [ ] D) Por el autocommit

**38. Después de un COMMIT, ¿puede un ROLLBACK deshacer esos cambios ya confirmados?**
- [ ] A) Sí, siempre
- [ ] B) No, ROLLBACK solo deshace lo no confirmado desde el último COMMIT
- [ ] C) Sí, pero solo en pgAdmin
- [ ] D) Sí, dentro de las 24 horas

---

# PARTE 3 · Examen Práctico

> **Entorno:** máquina virtual con PostgreSQL y acceso a psql/pgAdmin. **Necesitarás abrir dos sesiones** para el ejercicio de aislamiento. Documenta cada paso con el comando y su salida (transcripción o captura).
>
> Sugerencia: activa `\timing` y verifica el autocommit con `\echo :AUTOCOMMIT` al inicio.

## Escenario 1 — Caso bancario (BEGIN, COMMIT, ROLLBACK, aislamiento)

### Bloque A — Preparación

**A1.** Crea la base, la tabla y el estado inicial:
```sql
CREATE DATABASE banco;
\c banco
CREATE TABLE cuentas (
  id SERIAL PRIMARY KEY,
  nombre VARCHAR(50),
  saldo NUMERIC
);
INSERT INTO cuentas (nombre, saldo) VALUES ('Ana', 1000), ('Luis', 500);
```

**A2.** Crea un usuario de prueba con permisos acotados y comenta qué puede y qué NO puede hacer:
```sql
CREATE USER a_cortes WITH PASSWORD 'linux';
GRANT CONNECT ON DATABASE banco TO a_cortes;
GRANT USAGE ON SCHEMA public TO a_cortes;
GRANT SELECT, INSERT ON cuentas TO a_cortes;
```

### Bloque B — Transacción exitosa (COMMIT)

**B3.** Ejecuta la transferencia de $200 de Ana a Luis dentro de una transacción y confírmala:
```sql
BEGIN;
  UPDATE cuentas SET saldo = saldo - 200 WHERE nombre = 'Ana';
  UPDATE cuentas SET saldo = saldo + 200 WHERE nombre = 'Luis';
COMMIT;
SELECT * FROM cuentas;
```
Verifica que Ana = 800 y Luis = 700. Relaciona el resultado con la **Atomicidad**.

### Bloque C — Transacción fallida (ROLLBACK)

**C4.** Ejecuta una transferencia con un error intencional (cuenta destino `'LuisX'` inexistente) y revierte:
```sql
BEGIN;
  UPDATE cuentas SET saldo = saldo - 200 WHERE nombre = 'Ana';
  UPDATE cuentas SET saldo = saldo + 200 WHERE nombre = 'LuisX';
ROLLBACK;
SELECT * FROM cuentas;
```

**C5.** **Análisis:** ¿Quedó Ana con 600? Explica por qué el `ROLLBACK` protege la integridad y por qué dejar el primer `UPDATE` aplicado sin el segundo habría sido un desastre (relaciónalo con "la transferencia a medias").

### Bloque D — El muro de cristal (aislamiento, dos sesiones)

**D6.** En la **Sesión 1**, ejecuta sin confirmar:
```sql
BEGIN;
UPDATE cuentas SET saldo = saldo - 100 WHERE nombre = 'Ana';
SELECT * FROM cuentas;   -- ¿qué ve la Sesión 1?
```

**D7.** En una **Sesión 2** (otra terminal/Query Tool), ejecuta:
```sql
SELECT * FROM cuentas;   -- ¿qué ve la Sesión 2?
```

**D8.** **Pregunta clave:** ¿Coinciden los saldos de Ana entre ambas sesiones? Explica por qué, nombrando la propiedad ACID responsable.

**D9.** Vuelve a la Sesión 1, ejecuta `COMMIT;` y repite el `SELECT` en la Sesión 2. ¿Qué cambió y por qué?

## Escenario 2 — E-commerce y control de inventario (SAVEPOINT, ROLLBACK TO)

### Bloque E — Preparación del entorno

**E10.** Crea la estructura de tablas (incluye restricciones `CHECK` y `DEFAULT`):
```sql
DROP TABLE IF EXISTS logs;
DROP TABLE IF EXISTS clientes;
DROP TABLE IF EXISTS inventario;
DROP TABLE IF EXISTS pedidos;

CREATE TABLE pedidos (
  id INT PRIMARY KEY,
  cliente VARCHAR(50) NOT NULL,
  estado VARCHAR(30) DEFAULT 'NUEVO'
);
CREATE TABLE inventario (
  producto VARCHAR(50) PRIMARY KEY,
  cantidad INT NOT NULL CHECK (cantidad >= 0)
);
CREATE TABLE clientes (
  nombre VARCHAR(50) PRIMARY KEY,
  saldo NUMERIC NOT NULL CHECK (saldo >= 0)
);
CREATE TABLE logs (
  id SERIAL PRIMARY KEY,
  evento VARCHAR(100) NOT NULL,
  fecha TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO clientes (nombre, saldo) VALUES ('Carlos', 50000);
INSERT INTO inventario (producto, cantidad) VALUES ('TV', 5);
```

### Bloque F — La compra con cobro fallido

**F11.** Ejecuta el flujo completo de compra. El banco rechaza la tarjeta, así que se usa `ROLLBACK TO` para deshacer **solo** el cobro:
```sql
BEGIN;
  INSERT INTO pedidos (id, cliente) VALUES (999, 'Carlos');           -- Paso 2
  UPDATE inventario SET cantidad = cantidad - 1 WHERE producto = 'TV'; -- Paso 3
  SAVEPOINT cobro;                                                     -- Paso 4
  UPDATE clientes SET saldo = saldo - 45000 WHERE nombre = 'Carlos';  -- Paso 5
  INSERT INTO logs (evento) VALUES ('Intento de cobro');              -- Paso 6
  ROLLBACK TO cobro;   -- Paso 7: el banco rechaza la tarjeta
  UPDATE pedidos SET estado = 'PENDIENTE' WHERE id = 999;             -- Paso 8
  INSERT INTO logs (evento) VALUES ('Fallo de cobro');               -- Paso 9
COMMIT;                                                                -- Paso 10
```

### Bloque G — Verificación y análisis del estado final

**G12.** Consulta el estado final de las cuatro tablas:
```sql
SELECT * FROM pedidos;
SELECT * FROM inventario;
SELECT * FROM clientes;
SELECT * FROM logs;
```

**G13.** Completa esta tabla de rastreo, justificando cada valor:

| Tabla | Estado final esperado | ¿Por qué? |
|-------|----------------------|-----------|
| `pedidos` (id 999) | estado = ? | … |
| `clientes` (Carlos) | saldo = ? | … |
| `logs` | ¿qué eventos quedan? | … |
| `inventario` (TV) | cantidad = ? | … |

**G14.** **Pregunta de análisis crítico (clave):** El `SAVEPOINT cobro` se colocó **después** del descuento de inventario (Paso 3). Tras el `ROLLBACK TO cobro` y el `COMMIT`, ¿el inventario de TV volvió a 5 o quedó en 4? Dado que el objetivo del negocio era *no perder inventario por un cobro fallido*, ¿el savepoint está bien ubicado? ¿Dónde debería colocarse (o cómo reordenar los pasos) para que un cobro rechazado **sí** restaure el inventario? Propón la corrección.

**G15.** **Pregunta sobre el log:** ¿Por qué el evento `'Intento de cobro'` **no** aparece en la tabla final pero `'Fallo de cobro'` **sí**? Relaciónalo con la posición de cada `INSERT` respecto al `SAVEPOINT` y al `ROLLBACK TO`.

## Escenario 3 — Autocommit

**H16.** En psql, verifica el estado actual del autocommit y luego deshabilítalo:
```sql
\echo :AUTOCOMMIT
\set AUTOCOMMIT off
```

**H17.** Con autocommit apagado, ejecuta un `UPDATE` sobre `cuentas` (o `clientes`) y, **sin** hacer COMMIT, ábrelo desde otra sesión para confirmar que no se ve. Luego decide entre `COMMIT;` o `ROLLBACK;` y observa el efecto.

**H18.** Reactiva el autocommit y verifica:
```sql
\set AUTOCOMMIT on
\echo :AUTOCOMMIT
```

**H19.** **Pregunta:** explica con tus palabras la diferencia entre (a) deshabilitar el autocommit con `\set AUTOCOMMIT off` y (b) usar el "truco universal" de abrir `BEGIN ... COMMIT`. ¿Cuándo preferirías cada uno?

## Bloque I — Limpieza

**I20.** Elimina las tablas y, si lo deseas, las bases de datos de práctica. Documenta los comandos.

---

### Criterios de evaluación sugeridos

| Criterio | Peso |
|----------|:----:|
| Uso correcto de BEGIN/COMMIT/ROLLBACK y SAVEPOINT/ROLLBACK TO | 30% |
| Demostración y explicación del aislamiento (dos sesiones) | 20% |
| Rastreo del estado final y análisis crítico del SAVEPOINT (G13–G15) | 25% |
| Manejo del autocommit (psql y/o pgAdmin) | 15% |
| Orden, documentación y limpieza | 10% |

---

# Clave de respuestas (Cuestionario)

> Revisa solo después de haber respondido todo.

| # | R | # | R | # | R | # | R |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | B | 11 | B | 21 | B | 31 | B |
| 2 | B | 12 | B | 22 | B | 32 | B |
| 3 | C | 13 | C | 23 | A | 33 | B |
| 4 | B | 14 | B | 24 | B | 34 | C |
| 5 | C | 15 | B | 25 | B | 35 | B |
| 6 | B | 16 | B | 26 | B | 36 | B |
| 7 | B | 17 | A | 27 | B | 37 | B |
| 8 | B | 18 | B | 28 | B | 38 | B |
| 9 | A | 19 | A | 29 | B |   |   |
| 10 | B | 20 | B | 30 | B |   |   |

**Escala de autoevaluación:** 35–38 excelente · 29–34 bueno · 23–28 repasa las secciones 3 (aislamiento), 4 (SAVEPOINT) y 5 (autocommit) · menos de 23, vuelve al resumen completo antes del práctico.

> **Solución del análisis G14 (para el instructor):** como el `SAVEPOINT cobro` se ubica **después** del `UPDATE inventario` (Paso 3), el `ROLLBACK TO cobro` **no** restaura el inventario: la TV queda en **4**, aunque el cobro falló. Para proteger realmente el inventario, el `SAVEPOINT` debería colocarse **antes** del descuento de inventario (o mover el descuento de inventario a después del savepoint, junto con el cobro), de modo que un `ROLLBACK TO` revierta tanto el cobro como el apartado de inventario. Es un excelente punto para discutir el **diseño** de los puntos de control, no solo su sintaxis.
