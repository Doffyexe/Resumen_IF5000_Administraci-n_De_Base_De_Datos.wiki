# Guía de Estudio — JOINs y Triggers en PostgreSQL

**IF-5100 Administración de Bases de Datos · Universidad de Costa Rica, Sede Liberia**
**Unidad 4 · Consultas Complejas (JOIN) y Disparadores (Triggers)**

> Esta guía cubre tres bloques: (1) un **resumen ordenado** de la materia (JOINs, fundamentos de funciones PL/pgSQL y Triggers), (2) un **cuestionario tipo certificación** de selección única, y (3) un **examen práctico** con los esquemas reales del curso (biblioteca, empleados/pedidos y bitácora), para ejecutar en tu máquina virtual con pgAdmin/psql.

---

# PARTE 1 · Resumen de la Materia

## Sección A · Sentencias JOIN

### Idea central: el "puente" de la base de datos relacional

Las bases relacionales **separan** la información en varias tablas para **evitar redundancias**. Un `JOIN` es el **puente** que vuelve a unir esa información, combinando registros según sus **campos comunes**.

```
   Tabla A (libros)                       Tabla B (editoriales)
   codigo (PK)                            codigo (PK)
   codigoeditorial (FK) ───── puente ──── codigo
```

> Un `JOIN` es la operación fundamental que relaciona dos o más tablas en PostgreSQL (un **ORDBMS**). El enlace típico va de una **clave foránea (FK)** de una tabla hacia la **clave primaria (PK)** de la otra. Los campos comunes deben tener **tipos de datos iguales o similares**.

### Anatomía de la sintaxis

```sql
SELECT  <campos>            -- qué columnas quiero ver
FROM    tabla_izquierda     -- tabla principal
JOIN    tabla_derecha       -- tabla a unir
ON      condición_de_enlace;-- qué campo empareja los registros
```

| Cláusula | Rol |
|----------|-----|
| `SELECT` | Define los campos del resultado |
| `FROM` | Define la **tabla principal** ("tabla izquierda") |
| `JOIN` | Define la **tabla a unir** ("tabla derecha") y el tipo de combinación |
| `ON` | Condición de enlace: el campo exacto que empareja los registros |

> **Importante:** escribir solo `JOIN` es la forma **abreviada** de `INNER JOIN`.

### Los cinco tipos de combinación

| Tipo | Qué devuelve | Filas izquierda | Filas derecha | No coincidentes |
|------|--------------|-----------------|----------------|-----------------|
| **INNER JOIN** | Solo donde el campo común existe en **ambas** | Solo con match | Solo con match | Se omiten |
| **LEFT (OUTER) JOIN** | Todo lo de la izquierda + coincidencias | **Todas** | Solo con match | `[NULL]` en lado derecho |
| **RIGHT (OUTER) JOIN** | Todo lo de la derecha + coincidencias | Solo con match | **Todas** | `[NULL]` en lado izquierdo |
| **FULL OUTER JOIN** | Absolutamente todos los registros de ambas | **Todas** | **Todas** | `[NULL]` en el lado que falte |
| **CROSS JOIN** | Producto cartesiano (sin `ON`) | **Todas** × | **Todas** | Multiplicación total de filas |

### Cómo entender cada uno

- **INNER JOIN — "intersección estricta":** retorna únicamente los registros cuyo campo común existe en ambas tablas a la vez. Los registros sin contraparte **desaparecen** del resultado. Es el más utilizado.
- **LEFT OUTER JOIN — "prioridad a la izquierda":** garantiza la supervivencia de **todos** los registros de la primera tabla mencionada; si un registro izquierdo no tiene match, sus columnas derechas se rellenan con `[NULL]`.
- **RIGHT OUTER JOIN — "prioridad a la derecha":** el caso inverso. Retorna todos los registros de la segunda tabla, tengan o no correspondencia.
- **FULL OUTER JOIN — "inclusión total":** combina LEFT + RIGHT. Nadie se queda atrás: incluye huérfanos de ambos lados con `[NULL]` donde falte.
- **CROSS JOIN — "producto cartesiano":** combina **cada** registro de la primera tabla con **cada** registro de la segunda, sin cláusula `ON` ni filtro. Genera volúmenes masivos; se usa poco en la práctica ordinaria.

### Reglas de oro para el desarrollador

1. **Uso de alias (`AS`):** simplifica y hace la consulta más legible, sobre todo en sentencias largas. Ej.: `FROM libros AS l`. A veces es solo por comodidad, pero en algunas consultas (como un *self-join*, combinar una tabla consigo misma) es **absolutamente necesario**.
2. **Evitar la ambigüedad:** si dos tablas tienen un campo con el **mismo nombre** (ej. `codigo`), es **obligatorio** anteponer el nombre de la tabla al campo (`editoriales.codigo`). Si no, PostgreSQL responde:
   ```
   ERROR: column reference "codigo" is ambiguous
   ```
3. **Claves compuestas:** si una tabla tiene **clave primaria compuesta**, la cláusula `ON` debe referenciar **todos** los campos clave que identifican al registro.

### El poder integrado: JOIN + WHERE + ORDER BY

Los JOIN no trabajan solos. Al combinarlos con `WHERE` (filtrar) y `ORDER BY` (ordenar), transformamos datos fragmentados en información lista para análisis.

```sql
SELECT l.codigo, titulo, autor, nombre, precio
FROM   libros AS l
JOIN   editoriales AS e ON codigoeditorial = e.codigo
WHERE  e.nombre = 'Siglo XXI'
ORDER  BY titulo;
```

---

## Sección B · Funciones PL/pgSQL (la base para Triggers)

Antes de los triggers hay que dominar las **funciones**, porque un trigger **siempre** ejecuta una función. PostgreSQL usa el lenguaje **PL/pgSQL**.

### Bloques anónimos `DO` y `RAISE NOTICE`

`RAISE NOTICE` muestra mensajes de texto en la consola. `DO` ejecuta un bloque de código **anónimo** (sin guardarlo como función).

```sql
DO
$$
  DECLARE
    rec record := NULL;
  BEGIN
    RAISE NOTICE 'Algo está pasando!';
  END
$$;
```

### Recorrer registros con un ciclo `FOR` y un acumulador

```sql
DO
$$
  DECLARE
    rec record := NULL;
    contador integer := 0;
  BEGIN
    FOR rec IN SELECT * FROM "empleados" LOOP
      RAISE NOTICE 'La persona se llama %', rec.nombre;
      contador := contador + 1;
    END LOOP;
    RAISE NOTICE 'La cantidad de personas es: %', contador;
  END
$$;
```

> El `%` es un **marcador de posición**: se sustituye por el valor de la variable que va después de la coma.

### Crear, llamar y eliminar una función

```sql
-- Crear (esta no devuelve valor: RETURNS void)
CREATE OR REPLACE FUNCTION consultaempleados() RETURNS void
AS
$$
  DECLARE
    rec record;
    contador integer := 0;
  BEGIN
    FOR rec IN SELECT * FROM "empleados" LOOP
      RAISE NOTICE 'La persona se llama %', rec.nombre;
      contador := contador + 1;
    END LOOP;
    RAISE NOTICE 'La cantidad de personas es: %', contador;
  END
$$
LANGUAGE PLPGSQL;

SELECT consultaempleados();      -- llamar
DROP FUNCTION consultaempleados();-- eliminar
```

| Elemento | Significado |
|----------|-------------|
| `CREATE OR REPLACE FUNCTION` | Crea o reemplaza la función |
| `RETURNS void / integer / …` | Tipo de valor que devuelve (`void` = ninguno) |
| `$$ … $$` | Delimitadores del cuerpo (dollar quoting) |
| `DECLARE` | Zona de declaración de variables |
| `BEGIN … END` | Cuerpo de instrucciones ejecutables |
| `LANGUAGE PLPGSQL` | Habilita el lenguaje procedimental |

---

## Sección C · Triggers (Disparadores)

### Qué son y para qué sirven

Un **trigger** es un objeto asociado a una tabla, almacenado en la base de datos, que se **ejecuta automáticamente** cuando ocurre un evento. Se invocan con:

- `INSERT`
- `UPDATE`
- `DELETE`

> Su uso más generalizado es el **registro de bitácoras para auditoría**: tablas que almacenan los valores **antes** y/o **después** de cada evento, según las necesidades del negocio.

### Conceptos clave

| Concepto | Significado | Se usa con |
|----------|-------------|-----------|
| **NEW** | Los datos **actuales/nuevos** de la sentencia | `INSERT` (y el nuevo valor en `UPDATE`) |
| **OLD** | Los datos **antiguos** de la sentencia | `UPDATE`, `DELETE` |
| **BEFORE** | El disparador se ejecuta **antes** del evento | momento de ejecución |
| **AFTER** | El disparador se ejecuta **después** del evento | momento de ejecución |

### Implementación en dos pasos

**Paso 1 — Crear la función del trigger** (contiene la lógica; devuelve `TRIGGER`):

```sql
CREATE OR REPLACE FUNCTION InsertarBarrio()
RETURNS TRIGGER
LANGUAGE 'plpgsql'
AS
$$
  DECLARE
    usuario character(25) := 'a_cortes';
    fecha   date          := '2021-01-13';
    accion  character(25) := 'INSERTAR';
  BEGIN
    INSERT INTO "BitacoraBarrio"
    VALUES (NEW.id_barrio, NEW.nombre, usuario, accion, fecha);
    RETURN NULL;            -- puede ser NULL, NEW u OLD según la necesidad
  END
$$;
```

**Paso 2 — Crear el objeto TRIGGER** (lo enlaza con la tabla y el evento):

```sql
CREATE TRIGGER BitacoraBarrio
AFTER INSERT
ON public."barrio"
FOR EACH ROW
EXECUTE PROCEDURE InsertarBarrio();
```

**Paso 3 — Disparar el trigger** con una operación normal:

```sql
INSERT INTO public.barrio(id_barrio, nombre) VALUES (20, 'FilaVeroliz');
```

| Línea de `CREATE TRIGGER` | Qué define |
|---------------------------|------------|
| `AFTER` / `BEFORE` `INSERT/UPDATE/DELETE` | Cuándo y con qué evento se dispara |
| `ON public."tabla"` | La tabla que se vigila |
| `FOR EACH ROW` | Se ejecuta una vez por cada fila afectada |
| `EXECUTE PROCEDURE funcion()` | La función que se ejecuta |

> **Flujo mental:** se crea la **función** (la lógica) → se crea el **trigger** (el "vigilante" que la dispara) → se ejecuta una operación `INSERT/UPDATE/DELETE` que, sin que el usuario haga nada extra, activa la función automáticamente.

---

# PARTE 2 · Cuestionario tipo certificación

> **Instrucciones:** marca con una **`X`** una sola opción por pregunta. Las respuestas están en la *Clave de respuestas* al final. Responde primero, corrige después.

## JOINs

**1. ¿Qué es un JOIN?**
- [ ] A) Una copia de seguridad de dos tablas
- [ ] B) Una operación que relaciona dos o más tablas combinándolas por sus campos comunes
- [ ] C) Un tipo de índice
- [ ] D) Una restricción de integridad

**2. El enlace de un JOIN típicamente conecta:**
- [ ] A) Dos claves primarias idénticas
- [ ] B) Una clave foránea (FK) con una clave primaria (PK)
- [ ] C) Dos columnas de texto cualesquiera
- [ ] D) La base de datos con el esquema

**3. ¿Qué cláusula define el campo exacto que empareja los registros de ambas tablas?**
- [ ] A) WHERE
- [ ] B) FROM
- [ ] C) ON
- [ ] D) SELECT

**4. Escribir solo `JOIN` es la forma abreviada de:**
- [ ] A) LEFT JOIN
- [ ] B) CROSS JOIN
- [ ] C) INNER JOIN
- [ ] D) FULL OUTER JOIN

**5. El INNER JOIN devuelve:**
- [ ] A) Todos los registros de ambas tablas
- [ ] B) Solo los registros cuyo campo común existe en ambas tablas
- [ ] C) Solo los de la tabla izquierda
- [ ] D) El producto cartesiano

**6. En un INNER JOIN, los registros sin contraparte:**
- [ ] A) Aparecen con [NULL]
- [ ] B) Se omiten (desaparecen del resultado)
- [ ] C) Generan un error
- [ ] D) Se duplican

**7. El LEFT OUTER JOIN garantiza:**
- [ ] A) Todos los registros de la tabla derecha
- [ ] B) Todos los registros de la tabla izquierda (la primera mencionada)
- [ ] C) Solo las coincidencias
- [ ] D) Ningún registro

**8. En un LEFT JOIN, cuando un registro izquierdo no tiene match, sus columnas derechas muestran:**
- [ ] A) Cero
- [ ] B) Un error
- [ ] C) [NULL]
- [ ] D) El registro anterior

**9. El RIGHT OUTER JOIN es:**
- [ ] A) Igual al INNER JOIN
- [ ] B) El caso inverso al LEFT: devuelve todos los de la tabla derecha
- [ ] C) Un producto cartesiano
- [ ] D) Una combinación sin ON

**10. El FULL OUTER JOIN retorna:**
- [ ] A) Solo coincidencias estrictas
- [ ] B) Todos los registros de ambas tablas, con [NULL] donde no haya correspondencia
- [ ] C) Solo los de la izquierda
- [ ] D) Solo los huérfanos

**11. El CROSS JOIN produce:**
- [ ] A) La intersección de ambas tablas
- [ ] B) El producto cartesiano (cada fila de A con cada fila de B)
- [ ] C) Solo coincidencias
- [ ] D) Una sola fila

**12. ¿Qué tipo de JOIN NO utiliza cláusula ON?**
- [ ] A) INNER JOIN
- [ ] B) LEFT JOIN
- [ ] C) CROSS JOIN
- [ ] D) RIGHT JOIN

**13. ¿Por qué CROSS JOIN se usa poco en la práctica?**
- [ ] A) Porque está obsoleto
- [ ] B) Porque genera volúmenes masivos de datos multiplicados
- [ ] C) Porque solo funciona con una tabla
- [ ] D) Porque siempre da error

**14. La cláusula `AS` se utiliza para:**
- [ ] A) Crear una tabla nueva
- [ ] B) Asignar alias a las tablas y hacer la consulta más legible
- [ ] C) Filtrar registros
- [ ] D) Ordenar el resultado

**15. El error `column reference "codigo" is ambiguous` ocurre cuando:**
- [ ] A) La columna no existe
- [ ] B) Dos tablas tienen un campo con el mismo nombre y no se prefijó la tabla
- [ ] C) Falta el punto y coma
- [ ] D) La tabla está vacía

**16. La forma correcta de resolver la ambigüedad de un campo `codigo` es:**
- [ ] A) Renombrar la base de datos
- [ ] B) Anteponer el nombre (o alias) de la tabla al campo: `editoriales.codigo`
- [ ] C) Eliminar una de las tablas
- [ ] D) Usar comillas dobles

**17. Si una tabla tiene clave primaria compuesta, en el ON se debe:**
- [ ] A) Referenciar solo el primer campo clave
- [ ] B) Referenciar todos los campos que identifican al registro
- [ ] C) Omitir el ON
- [ ] D) Usar un CROSS JOIN

**18. ¿Cuál cláusula se agrega a un JOIN para restringir los registros del resultado?**
- [ ] A) ORDER BY
- [ ] B) GROUP BY
- [ ] C) WHERE
- [ ] D) HAVING

**19. ¿Es posible combinar una tabla consigo misma (self-join)?**
- [ ] A) No, nunca
- [ ] B) Sí, y para ello el uso de alias es necesario
- [ ] C) Solo con CROSS JOIN
- [ ] D) Solo si tiene clave compuesta

**20. Los campos comunes usados para combinar deben tener:**
- [ ] A) El mismo nombre obligatoriamente
- [ ] B) Tipos de datos iguales o similares
- [ ] C) Valores idénticos en todas las filas
- [ ] D) Una clave foránea compuesta

**21. En la base `biblioteca`, el JOIN entre `libros` y `editoriales` se hace por:**
- [ ] A) `libros.codigo = editoriales.codigo`
- [ ] B) `libros.codigoeditorial = editoriales.codigo`
- [ ] C) `libros.titulo = editoriales.nombre`
- [ ] D) `libros.precio = editoriales.codigo`

## Funciones PL/pgSQL

**22. ¿Qué comando muestra mensajes de texto en la consola de PostgreSQL?**
- [ ] A) PRINT
- [ ] B) RAISE NOTICE
- [ ] C) ECHO
- [ ] D) DISPLAY

**23. Un bloque `DO $$ ... $$` se usa para:**
- [ ] A) Crear una tabla
- [ ] B) Ejecutar un bloque de código anónimo (sin guardarlo como función)
- [ ] C) Hacer un backup
- [ ] D) Definir un índice

**24. En `RAISE NOTICE 'Nombre: %', rec.nombre;` el símbolo `%`:**
- [ ] A) Calcula un porcentaje
- [ ] B) Es un marcador que se sustituye por el valor de la variable siguiente
- [ ] C) Indica un comentario
- [ ] D) Es un operador de módulo obligatorio

**25. El lenguaje procedimental que se indica al crear estas funciones es:**
- [ ] A) SQL puro
- [ ] B) PLPGSQL
- [ ] C) Python
- [ ] D) Java

**26. Una función que no devuelve ningún valor se declara con:**
- [ ] A) `RETURNS integer`
- [ ] B) `RETURNS void`
- [ ] C) `RETURNS NULL`
- [ ] D) `RETURNS TABLE`

**27. ¿Cómo se llama (ejecuta) una función llamada `consultaempleados`?**
- [ ] A) `CALL consultaempleados;`
- [ ] B) `SELECT consultaempleados();`
- [ ] C) `RUN consultaempleados();`
- [ ] D) `EXEC consultaempleados;`

**28. ¿Cómo se elimina una función?**
- [ ] A) `DELETE FUNCTION nombre();`
- [ ] B) `DROP FUNCTION nombre();`
- [ ] C) `REMOVE FUNCTION nombre();`
- [ ] D) `TRUNCATE FUNCTION nombre();`

**29. La sección `DECLARE` de una función sirve para:**
- [ ] A) Ejecutar las instrucciones
- [ ] B) Declarar las variables a utilizar
- [ ] C) Cerrar la función
- [ ] D) Llamar a otra función

**30. Los delimitadores `$$ ... $$` en una función indican:**
- [ ] A) Un comentario
- [ ] B) El cuerpo de la función (dollar quoting)
- [ ] C) Una variable monetaria
- [ ] D) El final del archivo

## Triggers

**31. ¿Qué es un trigger?**
- [ ] A) Una tabla temporal
- [ ] B) Un objeto asociado a una tabla que se ejecuta automáticamente ante un evento
- [ ] C) Un tipo de índice
- [ ] D) Una vista materializada

**32. ¿Cuáles sentencias pueden invocar un trigger?**
- [ ] A) SELECT, GRANT, REVOKE
- [ ] B) INSERT, UPDATE, DELETE
- [ ] C) BEGIN, COMMIT, ROLLBACK
- [ ] D) CREATE, ALTER, DROP

**33. El uso más generalizado de los triggers es:**
- [ ] A) Acelerar consultas
- [ ] B) El registro de bitácoras para auditoría
- [ ] C) Crear índices automáticos
- [ ] D) Respaldar la base de datos

**34. La palabra clave `NEW` hace referencia a:**
- [ ] A) Los datos antiguos
- [ ] B) Los datos actuales/nuevos de la sentencia (típico en INSERT)
- [ ] C) Una tabla nueva
- [ ] D) Un usuario nuevo

**35. La palabra clave `OLD` se utiliza usualmente con:**
- [ ] A) INSERT
- [ ] B) UPDATE o DELETE
- [ ] C) SELECT
- [ ] D) CREATE

**36. `BEFORE` y `AFTER` en un trigger definen:**
- [ ] A) El nombre de la tabla
- [ ] B) El momento de ejecución (antes o después del evento)
- [ ] C) El tipo de dato
- [ ] D) El usuario que dispara

**37. ¿Qué se debe crear PRIMERO al implementar un trigger?**
- [ ] A) El objeto TRIGGER
- [ ] B) La función que contiene la lógica (RETURNS TRIGGER)
- [ ] C) Un índice
- [ ] D) Una vista

**38. La función de un trigger se declara con:**
- [ ] A) `RETURNS void`
- [ ] B) `RETURNS TRIGGER`
- [ ] C) `RETURNS integer`
- [ ] D) `RETURNS NULL`

**39. En `CREATE TRIGGER ... FOR EACH ROW`, esto significa que el trigger:**
- [ ] A) Se ejecuta una sola vez por sentencia
- [ ] B) Se ejecuta una vez por cada fila afectada
- [ ] C) No se ejecuta nunca
- [ ] D) Se ejecuta solo en SELECT

**40. La cláusula que enlaza el trigger con su función es:**
- [ ] A) `USING funcion()`
- [ ] B) `EXECUTE PROCEDURE funcion()`
- [ ] C) `CALL funcion()`
- [ ] D) `RUN funcion()`

**41. En el ejemplo de bitácora, la función hace un `INSERT` en la tabla de auditoría usando valores como `NEW.id_barrio`. ¿De dónde viene ese valor?**
- [ ] A) De una variable global
- [ ] B) De la fila que se está insertando en la tabla vigilada
- [ ] C) De la tabla de bitácora
- [ ] D) Del sistema operativo

**42. Un trigger `AFTER INSERT ON public."barrio"` se dispara cuando:**
- [ ] A) Se consulta la tabla barrio
- [ ] B) Se inserta una fila en la tabla barrio
- [ ] C) Se elimina la tabla barrio
- [ ] D) Se crea la base de datos

---

# PARTE 3 · Examen Práctico

> **Entorno:** máquina virtual con PostgreSQL y pgAdmin/psql. Documenta cada paso con el comando y su salida. Recomendado: activa `\timing` al inicio.

## Escenario 1 — JOINs con la base `biblioteca`

### Bloque A — Montaje del esquema

**A1.** Crea la base y las tablas (nota la FK `codigoeditorial` y las PK `serial`):
```sql
CREATE DATABASE biblioteca;
\c biblioteca

DROP TABLE IF EXISTS libros;
CREATE TABLE libros(
  codigo serial,
  titulo varchar(40),
  autor varchar(30) DEFAULT 'Desconocido',
  codigoeditorial smallint NOT NULL,
  precio decimal(5,2),
  PRIMARY KEY (codigo)
);

DROP TABLE IF EXISTS editoriales;
CREATE TABLE editoriales(
  codigo serial,
  nombre varchar(20),
  PRIMARY KEY (codigo)
);

INSERT INTO editoriales(nombre) VALUES ('Planeta'), ('Emece'), ('Siglo XXI');

INSERT INTO libros(titulo,autor,codigoeditorial,precio) VALUES ('El aleph','Borges',2,20);
INSERT INTO libros(titulo,autor,codigoeditorial,precio) VALUES ('Martin Fierro','Jose Hernandez',1,30);
INSERT INTO libros(titulo,autor,codigoeditorial,precio) VALUES ('Aprenda PHP','Mario Molina',3,50);
INSERT INTO libros(titulo,autor,codigoeditorial,precio) VALUES ('Java en 10 minutos',DEFAULT,3,45);
```

### Bloque B — INNER JOIN básico

**B2.** Ejecuta `SELECT * FROM libros;` y explica por qué el campo `codigoeditorial` muestra un número pero no el nombre de la editorial.

**B3.** Haz un INNER JOIN para mostrar título, autor y nombre de la editorial:
```sql
SELECT titulo, autor, nombre
FROM libros
JOIN editoriales ON codigoeditorial = editoriales.codigo;
```

**B4.** Repite con **alias** y agregando el precio:
```sql
SELECT l.codigo, titulo, autor, nombre, precio
FROM libros AS l
JOIN editoriales AS e ON codigoeditorial = e.codigo;
```

### Bloque C — JOIN + WHERE + ORDER BY

**C5.** Filtra solo los libros de la editorial `'Siglo XXI'`:
```sql
SELECT l.codigo, titulo, autor, nombre, precio
FROM libros AS l
JOIN editoriales AS e ON codigoeditorial = e.codigo
WHERE e.nombre = 'Siglo XXI';
```

**C6.** Lista título, autor y editorial **ordenados por título**:
```sql
SELECT titulo, autor, nombre
FROM libros AS l
JOIN editoriales AS e ON codigoeditorial = e.codigo
ORDER BY titulo;
```

### Bloque D — Explorando los tipos (análisis)

**D7.** Inserta una editorial **sin libros** (ej. `'Sevilla'` / un código que no use ningún libro) y un libro con `codigoeditorial` que **sí** exista, para tener datos "huérfanos".

**D8.** Ejecuta y compara los resultados de:
```sql
SELECT titulo, nombre FROM libros AS l INNER JOIN editoriales AS e ON l.codigoeditorial = e.codigo;
SELECT titulo, nombre FROM libros AS l LEFT  JOIN editoriales AS e ON l.codigoeditorial = e.codigo;
SELECT titulo, nombre FROM libros AS l RIGHT JOIN editoriales AS e ON l.codigoeditorial = e.codigo;
SELECT titulo, nombre FROM libros AS l FULL  JOIN editoriales AS e ON l.codigoeditorial = e.codigo;
```

**D9.** **Tabla de análisis (entregable):** para cada JOIN anterior, anota cuántas filas devolvió, dónde aparecieron `[NULL]` y por qué. Relaciónalo con la teoría (INNER omite, LEFT prioriza izquierda, RIGHT prioriza derecha, FULL incluye todo).

**D10.** Ejecuta un `CROSS JOIN` y explica el número de filas resultante (filas de `libros` × filas de `editoriales`):
```sql
SELECT titulo, nombre FROM libros CROSS JOIN editoriales;
```

**D11.** **Prueba de ambigüedad:** ejecuta a propósito un `SELECT codigo FROM libros JOIN editoriales ON ...` sin prefijar la tabla. Captura el mensaje de error y corrígelo prefijando la tabla.

## Escenario 2 — Funciones PL/pgSQL (base de datos `pedidos`)

> Usa la base de datos `pedidos` con las tablas `empleados` y `detalles_pedido`. Para las pruebas de pedido usa `id_pedido = 101`.

### Bloque E — Calentamiento

**E12.** Ejecuta un bloque `DO` que muestre un `RAISE NOTICE` con un mensaje libre.

**E13.** Ejecuta un bloque `DO` que recorra `empleados` con un `FOR ... LOOP` y muestre el nombre de cada uno, además de un contador final con la cantidad total.

### Bloque F — Los cuatro ejercicios

**F14. (Ejercicio #1)** Crea una función que consulte todos los registros de `empleados`, los muestre en pantalla y **retorne un entero** con la cantidad total de empleados. Llámala con `SELECT`.

**F15. (Ejercicio #2)** Crea una función que reciba un número de pedido, recorra `detalles_pedido` **sumando** el campo `cantidad`, y **retorne el total**. Pruébala con `id_pedido = 101`.

**F16. (Ejercicio #3)** Crea una función que reciba un número de pedido, recorra `detalles_pedido` sumando `cantidad`, **calcule el promedio** (a mano: suma / número de filas) y lo retorne.

**F17. (Ejercicio #4)** Crea una función que reciba un número de pedido y, mediante una **función SQL de agregación** (`AVG`), calcule el promedio y lo retorne. Compara el resultado y el código con el del Ejercicio #3 y comenta cuál es más simple.

## Escenario 3 — Triggers (bitácora de auditoría)

### Bloque G — Preparar las tablas

**G18.** Crea una tabla `barrio` (con `id_barrio` y `nombre`) y una tabla de bitácora `BitacoraBarrio` con columnas para el id, el nombre, el usuario, la acción y la fecha.

### Bloque H — Función + Trigger

**H19.** Crea la **función del trigger** que inserte en `BitacoraBarrio` los datos de la fila nueva (`NEW.id_barrio`, `NEW.nombre`) junto con usuario, acción (`'INSERTAR'`) y fecha:
```sql
CREATE OR REPLACE FUNCTION InsertarBarrio()
RETURNS TRIGGER
LANGUAGE 'plpgsql'
AS
$$
  DECLARE
    usuario character(25) := 'a_cortes';
    fecha   date          := CURRENT_DATE;
    accion  character(25) := 'INSERTAR';
  BEGIN
    INSERT INTO "BitacoraBarrio"
    VALUES (NEW.id_barrio, NEW.nombre, usuario, accion, fecha);
    RETURN NULL;
  END
$$;
```

**H20.** Crea el **objeto trigger** que dispare esa función después de cada inserción:
```sql
CREATE TRIGGER BitacoraBarrio
AFTER INSERT
ON public."barrio"
FOR EACH ROW
EXECUTE PROCEDURE InsertarBarrio();
```

**H21.** **Dispara el trigger** con una inserción normal y verifica:
```sql
INSERT INTO public.barrio(id_barrio, nombre) VALUES (20, 'FilaVeroliz');
SELECT * FROM "BitacoraBarrio";   -- debe aparecer el registro de auditoría
```

**H22.** **Análisis:** explica por qué no tuviste que insertar manualmente en `BitacoraBarrio`. ¿Qué pasaría si cambias `AFTER` por `BEFORE`? ¿Y si quisieras auditar también los `DELETE` (qué palabra clave usarías en lugar de `NEW`)?

### Bloque I — Reto integrador (opcional)

**I23.** Crea un trigger `AFTER UPDATE` sobre `libros` que registre en una bitácora el precio **anterior** (`OLD.precio`) y el **nuevo** (`NEW.precio`) cada vez que se modifique un libro. Pruébalo con un `UPDATE` de precio y verifica la bitácora.

## Bloque J — Limpieza

**J24.** Elimina triggers, funciones y tablas de prueba. Recuerda el orden: el trigger depende de la función, así que elimina el trigger antes que la función si fuese necesario (`DROP TRIGGER ... ON tabla;`, luego `DROP FUNCTION ...`).

---

### Criterios de evaluación sugeridos

| Criterio | Peso |
|----------|:----:|
| JOINs correctos (INNER/LEFT/RIGHT/FULL/CROSS) y manejo de alias/ambigüedad | 30% |
| Análisis de resultados de los JOIN (filas y NULL — bloque D) | 15% |
| Funciones PL/pgSQL (los 4 ejercicios) | 25% |
| Trigger funcional (función + objeto + disparo) y análisis NEW/OLD/BEFORE/AFTER | 20% |
| Orden, documentación y limpieza | 10% |

---

# Clave de respuestas (Cuestionario)

> Revisa solo después de haber respondido todo.

| # | R | # | R | # | R | # | R |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | B | 12 | C | 23 | B | 34 | B |
| 2 | B | 13 | B | 24 | B | 35 | B |
| 3 | C | 14 | B | 25 | B | 36 | B |
| 4 | C | 15 | B | 26 | B | 37 | B |
| 5 | B | 16 | B | 27 | B | 38 | B |
| 6 | B | 17 | B | 28 | B | 39 | B |
| 7 | B | 18 | C | 29 | B | 40 | B |
| 8 | C | 19 | B | 30 | B | 41 | B |
| 9 | B | 20 | B | 31 | B | 42 | B |
| 10 | B | 21 | B | 32 | B |   |   |
| 11 | B | 22 | B | 33 | B |   |   |

**Escala de autoevaluación:** 38–42 excelente · 32–37 bueno · 26–31 repasa la tabla de tipos de JOIN (Sección A) y la implementación de triggers (Sección C) · menos de 26, vuelve al resumen completo antes del práctico.

> **Nota integradora:** observa cómo se enlazan los tres temas. Un **trigger** ejecuta una **función** PL/pgSQL; por eso dominar funciones (Sección B) es requisito para los triggers (Sección C). Y los **JOINs** son la herramienta para *leer* la información que esas funciones y triggers ayudan a mantener consistente. Las tres piezas forman el núcleo de la programación del lado del servidor en PostgreSQL.
