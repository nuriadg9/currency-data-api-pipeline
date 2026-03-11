# Currency Data API Pipeline

## Descripción

Este proyecto automatiza la extracción y procesamiento de datos de tipos de cambio de divisas a partir de una API pública utilizando Python. 

El pipeline desarrollado obtiene los datos desde la API, los transforma en un DataFrame mediante **pandas**, realiza comprobaciones de calidad de los datos (valores nulos, duplicados o negativos), limpia automáticamente posibles errores y genera un dataset final exportado en formato CSV.

El objetivo del proyecto es mostrar un pequeño flujo de procesamiento de datos que combine **extracción de datos desde APIs, limpieza automática de datos y análisis exploratorio básico**.

---

## Tecnologías utilizadas

- Python
- pandas
- requests
- Jupyter Notebook

---

## Flujo del proyecto

El pipeline de datos sigue los siguientes pasos:

1. Extracción de datos desde una API pública de tipos de cambio.
2. Transformación de los datos en un DataFrame con **pandas**.
3. Detección de posibles errores en los datos:
   - valores nulos
   - duplicados
   - valores negativos
4. Limpieza automática del dataset.
5. Análisis exploratorio básico de los datos.
6. Exportación del dataset final a un archivo CSV.
