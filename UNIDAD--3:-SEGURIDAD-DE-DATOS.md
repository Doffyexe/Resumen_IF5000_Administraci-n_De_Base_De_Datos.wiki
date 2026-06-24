# Guía de Estudio — Seguridad de los Datos en PostgreSQL

**IF-5100 Administración de Bases de Datos · Universidad de Costa Rica, Sede Liberia**

> Esta guía cubre tres bloques: (1) un **resumen ordenado** de la materia, (2) un **cuestionario tipo certificación** de selección única, y (3) un **examen práctico** para ejecutar en tu máquina virtual con psql y pgAdmin.

---

# PARTE 1 · Resumen de la Materia

## Mapa mental: ¿cómo encaja todo?

Antes de memorizar comandos, fija esta idea central. La seguridad en PostgreSQL funciona como **capas que se atraviesan en orden**. Si fallas en una capa, las de adentro no sirven de nada.

```
   Motor de BD  →  Base de Datos  →  Esquema  →  Tabla  →  Columna
   (el servidor)   (el edificio)    (el piso)   (la oficina)  (el archivero)
```

La analogía del **edificio de oficinas**:

| Capa | Analogía | Privilegio que necesitas |
|------|----------|--------------------------|
| Base de Datos | Entrar al edificio | `CONNECT` |
| Esquema | Acceder al piso correcto (por defecto `public`) | `USAGE` |
| Tabla | Abrir la oficina | `SELECT`, `INSERT`, `UPDATE`, `DELETE`… |
| Columna | Abrir solo ciertos cajones | `SELECT (col)`, `UPDATE (col)`… |

> **Regla de oro:** la ruta debe estar *completa*. Aunque tengas todos los permisos sobre una tabla, si te niegan `CONNECT` a la base o `USAGE` al esquema, no llegas al dato.

---

## 1. Conceptos base que hay que distinguir

Tres distinciones que el examen siempre evalúa:

1. **Privilegios sobre el motor** (globales: crear BDs, crear roles, replicación) **vs. privilegios sobre la propia base de datos** (acceder a tablas, esquemas…).
2. **Rol vs. Usuario.** Son el mismo tipo de objeto; lo único que cambia es el atributo `LOGIN`.
3. **Usuarios del sistema operativo vs. usuarios del motor.** Son entidades distintas. PostgreSQL está acoplado a UNIX y puede usar las cuentas del SO para autenticar, pero el usuario `postgres` del motor no es lo mismo que el usuario `postgres` del SO.

### Rol vs. Usuario en una frase

| | Rol (de grupo) | Usuario (rol de inicio de sesión) |
|---|---|---|
| ¿Puede hacer login? | **No** (`NOLOGIN`) | **Sí** (`LOGIN`) |
| ¿Para qué sirve? | Agrupar permisos | Conectarse y trabajar |
| ¿Es global al motor? | Sí | Sí |
| Se crea con… | `CREATE ROLE nombre;` | `CREATE ROLE nombre WITH LOGIN PASSWORD '…';` |

> Un **rol** es un objeto global, definido sobre todo el motor, que **no** puede iniciar sesión por psql ni por pgAdmin. Un **usuario** sí puede, por eso se le llama *"rol de inicio de sesión"*.

---

## 2. El usuario `postgres` y por qué no debes vivir en él

Durante la instalación se crea el usuario `postgres` como **superusuario** (todos los privilegios) y también como usuario del SO con acceso a la instalación.

> ⚠ **Advertencia pedagógica:** trabajar siempre como `postgres` es peligroso, porque puede borrar bases de datos completas. Un error tipográfico puede arruinarlo todo. **Buena práctica:** crear un rol/usuario con los permisos justos y trabajar con él (principio de **mínimo privilegio**).

La base de datos `postgres` (creada por defecto) tampoco debe usarse para fines operativos: pertenece al *core* del motor y sirve para gestionar las demás bases.

---

## 3. Roles: creación, atributos y ciclo de vida

Los roles pueden **crear y eliminar otros roles**, tienen **atributos** (login, crear BDs, etc.) y pueden **agruparse** bajo permisos globales. Son **independientes de las bases de datos**: no necesitas cambiar de base para crearlos o eliminarlos.

### Sintaxis

```sql
CREATE ROLE nombre [ WITH opcion [ ... ] ];
```

> **Nota:** desde la versión 9.3, `CREATE USER` es un alias de `CREATE ROLE` (con la diferencia de que `CREATE USER` activa `LOGIN` por defecto). Para ver toda la ayuda: `\h CREATE ROLE`.

### Atributos más usados (cláusula `WITH`)

| Atributo | Qué hace |
|----------|----------|
| `SUPERUSER` / `NOSUPERUSER` | Concede o quita todos los privilegios |
| `CREATEDB` / `NOCREATEDB` | Permite crear bases de datos |
| `CREATEROLE` / `NOCREATEROLE` | Permite crear/modificar otros roles |
| `LOGIN` / `NOLOGIN` | Define si es usuario (login) o rol (sin login) |
| `INHERIT` / `NOINHERIT` | Si hereda privilegios de los roles padre |
| `REPLICATION` / `NOREPLICATION` | Permite replicación y backups en streaming |
| `PASSWORD 'clave'` | Asigna contraseña |
| `VALID UNTIL 'timestamp'` | Caducidad de la contraseña (`'infinity'` = nunca) |
| `CONNECTION LIMIT n` | Máximo de conexiones simultáneas |

### Ciclo de vida con `ALTER` y `DROP`

```sql
CREATE ROLE usuario_consulta;
ALTER ROLE usuario_consulta WITH LOGIN;
ALTER ROLE usuario_consulta WITH SUPERUSER;
ALTER ROLE usuario_consulta WITH PASSWORD 'linux';
ALTER ROLE usuario_consulta WITH NOLOGIN;   -- lo deja sin poder entrar
DROP ROLE usuario_consulta;                  -- lo elimina
```

> Si un rol tiene `NOLOGIN` e intenta conectarse, PostgreSQL responde:
> `FATAL: role "usuario_consulta" is not permitted to log in`

### Creación equivalente en pgAdmin (pestaña *Privileges*)

| Opción en pgAdmin | Equivalente SQL |
|---|---|
| Can login? | `LOGIN` (diferencia rol de usuario) |
| Superuser? | `SUPERUSER` |
| Create roles? | `CREATEROLE` |
| Create databases? | `CREATEDB` |
| Update catalog? | Solo si antes hay superusuario (modifica catálogos) |
| Inherit rights from parent roles? | `INHERIT` (activo por defecto) |
| Can initiate streaming replication and backups? | `REPLICATION` |

---

## 4. Comandos esenciales de psql

`psql` es la terminal interactiva (la consola); **pgAdmin** es la interfaz gráfica.

### Ayuda
| Comando | Función |
|---------|---------|
| `\?` | Lista todos los comandos de consola (los que empiezan con `\`) |
| `\h` | Ayuda de las consultas SQL; `\h CREATE` para una en específico |

### Navegación e inspección
| Comando | Función |
|---------|---------|
| `\l` | Listar bases de datos y sus propietarios |
| `\c <bd>` | Conectarse a una base de datos |
| `\dt` | Listar tablas |
| `\d <tabla>` | Ver la estructura de una tabla |
| `\dn` | Listar esquemas |
| `\dn+` | Esquemas con sus permisos de acceso |
| `\df` | Listar funciones |
| `\dv` | Listar vistas |
| `\du` o `\dg` | Listar usuarios/roles y sus atributos |
| `\dp` | Permisos sobre tablas (display privileges) |

### Ejecución y depuración
| Comando | Función |
|---------|---------|
| `\s` | Ver historial de comandos |
| `\s <archivo>` | Guardar el historial a un archivo |
| `\i <archivo>` | Ejecutar comandos desde un archivo |
| `\timing` | Activar/desactivar el contador de tiempo por consulta (recomendado) |
| `\q` | Cerrar la consola |

> **Tip de lectura de `\du`:** en la columna *Attributes*, un rol "puro" muestra **`Cannot login`**; la columna *Member of* indica a qué roles de grupo pertenece.

### Conexión al motor

```bash
# Instalación directa en el SO
psql -U postgres -h IP_Del_Servidor -p Puerto_Del_Servidor

# Desde un contenedor Docker
sudo docker run -it --rm --link Nombre_Contenedor:postgres postgres psql -h postgres -U postgres
```

---

## 5. Concesión de privilegios: GRANT y REVOKE

### Sintaxis general

```sql
GRANT  <lista de privilegios> ON <objeto> TO   <lista de roles/usuarios>;
REVOKE <lista de privilegios> ON <objeto> FROM <lista de roles/usuarios>;
```

Con `ALL` se conceden todos los privilegios de una vez.

### Las tres "llaves" de movimiento

| Privilegio | Aplica a | Permite |
|-----------|----------|---------|
| `CONNECT` | Base de Datos | Entrar al "edificio". Sin esto nada funciona. |
| `USAGE` | Esquema | Derecho de tránsito por el esquema (no ver datos, solo "caminar el pasillo"). |
| `CREATE` | BD / Esquema | Crear objetos nuevos. Quien crea el objeto es su **Dueño (Owner)**. |

### Privilegios a nivel de tabla
`SELECT` (leer), `INSERT` (crear registros), `UPDATE` (modificar), `DELETE` (borrar), `TRUNCATE`, `REFERENCES`, `TRIGGER`.

### Receta clásica: un usuario de solo lectura sobre la BD `tribunal`

```sql
\c tribunal
GRANT CONNECT ON DATABASE tribunal TO consulta;
GRANT USAGE   ON SCHEMA public      TO consulta;
GRANT SELECT  ON ALL TABLES     IN SCHEMA public TO consulta;
GRANT SELECT  ON ALL SEQUENCES  IN SCHEMA public TO consulta;  -- si hay autonuméricos
```

O solo sobre una tabla:

```sql
GRANT SELECT ON Nombre_BD.tabla TO Nombre_Rol_o_Usuario;
```

### Revocar

```sql
REVOKE INSERT ON public."NombreTabla" FROM usuario_consulta;
```

---

## 6. Privilegios granulares (a nivel de columna)

`SELECT`, `INSERT` y `UPDATE` pueden limitarse a **columnas específicas**. Los atributos van **entre paréntesis, sin espacio**, justo después del privilegio. Si no se especifican, el privilegio aplica a **todas** las columnas.

```sql
GRANT SELECT (nombre, correo)  ON empleados            TO analista;
GRANT UPDATE (descripcion)     ON public."CatalogoExtras" TO usuario_consulta;
GRANT update (calle)           ON esquema1.tabla1       TO fulanito;
```

> Caso típico: Recursos Humanos puede ver `nombre` de un empleado pero **no** su `salario`. En `INSERT` granular, las columnas no especificadas se rellenan con su valor por defecto o `NULL`.

---

## 7. Roles de grupo (gestión de miembros)

Los miembros de un rol de grupo se administran con `GRANT`/`REVOKE`:

```sql
GRANT  grupo_consultas TO usuario_consulta;
REVOKE grupo_consultas FROM usuario_consulta;
```

Verifica el resultado en la columna **"Member of"** con `\du` o `\dg`. Un usuario puede pertenecer a **varios** roles; en ese caso obtiene la **suma** de todos sus permisos.

---

## 8. Roles por defecto (predefinidos del sistema)

| Rol | Acceso permitido |
|-----|-----------------|
| `pg_read_all_settings` | Lee todas las variables de configuración, incluso las reservadas a superusuarios |
| `pg_read_all_stats` | Lee todas las vistas `pg_stat_*` y extensiones de estadísticas |
| `pg_stat_scan_tables` | Ejecuta funciones de supervisión con bloqueos `ACCESS SHARE` |
| `pg_monitor` | Lee/ejecuta vistas de monitoreo (incluye los tres roles anteriores) |
| `pg_signal_backend` | Cancela consultas o termina sesiones de otro backend |

---

## 9. Códigos de privilegios (cómo leer `\dp` y `\dn+`)

PostgreSQL muestra los permisos como letras. Memoriza estas:

**Sobre tablas:**

| Letra | Privilegio |
|:-----:|-----------|
| `a` | INSERT (inserción) |
| `r` | SELECT (lectura) |
| `w` | UPDATE (escritura) |
| `d` | DELETE (borrado) |
| `D` | TRUNCATE (vaciado) |
| `x` | REFERENCES (claves/relaciones) |
| `t` | TRIGGER (disparadores) |
| **`arwdDxt`** | **ALL PRIVILEGES** (en tablas) |

**Sobre bases de datos y esquemas:**

| Letra | Privilegio |
|:-----:|-----------|
| `c` | CONNECT (base de datos) |
| `C` | CREATE (BD o esquema) |
| `T` | TEMPORARY (base de datos) |
| `U` | USAGE (esquema) |

> Ejemplo real de `\dp padron_electoral`: `postgres=arwdDxt/postgres` significa que `postgres` tiene **todos** los privilegios y fue concedido por `postgres` (lo que va después de `/`). Una línea como `=Tc/postgres` con el lado izquierdo vacío indica permisos del rol **PUBLIC**.

---

## 10. Buenas prácticas de control de acceso (modelo recomendado)

Basado en el principio de **mínimo privilegio**:

1. **No uses el usuario maestro/`postgres` para la aplicación.** Resérvalo para administración (crear roles, usuarios y BDs).
2. **Crea roles por caso de uso**, no permisos sueltos por usuario: típicamente `readonly` y `readwrite`.
3. **Asigna roles a usuarios**, no permisos individuales. Así revocar es trivial (`REVOKE readwrite FROM app_user;`).
4. **Cuidado con el esquema y rol `public`.** Todo usuario nuevo hereda `public` y por defecto puede crear objetos en el esquema `public`. Para un verdadero solo-lectura hay que neutralizarlo:
   ```sql
   REVOKE CREATE ON SCHEMA public FROM PUBLIC;
   REVOKE ALL ON DATABASE mydatabase FROM PUBLIC;
   ```
5. **Permisos para tablas futuras** con `ALTER DEFAULT PRIVILEGES`:
   ```sql
   ALTER DEFAULT PRIVILEGES IN SCHEMA myschema GRANT SELECT ON TABLES TO readonly;
   ```

### Plantilla de referencia (readonly + readwrite)

```sql
-- Neutralizar 'public'
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
REVOKE ALL ON DATABASE mydatabase FROM PUBLIC;

-- Rol de solo lectura
CREATE ROLE readonly;
GRANT CONNECT ON DATABASE mydatabase TO readonly;
GRANT USAGE   ON SCHEMA myschema     TO readonly;
GRANT SELECT  ON ALL TABLES IN SCHEMA myschema TO readonly;
ALTER DEFAULT PRIVILEGES IN SCHEMA myschema GRANT SELECT ON TABLES TO readonly;

-- Rol de lectura-escritura
CREATE ROLE readwrite;
GRANT CONNECT ON DATABASE mydatabase TO readwrite;
GRANT USAGE, CREATE ON SCHEMA myschema TO readwrite;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA myschema TO readwrite;

-- Usuarios que heredan los roles
CREATE USER reporting_user WITH PASSWORD 'secreto';
GRANT readonly TO reporting_user;
CREATE USER app_user WITH PASSWORD 'secreto';
GRANT readwrite TO app_user;
```

---

## 11. Backup y Restore

PostgreSQL respalda con `pg_dump` y restaura con `pg_restore`. En pgAdmin: clic derecho sobre la base → **Backup** / **Restore**.

### Los cuatro formatos de backup

| Formato | Qué es | Cuándo usarlo |
|---------|--------|---------------|
| **Custom** | Formato binario propio de PostgreSQL, optimizado y con más opciones. Solo se recupera con pgAdmin/psql. | Recomendado en general; respaldos potentes |
| **Tar** | Archivo comprimido con la estructura de la BD | Respaldo portable |
| **Plain** | SQL plano (`CREATE TABLE`, `INSERT`…) como un gran script | **Migrar entre versiones distintas** de PostgreSQL |
| **Directory** | Estructura **sin comprimir** de la BD | Respaldos por archivos/paralelizables |

> **Nota clave:** para restaurar en una **versión diferente** de PostgreSQL, usa **Plain**, porque el formato Custom puede variar entre versiones.

### Pasos resumidos
- **Backup:** definir nombre de archivo → elegir formato → dejar el resto por defecto.
- **Restore:** indicar formato (`Custom or Tar`) → seleccionar el archivo de backup → dejar el resto por defecto.

---

# PARTE 2 · Cuestionario tipo certificación

> **Instrucciones:** marca con una **`X`** una sola opción por pregunta. Las respuestas correctas están al final, en la sección *Clave de respuestas*. No hagas trampa: primero responde, luego corrige.

**1. ¿Cuál es la diferencia fundamental entre un rol y un usuario en PostgreSQL?**
- [ ] A) El usuario es global y el rol es local a una base de datos
- [ ] B) El usuario puede hacer login y el rol no, por defecto
- [ ] C) El rol puede tener contraseña y el usuario no
- [ ] D) No existe ninguna diferencia técnica

**2. Para que un usuario pueda ejecutar `SELECT` sobre una tabla, ¿qué ruta de permisos necesita como mínimo?**
- [ ] A) Solo `SELECT` sobre la tabla
- [ ] B) `CONNECT` a la BD + `SELECT` sobre la tabla
- [ ] C) `CONNECT` a la BD + `USAGE` en el esquema + `SELECT` sobre la tabla
- [ ] D) `SUPERUSER`

**3. ¿Qué privilegio permite "entrar al edificio" (iniciar sesión en la base de datos)?**
- [ ] A) `USAGE`
- [ ] B) `CREATE`
- [ ] C) `CONNECT`
- [ ] D) `SELECT`

**4. El privilegio `USAGE` sobre un esquema permite:**
- [ ] A) Ver el contenido de todas las tablas del esquema
- [ ] B) El derecho de tránsito para que el motor busque objetos en el esquema
- [ ] C) Crear nuevas tablas en el esquema
- [ ] D) Conectarse a la base de datos

**5. ¿Qué instrucción crea un usuario que puede iniciar sesión con contraseña?**
- [ ] A) `CREATE ROLE consulta;`
- [ ] B) `CREATE ROLE consulta WITH LOGIN PASSWORD '123';`
- [ ] C) `CREATE GROUP consulta;`
- [ ] D) `ALTER TABLE consulta ADD LOGIN;`

**6. Desde la versión 9.3, `CREATE USER` es:**
- [ ] A) Un comando obsoleto que ya no funciona
- [ ] B) Un alias de `CREATE ROLE`
- [ ] C) Exclusivo para superusuarios
- [ ] D) Solo válido en pgAdmin

**7. ¿Qué comando de psql lista los usuarios/roles y sus atributos?**
- [ ] A) `\dt`
- [ ] B) `\l`
- [ ] C) `\du`
- [ ] D) `\dn`

**8. En la salida de `\du`, ¿cómo identificas un rol que NO es usuario?**
- [ ] A) Aparece en rojo
- [ ] B) Muestra el atributo `Cannot login`
- [ ] C) No tiene nombre
- [ ] D) Aparece con `Superuser`

**9. ¿Qué comando muestra los permisos sobre las tablas?**
- [ ] A) `\dp`
- [ ] B) `\df`
- [ ] C) `\dv`
- [ ] D) `\timing`

**10. El código de privilegios `arwdDxt` sobre una tabla equivale a:**
- [ ] A) Solo lectura
- [ ] B) `ALL PRIVILEGES`
- [ ] C) Solo `INSERT` y `UPDATE`
- [ ] D) Permisos a nivel de esquema

**11. En los códigos de privilegio de tabla, la letra `r` corresponde a:**
- [ ] A) `INSERT`
- [ ] B) `SELECT`
- [ ] C) `UPDATE`
- [ ] D) `REFERENCES`

**12. La letra `w` en los privilegios de tabla representa:**
- [ ] A) `DELETE`
- [ ] B) `UPDATE`
- [ ] C) `TRUNCATE`
- [ ] D) `TRIGGER`

**13. ¿Qué formato de backup se recomienda para restaurar en una versión DIFERENTE de PostgreSQL?**
- [ ] A) Custom
- [ ] B) Tar
- [ ] C) Plain
- [ ] D) Directory

**14. El formato de backup `Custom`:**
- [ ] A) Genera SQL plano legible en cualquier editor
- [ ] B) Es un formato binario propio de PostgreSQL, recuperable solo con pgAdmin/psql
- [ ] C) No se puede comprimir
- [ ] D) Solo guarda la estructura, no los datos

**15. ¿Qué herramientas usa PostgreSQL para respaldo y restauración?**
- [ ] A) `mysqldump` y `mysqlimport`
- [ ] B) `pg_dump` y `pg_restore`
- [ ] C) `backup` y `restore`
- [ ] D) `cp` y `tar`

**16. Para conceder todos los privilegios de una sola vez en un `GRANT` se usa:**
- [ ] A) `EVERYTHING`
- [ ] B) `FULL`
- [ ] C) `ALL`
- [ ] D) `*`

**17. ¿Cuál es la sintaxis correcta de GRANT?**
- [ ] A) `GRANT <objeto> TO <privilegios> ON <roles>`
- [ ] B) `GRANT <privilegios> ON <objeto> TO <roles>`
- [ ] C) `GRANT TO <roles> <privilegios>`
- [ ] D) `GRANT <roles> ON <privilegios>`

**18. Para dar permiso de actualización SOLO sobre la columna `calle` de `esquema1.tabla1`:**
- [ ] A) `GRANT UPDATE ON esquema1.tabla1(calle) TO fulanito;`
- [ ] B) `GRANT UPDATE(calle) ON esquema1.tabla1 TO fulanito;`
- [ ] C) `GRANT calle ON UPDATE esquema1.tabla1 TO fulanito;`
- [ ] D) `GRANT UPDATE calle ON esquema1.tabla1 TO fulanito;`

**19. Al conceder `INSERT` granular sobre ciertas columnas, las columnas no especificadas se llenan con:**
- [ ] A) Ceros siempre
- [ ] B) Su valor por defecto o `NULL`
- [ ] C) El último valor insertado
- [ ] D) Un error que aborta el INSERT

**20. La eliminación de un privilegio se hace con:**
- [ ] A) `DELETE`
- [ ] B) `DROP`
- [ ] C) `REVOKE`
- [ ] D) `REMOVE`

**21. ¿Cuál instrucción quita la membresía de un rol de grupo a un usuario?**
- [ ] A) `DROP grupo FROM usuario;`
- [ ] B) `REVOKE grupo FROM usuario;`
- [ ] C) `DELETE grupo TO usuario;`
- [ ] D) `ALTER usuario REMOVE grupo;`

**22. ¿En qué columna de `\du`/`\dg` se ven los roles de grupo a los que pertenece un usuario?**
- [ ] A) Attributes
- [ ] B) Role name
- [ ] C) Member of
- [ ] D) Owner

**23. ¿Qué afirmación sobre los roles es correcta?**
- [ ] A) Los roles dependen de una base de datos específica
- [ ] B) Hay que cambiar de base de datos para crear cada rol
- [ ] C) Los roles son independientes de las bases de datos
- [ ] D) Solo el SO puede crear roles

**24. El usuario `postgres` creado durante la instalación tiene por defecto el rol de:**
- [ ] A) Solo lectura
- [ ] B) Superusuario
- [ ] C) Sin privilegios
- [ ] D) Replicación únicamente

**25. ¿Por qué NO se recomienda trabajar siempre con el usuario `postgres`?**
- [ ] A) Es lento
- [ ] B) Tiene poder para borrar bases de datos y un error puede arruinarlo todo
- [ ] C) No puede crear tablas
- [ ] D) Caduca cada 24 horas

**26. ¿Qué atributo diferencia en pgAdmin si defines un rol o un usuario?**
- [ ] A) Superuser?
- [ ] B) Create databases?
- [ ] C) Can login?
- [ ] D) Update catalog?

**27. La opción "Update catalog?" en pgAdmin solo puede activarse si antes se activa:**
- [ ] A) Create roles?
- [ ] B) Superusuario
- [ ] C) Create databases?
- [ ] D) Can login?

**28. El mensaje `FATAL: role "x" is not permitted to log in` aparece cuando el rol tiene:**
- [ ] A) `NOSUPERUSER`
- [ ] B) `NOLOGIN`
- [ ] C) `NOCREATEDB`
- [ ] D) `NOINHERIT`

**29. ¿Cuál es la terminal interactiva de línea de comandos de PostgreSQL?**
- [ ] A) pgAdmin
- [ ] B) psql
- [ ] C) bash
- [ ] D) PuTTY

**30. El comando `\timing` sirve para:**
- [ ] A) Cerrar la consola
- [ ] B) Activar/desactivar el contador de tiempo por consulta
- [ ] C) Programar tareas
- [ ] D) Ver la hora del servidor

**31. ¿Qué comando muestra la estructura de una tabla específica?**
- [ ] A) `\dt`
- [ ] B) `\d <nombre_tabla>`
- [ ] C) `\l`
- [ ] D) `\dn`

**32. En los privilegios de base de datos, la letra `c` (minúscula) representa:**
- [ ] A) CREATE
- [ ] B) CONNECT
- [ ] C) TEMPORARY
- [ ] D) COLUMN

**33. Sobre un esquema, la combinación de privilegios `UC` significa:**
- [ ] A) USAGE y CONNECT
- [ ] B) USAGE y CREATE
- [ ] C) UPDATE y CREATE
- [ ] D) USER y CONNECT

**34. ¿Qué hace `REVOKE CREATE ON SCHEMA public FROM PUBLIC;` en el modelo de buenas prácticas?**
- [ ] A) Borra el esquema public
- [ ] B) Impide que cualquier usuario cree objetos en el esquema public por herencia
- [ ] C) Elimina todos los usuarios
- [ ] D) Da permisos de creación a todos

**35. Para que un usuario también obtenga permisos sobre tablas creadas en el FUTURO se usa:**
- [ ] A) `GRANT FUTURE ON ...`
- [ ] B) `ALTER DEFAULT PRIVILEGES IN SCHEMA ... GRANT ...`
- [ ] C) `CREATE FUTURE PERMISSION ...`
- [ ] D) No es posible, hay que repetir el GRANT manualmente

**36. Si un usuario es miembro de varios roles con permisos distintos, obtiene:**
- [ ] A) Solo los permisos del primer rol
- [ ] B) Solo los permisos del último rol asignado
- [ ] C) La suma de todos los permisos
- [ ] D) Ningún permiso por conflicto

**37. ¿Qué comando de psql ejecuta los comandos contenidos en un archivo?**
- [ ] A) `\s <archivo>`
- [ ] B) `\i <archivo>`
- [ ] C) `\h <archivo>`
- [ ] D) `\c <archivo>`

**38. ¿Qué comando lista las bases de datos y sus propietarios?**
- [ ] A) `\dt`
- [ ] B) `\du`
- [ ] C) `\l`
- [ ] D) `\dp`

**39. La letra `D` (mayúscula) en privilegios de tabla corresponde a:**
- [ ] A) DELETE
- [ ] B) TRUNCATE
- [ ] C) DATABASE
- [ ] D) DEFAULT

**40. ¿Cuál de estos NIVELES NO forma parte de la estructura de almacenamiento de PostgreSQL?**
- [ ] A) Motor de base de datos
- [ ] B) Esquemas
- [ ] C) Tablas
- [ ] D) Carpetas del escritorio

---

# PARTE 3 · Examen Práctico

> **Entorno:** máquina virtual con PostgreSQL en ejecución y pgAdmin disponible. Puedes resolver los ejercicios por **consola (psql)** o por **interfaz gráfica (pgAdmin)**, salvo que el ejercicio pida una vía específica. **Documenta cada paso** con el comando ejecutado y una captura o transcripción de la salida.
>
> Sugerencia: activa `\timing` al inicio de tu sesión de consola.

## Bloque A — Conexión e inspección inicial

**A1.** Conéctate al motor como `postgres` (por instalación directa o por contenedor Docker). Ejecuta `SELECT version();` y registra la versión del servidor.

**A2.** Lista todas las bases de datos con sus propietarios. ¿Cuál es la base de datos del *core* que no deberías usar para fines operativos y por qué?

**A3.** Lista todos los roles/usuarios actuales. Identifica cuáles son **roles** (sin login) y cuáles son **usuarios** (con login), justificando con la columna *Attributes*.

## Bloque B — Creación de roles y usuarios

**B4.** Crea una base de datos llamada `tribunal` (si no existe).

**B5.** Crea un **rol de grupo** llamado `grupo_consultas` (sin capacidad de login).

**B6.** Crea un **usuario** llamado `consulta` con login, contraseña `'123456'`, sin ser superusuario, que herede privilegios, sin permiso para crear BDs ni roles, sin replicación y con `VALID UNTIL 'infinity'`. Escribe la instrucción completa en una sola línea.

**B7.** Verifica con `\du` que `consulta` tiene login y `grupo_consultas` muestra `Cannot login`. Adjunta la salida.

## Bloque C — Validación de acceso

**C8.** Desde una **segunda terminal**, conéctate a la base `tribunal` usando el usuario `consulta`. Confirma que el acceso funciona.

**C9.** Vuelve a la terminal de `postgres` y ejecuta `ALTER ROLE consulta WITH NOLOGIN;`. Intenta reconectarte como `consulta` desde la segunda terminal y **transcribe el mensaje de error exacto** que aparece.

**C10.** Restaura el acceso con `ALTER ROLE consulta WITH LOGIN;` y confirma que vuelve a conectar.

## Bloque D — Privilegios escalonados (el caso del solo-lectura)

> Crea al menos una tabla en el esquema `public` de `tribunal` (por ejemplo `padron_electoral` con algunas columnas y filas) para poder probar.

**D11.** Conéctate a `tribunal` y concede a `consulta`, en orden, los permisos necesarios para que pueda **leer** todas las tablas:
- `CONNECT` sobre la base
- `USAGE` sobre el esquema `public`
- `SELECT` sobre todas las tablas (y secuencias si hay autonuméricos)

**D12.** Comprueba con `\dp` los permisos resultantes sobre tu tabla e **interpreta los códigos** que aparecen (ej. `r`, `arwdDxt`, la parte después de `/`).

**D13.** **Prueba negativa:** desde el usuario `consulta`, intenta hacer un `INSERT` en la tabla. Debe fallar. Explica por qué falla aunque tenga `CONNECT` y `USAGE`.

**D14.** Concede ahora `INSERT` sobre esa tabla a `consulta`, repite el `INSERT` y verifica que ya funciona. Luego **revoca** ese `INSERT` con `REVOKE` y vuelve a comprobar `\dp`.

## Bloque E — Privilegios granulares por columna

**E15.** Concede a `consulta` permiso para actualizar **únicamente** una columna específica de tu tabla (por ejemplo `descripcion`), usando la sintaxis con paréntesis.

**E16.** Verifica los *Column privileges* con `\dp`. Intenta actualizar una columna **distinta** a la autorizada como `consulta` y comprueba que se deniega.

## Bloque F — Roles de grupo

**F17.** Asigna el usuario `consulta` como miembro de `grupo_consultas` con `GRANT`. Verifica la columna *Member of* en `\du`.

**F18.** Concede algún privilegio de lectura al **grupo** (`grupo_consultas`) y razona si `consulta` lo hereda automáticamente.

**F19.** Quita la membresía con `REVOKE grupo_consultas FROM consulta;` y confirma el cambio.

## Bloque G — Buenas prácticas (modelo readonly / readwrite)

**G20.** En `tribunal`, aplica el modelo de mínimo privilegio:
1. Neutraliza el rol `public`: `REVOKE CREATE ON SCHEMA public FROM PUBLIC;` y `REVOKE ALL ON DATABASE tribunal FROM PUBLIC;`
2. Crea los roles `readonly` y `readwrite` con los `GRANT` apropiados sobre la BD, el esquema y todas las tablas.
3. Usa `ALTER DEFAULT PRIVILEGES` para que ambos roles cubran tablas **futuras**.
4. Crea un usuario `reportes` (hereda `readonly`) y un usuario `app` (hereda `readwrite`).

**G21.** Crea una **tabla nueva** después de haber configurado los *default privileges* y comprueba que `reportes` puede hacer `SELECT` sobre ella **sin** un `GRANT` adicional.

## Bloque H — Backup y Restore

**H22.** Desde pgAdmin, genera un **Backup** de la base `tribunal` en formato **Custom**. Indica el nombre de archivo usado.

**H23.** Genera un segundo backup en formato **Plain** y abre el archivo en un editor de texto. Describe qué encuentras dentro (busca `CREATE TABLE`, `INSERT`, etc.).

**H24.** Simula una pérdida: crea una base vacía `tribunal_restore` y **restaura** sobre ella el backup en formato *Custom or Tar*. Verifica que las tablas y datos están presentes.

**H25.** **Pregunta de análisis:** si tuvieras que mover esta base a un servidor con una **versión diferente** de PostgreSQL, ¿qué formato elegirías y por qué?

## Bloque I — Limpieza

**I26.** Elimina los objetos de prueba que ya no necesites con `DROP ROLE` (recuerda revocar permisos o reasignar objetos antes si un rol es propietario de alguno). Documenta el orden en que lo hiciste y cualquier error de dependencia que hayas tenido que resolver.

---

### Criterios de evaluación sugeridos

| Criterio | Peso |
|----------|:----:|
| Comandos correctos y bien formados | 30% |
| Interpretación de salidas (`\du`, `\dp`, códigos de privilegio) | 20% |
| Pruebas negativas (entender *por qué* algo se deniega) | 20% |
| Backup/restore funcional y justificación de formatos | 20% |
| Orden, documentación y limpieza | 10% |

---

# Clave de respuestas (Cuestionario)

> Revisa solo después de haber respondido todo.

| # | R | # | R | # | R | # | R |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | B | 11 | B | 21 | B | 31 | B |
| 2 | C | 12 | B | 22 | C | 32 | B |
| 3 | C | 13 | C | 23 | C | 33 | B |
| 4 | B | 14 | B | 24 | B | 34 | B |
| 5 | B | 15 | B | 25 | B | 35 | B |
| 6 | B | 16 | C | 26 | C | 36 | C |
| 7 | C | 17 | B | 27 | B | 37 | B |
| 8 | B | 18 | B | 28 | B | 38 | C |
| 9 | A | 19 | B | 29 | B | 39 | B |
| 10 | B | 20 | C | 30 | B | 40 | D |

**Escala de autoevaluación:** 36–40 excelente · 30–35 bueno · 24–29 repasar las partes 5, 6 y 9 · menos de 24, vuelve al resumen completo antes del práctico.
