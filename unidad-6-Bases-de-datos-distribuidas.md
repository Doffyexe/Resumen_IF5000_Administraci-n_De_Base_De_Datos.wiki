# 📘 Bases de Datos Distribuidas
### Guía de estudio y cuestionario de autoevaluación
*Unidad 6 — Integración en un Mundo Globalizado*

---

## 🎯 Objetivo de aprendizaje

Al finalizar este material, el estudiante será capaz de **definir, caracterizar y evaluar** un sistema de bases de datos distribuidas (BDD), reconocer los problemas que resuelve frente a los sistemas independientes, y comprender cómo se materializa mediante puentes de red como `dblink`.

---

## 🗺️ Mapa de ruta del tema

```
1. El catalizador de la descentralización (¿por qué distribuir?)
        ↓
2. El problema de los sistemas independientes
        ↓
3. ¿Qué es una Base de Datos Distribuida? (BDD + SGBDD)
        ↓
4. Los cinco principios fundamentales
        ↓
5. Ganancias arquitectónicas: velocidad y tolerancia a fallos
        ↓
6. Matriz de evaluación: ventajas vs. desventajas
        ↓
7. De la teoría a la consola: el laboratorio con dblink
```

---

## 1. ⚡ El catalizador de la descentralización

> La mayoría de los sistemas históricos son **centralizados**, pero tres fuerzas obligan a repensar la arquitectura:

| # | Fuerza | Descripción |
|---|---|---|
| 1 | 🌐 **Redes de alta capacidad** | Infraestructura moderna de comunicación rápida que permite flujos masivos de datos. |
| 2 | 🌎 **Entorno globalizado** | Empresas distribuidas geográficamente que requieren acceso simultáneo en diferentes husos horarios. |
| 3 | 🏠 **Autonomía operativa** | Necesidad crítica de tener los datos alojados exactamente allí donde se gestionan y producen. |

---

## 2. 🧩 El problema de los sistemas independientes

El desarrollo aislado de bases de datos genera **ecosistemas fracturados** que no responden a los objetivos globales de la empresa.

| Problema | Descripción | Consecuencia |
|---|---|---|
| **Datos redundantes** | Copias innecesarias de la misma información en distintas plataformas. | Inconsistencia en los datos |
| **SGBD distintos / incompatibilidad** | Diferentes motores de bases de datos y plataformas de hardware que no pueden dialogar (PC, estaciones de trabajo, servidores). | Dificultad de interoperabilidad |
| **Aislamiento de usuarios** | Grupos de usuarios segregados por sistemas desconectados. | Barreras de comunicación entre departamentos |

> 💡 **Conclusión clave:** existe una **necesidad de sistemas de información integrados** que respondan a los objetivos globales de la empresa.

---

## 3. 🏗️ ¿Qué es una Base de Datos Distribuida?

### Definiciones oficiales

- **BDD (Base de Datos Distribuida):** colección de **múltiples bases de datos**, lógicamente interrelacionadas, distribuidas sobre una red de ordenadores.
- **SGBDD (Sistema de Gestión de Base de Datos Distribuida):** producto de software capaz de gestionar una BDD, suministrando mecanismos de acceso que hacen **transparente** la distribución al usuario.

### La ecuación de la anatomía del sistema

```
   BDD                    SGBDD                  Ecosistema
(múltiples BD        +   (capa de gestión   =    Unificado
 interrelacionadas)       / acceso)               (una app global consulta
                                                    los datos fragmentados
                                                    como si fueran uno solo)
```

> **Sistema de Base de Datos Distribuida = BDD + SGBDD**

### Definición ampliada

Cada sitio en la red es **autónomo** en su capacidad de procesamiento y puede realizar operaciones locales; sin embargo, en cada nodo debe ejecutarse una **aplicación global** que permita consultar todos los datos como si se tratara de una sola base de datos, sin importar su ubicación física real.

---

## 4. 🔷 Los cinco principios fundamentales

```
                     Esquema Lógico Global
                    /       |        |       \
                   /        |        |        \
          Distribución  Operación  Integración  Interconexión
            Física      Unificada    Lógica
                              |
                        Transparencia
                            Total
```

| Principio | Descripción |
|---|---|
| **1. Distribución física** | Los datos residen físicamente en más de un ordenador (sedes). |
| **2. Interconexión** | Las sedes están enlazadas mediante una red, actuando cada una como un nodo. |
| **3. Integración lógica** | Recuperación y actualización de datos bajo un esquema único, tanto en local como en remoto. |
| **4. Operación unificada** | Una única operación puede acceder (recuperar o actualizar) datos ubicados en más de una sede. |
| **5. Transparencia total** | Todas las acciones sobre múltiples sedes son **completamente invisibles** para el usuario final. |

---

## 5. 🚀 Ganancias arquitectónicas: velocidad y tolerancia a fallos

| Ganancia | Mecánica | Beneficio |
|---|---|---|
| **⚡ Procesamiento distribuido** | Varios nodos intervienen en la carga de trabajo; los datos se ubican cerca de quienes los acceden frecuentemente. | Acceso y procesamiento significativamente más rápidos. |
| **🛡️ Alta disponibilidad** | Mediante la **replicación de información**, una falla en un solo nodo no compromete todo el ecosistema. | El funcionamiento ya no depende de un solo punto central (a diferencia de un sistema centralizado). |

---

## 6. ⚖️ Matriz de evaluación del modelo

### ✅ Ventajas

| Ventaja | Descripción |
|---|---|
| 🚀 **Acceso más rápido** | Los datos se localizan cerca del usuario que los necesita. |
| 🛡️ **Tolerancia a fallos** | La replicación evita que un fallo en un nodo detenga todo el sistema. |
| 📈 **Escalabilidad** | Nuevos nodos se agregan de forma fácil y rápida. |
| 👤 **Autonomía local** | Los usuarios aplican políticas propias sobre sus datos. |
| 🤝 **Comunicación mejorada** | Los sistemas son amigables al usuario y facilitan la interacción entre nodos. |

### ⚠️ Desventajas

| Desventaja | Descripción |
|---|---|
| 🔗 **Complejidad** | Diseño e implementación más difíciles; la búsqueda de transparencia eleva la complejidad del sistema. |
| 🔓 **Menor seguridad** | Control de acceso y réplicas más vulnerables ante errores de red. |
| 💰 **Costos elevados** | Mayor inversión necesaria para lograr la transparencia total. |
| 🚫 **Falta de estándares** | Escasez de experiencia y normas unificadas en modelos avanzados de BD. |
| ❓ **Incertidumbre** | No se puede garantizar al 100% el rendimiento ni la fiabilidad del sistema. |

---

## 7. 💻 De la teoría a la consola: el laboratorio con `dblink`

### 7.1 Contexto de la práctica

| Elemento | Detalle |
|---|---|
| **Objetivo** | Materializar los conceptos de distribución e integración lógica a través de **dos contenedores autónomos**. |
| **Herramienta** | `dblink` — puente de red entre bases de datos |

### 7.2 Topología base del entorno

```
     NODO LOCAL                              NODO REMOTO
┌──────────────────┐                    ┌──────────────────────┐
│ Tabla: Clientes   │◄── Conexión de ──►│ BD: Tribunal          │
│  [cédula]         │      Red           │  Tabla: Personas      │
└──────────────────┘                    └──────────────────────┘
  Máquina virtual                          Contenedor de
  para consulta de                         almacenamiento masivo
  usuarios (mín. 30                        (padrón del TSE)
  registros)
```

- **LOCAL:** aloja únicamente las llaves de identificación (campo `cédula`).
- **REMOTO:** aloja el padrón público completo (ej. Tribunal Supremo de Elecciones).

### 7.3 Transparencia en extracción: creación de vistas

La vista **`DatosClientesCompletos`** opera como un **puente invisible** para el usuario:

1. Inicia en LOCAL tomando el campo `cédula`.
2. Cruza el enlace hacia el nodo REMOTO mediante `dblink`.
3. Empareja la cédula y extrae todos los campos asociados de la tabla `Personas`.
4. Presenta el registro completo en LOCAL, **como si los datos nunca hubieran estado separados**.

### 7.4 Procesamiento remoto y optimización

La vista **`FiltroPrimerApellido`** demuestra un principio arquitectónico clave: **el filtrado directo en el nodo de origen**.

| Mecanismo | Valor arquitectónico |
|---|---|
| En lugar de trasladar toda la base de datos a LOCAL, la instrucción `LIKE 'COR%'` se ejecuta directamente en REMOTO. | Demuestra la **autonomía de los nodos**: el procesamiento se distribuye y solo se envía por la red el conjunto de resultados necesario, optimizando el tráfico. |

---

## 📌 Resumen ejecutivo (para repasar en 60 segundos)

1. Tres fuerzas impulsan la descentralización: **redes rápidas, globalización y autonomía operativa**.
2. Los sistemas independientes generan **redundancia, incompatibilidad y aislamiento**.
3. **BDD + SGBDD = Sistema de Base de Datos Distribuida.**
4. Cinco principios: **distribución física, interconexión, integración lógica, operación unificada y transparencia total**.
5. Ganancias: **velocidad (procesamiento distribuido)** y **tolerancia a fallos (alta disponibilidad)**.
6. Ventajas: rapidez, tolerancia a fallos, escalabilidad, autonomía. Desventajas: complejidad, menor seguridad, costos, falta de estándares.
7. `dblink` materializa la integración lógica entre nodos LOCAL y REMOTO mediante **vistas transparentes**.

---
---

# 📝 Cuestionario de Autoevaluación
### Bases de Datos Distribuidas — Selección única

> **Instrucciones:** marca con una **`X`** una sola opción por pregunta. Las respuestas están en la *Clave de respuestas* al final. Responde primero, corrige después.

**1. ¿Cuál es el propósito de la mayoría de los sistemas históricos de bases de datos?**
- [ ] A) Ser distribuidos desde su origen
- [ ] B) Ser centralizados
- [ ] C) No requerir SGBD
- [ ] D) Operar sin red

**2. ¿Cuáles son las tres fuerzas que impulsan la descentralización según el material?**
- [ ] A) Costo, tiempo y personal
- [ ] B) Redes de alta capacidad, entorno globalizado y autonomía operativa
- [ ] C) Seguridad, velocidad y estándares
- [ ] D) Hardware, software y firmware

**3. La necesidad de tener los datos alojados exactamente donde se gestionan y producen corresponde a:**
- [ ] A) Redes de alta capacidad
- [ ] B) Entorno globalizado
- [ ] C) Autonomía operativa
- [ ] D) Interconexión de sedes

**4. ¿Cuál de los siguientes NO es un problema derivado del desarrollo de bases de datos independientes?**
- [ ] A) Datos redundantes
- [ ] B) SGBD distintos
- [ ] C) Transparencia total automática
- [ ] D) Plataformas variadas (PC, estaciones de trabajo)

**5. La existencia de datos duplicados innecesariamente en múltiples nodos se denomina:**
- [ ] A) Incompatibilidad
- [ ] B) Redundancia
- [ ] C) Aislamiento
- [ ] D) Transparencia

**6. Los "grupos de usuarios segregados", que generan severa inconsistencia y dificultan la interoperabilidad, corresponden al problema de:**
- [ ] A) Redundancia
- [ ] B) Incompatibilidad
- [ ] C) Aislamiento de usuarios
- [ ] D) Escalabilidad

**7. ¿Qué es una Base de Datos Distribuida (BDD)?**
- [ ] A) Una única base de datos centralizada con múltiples usuarios
- [ ] B) Una colección de múltiples bases de datos lógicamente interrelacionadas, distribuidas sobre una red de ordenadores
- [ ] C) Un respaldo físico de una base de datos
- [ ] D) Un tipo de índice distribuido

**8. ¿Qué es el SGBDD?**
- [ ] A) Un tipo de hardware especializado
- [ ] B) El software de gestión que suministra mecanismos de acceso, haciendo la distribución transparente al usuario
- [ ] C) Un protocolo de red exclusivo
- [ ] D) Un lenguaje de consulta distribuido

**9. La fórmula correcta que define un Sistema de Base de Datos Distribuidas es:**
- [ ] A) BDD − SGBDD
- [ ] B) SGBDD × Red
- [ ] C) BDD + SGBDD
- [ ] D) BDD / Nodos

**10. Según la definición ampliada, cada sitio en la red es:**
- [ ] A) Totalmente dependiente del nodo central
- [ ] B) Autónomo en sus capacidades de procesamiento local
- [ ] C) Incapaz de realizar operaciones locales
- [ ] D) Solo de lectura

**11. ¿Cuál de los siguientes NO es uno de los cinco principios fundamentales de una BDD?**
- [ ] A) Distribución física
- [ ] B) Interconexión
- [ ] C) Centralización de hardware
- [ ] D) Transparencia total

**12. El principio de "Distribución física" establece que:**
- [ ] A) Los datos residen físicamente en más de un ordenador (sedes)
- [ ] B) Los datos deben estar en un único servidor
- [ ] C) No se permite el acceso remoto
- [ ] D) Los datos no pueden replicarse

**13. El principio de "Interconexión" establece que:**
- [ ] A) Las sedes funcionan de forma completamente aislada
- [ ] B) Las sedes están enlazadas mediante una red, actuando como nodos
- [ ] C) Solo puede existir una sede activa a la vez
- [ ] D) La red es opcional

**14. El principio de "Integración lógica" implica que la recuperación y actualización de datos ocurre bajo:**
- [ ] A) Esquemas independientes por cada sede
- [ ] B) Un esquema lógico único, tanto en local como en remoto
- [ ] C) Ningún esquema definido
- [ ] D) Un esquema físico compartido únicamente

**15. El principio de "Operación unificada" permite:**
- [ ] A) Acceder a datos de una sola sede por operación
- [ ] B) Que una única operación acceda a datos en más de una sede simultáneamente
- [ ] C) Prohibir el acceso a datos remotos
- [ ] D) Duplicar manualmente los datos entre sedes

**16. La "Transparencia total" significa que:**
- [ ] A) El usuario debe conocer la ubicación exacta de cada dato
- [ ] B) Las acciones sobre múltiples sedes son completamente invisibles para el usuario final
- [ ] C) Solo los administradores pueden usar el sistema
- [ ] D) Los datos nunca se replican

**17. La ganancia arquitectónica de "Procesamiento distribuido" se debe principalmente a que:**
- [ ] A) Un solo nodo procesa toda la carga de trabajo
- [ ] B) Varios nodos intervienen en la carga de trabajo y los datos se ubican cerca de quienes los acceden
- [ ] C) Se elimina la necesidad de red
- [ ] D) Los datos se centralizan en un único punto

**18. La ganancia de "Alta disponibilidad" se logra mediante:**
- [ ] A) La eliminación de nodos redundantes
- [ ] B) La replicación de información entre nodos
- [ ] C) El uso exclusivo de un solo servidor
- [ ] D) La desconexión de la red

**19. Según el material, si un nodo falla en un sistema con alta disponibilidad distribuida:**
- [ ] A) Todo el sistema se detiene
- [ ] B) El ecosistema no se ve comprometido gracias a la replicación
- [ ] C) Se pierde toda la información permanentemente
- [ ] D) Es necesario reiniciar todos los nodos

**20. ¿Cuál de las siguientes es una VENTAJA de las bases de datos distribuidas?**
- [ ] A) Menor seguridad en el control de acceso
- [ ] B) Acceso más rápido a los datos localizados cerca del usuario
- [ ] C) Mayor complejidad de diseño
- [ ] D) Excesivos costos de implementación

**21. ¿Cuál de las siguientes es una VENTAJA relacionada con el crecimiento del sistema?**
- [ ] A) Escalabilidad: nuevos nodos se agregan de forma fácil y rápida
- [ ] B) Incertidumbre en el rendimiento
- [ ] C) Falta de estándares
- [ ] D) Costos elevados

**22. La "Autonomía local" como ventaja permite que:**
- [ ] A) Los usuarios apliquen políticas locales sobre sus propios datos
- [ ] B) Se elimine el control de acceso
- [ ] C) Un solo administrador controle todos los nodos
- [ ] D) Los datos se centralicen automáticamente

**23. ¿Cuál de las siguientes es una DESVENTAJA de las bases de datos distribuidas?**
- [ ] A) Escalabilidad rápida
- [ ] B) Mayor complejidad en el diseño e implementación del sistema
- [ ] C) Tolerancia a fallos
- [ ] D) Acceso más rápido

**24. La desventaja de "Menor seguridad" se relaciona principalmente con:**
- [ ] A) El control de accesos, réplicas y errores que puedan producirse en la red
- [ ] B) La velocidad de procesamiento
- [ ] C) La cantidad de nodos disponibles
- [ ] D) El tamaño de las tablas

**25. ¿Qué desventaja se refiere al esfuerzo económico necesario para lograr la transparencia del sistema?**
- [ ] A) Falta de estándares
- [ ] B) Incertidumbre
- [ ] C) Costos elevados
- [ ] D) Seguridad

**26. La desventaja de "Falta de estándares" implica:**
- [ ] A) Que existe abundante experiencia en modelos avanzados de BD
- [ ] B) Escasez de experiencia y normas unificadas en estos modelos avanzados
- [ ] C) Que todos los SGBD son idénticos
- [ ] D) Que no se requieren protocolos de red

**27. Respecto al rendimiento y la fiabilidad de un sistema distribuido, el material afirma que:**
- [ ] A) Se garantiza el 100% en ambos casos
- [ ] B) No se puede garantizar al 100% ni el rendimiento ni la fiabilidad
- [ ] C) Solo se garantiza la fiabilidad
- [ ] D) Solo se garantiza el rendimiento

**37. ¿Cuál es la diferencia clave entre un sistema centralizado y uno distribuido en cuanto a fallos?**
- [ ] A) En el distribuido, una falla en un nodo detiene todo el sistema igual que en el centralizado
- [ ] B) En el distribuido, el funcionamiento no depende de un solo punto central gracias a la replicación
- [ ] C) Los sistemas centralizados nunca fallan
- [ ] D) No existe diferencia entre ambos modelos

**38. ¿Qué significa que "cada sede actúa como un nodo de red"?**
- [ ] A) Que cada sede está completamente desconectada de las demás
- [ ] B) Que cada sede está conectada mediante redes de alta velocidad dentro del esquema distribuido
- [ ] C) Que solo una sede puede estar activa
- [ ] D) Que las sedes no pueden compartir información

**39. La "Operación Única Multi-sede" permite:**
- [ ] A) Recuperar o actualizar datos de múltiples ubicaciones en una sola operación de forma transparente
- [ ] B) Acceder solo a una ubicación por sesión
- [ ] C) Bloquear el acceso remoto
- [ ] D) Duplicar manualmente cada consulta

**40. En síntesis, la integridad de los datos en un sistema distribuido depende, según el mensaje final del material, de:**
- [ ] A) Únicamente la tecnología utilizada
- [ ] B) La integridad del profesional que administra los datos
- [ ] C) El tamaño de la red
- [ ] D) La cantidad de nodos configurados

---

## 🔑 Clave de respuestas

| # | R | # | R | # | R | # | R |
|---|---|---|---|---|---|---|---|
| 1 | B | 11 | C | 21 | A | 31 | B |
| 2 | B | 12 | A | 22 | A | 32 | B |
| 3 | C | 13 | B | 23 | B | 33 | B |
| 4 | C | 14 | B | 24 | A | 34 | B |
| 5 | B | 15 | B | 25 | C | 35 | B |
| 6 | C | 16 | B | 26 | B | 36 | A |
| 7 | B | 17 | B | 27 | B | 37 | B |
| 8 | B | 18 | B | 28 | B | 38 | B |
| 9 | C | 19 | B | 29 | B | 39 | A |
| 10 | B | 20 | B | 30 | B | 40 | B |

---

### 📊 Escala de resultados sugerida

| Aciertos (de 40) | Nivel |
|---|---|
| 36 – 40 | 🏆 Dominio experto |
| 28 – 35 | ✅ Aprobado con buen manejo |
| 20 – 27 | ⚠️ Requiere repaso de secciones específicas |
| < 20 | 🔁 Se recomienda repasar todo el material antes de continuar |

---

*Material elaborado con base en las presentaciones "Bases de Datos Distribuidas" (Unidad 6) y "Arquitectura de Datos Distribuidos" (Universidad de Costa Rica, Sede Liberia — Carrera de Informática Empresarial).*