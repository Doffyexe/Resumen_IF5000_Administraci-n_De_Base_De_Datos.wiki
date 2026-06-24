**IF-5100 Administración de Bases de Datos · Universidad de Costa Rica, Sede Liberia**
**Unidad 4 · Control de Concurrencia — Índices**

> Esta guía cubre tres bloques: (1) un **resumen ordenado** de la materia, (2) un **cuestionario tipo certificación** de selección única, y (3) un **examen práctico** basado en la demostración con `EXPLAIN ANALYZE`, para ejecutar en tu máquina virtual con psql/pgAdmin (instalación nativa o contenedor Docker).

---

# PARTE 1 · Resumen de la Materia

## Idea central: ¿qué es y para qué sirve un índice?

Antes de los tipos y comandos, fija esta intuición. Un índice es **un atajo ordenado** hacia las filas de una tabla. En lugar de revisar la tabla entera fila por fila, el motor consulta el índice y salta directo a lo que busca.

```
   Sin índice:  el motor recorre TODA la tabla   → Seq Scan (escaneo secuencial)
   Con índice:  el motor salta al dato buscado    → Index Scan / Bitmap Index Scan
```

### Definición formal

Un índice es **un objeto más de la base de datos**, vinculado a una tabla, formado por **una o más columnas** y por un **puntero** a la fila que representa.

| Característica | Detalle |
|----------------|---------|
| Vínculo | Pertenece a una tabla concreta |
| Composición | Una o varias columnas + puntero a la fila |
| Orden | Las filas del índice mantienen un **orden** definido por un **algoritmo** |
| Mantenimiento | El orden se conserva también al **eliminar** y **actualizar** las columnas indexadas |

> Cuando insertas una fila, en la **tabla** se graba en cualquier lugar libre del fichero físico; pero en el **índice**, el valor de la columna indexada se coloca en su **posición ordenada** según el algoritmo.

---

## 1. El costo de los índices (no son gratis)

Un punto que el examen suele evaluar: indexar tiene **ventajas y desventajas**.

| Beneficio | Costo |
|-----------|-------|
| Acelera las búsquedas (evita el escaneo secuencial completo) | Hace **más lentas** las operaciones `INSERT`, `DELETE` y los `UPDATE` sobre columnas indexadas (hay que mantener tabla **e** índice) |
| Útil sobre todo en **tablas grandes** | El índice **ocupa espacio físico** (su tamaño no es despreciable) |

> **Conclusión pedagógica:** tener los índices **adecuados** compensa con creces estos inconvenientes, pero indexar "todo por si acaso" penaliza la escritura y desperdicia espacio. La clave es indexar las columnas que realmente se usan en filtros y uniones.

---

## 2. Cómo funciona el planificador (query planner)

El **planificador de consultas** decide, según la consulta y los operadores usados, si conviene usar un índice o hacer un escaneo secuencial.

- Sin índice → **escaneo secuencial** (Seq Scan): lee la tabla completa. Caro en tablas grandes.
- Con un índice **apropiado para el operador** de la consulta → usa el índice.

Por eso cada tipo de índice "sirve" solo para ciertos operadores: si tu consulta usa un operador que el índice no soporta, el planificador lo ignorará.

---

## 3. Tipos de índices y sus operadores

Esta es la tabla más importante de la unidad. Memoriza **qué resuelve cada uno** y **con qué operadores**.

| Tipo | Idea clave | Operadores que soporta | Caso ideal |
|------|-----------|------------------------|------------|
| **B-Tree** | El **predeterminado**. Árbol balanceado y ordenado. | `<` `<=` `=` `>=` `>` `BETWEEN` `IN` `IS / IS NOT NULL` | Igualdades y **rangos**; la mayoría de los casos |
| **Hash** | Guarda un **código hash de 32 bits** del valor. | Solo `=` (igualdad simple) | Búsquedas exactas por igualdad |
| **GiST** | No es un índice "al uso", sino una **infraestructura** extensible por clase de operador. | `<<` `&<` `&>` `>>` `<<\|` `&<\|` `\|&>` `\|>>` `@>` `<@` `-=` `&&` | Datos **geométricos 2D**; p. ej. "lugares más cercanos a un punto" |
| **SP-GiST** | Infraestructura para búsquedas particionadas (Space-Partitioned GiST). | `<<` `>>` `~=` `<@` `<<\|` `\|>>` | Estructuras particionadas/no balanceadas |
| **GIN** | **Índice invertido**: una entrada por cada valor de componente. | `<@` `@>` `=` `&&` | Datos con **múltiples componentes** (p. ej. **arreglos/arrays**, búsqueda de texto) |
| **BRIN** | **Block Range Index**: guarda resúmenes (mín/máx) por **bloques físicos**. | `<` `<=` `=` `>=` `>` | Columnas **ordenadas linealmente** con el orden físico (p. ej. fechas/IDs secuenciales) |

### Notas que distinguen a cada tipo

- **B-Tree** es el que se crea si **no indicas el algoritmo** explícitamente.
- **Hash** *solo* sirve para `=`. Si la consulta usa un rango, no lo usa.
- **GiST** y **SP-GiST** son **infraestructuras** que admiten muchas estrategias de indexación; GiST es el típico para datos espaciales/geográficos.
- **GIN** se llama "invertido" porque tiene una entrada **separada por cada valor de componente**; brilla cuando pruebas la **presencia** de un valor dentro de un dato compuesto.
- **BRIN** es el **más pequeño y eficiente en espacio**: en vez de un valor por fila, guarda un **par (mín, máx) por cada conjunto de n filas** (las que caben en un bloque). Es óptimo cuando el orden de la columna coincide con el orden físico de las filas.

---

## 4. Comandos de creación, borrado e inspección

### Crear

```sql
-- B-Tree (por defecto, no se indica el tipo)
CREATE INDEX test_idx ON test (id);

-- Especificando el algoritmo con USING
CREATE INDEX test_name_idx_hash ON test USING hash (name);
CREATE INDEX test_name_idx_brin ON test USING brin (id);
-- También: USING gist (...), USING spgist (...), USING gin (...)
```

### Borrar

```sql
DROP INDEX nombre;
```

### Inspeccionar

```sql
\dti+    -- lista los índices existentes y su TAMAÑO
```

> `\dti+` combina **d**isplay + **t**ablas + **i**ndices, con `+` para ver detalles como el tamaño. Es tu herramienta para comparar cuánto ocupa cada tipo de índice.

---

## 5. Medir el rendimiento con `EXPLAIN ANALYZE`

`EXPLAIN ANALYZE` **ejecuta** la consulta y devuelve el plan real con tiempos y costos. Es la forma de **probar objetivamente** si un índice ayudó.

```sql
EXPLAIN ANALYZE SELECT * FROM test WHERE id > 100 AND id <= 150;
```

### Qué mirar en la salida

| Señal en el plan | Qué significa |
|------------------|---------------|
| `Seq Scan` | Escaneo secuencial: **no** se usó índice |
| `Index Scan` / `Bitmap Index Scan` | Se **usó** un índice |
| `Execution Time` | Tiempo real de ejecución (compáralo antes/después de indexar) |
| `cost=...` | Estimación del planificador |

> **Método de la demostración:** ejecutas la consulta **antes** de crear el índice y anotas el tiempo; creas el índice; ejecutas **otra vez** la misma consulta; comparas. La diferencia evidencia el efecto del índice. (Consejo: activa `\timing` para ver tiempos también.)

---

## 6. Resumen visual de decisión

¿Qué índice elegir? Una guía rápida:

| Si tu consulta… | Considera… |
|------------------|-----------|
| Filtra por igualdad y rangos (`=`, `<`, `>`, `BETWEEN`) | **B-Tree** (default, casi siempre) |
| Filtra **solo** por igualdad exacta | **Hash** |
| Trabaja con datos **geométricos / geográficos** | **GiST** (o SP-GiST) |
| Busca dentro de **arrays / documentos / texto** | **GIN** |
| Tiene una columna **naturalmente ordenada** y una tabla enorme donde importa el espacio | **BRIN** |

---

# PARTE 2 · Cuestionario tipo certificación

> **Instrucciones:** marca con una **`X`** una sola opción por pregunta. Las respuestas correctas están al final, en la *Clave de respuestas*. Responde primero, corrige después.

**1. ¿Qué es un índice en PostgreSQL?**
- [ ] A) Una copia de seguridad de la tabla
- [ ] B) Un objeto de la base de datos, vinculado a una tabla, con columnas y un puntero a la fila
- [ ] C) Una vista materializada
- [ ] D) Un tipo de dato

**2. ¿Qué mantienen siempre ordenado las filas dentro de un índice?**
- [ ] A) El orden de inserción físico
- [ ] B) Un orden definido por algún algoritmo
- [ ] C) El orden alfabético del nombre de la tabla
- [ ] D) Nada, están desordenadas

**3. ¿Qué ocurre con una búsqueda en una tabla SIN índice?**
- [ ] A) Falla
- [ ] B) El planificador hace un escaneo secuencial completo
- [ ] C) Se crea un índice automáticamente
- [ ] D) Devuelve solo la primera fila

**4. ¿Cuál de los siguientes es un COSTO de tener índices?**
- [ ] A) Aceleran las consultas SELECT
- [ ] B) Hacen más lentas las inserciones, borrados y actualizaciones de columnas indexadas
- [ ] C) Reducen el espacio en disco
- [ ] D) No tienen ningún costo

**5. ¿Qué tipo de índice se crea por defecto si no se indica el algoritmo?**
- [ ] A) Hash
- [ ] B) BRIN
- [ ] C) B-Tree
- [ ] D) GIN

**6. El índice B-Tree NO soporta cuál de estos operadores:**
- [ ] A) `BETWEEN`
- [ ] B) `=`
- [ ] C) `@>` (contiene, de tipo geométrico/array)
- [ ] D) `>=`

**7. Los índices Hash almacenan:**
- [ ] A) Los valores completos ordenados
- [ ] B) Un código hash de 32 bits del valor de la columna
- [ ] C) Resúmenes por bloques físicos
- [ ] D) Punteros invertidos

**8. ¿Qué comparaciones puede manejar un índice Hash?**
- [ ] A) Solo rangos
- [ ] B) Solo igualdad simple (`=`)
- [ ] C) Igualdad y rangos
- [ ] D) Operadores geométricos

**9. ¿Qué tipo de índice es ideal para datos geométricos bidimensionales (p. ej. el punto más cercano)?**
- [ ] A) Hash
- [ ] B) B-Tree
- [ ] C) GiST
- [ ] D) BRIN

**10. ¿Qué significa que GiST "no es un índice al uso"?**
- [ ] A) Que está obsoleto
- [ ] B) Que es una infraestructura sobre la cual se implementan varias estrategias de indexación
- [ ] C) Que no se puede crear
- [ ] D) Que solo funciona con números

**11. Los índices GIN se conocen como:**
- [ ] A) Índices balanceados
- [ ] B) Índices invertidos
- [ ] C) Índices de rango de bloque
- [ ] D) Índices hash

**12. ¿Para qué tipo de datos son apropiados los índices GIN?**
- [ ] A) Datos con múltiples componentes (p. ej. arreglos/arrays)
- [ ] B) Solo enteros
- [ ] C) Solo fechas
- [ ] D) Datos geográficos exclusivamente

**13. ¿Qué significa la sigla BRIN?**
- [ ] A) Binary Range Index
- [ ] B) Block Range Indexes
- [ ] C) Balanced Reverse Index Node
- [ ] D) Basic Relational Index

**14. ¿Qué almacena un índice BRIN?**
- [ ] A) Un valor por cada fila
- [ ] B) Resúmenes (mín/máx) sobre los valores de bloques físicos consecutivos
- [ ] C) Códigos hash de 32 bits
- [ ] D) Punteros invertidos por componente

**15. ¿En qué caso es óptimo un índice BRIN?**
- [ ] A) Columnas con valores aleatorios
- [ ] B) Columnas cuyos valores están ordenados linealmente con el orden físico de las filas
- [ ] C) Datos geométricos
- [ ] D) Arreglos de texto

**16. Comparado con los demás, el tamaño de un índice BRIN es:**
- [ ] A) Mucho mayor
- [ ] B) Igual a un B-Tree
- [ ] C) Mucho menor
- [ ] D) Imposible de medir

**17. ¿Qué instrucción crea un índice B-Tree sobre la columna `id` de `test`?**
- [ ] A) `CREATE INDEX test_idx ON test USING hash (id);`
- [ ] B) `CREATE INDEX test_idx ON test (id);`
- [ ] C) `CREATE BTREE test_idx (id);`
- [ ] D) `ADD INDEX id TO test;`

**18. ¿Cómo se especifica explícitamente un índice Hash sobre la columna `name`?**
- [ ] A) `CREATE INDEX i ON test (name) TYPE hash;`
- [ ] B) `CREATE HASH INDEX i ON test (name);`
- [ ] C) `CREATE INDEX i ON test USING hash (name);`
- [ ] D) `CREATE INDEX i HASH ON test (name);`

**19. ¿Con qué instrucción se elimina un índice?**
- [ ] A) `DELETE INDEX nombre;`
- [ ] B) `DROP INDEX nombre;`
- [ ] C) `REMOVE INDEX nombre;`
- [ ] D) `REVOKE INDEX nombre;`

**20. ¿Qué comando lista los índices existentes junto con su tamaño?**
- [ ] A) `\dt`
- [ ] B) `\di`
- [ ] C) `\dti+`
- [ ] D) `\l+`

**21. ¿Qué hace `EXPLAIN ANALYZE`?**
- [ ] A) Solo estima el plan sin ejecutar la consulta
- [ ] B) Ejecuta la consulta y muestra el plan real con tiempos
- [ ] C) Crea un índice automáticamente
- [ ] D) Borra el plan de la caché

**22. En la salida de un plan, `Seq Scan` indica que:**
- [ ] A) Se usó un índice
- [ ] B) No se usó índice; se escaneó la tabla completa
- [ ] C) La consulta falló
- [ ] D) Se usó un índice BRIN

**23. En la salida de un plan, `Index Scan` indica que:**
- [ ] A) No se usó índice
- [ ] B) Se usó un índice
- [ ] C) La tabla no tiene filas
- [ ] D) Se ejecutó un TRUNCATE

**24. ¿Cuál es la métrica que conviene comparar antes y después de crear un índice?**
- [ ] A) El nombre de la tabla
- [ ] B) El `Execution Time`
- [ ] C) El número de columnas
- [ ] D) El propietario de la base de datos

**25. La presentación ubica la creación de índices junto a `EXPLAIN ANALYZE` porque:**
- [ ] A) Son temas sin relación
- [ ] B) Permite demostrar objetivamente el efecto del índice en el rendimiento
- [ ] C) `EXPLAIN ANALYZE` crea el índice
- [ ] D) Es obligatorio por sintaxis

**26. ¿Qué operador NO está soportado por un índice Hash?**
- [ ] A) `=`
- [ ] B) `>` (mayor que)
- [ ] C) (Hash solo soporta `=`, por lo tanto este `>` no aplica)
- [ ] D) Las opciones B y C describen lo mismo: Hash no soporta rangos

**27. Un índice puede estar formado por:**
- [ ] A) Solo una columna, nunca más
- [ ] B) Una o más columnas de la tabla
- [ ] C) Solo columnas numéricas
- [ ] D) La tabla completa duplicada

**28. ¿Qué tipo de índice usarías para una columna `fecha` insertada de forma cronológica en una tabla enorme, priorizando poco espacio?**
- [ ] A) Hash
- [ ] B) GIN
- [ ] C) BRIN
- [ ] D) GiST

**29. ¿Qué tipo de índice es más adecuado para buscar la presencia de un elemento dentro de un array?**
- [ ] A) B-Tree
- [ ] B) GIN
- [ ] C) BRIN
- [ ] D) Hash

**30. El operador `BETWEEN` en una columna indexada típicamente aprovecha un índice:**
- [ ] A) Hash
- [ ] B) B-Tree
- [ ] C) GIN
- [ ] D) Ninguno

**31. ¿Cuál afirmación sobre el mantenimiento de índices es correcta?**
- [ ] A) El índice solo se actualiza al insertar, nunca al borrar
- [ ] B) El índice mantiene el orden también en operaciones de eliminación y actualización de las columnas indexadas
- [ ] C) Los índices nunca se actualizan
- [ ] D) Hay que recrear el índice manualmente tras cada UPDATE

**32. ¿Qué instrucción de la demostración llena la tabla `test` masivamente?**
- [ ] A) `COPY test FROM 'archivo.csv';`
- [ ] B) `INSERT INTO test (SELECT generate_series(1,10000000), ...);`
- [ ] C) `CREATE TABLE test AS SELECT 10000000;`
- [ ] D) `FILL test WITH 10000000;`

**33. ¿Por qué la demostración crea una tabla con millones de registros?**
- [ ] A) Para que la base ocupe más disco
- [ ] B) Porque el efecto de los índices se aprecia sobre todo en tablas grandes
- [ ] C) Porque es obligatorio para crear índices
- [ ] D) Para usar índices Hash únicamente

**34. ¿Cuál de estos NO es un tipo de índice de PostgreSQL visto en la unidad?**
- [ ] A) B-Tree
- [ ] B) GIN
- [ ] C) COLUMNSTORE
- [ ] D) BRIN

**35. La cláusula usada para indicar explícitamente el algoritmo de un índice es:**
- [ ] A) `WITH`
- [ ] B) `USING`
- [ ] C) `TYPE`
- [ ] D) `AS`

**36. Tener "índices adecuados" significa:**
- [ ] A) Indexar todas las columnas siempre
- [ ] B) Indexar las columnas realmente usadas en filtros/uniones, asumiendo conscientemente el costo
- [ ] C) Nunca crear índices
- [ ] D) Crear solo índices Hash

---

# PARTE 3 · Examen Práctico

> **Entorno:** máquina virtual con PostgreSQL (instalación nativa **o** contenedor Docker) y acceso a psql/pgAdmin. Resuelve por consola. **Documenta cada paso** con el comando ejecutado y la salida (transcripción o captura).
>
> Activa `\timing` al inicio para registrar tiempos.

## Bloque A — Preparación del entorno

**A1.** Crea la base de datos de práctica y conéctate a ella:
```sql
CREATE DATABASE demoindices;
\c demoindices
```

**A2.** Crea la tabla de prueba:
```sql
CREATE TABLE test (id numeric, name varchar, fecha date);
```

**A3.** Llena la tabla masivamente con 10 millones de registros y mide cuánto tarda:
```sql
INSERT INTO test (
  SELECT generate_series(1,10000000),
         'name-'||generate_series(1,10000000),
         now() + interval '1' minute
);
```
Registra el tiempo de la inserción y comenta por qué conviene una tabla tan grande para esta demostración.

## Bloque B — Demostración B-Tree (rangos sobre `id`)

**B4.** Ejecuta la consulta **antes** de indexar y guarda el plan:
```sql
EXPLAIN ANALYZE SELECT * FROM test WHERE id > 100 AND id <= 150;
```
Anota el tipo de escaneo (`Seq Scan` vs `Index Scan`) y el `Execution Time`.

**B5.** Crea el índice **B-Tree** (sin indicar tipo, es el predeterminado):
```sql
CREATE INDEX test_idx ON test (id);
```

**B6.** Repite **exactamente** la misma consulta de B4 y vuelve a guardar el plan.

**B7.** **Análisis:** compara ambos planes. ¿Cambió de `Seq Scan` a `Index Scan`? ¿Cuánto bajó el `Execution Time`? Explica por qué el operador de rango aprovecha un B-Tree.

## Bloque C — Demostración Hash (igualdad sobre `name`)

**C8.** Plan **antes** del índice:
```sql
EXPLAIN ANALYZE SELECT * FROM test WHERE name = 'name-123';
```

**C9.** Crea el índice **Hash**:
```sql
CREATE INDEX test_name_idx_hash ON test USING hash (name);
```

**C10.** Repite la consulta de C8 y compara el plan y el tiempo.

**C11.** **Pregunta de análisis:** si en lugar de `name = 'name-123'` la consulta fuera `name > 'name-100'`, ¿esperarías que el índice Hash se use? Justifica con lo aprendido sobre los operadores de Hash.

## Bloque D — Demostración BRIN (rangos sobre `id` ordenado)

**D12.** Plan **antes** del índice:
```sql
EXPLAIN ANALYZE SELECT * FROM test WHERE id > 300 AND id <= 350;
```

**D13.** Crea el índice **BRIN**:
```sql
CREATE INDEX test_name_idx_brin ON test USING brin (id);
```

**D14.** Repite la consulta de D12 y compara plan y tiempo.

**D15.** **Análisis:** dado que `id` se insertó de forma secuencial (ordenado linealmente con el orden físico), explica por qué BRIN es especialmente apropiado aquí.

## Bloque E — Comparación de tamaños

**E16.** Lista todos los índices creados y su tamaño:
```sql
\dti+
```
Construye una pequeña tabla comparativa con el **tamaño** de `test_idx` (B-Tree), `test_name_idx_hash` (Hash) y `test_name_idx_brin` (BRIN).

**E17.** **Pregunta de análisis:** según lo observado, ¿cuál índice ocupó **menos** espacio? ¿Coincide con lo que dice la teoría sobre BRIN?

## Bloque F — Síntesis y costo de escritura

**F18.** Con los tres índices ya creados, ejecuta un `INSERT` de un registro y otro `UPDATE` sobre `id`, midiendo el tiempo:
```sql
INSERT INTO test VALUES (10000001, 'name-nuevo', now());
UPDATE test SET id = 999999999 WHERE id = 10000001;
```
Comenta cómo el costo de mantener varios índices afecta las operaciones de escritura (relaciónalo con la teoría del costo de los índices).

**F19.** Elimina uno de los índices y verifica con `\dti+`:
```sql
DROP INDEX test_name_idx_hash;
```

**F20.** **Tabla resumen final (entregable):** completa una matriz con, para cada tipo demostrado (B-Tree, Hash, BRIN): operador(es) de la consulta, tipo de escaneo antes/después, tiempo antes/después y tamaño del índice. Concluye con una recomendación de cuándo usar cada uno.

## Bloque G — Limpieza

**G21.** Elimina los índices restantes y, si lo deseas, la base de datos de práctica. Documenta los comandos usados.

---

### Criterios de evaluación sugeridos

| Criterio | Peso |
|----------|:----:|
| Comandos correctos (creación, tipos con `USING`, borrado) | 25% |
| Uso e interpretación de `EXPLAIN ANALYZE` (Seq vs Index Scan, tiempos) | 30% |
| Comparación de tamaños con `\dti+` y conclusiones | 15% |
| Análisis del costo de escritura y elección del índice adecuado | 20% |
| Orden, documentación y limpieza | 10% |

---

# Clave de respuestas (Cuestionario)

> Revisa solo después de haber respondido todo.

| # | R | # | R | # | R | # | R |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | B | 10 | B | 19 | B | 28 | C |
| 2 | B | 11 | B | 20 | C | 29 | B |
| 3 | B | 12 | A | 21 | B | 30 | B |
| 4 | B | 13 | B | 22 | B | 31 | B |
| 5 | C | 14 | B | 23 | B | 32 | B |
| 6 | C | 15 | B | 24 | B | 33 | B |
| 7 | B | 16 | C | 25 | B | 34 | C |
| 8 | B | 17 | B | 26 | D | 35 | B |
| 9 | C | 18 | C | 27 | B | 36 | B |

**Escala de autoevaluación:** 33–36 excelente · 27–32 bueno · 21–26 repasa la tabla de tipos (Parte 1, sección 3) · menos de 21, vuelve al resumen completo antes del práctico.

> **Nota sobre la pregunta 26:** está redactada para reforzar que el índice **Hash solo soporta `=`**; por eso un operador de rango como `>` no aplica. La opción D lo expresa de forma completa.