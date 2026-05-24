# Importación de distritos de Costa Rica a PostgreSQL

## Objetivo

Cargar únicamente los distritos de Costa Rica en la tabla `distritos`, utilizando los cantones ya almacenados en la base de datos PostgreSQL ubicada en una máquina virtual.

---

# Estructura de la tabla utilizada

La tabla `distritos` posee la siguiente estructura:

```sql
CREATE TABLE distritos(
    id_distrito INTEGER,
    id_canton INTEGER,
    nombre_distrito VARCHAR(50)
);
```

Los datos de provincias y cantones ya estaban cargados previamente.

---

# Paso 1: Instalar dependencias

Abrir PowerShell y ejecutar:

```powershell
python -m pip install requests
python -m pip install psycopg2-binary
```

Estas librerías permiten:

- `requests` → descargar información desde Internet.
- `psycopg2-binary` → conectar Python con PostgreSQL.

---

# Paso 2: Verificar conexión con PostgreSQL

Como PostgreSQL se encontraba dentro de una máquina virtual, fue necesario verificar la conectividad.

Ejecutar:

```powershell
Test-NetConnection 192.168.56.120 -Port 5432
```

Resultado esperado:

```text
ComputerName     : 192.168.56.120
RemotePort       : 5432
TcpTestSucceeded : True
```

Si aparece `True`, existe conexión con PostgreSQL.

---

# Paso 3: Configurar conexión en Python

Se cambió:

```python
host="localhost"
```

por:

```python
host="192.168.56.120"
```

Configuración final:

```python
conn = psycopg2.connect(
    dbname="hipodromo",
    user="postgres",
    password="linux",
    host="192.168.56.120",
    port="5432"
)
```

---

# Paso 4: Problema encontrado con GeoJSON

La URL original:

```python
https://raw.githubusercontent.com/schweini/CR_distritos_geojson/master/distritos.geojson
```

devolvía:

```text
Error descargando archivo: 404
```

Se reemplazó por:

```python
URL = "https://gist.githubusercontent.com/josuenoel/80daca657b71bc1cfd95a4e27d547abe/raw/provincias_cantones_distritos_costa_rica.json"
```

---

# Paso 5: Código final utilizado

Guardar como:

```text
prueba.py
```

Código:

```python
import requests
import psycopg2

URL = "https://gist.githubusercontent.com/josuenoel/80daca657b71bc1cfd95a4e27d547abe/raw/provincias_cantones_distritos_costa_rica.json"

conn = psycopg2.connect(
    dbname="hipodromo",
    user="postgres",
    password="linux",
    host="192.168.56.120",
    port="5432"
)

cur = conn.cursor()

print("Descargando distritos...")

response = requests.get(URL)

if response.status_code != 200:
    raise Exception(
        f"Error descargando archivo: {response.status_code}"
    )

data = response.json()

insertados = 0
omitidos = 0

for provincia_id, provincia in data["provincias"].items():

    for canton_codigo, canton in provincia["cantones"].items():

        nombre_canton = canton["nombre"]

        cur.execute("""
            SELECT id_canton
            FROM cantones
            WHERE UPPER(nombre_canton)=UPPER(%s)
        """, (nombre_canton,))

        resultado = cur.fetchone()

        if resultado is None:

            print(
                f"Cantón no encontrado: {nombre_canton}"
            )

            omitidos += len(
                canton["distritos"]
            )

            continue

        id_canton = resultado[0]

        for distrito_codigo, nombre_distrito in canton[
            "distritos"
        ].items():

            cur.execute("""
                SELECT 1
                FROM distritos
                WHERE id_canton=%s
                AND UPPER(
                    nombre_distrito
                )=UPPER(%s)
            """, (
                id_canton,
                nombre_distrito
            ))

            if cur.fetchone():

                omitidos += 1

                continue

            cur.execute("""
                INSERT INTO distritos(
                    id_canton,
                    nombre_distrito
                )
                VALUES(%s,%s)
            """, (
                id_canton,
                nombre_distrito
            ))

            insertados += 1

            print(
                f"Insertado: "
                f"{nombre_distrito}"
                f" -> "
                f"{nombre_canton}"
            )

conn.commit()

cur.close()
conn.close()

print(
    f"Insertados: {insertados}"
)

print(
    f"Omitidos: {omitidos}"
)

print(
    "Proceso finalizado"
)
```

---

# Paso 6: Ejecutar el programa

Abrir PowerShell:

```powershell
python prueba.py
```

---

# Errores encontrados y solución

## Error 1

```text
ModuleNotFoundError:
No module named 'requests'
```

Solución:

```powershell
python -m pip install requests
```

---

## Error 2

```text
connection refused localhost
```

Causa:

El programa intentaba conectarse a:

```python
host="localhost"
```

La base de datos estaba en una máquina virtual.

Solución:

```python
host="192.168.56.120"
```

---

## Error 3

```text
Error descargando archivo: 404
```

Causa:

La URL del GeoJSON ya no existía.

Solución:

Cambiar la fuente de datos por:

```python
https://gist.githubusercontent.com/josuenoel/80daca657b71bc1cfd95a4e27d547abe/raw/provincias_cantones_distritos_costa_rica.json
```

---

# Resultado final

El script:

✅ Consulta la tabla `cantones`

✅ Busca el `id_canton`

✅ Inserta únicamente registros en `distritos`

NO inserta:

- Provincias
- Cantones

Solo utiliza esos datos para establecer relaciones.

Tabla final utilizada:

```text
distritos
│
├── id_distrito
├── id_canton
└── nombre_distrito
```