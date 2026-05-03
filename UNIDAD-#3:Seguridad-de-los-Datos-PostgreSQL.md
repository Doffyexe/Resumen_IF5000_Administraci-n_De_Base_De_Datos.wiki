---
# 🔐 Seguridad de los Datos en PostgreSQL
---

## ⚠️ Ala hora de gestionar permisos de usuario en PostgreSQL 

- 🔑 Se deben diferenciar:
  - Privilegios sobre el **motor de bases de datos**
  - Privilegios sobre las **bases de datos específicas**

- 👥 **Roles y usuarios NO son lo mismo** (aunque están relacionados)

- 🖥️ Los usuarios del **Sistema Operativo** son distintos a los del **motor PostgreSQL**

---

## 🛠️ Privilegios sobre el motor de bases de datos

---

### 🧩 Roles

- Objeto **global** dentro del motor PostgreSQL  
- Aplica a **todas las bases de datos**  
- ❌ No puede iniciar sesión directamente (consola psql y pgadmin)  

📌 Se utilizan para:
- Agrupar permisos  
- Asignar privilegios a múltiples usuarios  

---

### 👤 Usuario

- Es un **rol con permiso de inicio de sesión**  
- ✔️ Puede acceder mediante:
  - Terminal `psql`
  - Herramientas como **pgAdmin**

📌 También se les conoce como:
👉 **Roles con LOGIN**

---

### 🚨 Importante

Durante la instalación de PostgreSQL se crea por defecto el usuario:

- 👤 `postgres`

Este usuario:

- Tiene **todos los permisos (superusuario)** 🔓  
- Puede acceder al motor de base de datos  
- Está asociado al usuario del sistema operativo  

📌 Es el equivalente a un **administrador total del sistema**

---

## 🏗️ Estructura de la información en PostgreSQL

Cada nivel tiene propiedades de seguridad y control de acceso.

📌 Ejemplo de jerarquía:

- 🏢 Servidor PostgreSQL  
- 🗄️ Base de datos  
- 📂 Esquemas  
- 📊 Tablas / Objetos  

🔐 En cada nivel se pueden asignar:
- Permisos  
- Roles  
- Privilegios  

---

## 🖼️ Representación visual

![Estructura PostgreSQL](https://github.com/user-attachments/assets/8b9acc58-0ba0-4d79-8004-777b67118197)

---

## 🧠 Resumen rápido

- 🧩 **Rol** → agrupa permisos (no inicia sesión)  
- 👤 **Usuario** → rol con acceso (LOGIN)  
- 🔐 **Privilegios** → controlan acceso a recursos  
- 🏢 **Estructura** → niveles con seguridad independiente  

---

💡 **Tip para examen:**

👉 "Todo usuario es un rol, pero no todo rol es un usuario"

---
## 👥 Creación de Roles y Usuarios en PostgreSQL (pgAdmin)

---

### 🧭 Paso 1: Acceso a la creación de roles

Desde la conexión en **pgAdmin**:

👉 Buscar: **Login/Group Roles**  
👉 Clic derecho → **Create → Login/Group Role**

![Paso 1](https://github.com/user-attachments/assets/045fc300-866f-4508-bd58-b70ddcb03229)

---

### 📝 Paso 2: Pestaña General

Aquí se define:

- 🏷️ **Nombre del rol o usuario**

![Paso 2](https://github.com/user-attachments/assets/d858b9bc-ba08-4a94-ba1a-04782103a26e)

---

### 🔐 Paso 3: Pestaña Definition

En esta sección se configuran datos importantes de seguridad:

![Paso 3](https://github.com/user-attachments/assets/7100e79d-25b0-4741-915c-af0c08cbacf2)

Debes definir:

- 🔑 **Contraseña**
- 📅 **Fecha de caducidad de la contraseña**  
  👉 Buena práctica de seguridad
- 🔌 **Límite de conexiones**
  - `-1` → conexiones ilimitadas (por defecto)
  - ✔️ Recomendado: definir según necesidades del equipo

---

### ⚙️ Paso 4: Pestaña Privileges

Aquí defines si estás creando un **usuario o un rol**, y sus permisos:

![Paso 4](https://github.com/user-attachments/assets/b247c82f-f9bb-4dbf-8d29-94a740e1e775)

#### 🔍 Descripción de opciones:

- 🔑 **Can login?**  
  - ✔️ Sí → Usuario  
  - ❌ No → Rol  

- 👑 **Superuser**  
  - Permite control total del sistema  
  - ⚠️ Usar con precaución

- 🧩 **Create roles?**  
  - Permite crear o modificar roles en el servidor  

- 🗄️ **Create databases?**  
  - Permite crear nuevas bases de datos  

- ⚠️ **Update catalog?**  
  - Permite modificar los catálogos del sistema (En los catálogos se almacenan los datos de esquemas y tablas, relaciones, índice)
  - ❗ Solo disponible si es superusuario  
  - ❗ Puede afectar el funcionamiento del motor  

- 🔄 **Inherit rights from parent roles?**  
  - Permite heredar permisos de otros roles  
  - ✔️ Activado por defecto  

- 🔁 **Can initiate streaming replication and backups?**  
  - Permite realizar replicación y copias de seguridad  

---
### Paso 4: 

## 🧠 Resumen rápido

- 👤 **Usuario** → tiene login  
- 🧩 **Rol** → no tiene login  
- 🔐 **Privileges** → definen qué puede hacer cada perfil  
- ⚠️ **Superuser** → acceso total (usar con cuidado)

---

💡 **Tip para examen:**

👉 "El login define si es usuario o rol"  
👉 "Los privilegios definen el poder dentro del sistema"

---
# 🔐 Otorgamiento de Permisos en los Distintos Niveles

---

## 🗄️ Permisos de acceso a la Base de Datos

En esta sección se especifican las acciones permitidas para un **rol o usuario** sobre una base de datos.

![Permisos BD](https://github.com/user-attachments/assets/82889c78-a09d-43e0-98db-b6a5f673ee46)

---

### 👤 Grantee (Beneficiario)

Indica el **rol o usuario** al que se le asignarán los permisos.

---

### ⚙️ Privilegios disponibles

- 🔌 **CONNECT**  
  Permite al usuario conectarse a la base de datos.

- 🧩 **CREATE**  
  Autoriza al usuario a crear nuevos esquemas dentro de la base de datos.

- ⏳ **TEMPORARY**  
  Permite crear tablas temporales.

- 🔓 **ALL**  
  Otorga todos los privilegios anteriores de una sola vez.

---

## 🔁 WITH GRANT OPTION

📌 Este permiso es muy importante:

Cuando se activa, el usuario no solo recibe el privilegio, sino que también puede **otorgarlo a otros usuarios**.

---

### 📌 Ejemplo

Si al usuario `simulacro` se le asigna:

- CONNECT  
- WITH GRANT OPTION  

Entonces:

- ✔️ Puede conectarse a la base de datos  
- ✔️ Puede dar permiso CONNECT a otros usuarios  

---
### 👤 Grantor(Concede)

Quién le concedió esos permisos .

---

### 🧠 Resumen rápido

- 👤 **Grantee** → quién recibe el permiso  
- 🔐 **Privilegios** → qué puede hacer  
- 🔁 **WITH GRANT OPTION** → puede delegar permisos  

---

💡 **Tip para examen:**

👉 CONNECT = entrar  
👉 CREATE = construir  
👉 TEMP = temporal  
👉 GRANT OPTION = compartir permisos  

---
## 🗄️ Permisos de acceso a los Esquemas (Schemas)

En esta sección se definen las acciones permitidas para un **rol o usuario** sobre los objetos dentro de un esquema.

![Permisos Schema](https://github.com/user-attachments/assets/e0f111e0-13d1-444e-b285-1ed8579ca383)

---

### 🧭 Ruta para acceder

👉 Base de datos → **Schemas** → Seleccionar esquema → **Propiedades**

---

### 👤 Grantee (Beneficiario)

Indica el **rol o usuario** al que se le asignarán los permisos.

---

### ⚙️ Privilegios disponibles

- 🔍 **USAGE (U)**  
  Permite al usuario **acceder al esquema** y usar sus objetos (tablas, vistas, funciones).  
  ❗ Sin este permiso, el usuario no puede ver ni utilizar el contenido del esquema.

- 🧩 **CREATE (C)**  
  Permite crear nuevos objetos dentro del esquema:
  - Tablas  
  - Vistas  
  - Funciones  

- 🔓 **ALL**  
  Otorga todos los privilegios disponibles (USAGE + CREATE).

---

### 🔁 WITH GRANT OPTION

Permite que el usuario no solo tenga el permiso, sino que también pueda **asignarlo a otros usuarios**.

---

### 🧑‍⚖️ Grantor

Indica quién **otorga los permisos**.

---

### 🧠 Resumen rápido

- 👤 **Grantee** → quién recibe el permiso  
- 🧑‍⚖️ **Grantor** → quién lo otorga  
- 🔐 **USAGE** → usar el esquema  
- 🧩 **CREATE** → crear objetos  
- 🔁 **GRANT OPTION** → delegar permisos  

---

💡 **Tip para examen:**

👉 Sin **USAGE**, no hay acceso  
👉 Con **CREATE**, puedes construir dentro del esquema  
👉 Con **GRANT OPTION**, puedes compartir permisos  
---
## 🗄️ Permisos de acceso a las Tablas

En esta sección se definen las acciones permitidas para un **rol o usuario** sobre las tablas de una base de datos.

![Permisos Tablas](https://github.com/user-attachments/assets/6c2c40a4-c486-474f-a3c3-4416499b7921)

---

### 👤 Grantee (Beneficiario)

Indica el **rol o usuario** al que se le asignarán los permisos.

---

### ⚙️ Privilegios disponibles

- 🔍 **SELECT**  
  Permite consultar datos de la tabla.  
  👉 Ejemplo: `SELECT * FROM tabla;`

- ➕ **INSERT**  
  Permite insertar nuevas filas.  
  👉 Ejemplo: `INSERT INTO tabla VALUES (...);`

- ✏️ **UPDATE**  
  Permite modificar datos existentes.  
  👉 Ejemplo: `UPDATE tabla SET campo = valor;`

- ❌ **DELETE**  
  Permite eliminar filas.  
  👉 Ejemplo: `DELETE FROM tabla WHERE condición;`

- 🧹 **TRUNCATE**  
  Permite vaciar completamente la tabla (más rápido que DELETE).  
  👉 Ejemplo: `TRUNCATE TABLE tabla;`

- 🔗 **REFERENCES**  
  Permite usar la tabla en claves foráneas (relaciones con otras tablas).

- ⚡ **TRIGGER**  
  Permite crear triggers (disparadores) sobre la tabla.

---

### 🔁 WITH GRANT OPTION

📌 Si se activa junto a un privilegio:

- ✔️ El usuario puede usar ese permiso  
- ✔️ También puede **otorgarlo a otros usuarios**

---

### 🧑‍⚖️ Grantor

Indica quién **otorga los permisos**.

---

## 🧠 Resumen rápido

- 👤 **Grantee** → quién recibe el permiso  
- 🧑‍⚖️ **Grantor** → quién lo otorga  
- 🔐 **SELECT** → consultar  
- ➕ **INSERT** → agregar  
- ✏️ **UPDATE** → modificar  
- ❌ **DELETE** → eliminar  
- 🔁 **GRANT OPTION** → compartir permisos  

---

💡 **Tip para examen:**

👉 CRUD = SELECT, INSERT, UPDATE, DELETE  
👉 TRUNCATE = borrar todo rápido  
👉 REFERENCES = relaciones  
👉 TRIGGER = automatización  

---
#Tutoria de Joshua
https://drive.google.com/file/d/1AAcc6CEjxWwNqh9mBMvR62MrmyE6N84g/view


