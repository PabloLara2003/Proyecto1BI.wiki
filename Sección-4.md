# Sección 4 – Resultados  

En esta sección se presentan los resultados finales del modelo seleccionado, así como el análisis de los términos clave identificados para cada ODS y las estrategias que se derivan de ellos.  

---

## 4.1 Desempeño del modelo final  

- El modelo seleccionado fue **Regresión Logística con TF-IDF**, al lograr el mejor equilibrio entre desempeño e interpretabilidad.  
- Obtuvo un **F1-macro en test ≈ 0.96**, con un desempeño consistente en las tres clases (ODS 1, ODS 3 y ODS 4).  
- La matriz de confusión evidenció pocas confusiones entre categorías, lo que refuerza la confiabilidad del modelo.  

---

## 4.2 Análisis de términos relevantes por ODS  

El análisis de los coeficientes del modelo permitió identificar los términos con mayor peso en cada categoría.  

- **ODS 1 – Fin de la pobreza**  
  - Palabras clave: *pobreza, desigualdad, ingresos, trabajo, vivienda*.  
  - Estas palabras reflejan directamente problemáticas económicas y sociales vinculadas con la falta de recursos básicos.  

- **ODS 3 – Salud y bienestar**  
  - Palabras clave: *salud, hospital, atención, médico, bienestar*.  
  - Se relacionan con la necesidad de mejorar el acceso a servicios de salud, infraestructura hospitalaria y calidad de vida.  

- **ODS 4 – Educación de calidad**  
  - Palabras clave: *educación, colegio, universidad, estudiar, aprender*.  
  - Enfatizan la importancia del acceso a instituciones educativas, calidad docente y oportunidades de formación.  

Este análisis aporta transparencia al modelo, ya que permite explicar de forma clara qué conceptos impulsan las predicciones.  

---

## 4.3 Estrategias sugeridas a partir de los resultados  

Con base en los términos identificados y la clasificación lograda, se plantean estrategias orientadas a apoyar la toma de decisiones:  

- **ODS 1:** Fortalecer políticas públicas para reducir la pobreza y la desigualdad, focalizando programas de empleo y acceso a vivienda.  
- **ODS 3:** Incrementar la inversión en hospitales y servicios médicos en territorios donde las opiniones reflejan mayores problemas de salud.  
- **ODS 4:** Diseñar programas para mejorar la cobertura y calidad educativa, priorizando a las comunidades con menor acceso a instituciones académicas.  

---

## 4.4 Utilidad para la organización  

- Los resultados permiten **automatizar la clasificación de nuevas opiniones ciudadanas**, reduciendo costos y tiempos de análisis manual.  
- Facilitan la **priorización de recursos y políticas públicas** de acuerdo con las necesidades más mencionadas en los territorios.  
- Brindan un insumo confiable para **monitorear tendencias y problemáticas emergentes** en torno a los ODS.  

---

## 4.5 Entregable adicional  

Se generó un archivo en formato **Excel** con las predicciones sobre el conjunto de datos de prueba, agregando una columna con la etiqueta asignada por el modelo.  
Este archivo será utilizado para la evaluación comparativa entre grupos.  

---
