# Sección 3 – Modelado y evaluación  

En esta sección se describe el proceso de construcción, entrenamiento y evaluación de los modelos utilizados para la clasificación de opiniones ciudadanas hacia los ODS 1, 3 y 4.  

---

## 3.1 Algoritmos seleccionados  

Se entrenaron y compararon tres algoritmos de clasificación supervisada:  

- **MNB (Multinomial Naive Bayes):** utilizado como línea base por su rapidez y buen rendimiento en problemas de texto.  
- **Regresión Logística (LogReg):** modelo lineal interpretable, adecuado para identificar términos influyentes en cada clase.  
- **SVC lineal (LinearSVC):** reconocido por su robustez y alto desempeño en clasificación de documentos.  

La elección de estos modelos responde a su efectividad comprobada en tareas de procesamiento de lenguaje natural, así como a la posibilidad de comparar enfoques probabilísticos y discriminativos.  

---

## 3.2 Preparación para el modelado  

- **Vectorización:** se utilizó **TF-IDF** en unigramas y bigramas, con variantes de min_df para filtrar términos poco frecuentes.  
- **Partición de datos:** se empleó un **split estratificado** 80/20 entre entrenamiento y prueba.  
- **Validación:** se aplicó **validación cruzada de 5 folds** en el conjunto de entrenamiento para ajustar hiperparámetros.  
- **Manejo de desbalance:** en LogReg y SVC se usó `class_weight="balanced"`.  

---

## 3.3 Métricas de evaluación  

Se emplearon las siguientes métricas, tanto en validación cruzada como en el conjunto de prueba:  

- **Precision**: proporción de predicciones correctas entre los ejemplos clasificados en cada clase.  
- **Recall**: proporción de ejemplos correctamente clasificados respecto al total real de la clase.  
- **F1-score macro**: balance entre precision y recall, calculado para cada clase y promediado sin ponderación.  
- **Accuracy**: proporción global de aciertos.  

El **F1-macro** fue la métrica principal de comparación por su capacidad de balancear el desempeño entre clases desiguales.  

---

## 3.4 Resultados obtenidos  

### MNB + TF-IDF  
- F1-macro (CV): ≈ 0.96  
- F1-macro (Test): ≈ 0.94  
- Buen desempeño general, aunque ligeramente menor al de los otros modelos.  

### Regresión Logística + TF-IDF  
- F1-macro (CV): ≈ 0.97  
- F1-macro (Test): ≈ 0.96  
- Alto desempeño y mejor balance entre clases.  
- Ventaja adicional: interpretabilidad de coeficientes por término.  

### SVC lineal + TF-IDF  
- F1-macro (CV): ≈ 0.97  
- F1-macro (Test): ≈ 0.96  
- Resultados muy similares a LogReg, con gran robustez.  
- Limitación: no ofrece probabilidades calibradas de manera directa.  

---

## 3.5 Selección del mejor modelo  

Aunque tanto LogReg como SVC lineal alcanzaron desempeños muy cercanos (F1-macro ≈ 0.96 en prueba), se seleccionó **Regresión Logística** como el modelo final porque:  

1. Alcanzó el mejor puntaje global en las métricas.  
2. Es más interpretable, permitiendo identificar los términos más influyentes en cada categoría, lo cual es fundamental para la comprensión por parte de la organización.  

---

## 3.6 Visualizaciones de evaluación  

- Se generaron **matrices de confusión en formato gráfico** para los tres modelos, mostrando el desempeño por clase.  
- Estas visualizaciones permitieron identificar errores de clasificación puntuales y validar la consistencia del modelo final.  

---

## 3.7 Conclusión  

El proceso de modelado y evaluación permitió comparar diferentes enfoques de clasificación de texto y seleccionar el modelo más adecuado. **La Regresión Logística se consolidó como la mejor alternativa**, no solo por su alto rendimiento, sino también por su capacidad de interpretación, que aporta transparencia y valor a la solución propuesta.  
