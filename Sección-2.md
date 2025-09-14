# Sección 2 – Entendimiento y preparación de los datos  

En esta sección se documenta el proceso de **perfilamiento, análisis de calidad y preparación de los datos** realizado en el notebook del proyecto.  

---

## 2.1 Entendimiento de los datos  

- Se trabajó con el archivo **`Datos_proyecto.xlsx`**, el cual contiene un conjunto de opiniones ciudadanas previamente etiquetadas.  
- Los datos fueron cargados en un dataframe llamado **`df_texto`**, con las siguientes características:  
  - Columna principal de texto: `textos`.  
  - Columna de etiqueta asociada a los ODS.  
- Se verificaron las dimensiones del dataset y el tipo de variables.  
- Se transformó la columna de texto a tipo **string** para asegurar consistencia.  
- Se aplicó normalización básica inicial: conversión a minúsculas.  

Este proceso permitió tener claridad sobre la estructura del dataset y confirmar que contenía la información necesaria para la tarea de clasificación supervisada.  

---

## 2.2 Análisis y calidad de los datos  

- **Valores nulos:** Se identificó la presencia de valores vacíos o nulos en la columna de texto. Estos registros se descartaron para no afectar el entrenamiento.  
- **Duplicados:** Se revisó si existían registros repetidos, considerando tanto el texto como la etiqueta. En caso de duplicados exactos, se eliminaron.  
- **Consistencia de etiquetas:** Se confirmó que las etiquetas pertenecían a los ODS 1, 3 y 4, sin presencia de valores extraños fuera de este rango.  
- **Distribución de clases:** Se observó un desbalance entre las clases, siendo unas más frecuentes que otras. Esto se tuvo en cuenta para aplicar **class weights** en los modelos.  
- **Longitud de los textos:** Se analizaron textos muy cortos o muy largos que podían generar ruido. Se conservaron, dado que la variabilidad refleja la forma natural en que los ciudadanos expresan sus opiniones.  

---

## 2.3 Preparación de los datos  

Las principales transformaciones realizadas fueron:  

1. **Normalización de texto:**  
   - Conversión a minúsculas.  
   - Eliminación de caracteres especiales, números y símbolos innecesarios.  
   - Limpieza de espacios en blanco repetidos.  

2. **Tokenización y lematización (opcional en fases posteriores):**  
   - División de las frases en palabras individuales.  
   - Reducción de palabras a su forma base o raíz para mejorar la generalización.  

3. **Vectorización:**  
   - Representación de los textos mediante **TF-IDF** en unigramas y bigramas.  
   - Se probó también el uso de n-gramas de caracteres para capturar variaciones ortográficas.  

Con estas transformaciones, los datos quedaron listos para alimentar los modelos de clasificación.  

---

## 2.4 Conclusión de la fase  

El proceso de entendimiento y preparación de datos permitió garantizar que el conjunto de entrenamiento fuera **limpio, consistente y representativo**. Además, se aplicaron transformaciones específicas para maximizar el desempeño de los modelos y mitigar problemas comunes como el desbalance de clases y la presencia de ruido en los textos.  
