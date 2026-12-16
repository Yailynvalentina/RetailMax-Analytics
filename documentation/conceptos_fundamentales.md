# Conceptos Fundamentales de Datos

## 1\. Introducción a los datos

Los datos son un recurso valioso para las organizaciones porque, cuando se analizan correctamente, permiten obtener información útil para tomar decisiones empresariales.

Actualmente, las empresas pueden recopilar y almacenar grandes cantidades de datos gracias a la disponibilidad de tecnologías y soluciones de almacenamiento.

Las principales actividades relacionadas con los datos son:

- Capturar datos.
  
- Almacenar datos.
  
- Analizar datos.
  
- Utilizar la información para tomar decisiones.
  

## 2\. Identificación de los formatos de datos

Los datos son una colección de elementos, como números, descripciones y observaciones, que permiten registrar información.

Se organizan en estructuras que representan entidades, como clientes, productos o pedidos. Cada entidad tiene atributos o características.

Existen tres tipos principales de datos:

### Datos estructurados

- Tienen un esquema fijo.
  
- Todos los registros contienen los mismos campos o propiedades.
  
- Generalmente se organizan en tablas.
  
- Se representan mediante filas y columnas.
  
- Se almacenan frecuentemente en bases de datos relacionales.
  

**Ejemplo:** una tabla de clientes con nombre, dirección y teléfono.

### Datos semiestructurados

- Tienen cierta estructura, pero permiten variaciones entre registros.
  
- No todos los registros necesitan tener los mismos campos.
  
- Un formato común es JSON.
  

**Ejemplo:** clientes que pueden tener uno, varios o ningún correo electrónico registrado.

### Datos no estructurados

No tienen una estructura específica definida.

**Ejemplos:**

- Documentos.
  
- Imágenes.
  
- Audios.
  
- Videos.
  
- Archivos binarios.
  

**Datos vectoriales (Embeddings):** son representaciones numéricas de contenidos como textos o imágenes. Se utilizan en aplicaciones de inteligencia artificial para buscar contenidos semánticamente similares.

## 3\. Almacenes de datos

Las organizaciones almacenan datos para registrar información sobre entidades, eventos y documentos, y poder recuperarlos posteriormente para analizarlos.

Existen dos categorías generales:

- Almacenes de archivos.
  
- Bases de datos.
  

## 4\. Exploración del almacenamiento de archivos

Los archivos permiten almacenar datos en equipos locales, dispositivos extraíbles o sistemas de almacenamiento compartidos, incluyendo servicios en la nube.

La elección del formato depende de:

- El tipo de datos.
  
- Las aplicaciones que necesitan utilizarlos.
  
- La facilidad de lectura.
  
- La eficiencia del almacenamiento y procesamiento.
  

### Formatos de archivos comunes

**CSV (valores separados por comas)**

- Almacena información en texto plano.
  
- Los campos se separan mediante comas.
  
- Las filas se separan mediante saltos de línea.
  
- Es útil para datos estructurados.
  

**TSV**

- Utiliza tabulaciones para separar los campos.
  

**JSON**

- Utiliza una estructura jerárquica.
  
- Organiza los datos mediante objetos y atributos.
  
- Los objetos se representan con llaves `{}` y las colecciones con corchetes `[]`.
  
- Es flexible y permite trabajar con datos estructurados y semiestructurados.
  

**XML**

- Utiliza etiquetas para representar elementos y atributos.
  
- Es un formato legible que todavía utilizan algunos sistemas.
  

**BLOB (objeto binario grande)**

- Almacena información en formato binario.
  
- Se utiliza especialmente para archivos como imágenes, videos, audios y documentos.
  

### Formatos de archivo optimizados

Se utilizan para mejorar el almacenamiento y procesamiento de datos.

**Parquet**

- Formato basado en columnas.
  
- Permite almacenar y procesar datos eficientemente.
  
- Utiliza compresión y metadatos.
  
- Es común en lagos de datos y lakehouses.
  

**Avro**

- Formato basado en filas.
  
- Almacena los datos en bloques binarios.
  
- Incluye un encabezado que describe la estructura de los datos.
  
- Permite comprimir datos y reducir el almacenamiento y el ancho de banda.
  

**Delta Lake**

- Formato de almacenamiento de código abierto basado en Parquet.
  
- Incorpora un registro de transacciones.
  
- Permite transacciones ACID, control de versiones y actualizaciones confiables.
  

## 5\. Exploración de bases de datos

Las bases de datos permiten almacenar, administrar y consultar registros de información.

### Bases de datos relacionales

- Almacenan datos estructurados en tablas.
  
- Cada registro tiene una clave principal que lo identifica de manera única.
  
- Utilizan claves para relacionar información entre tablas.
  
- Aplican la normalización para reducir la duplicación de datos.
  
- Se administran y consultan mediante SQL (Lenguaje de consulta estructurado).
  

### Bases de datos no relacionales (NoSQL)

No utilizan necesariamente un esquema relacional para organizar los datos.

Existen cuatro tipos principales:

**1\. Clave-valor**

- Cada registro contiene una clave única y un valor asociado.
  

**2\. Documentos**

- Almacenan información mediante documentos JSON.
  
- Permiten consultar y analizar esos documentos.
  

**3\. Familia de columnas**

- Almacenan datos en filas y columnas.
  
- Agrupan columnas relacionadas en familias.
  

**4\. Grafos**

- Representan entidades mediante nodos.
  
- Utilizan vínculos para mostrar las relaciones entre ellas.
  

## 6\. Procesamiento de datos transaccionales (OLTP)

Los sistemas transaccionales registran eventos específicos que una organización necesita controlar, como pagos, compras o transferencias bancarias.

Características:

- Procesan grandes volúmenes de transacciones.
  
- Necesitan acceso rápido a los datos.
  
- Están optimizados para operaciones de lectura y escritura.
  
- Utilizan operaciones CRUD:
  
  - Crear.
    
  - Leer.
    
  - Actualizar.
    
  - Eliminar.
    

### Propiedades ACID

Los sistemas OLTP utilizan cuatro propiedades para garantizar la integridad de las transacciones:

**Atomicidad:** una transacción se realiza completamente o no se realiza.

**Coherencia:** los datos deben pasar de un estado válido a otro válido.

**Aislamiento:** las transacciones simultáneas no deben interferir entre sí.

**Durabilidad:** una vez confirmada una transacción, sus resultados permanecen guardados.

## 7\. Procesamiento analítico de datos (OLAP)

El procesamiento analítico utiliza sistemas principalmente de lectura para trabajar con grandes volúmenes de datos históricos y métricas empresariales.

Su objetivo es analizar información para generar informes, visualizaciones y paneles.

### Arquitectura analítica

1. **ETL / ELT:** los datos se extraen de los sistemas de origen, se transforman y se cargan, o se cargan primero y se transforman después.
   
2. **Almacenamiento:** los datos se organizan en tablas mediante un almacén de lago de datos o un almacenamiento de datos.
   
3. **Modelo analítico:** los datos pueden agregarse en un modelo OLAP o modelo semántico.
   
4. **Visualización:** se generan informes, gráficos y paneles para analizar los resultados.
   

### Componentes principales

**Lago de datos (Data Lake)**

- Almacena grandes volúmenes de datos basados en archivos.
  
- Se utiliza para recopilar y analizar información.
  

**Almacenamiento de datos (Data Warehouse)**

- Organiza los datos mediante un esquema relacional.
  
- Está optimizado para consultas y operaciones de lectura.
  
- Facilita la generación de informes y visualizaciones.
  

**Lakehouse**

- Combina el almacenamiento flexible de un lago de datos con las características de consulta relacional de un almacenamiento de datos.
  

**OLAP / Modelo semántico**

- Organiza datos agregados para el análisis.
  
- Utiliza medidas y dimensiones.
  
- Permite explorar información en diferentes niveles de detalle.
  

### Usuarios del análisis de datos

- **Científicos de datos:** trabajan con archivos del lago de datos para explorar información y crear modelos.
  
- **Analistas de datos:** consultan tablas para generar informes y visualizaciones.
  
- **Usuarios empresariales:** utilizan informes y paneles con datos agregados.
  

## 8\. Plataformas de análisis modernas

Existen plataformas que reúnen diferentes funcionalidades para trabajar con datos.

**Microsoft Fabric**

- Plataforma de análisis unificada.
  
- Integra almacenamiento, ingeniería de datos, almacenamiento de datos e informes.
  

**Azure Databricks**

- Plataforma de análisis en la nube.
  
- Está orientada a la ingeniería de datos a gran escala y la ciencia de datos.
  
- Utiliza Delta Lake como formato de almacenamiento predeterminado.
  

**Microsoft Purview**

- Se enfoca en la gobernanza, seguridad y cumplimiento de los datos.
  
- Permite detectar, clasificar, proteger y administrar datos.
  

## 9\. Arquitectura medallón

Es un patrón utilizado para organizar los datos dentro de un lakehouse mediante tres capas:

**Bronze**

- Datos originales y sin procesar.
  
- Se conservan tal como llegan desde los sistemas de origen.
  

**Silver**

- Datos depurados y armonizados.
  
- Se eliminan duplicados y se estandarizan los tipos de datos.
  

**Gold**

- Datos agregados y preparados para el negocio.
  
- Se utilizan para informes y análisis específicos.
  

Esta arquitectura permite organizar los datos según su nivel de calidad y facilita volver a procesar la información original cuando sea necesario.

## 10\. CLAVES PARA RECORDAR, OJO

| Concepto | Idea principal |
| --- | --- |
| Estructurados | Datos organizados en tablas con esquema fijo. |
| Semiestructurados | Datos con cierta estructura flexible. |
| No estructurados | Datos sin estructura específica. |
| CSV | Datos separados por comas. |
| JSON | Datos organizados en objetos y colecciones. |
| XML | Datos organizados mediante etiquetas. |
| BLOB | Archivos almacenados como datos binarios. |
| Parquet | Formato basado en columnas. |
| Avro | Formato basado en filas. |
| Delta Lake | Parquet con registro de transacciones. |
| SQL | Lenguaje para consultar bases de datos. |
| NoSQL | Bases de datos no relacionales. |
| OLTP | Procesamiento de transacciones. |
| ACID | Propiedades que garantizan transacciones confiables. |
| OLAP | Procesamiento analítico de datos. |
| ETL / ELT | Procesos de extracción, transformación y carga. |
| Data Lake | Almacenamiento de grandes volúmenes de datos. |
| Data Warehouse | Almacenamiento relacional para análisis. |
| Lakehouse | Combina características de Data Lake y Data Warehouse. |
| Bronze, Silver y Gold | Capas de organización y calidad de los datos. |
