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