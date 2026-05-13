# Guía de Seguridad en PostgreSQL: Roles, Usuarios y Permisos (RBAC)

**IF-5100 Administración de Bases de Datos — Universidad de Costa Rica, Sede Liberia**

---

## Tabla de Contenidos

1. [¿Qué es RBAC?](#1-qué-es-rbac)
2. [Blindaje Inicial: Revocar Permisos Públicos](#2-blindaje-inicial-revocar-permisos-públicos)
3. [Creación de Roles](#3-creación-de-roles)
4. [Permisos de Conexión a la Base de Datos](#4-permisos-de-conexión-a-la-base-de-datos)
5. [Permisos sobre Esquemas](#5-permisos-sobre-esquemas)
6. [Permisos sobre Tablas](#6-permisos-sobre-tablas)
7. [Permisos para Tablas Futuras (DEFAULT PRIVILEGES)](#7-permisos-para-tablas-futuras-default-privileges)
8. [Creación de Usuarios](#8-creación-de-usuarios)
9. [Asignación de Roles a Usuarios](#9-asignación-de-roles-a-usuarios)
10. [Resumen Visual del Flujo](#10-resumen-visual-del-flujo)
11. [Referencia Rápida de Comandos](#11-referencia-rápida-de-comandos)

---

## 1. ¿Qué es RBAC?

**Role-Based Access Control (RBAC)** es un modelo de seguridad donde los permisos se asignan a *roles*, y los usuarios heredan esos permisos al ser vinculados a un rol.

```
Usuario → Rol → Permisos (sobre BD, esquemas, tablas)
```

**Principio clave:** *Menor Privilegio* — cada usuario/rol debe tener únicamente los permisos estrictamente necesarios para su función.

---

## 2. Blindaje Inicial: Revocar Permisos Públicos

Por defecto, PostgreSQL otorga permisos permisivos al rol especial `PUBLIC` (que representa a *todos los usuarios*). El primer paso es revocarlos.

### ¿Por qué hacerlo?

- Cualquier usuario nuevo hereda los permisos de `PUBLIC`.
- Sin blindaje, cualquiera puede conectarse a la BD o crear objetos en `public`.

### Código

```sql
-- 1. Revocar permiso de CREAR objetos en el esquema public
REVOKE CREATE ON SCHEMA public FROM PUBLIC;

-- 2. Revocar permiso de CONECTARSE a la base de datos
--    (reemplaza 'nombre_bd' con el nombre real de tu base de datos)
REVOKE CONNECT ON DATABASE nombre_bd FROM PUBLIC;
```
`REVOKE ALL ON DATABASE mydatabase FROM PUBLIC;
`

> **Nota:** Después de esto, ningún usuario podrá conectarse a la BD a menos que se le otorgue explícitamente el permiso `CONNECT`.

---

## 3. Creación de Roles

Un **rol** en PostgreSQL es una entidad que puede recibir permisos. Se diferencia de un usuario en que, por defecto, no tiene contraseña ni capacidad de login.

### Sintaxis básica

```sql
-- Rol sin capacidad de login (solo agrupa permisos)
CREATE ROLE nombre_rol;

-- Rol con capacidad de login (equivalente a usuario)
CREATE ROLE nombre_rol LOGIN PASSWORD 'contraseña_segura';
```

### Opciones comunes de `CREATE ROLE`

| Opción | Descripción |
|--------|-------------|
| `LOGIN` | Permite al rol iniciar sesión |
| `NOLOGIN` | No puede iniciar sesión (por defecto) |
| `PASSWORD 'xxx'` | Establece contraseña |
| `SUPERUSER` | Tiene todos los privilegios (usar con extrema cautela) |
| `CREATEDB` | Puede crear bases de datos |
| `CREATEROLE` | Puede crear otros roles |
| `INHERIT` | Hereda permisos de roles que se le asignen (por defecto) |

### Ejemplo

```sql
CREATE ROLE auditor_externo;
CREATE ROLE vendedor;
CREATE ROLE gerente_rh;
```

---

## 4. Permisos de Conexión a la Base de Datos

Tras el blindaje inicial, hay que otorgar `CONNECT` explícitamente a los roles que lo necesiten.

```sql
-- Otorgar conexión a la BD a un rol específico
GRANT CONNECT ON DATABASE nombre_bd TO nombre_rol;

-- Ejemplo con múltiples roles
GRANT CONNECT ON DATABASE erp_guanacaste TO auditor_externo;
GRANT CONNECT ON DATABASE erp_guanacaste TO vendedor;
GRANT CONNECT ON DATABASE erp_guanacaste TO gerente_rh;
```

---

## 5. Permisos sobre Esquemas

Antes de acceder a tablas dentro de un esquema, el rol debe tener permisos sobre el **esquema** mismo.

### Tipos de permisos en esquemas

| Permiso | Descripción |
|---------|-------------|
| `USAGE` | Permite ver/usar los objetos del esquema (necesario para acceder a tablas) |
| `CREATE` | Permite crear nuevos objetos (tablas, vistas, etc.) dentro del esquema |

### Código

```sql
-- Solo lectura/uso del esquema (sin poder crear objetos)
GRANT USAGE ON SCHEMA nombre_esquema TO nombre_rol;

-- Uso + creación de objetos en el esquema
GRANT USAGE, CREATE ON SCHEMA nombre_esquema TO nombre_rol;

-- Ejemplo
GRANT USAGE ON SCHEMA ventas TO vendedor;
GRANT USAGE, CREATE ON SCHEMA inventario TO bibliotecologo;
```

---

## 6. Permisos sobre Tablas

Una vez que el rol puede acceder al esquema, se le otorgan permisos específicos sobre las tablas.

### Tipos de permisos DML

| Permiso | Operación SQL |
|---------|---------------|
| `SELECT` | Consultar datos (`SELECT`) |
| `INSERT` | Insertar filas (`INSERT`) |
| `UPDATE` | Actualizar filas (`UPDATE`) |
| `DELETE` | Eliminar filas (`DELETE`) |
| `ALL PRIVILEGES` | Todos los permisos anteriores juntos |

### Código

```sql
-- Solo lectura en todas las tablas actuales de un esquema
GRANT SELECT ON ALL TABLES IN SCHEMA nombre_esquema TO nombre_rol;

-- Lectura y escritura completa (DML total)
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA nombre_esquema TO nombre_rol;

-- Todos los privilegios
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA nombre_esquema TO nombre_rol;

-- Ejemplo
GRANT SELECT ON ALL TABLES IN SCHEMA ventas TO auditor_externo;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA ventas TO vendedor;
```

> **Importante:** `ON ALL TABLES IN SCHEMA` aplica solo a las tablas que ya existen en el momento de ejecutar el comando. Las tablas creadas en el futuro no quedan cubiertas automáticamente — para eso se usan los `DEFAULT PRIVILEGES`.

---

## 7. Permisos para Tablas Futuras (DEFAULT PRIVILEGES)

`ALTER DEFAULT PRIVILEGES` permite definir qué permisos se otorgarán automáticamente a los objetos que se creen *en el futuro* dentro de un esquema.

### Sintaxis

```sql
ALTER DEFAULT PRIVILEGES
  IN SCHEMA nombre_esquema
  GRANT tipo_permiso ON TABLES TO nombre_rol;
```

### Código por tipo de acceso

```sql
-- Tablas futuras: solo lectura
ALTER DEFAULT PRIVILEGES IN SCHEMA nombre_esquema
  GRANT SELECT ON TABLES TO nombre_rol;

-- Tablas futuras: lectura y escritura
ALTER DEFAULT PRIVILEGES IN SCHEMA nombre_esquema
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO nombre_rol;

-- Tablas futuras: todos los privilegios
ALTER DEFAULT PRIVILEGES IN SCHEMA nombre_esquema
  GRANT ALL PRIVILEGES ON TABLES TO nombre_rol;

-- Ejemplo completo para auditor (lectura en ambos esquemas, actuales y futuros)
GRANT SELECT ON ALL TABLES IN SCHEMA ventas TO auditor_externo;
GRANT SELECT ON ALL TABLES IN SCHEMA recursos_humanos TO auditor_externo;

ALTER DEFAULT PRIVILEGES IN SCHEMA ventas
  GRANT SELECT ON TABLES TO auditor_externo;
ALTER DEFAULT PRIVILEGES IN SCHEMA recursos_humanos
  GRANT SELECT ON TABLES TO auditor_externo;
```

---

## 8. Creación de Usuarios

Un **usuario** en PostgreSQL es técnicamente un rol con la opción `LOGIN`. Puede crearse con `CREATE USER` (equivalente a `CREATE ROLE ... LOGIN`) o con `CREATE ROLE ... LOGIN`.

### Sintaxis

```sql
-- Forma 1: CREATE USER (siempre incluye LOGIN implícitamente)
CREATE USER nombre_usuario WITH PASSWORD 'contraseña_segura';

-- Forma 2: CREATE ROLE con LOGIN explícito
CREATE ROLE nombre_usuario LOGIN PASSWORD 'contraseña_segura';
```

### Buenas prácticas para contraseñas

- Mínimo 12 caracteres
- Combinar mayúsculas, minúsculas, números y símbolos
- Nunca usar el nombre del usuario como contraseña

### Ejemplo

```sql
CREATE USER kpmg_audit    WITH PASSWORD 'Audit@2024#Secure!';
CREATE USER carlos_ventas WITH PASSWORD 'Ventas#2024$Carlos';
CREATE USER ana_gerente   WITH PASSWORD 'Gerente@RH_2024!';
```

---

## 9. Asignación de Roles a Usuarios

Una vez creados los roles y usuarios por separado, se vinculan con `GRANT`.

```sql
-- Sintaxis general
GRANT nombre_rol TO nombre_usuario;

-- Ejemplo
GRANT auditor_externo TO kpmg_audit;
GRANT vendedor        TO carlos_ventas;
GRANT gerente_rh      TO ana_gerente;
```

> Un usuario puede tener **múltiples roles** asignados, heredando los permisos de todos ellos (siempre que el rol tenga la opción `INHERIT`, que es el comportamiento por defecto).

---

## 10. Resumen Visual del Flujo

El orden correcto para implementar RBAC en PostgreSQL siempre debe seguir esta secuencia:

```
1. REVOCAR permisos de PUBLIC (blindaje)
        ↓
2. CREATE ROLE (crear roles funcionales sin login)
        ↓
3. GRANT CONNECT ON DATABASE (permitir conexión)
        ↓
4. GRANT USAGE [, CREATE] ON SCHEMA (acceso al esquema)
        ↓
5. GRANT permisos ON ALL TABLES IN SCHEMA (tablas actuales)
        ↓
6. ALTER DEFAULT PRIVILEGES IN SCHEMA (tablas futuras)
        ↓
7. CREATE USER (crear usuarios con login y contraseña)
        ↓
8. GRANT rol TO usuario (vincular usuario con su rol)
```

---

## 11. Referencia Rápida de Comandos

```sql
-- ══════════════════════════════════════════
--  BLINDAJE INICIAL
-- ══════════════════════════════════════════
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
REVOKE CONNECT ON DATABASE nombre_bd FROM PUBLIC;

-- ══════════════════════════════════════════
--  ROLES
-- ══════════════════════════════════════════
CREATE ROLE nombre_rol;                          -- Rol sin login
CREATE ROLE nombre_rol LOGIN PASSWORD 'xxx';     -- Rol con login (= usuario)

-- ══════════════════════════════════════════
--  PERMISOS DE CONEXIÓN
-- ══════════════════════════════════════════
GRANT CONNECT ON DATABASE nombre_bd TO nombre_rol;

-- ══════════════════════════════════════════
--  PERMISOS DE ESQUEMA
-- ══════════════════════════════════════════
GRANT USAGE ON SCHEMA esquema TO rol;
GRANT USAGE, CREATE ON SCHEMA esquema TO rol;

-- ══════════════════════════════════════════
--  PERMISOS EN TABLAS ACTUALES
-- ══════════════════════════════════════════
GRANT SELECT ON ALL TABLES IN SCHEMA esquema TO rol;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA esquema TO rol;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA esquema TO rol;

-- ══════════════════════════════════════════
--  PERMISOS EN TABLAS FUTURAS
-- ══════════════════════════════════════════
ALTER DEFAULT PRIVILEGES IN SCHEMA esquema
  GRANT SELECT ON TABLES TO rol;

ALTER DEFAULT PRIVILEGES IN SCHEMA esquema
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO rol;

-- ══════════════════════════════════════════
--  USUARIOS
-- ══════════════════════════════════════════
CREATE USER nombre_usuario WITH PASSWORD 'contraseña_segura';

-- ══════════════════════════════════════════
--  ASIGNACIÓN
-- ══════════════════════════════════════════
GRANT nombre_rol TO nombre_usuario;

-- ══════════════════════════════════════════
--  CONSULTAR ROLES Y PERMISOS (útil para verificar)
-- ══════════════════════════════════════════
\du                                              -- Lista roles y usuarios en psql
SELECT * FROM information_schema.role_table_grants WHERE grantee = 'nombre_rol';
```

---

*Guía elaborada para IF-5100 Administración de Bases de Datos — UCR Sede Liberia*
