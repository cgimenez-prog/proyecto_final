# Proyecto final: Análisis climático

Proyecto final de Programación Analítica II realizado por Candelaria Adolph y Clara Gimenez.

---

## Objetivo

Estudiar cómo evolucionó el clima mundial en las últimas cuatro décadas (1980–2019), respondiendo dos preguntas sobre Europa, África y América del Sur:

1. ¿Cómo cambiaron las **temperaturas medias** por década?  
2. ¿Cómo varió el **nivel promedio de lluvias** por década?

El resultado es un dashboard que reúne los gráficos y conclusiones del análisis.

---

## Estructura del proyecto

proyecto\_final

├── README.md

└── Proyecto\_análisis\_climatico \- Adolph\_Gimenez.ipynb

---

## Cómo ejecutar

1. Abrir el notebook en Google Colab.  
2. Cargar los tres datasets (`cities.csv`, `countries.csv`, `daily_weather.parquet`).  
3. Ejecutar las celdas en orden: preparación de datos, análisis de las temperaturas, análisis de las precipitaciones, temperatura vs. precipitación y dashboard.

---

## Datos

El análisis integra tres datasets:

1. `clima`: Mediciones diarias de clima (temperatura, precipitación, etc.) por estación meteorológica  
2. `cities`: Ciudad y país correspondiente a cada estación  
3. `countries`: País y continente

Los tres se unen (`merge`) en un único dataset de trabajo, **`clima_dt`**, que combina los fenómenos climáticos con su ubicación geográfica.  
---

## Pasos de limpieza y preparación

1. Seleccionamos las columnas relevantes y dropeamos el resto  
2. Filtramos los registros entre 1980 y 2019 (excluimos 2020 por no constituir una década completa).  
3. Unión de los tres datasets `clima`, `cities` y `countries` en `clima_dt`  
4. Filtramos los continentes Europa, África y América del Sur.  
5. Columna `decada`: se deriva del año de cada fecha (`(año // 10) * 10`), agrupando los registros en 1980, 1990, 2000 y 2010\.  
6. Eliminamos datos nulos 

---

## Análisis de temperatura

- Funciones de procesamiento (`temp_media_agrupada(df, *agrupadores)` y `estilizar_grafico(ax, titulo, **kwargs)`)  
- Temperatura media por década y continente ⇒ Gráfico de líneas  
- Aumento de temperatura media ⇒ Gráfico de barras  
- Variabilidad de la temperatura promedio por estación ⇒ Boxplot

---

## Análisis de las precipitaciones

- Eliminamos registros con valores nulos en `precipitation_mm`  
- Precipitación promedio por década y continente ⇒ Gráfico de líneas  
- Aumento de la precipitación promedio entre 1980 y 2010 ⇒ Gráfico de barras  
- Variación de la precipitación entre décadas ⇒ Tabla comparativa  
- Distribución de las precipitaciones por estación y continente ⇒ Boxplot 

---

## Temperatura vs. precipitaciones

- Gráfico de dispersión entre temperatura promedio y precipitación diaria  
- Se utilizó una muestra aleatoria de registros para mejorar la visualización por el gran volumen de datos

---

## Limitaciones y posibles mejoras

- Las estaciones (`season`) podrían estar etiquetadas según el hemisferio norte; en el hemisferio sur estarían invertidas respecto a la estación real.  
- El análisis usa promedios por década, que suavizan variaciones internas.  
- Posibles mejoras: Incorporar más variables climáticas, analizar tendencias por país y sumar pruebas estadísticas a las diferencias observadas.

- La variable `precipitation_mm` tenía más del 30% de los valores nulos. Aunque se eliminaron para poder trabajar con los datos disponibles, esto puede hacer que los resultados no representen exactamente la realidad, porque parte de la información no estaba registrada.  
- El análisis lo hicimos por continentes, por lo que pueden existir diferencias importantes entre países o regiones que quedan ocultas al trabajar con promedios generales. 

