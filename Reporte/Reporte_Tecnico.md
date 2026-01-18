# Protocolo Reto SQL Architect y Tuner

## Contexto General

Este proyecto forma parte del **Reto SQL Architect & Tuner** del *Diplomado en Gestión de Datos 2026*, enfocado en **Diseño Relacional** y **Optimización de Consultas SQL**.

La empresa ficticia **LegacyRetail S.A.** ha operado durante años utilizando un único archivo plano (flat file) para registrar todas sus ventas, lo que ha generado problemas severos de:
- redundancia de información
- inconsistencias semánticas
- alto consumo de recursos
- caídas del sistema ante consultas mal diseñadas

El objetivo principal es **revertir este escenario mediante prácticas reales de Ingeniería de Datos**, aplicando normalización  y auditoría de performance en SQL.

##  Objetivos

### Objetivo Principal
Diseñar, implementar y validar un **esquema relacional normalizado** a partir de un archivo CSV sucio (`raw_sales_dump.csv`), demostrando además el impacto que un mal diseño de consultas puede tener sobre el rendimiento del motor SQL.

### Objetivos Específicos
1. Analizar el dataset original e identificar entidades reales del negocio.
2. Eliminar redundancias y dependencias funcionales incorrectas.
3. Diseñar tablas normalizadas con claves primarias y foráneas.
4. Implementar un laboratorio de performance comparando:
   - `CROSS JOIN` (mal diseño)
   - `INNER JOIN` (diseño correcto)
5. Medir impacto mediante métricas reales:
   - Logical Reads
   - Uso de CPU
   - Mensajes de ejecución del motor SQL

---

## Preparación del Entorno (Infraestructura)

Antes de iniciar el proceso de normalización y tuning, se estableció un entorno controlado y reproducible mediante **Docker**.

### ¿Por qué Docker?
- Garantiza que el motor SQL y Python se ejecuten siempre en el mismo entorno.
- Evita diferencias entre máquinas locales.

---

## Carga Inicial de Datos (ETL Básico)

Se implementó un script `main.py` con las siguientes responsabilidades:

- Leer el archivo `raw_sales_dump.csv`.
- Conectarse al motor SQL levantado por Docker.
- Cargar los datos en una tabla inicial, ubicada en el entorno de sql desarrollado.
- Mantener el dataset sin transformaciones, respetando su estado original.

---

## Diseño del Esquema Relacional (DDL – Normalización)

Como parte de la **Misión A: Ingeniería Inversa y Normalización**, se procedió a la construcción del esquema relacional normalizado, partiendo del archivo plano `raw_sales_dump.csv`. El diseño se implementó exclusivamente mediante sentencias **DDL (`CREATE TABLE`)**, separando explícitamente las **tablas maestras** de la **tabla transaccional**, garantizando integridad referencial mediante claves primarias (PK) y foráneas (FK).

---

## Tablas Maestras

### Tabla `Clientes`

La tabla **Clientes** representa a las personas que realizan compras en la empresa. Se creó con una clave primaria artificial `ClienteID`, generada automáticamente mediante `IDENTITY` la cual se movera 1 a 1, la cual actúa como identificador único e inmutable del cliente. Adicionalmente, contiene los atributos descriptivos `Cliente_Nombre` y `Cliente_Email`, siendo este último marcado como `UNIQUE` para evitar la duplicación lógica de un mismo cliente durante los procesos de carga y normalización.

La clave primaria `ClienteID` será utilizada posteriormente como **clave foránea en la tabla Ventas**, permitiendo asociar múltiples transacciones a un mismo cliente sin repetir información textual.

---

### Tabla `Productos`

La tabla **Productos** almacena la información correspondiente a los artículos comercializados por la empresa.  
Cuenta con una clave primaria `ProductoID`, definida como `IDENTITY` y se movera desde 1000 cada 10 para crear su ID unico, y atributos descriptivos como el nombre del producto, su categoría y el precio unitario. En este diseño, tanto la categoría como el precio dependen funcionalmente del producto, por lo que su inclusión en esta tabla cumple con 3NF.  

El `ProductoID` será referenciado desde la tabla **Ventas**, permitiendo registrar transacciones sin duplicar descripciones ni precios en cada registro.

---

### Tabla `Sucursales`

La tabla **Sucursales** representa los puntos físicos donde se realizan las ventas. Se definió con una clave primaria `SucursalID` que se movera desde 10.000 creciendo de a 1 y los atributos `Sucursal_Nombre` y `Ciudad_Sucursal`. Cada combinación de nombre de sucursal y ciudad representa una entidad distinta, evitando unificaciones incorrectas entre sucursales con el mismo nombre ubicadas en diferentes ciudades.  

El identificador `SucursalID` será utilizado como clave foránea en la tabla **Ventas** para registrar el lugar donde ocurre cada transacción.

---

## Tabla Transaccional

### Tabla `Ventas`

La tabla **Ventas** es la tabla de hechos del modelo y representa los eventos transaccionales del negocio.  
Contiene su propia clave primaria `VentaID` moviendose de 1 a 1 y las claves foráneas `ClienteID`, `ProductoID` y `SucursalID`, que enlazan cada venta con las tablas maestras correspondientes.

Además, almacena los atributos propios del evento:
- `Fecha_Venta`, que indica cuándo ocurrió la transacción.
- `Cantidad`, que representa el número de unidades vendidas.

Este diseño permite registrar múltiples ventas para un mismo cliente, producto o sucursal sin redundancia de datos y con integridad referencial garantizada.

---

**Nota:** Las claves primarias (`ClienteID`, `ProductoID`, `SucursalID`, `VentaID`) funcionan como **identificadores técnicos** que se propagan a través del modelo mediante claves foráneas. Este enfoque facilita la lectura, el mantenimiento y la documentación del esquema, y permite que en el **Diccionario de Datos** sea sencillo identificar cada entidad a partir de su ID, evitando ambigüedades asociadas a nombres o descripciones textuales.

### **Evidencia de creación de tablas**

A continuación se muestra el resultado de la creación del esquema en el motor SQL:

![Creación de tablas maestras y transaccional](Imagenes/Imagen1.png)

---

## Inserción de Datos en el Modelo Normalizado (DML)

Una vez creado el esquema relacional, se procedió a la inserción de datos utilizando sentencias **DML**, con el objetivo de poblar las tablas maestras y la tabla transaccional a partir del archivo `raw_sales_dump.csv`. Este proceso permitió transformar el dato crudo en un modelo relacional consistente, eliminando redundancias y asegurando integridad referencial.

---

### Tabla Clientes

La tabla **Clientes** se pobló unificando los registros del archivo plano mediante el uso del correo electrónico como identificador natural. Para ello, los emails fueron normalizados (eliminando espacios y diferencias entre mayúsculas y minúsculas), garantizando que cada cliente real quedara representado una sola vez en la tabla. El identificador `ClienteID` se generó automáticamente y será utilizado posteriormente como clave foránea en la tabla de ventas.

![Evidencia inserción Clientes](Imagenes/Imagen2.png)

---

### Tabla Productos

La tabla **Productos** se cargó a partir de combinaciones únicas de producto, categoría y precio unitario, validando previamente que no existieran variaciones de precio para un mismo producto. De esta forma, se construyó un catálogo limpio de productos, evitando duplicaciones y permitiendo que cada artículo fuera identificado de manera única mediante `ProductoID`, el cual será referenciado desde la tabla transaccional.

![Evidencia inserción Productos](Imagenes/Imagen3.png)

---

### Tabla Sucursales

La tabla **Sucursales** se pobló considerando como entidad única la combinación de nombre de sucursal y ciudad. Este criterio permitió diferenciar correctamente sucursales con nombres similares ubicadas en distintas ciudades, evitando unificaciones incorrectas. Cada sucursal quedó identificada por un SucursalID, el cual será utilizado para registrar el lugar donde ocurre cada venta.

![Evidencia inserción Sucursales](Imagenes/Imagen4.png)

---

### Tabla Ventas

La tabla **Ventas** se cargó como tabla transaccional, vinculando cada registro del archivo plano con las tablas maestras mediante claves foráneas. Para ello, se utilizaron JOINs controlados que permitieron mapear clientes, productos y sucursales a sus respectivos identificadores. Además, se registraron los atributos propios del evento de venta, como la fecha y la cantidad, logrando así un modelo relacional completo, sin redundancia y con integridad referencial garantizada.

![Evidencia inserción Ventas](Imagenes/Imagen5.png)


---

## Diagrama Entidad–Relación (DER)

![Evidencia inserción Ventas](Imagenes/Imagen_Diagrama.png)


## Evaluación de Rendimiento: CROSS JOIN vs INNER JOIN

Como parte de la **Parte B del reto**, se realizó un laboratorio de rendimiento con el objetivo de comparar el impacto de un `CROSS JOIN` frente a un `INNER JOIN`, utilizando métricas reales de ejecución proporcionadas por SQL Server mediante `SET STATISTICS IO` y `SET STATISTICS TIME`.

---

### Análisis del CROSS JOIN (Producto Cartesiano)

El `CROSS JOIN` combina todas las filas de una tabla con todas las filas de otra sin aplicar ningún criterio de relación. En este ejercicio, se utilizó para unir las tablas **Clientes** y **Productos**, generando combinaciones artificiales que no representan ventas reales. Este tipo de unión provoca un crecimiento exponencial en el número de filas resultantes y obliga al motor SQL a realizar lecturas completas de ambas tablas, incrementando innecesariamente el uso de memoria y CPU. Aunque con un volumen pequeño de datos el impacto puede parecer bajo, este patrón no escala y representa un riesgo serio en entornos reales como las BIG DATA.

![Evidencia ejecución CROSS JOIN](Imagenes/Imagen6.png)

---

### Análisis del INNER JOIN (Unión Relacional Correcta)

El `INNER JOIN`, en contraste, utiliza las relaciones definidas entre claves primarias y foráneas para recuperar únicamente los registros que existen realmente en el contexto del negocio. En este caso, la consulta se apoyó en la tabla transaccional **Ventas**, uniendo de forma precisa clientes y productos asociados a cada venta. Gracias a este enfoque, el motor SQL procesó un número reducido de filas y realizó menos lecturas lógicas, logrando una ejecución más eficiente y coherente con el modelo relacional diseñado.

![Evidencia ejecución INNER JOIN](Imagenes/Imagen7.png)

---

### Conclusión

La consulta basada en `INNER JOIN` presentó un número considerablemente menor de lecturas lógicas en comparación con el `CROSS JOIN`, ya que el motor SQL pudo apoyarse en las relaciones PK–FK para acceder únicamente a los registros que realmente existen en la tabla de hechos **Ventas**. Esto se tradujo en un menor consumo de CPU y memoria, evidenciando que el uso correcto de las uniones no solo mejora el rendimiento, sino que también garantiza resultados alineados con la lógica del negocio y un comportamiento escalable del sistema.

---

