# 🔐 Definiciones de Claves

---

## 🐧 Usuario - Contraseña: Sistema Operativo Ubuntu Server

Permite acceder al sistema operativo **Ubuntu Server**.

**Acceso remoto por SSH o mediante el hipervisor VirtualBox.**

📌 Ejemplo de conexión:

```bash
ssh usuario@ip_del_servidor
```

![Acceso Ubuntu Server](https://github.com/user-attachments/assets/f440b8ca-31f7-4598-815d-f9a32ff02ce9)

---

## 🐘 Usuario y Clave - Motor de Base de Datos PostgreSQL nativo en Ubuntu Server

Corresponde a las credenciales utilizadas para ingresar al motor de base de datos **PostgreSQL** instalado en Ubuntu Server.

### ⚙️ Instalar PostgreSQL

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
```

### 🖥️ Ingresar a la consola de psql

```bash
sudo -u postgres psql
```

### 🔐 Cambiar contraseña del usuario postgres

Esta contraseña se puede utilizar para ingresar desde la terminal `psql` o desde herramientas como **pgAdmin**.

```sql
ALTER USER postgres WITH PASSWORD 'linux';
```

---

## 🐳 Usuario y Clave - Motor de Base de Datos en Contenedor Docker

Se puede acceder mediante:

- 🖥️ Terminal
- 🌐 Herramientas como **pgAdmin**

Para crear el contenedor se deben definir:

- Nombre del contenedor  
- Contraseña del usuario de la base de datos  
- Redirección de puerto  
- Imagen a utilizar  

```bash
docker run --name contenedor-psql \
-e POSTGRES_PASSWORD=linux \
-d -p 2022:5432 postgres
```

📌 Esta contraseña se utiliza para acceder al motor PostgreSQL dentro del contenedor.

```bash
docker run -it --rm \
--link contenedor-psql:postgres \
postgres psql -h postgres -U postgres
```
---

## 🌐 Usuario y Contraseña - Contenedor de pgAdmin4

Herramienta que permite ser accedida a través del navegador y es ejecutada desde un contenedor de Docker. 


📌 Para pgAdmin4 en contenedor normalmente se definen:

- Usuario (correo)
- Contraseña

Ejemplo:

```bash
docker run --name pgadmin \
-e PGADMIN_DEFAULT_EMAIL=admin@admin.com \
-e PGADMIN_DEFAULT_PASSWORD=admin \
-p 5050:80 \
-d dpage/pgadmin4
```

Luego acceder desde el navegador:

👉 http://localhost:5050

---

## 🧠 Resumen rápido

- 🖥️ **Ubuntu Server** → acceso al sistema operativo  
- 🗄️ **PostgreSQL local** → acceso al motor en el servidor  
- 🐳 **PostgreSQL Docker** → acceso al motor dentro de contenedor  
- 🌐 **pgAdmin** → interfaz gráfica web  
- 🔐 Cada entorno tiene **sus propias credenciales**

---