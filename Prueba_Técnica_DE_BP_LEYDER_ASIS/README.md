# Proyecto PySpark – Análisis y Exportación de Datos

Este proyecto reúne los ejercicios desarrollados durante la prueba técnica en **PySpark**, aplicando distintas operaciones de análisis, limpieza y exportación de datos.  
Se trabajó con dos conjuntos de información principales:

### Ejercicio de Ranking de Jugadores
En este primer bloque se construyó un **ranking de goleadores internacionales** utilizando dos tablas (jugadores y países).  
Se realizaron operaciones de unión, ordenamiento y cálculo de nuevos indicadores, generando finalmente un archivo en formato **JSON**:  
`/tmp/Nuevo_Ranking.json`

### Ejercicio de Centros Educativos de Madrid
En el segundo bloque se procesó el archivo `CENTROS_EDUCATIVOS_MADRID.json` para identificar el **centro educativo más céntrico por tipo de titularidad**.  
Se aplicó la **distancia euclidiana** sobre las coordenadas X y Y de cada institución y se exportaron los resultados en tres formatos:
- `Centros_Centricos.parquet`
- `Centros_Centricos.json`
- `Centros_Centricos.csv`

### Tecnologías utilizadas
- **Python 3.10**
- **Apache Spark / PySpark**
- **Google Colab (entorno de ejecución)**

Todo el desarrollo se realizó paso a paso, verificando los resultados y generando los archivos solicitados según las instrucciones de la prueba.

---

**Autor:** Leyder Javier Asís González  
**Fecha:** Octubre de 2025

