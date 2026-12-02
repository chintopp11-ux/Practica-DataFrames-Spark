# Practica DataFrames Spark

## Descripcion
Practica academica de procesamiento y analisis de datos utilizando Apache Spark y PySpark.

## Contenido

### Ejercicios
1. Creacion de DataFrames.
2. Filtrado de datos.
3. Agregar y modificar columnas.
4. Agrupaciones y estadisticas.
5. Ranking de productos mediante Window.
6. Combinacion de DataFrames con Joins.
7. Consultas SQL.
8. Funciones de texto.

### Proyecto de analisis de ventas
Se utiliza el archivo `pdi_sales.csv` para realizar:
- Ventas totales por pais.
- Filtro de ventas de Alemania.
- Codigo postal con mas registros de ventas en Alemania.
- Clasificacion de ventas en Alta y Normal.
- Promedio de ingresos por año.

## Tecnologias
- Python
- Apache Spark 3.5.0
- PySpark
- Jupyter Notebook

## Datos
El archivo CSV se descarga desde:

https://raw.githubusercontent.com/josepgarcia/datos/main/pdi_sales.csv

El archivo no se incluye en el repositorio debido a su tamaño.

Para utilizarlo, descarga el CSV y copialo al contenedor Docker con:

```powershell
docker cp ".\pdi_sales.csv" spark-lab:/home/jovyan/pdi_sales.csv
```

## Ejecucion
Abre Jupyter Notebook dentro del entorno Docker con PySpark y ejecuta las celdas de `Practica_DataFrames_Spark.ipynb` en orden.

## Objetivo
Practicar el procesamiento, transformacion, consulta y analisis de datos utilizando Apache Spark.
