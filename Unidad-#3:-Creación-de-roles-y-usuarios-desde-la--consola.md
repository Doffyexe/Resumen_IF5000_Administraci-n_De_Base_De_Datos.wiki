# 🛡️ Seguridad de los Datos en PostgreSQL (Guía Paso a Paso)

## 📌 Introducción
En esta guía aprenderás a:
- Conectarte a PostgreSQL
- Crear usuarios y roles
- Asignar permisos (`GRANT`)
- Consultar roles y privilegios

---

# 🔐 1. Formas de conectarse a PostgreSQL

## 🔹 Opción A: Instalación local (RECOMENDADO)

```bash
sudo -u postgres psql
```

> No pide contraseña y usa el usuario del sistema.

---

## 🔹 Opción B: Conexión por red

```bash
psql -U postgres -h localhost -p 5432
```

> Puede pedir contraseña.

---

## 🔹 Opción C: Desde Docker

```bash
sudo docker run -it --rm --link Nombre_Contenedor:postgres postgres psql -h postgres -U postgres
```

> Se usa cuando PostgreSQL está en un contenedor.

---

# 👤 2. Crear usuarios y roles

## 🔹 Crear un usuario (LOGIN)

```sql
CREATE ROLE consulta 
WITH LOGIN 
PASSWORD '123456' 
NOSUPERUSER 
INHERIT 
NOCREATEDB 
NOCREATEROLE 
NOREPLICATION 
VALID UNTIL 'infinity';
```

> Este usuario puede iniciar sesión.

---

## 🔹 Crear un rol (grupo)

```sql
CREATE ROLE grupo_consultas;
```

> Este rol no puede iniciar sesión.

---

## 🔹 Diferencia entre usuario y rol

- Usuario → tiene `LOGIN`
- Rol → no tiene `LOGIN`

---

# 🔍 3. Ver roles y usuarios

```sql
\du
```

> Permite visualizar roles, usuarios y sus permisos.

---

# 🗄️ 4. Trabajar con bases de datos

## 🔹 Ver bases de datos

```sql
\l
```

---

## 🔹 Conectarse a la base de datos

```sql
\c Transportes
```

> Se utilizará la base de datos **Transportes**.

---

# 🔑 5. Asignar permisos (GRANT)

## 📌 Sintaxis general

```sql
GRANT privilegios ON objeto TO usuario_o_rol;
```

---

## 🔹 Permitir conexión a la base de datos

```sql
GRANT CONNECT ON DATABASE Transportes TO consulta;
```

---

## 🔹 Permitir uso del esquema

```sql
GRANT USAGE ON SCHEMA public TO consulta;
```

---

## 🔹 Permitir solo lectura (SELECT)

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA public TO consulta;
```

---

## 🔹 Permitir acceso a secuencias (autonuméricos)

```sql
GRANT SELECT ON ALL SEQUENCES IN SCHEMA public TO consulta;
```

---

## 🔹 Permisos sobre una tabla específica

```sql
GRANT SELECT ON public.estacion TO consulta;
```

---

## 🔹 Permisos sobre una columna específica

```sql
GRANT UPDATE(nombre) ON public.estacion TO consulta;
```

> Los paréntesis indican columnas específicas.

---

## 🔹 Dar todos los permisos

```sql
GRANT ALL ON public.estacion TO consulta;
```

---

# 👥 6. Uso de roles (grupos)

## 🔹 Dar permisos al grupo

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA public TO grupo_consultas;
```

---

## 🔹 Agregar usuario al grupo

```sql
GRANT grupo_consultas TO consulta;
```

> El usuario hereda los permisos del grupo.

---

# 🔎 7. Ver permisos

## 🔹 Ver esquemas y privilegios

```sql
\dn+
```

---

## 🔹 Ver permisos de una tabla

```sql
\dp nombre_tabla
```

### Ejemplo

```sql
\dp estacion
```

---

# 🚀 8. Permisos por defecto

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public 
GRANT SELECT ON TABLES TO consulta;
```

> Aplica permisos automáticamente a futuras tablas.

---

# ✅ Conclusión

En esta guía aprendiste a:
- Conectarte a PostgreSQL
- Crear usuarios y roles
- Asignar permisos
- Consultar privilegios