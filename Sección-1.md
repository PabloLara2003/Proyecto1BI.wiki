# Sección 1 – Documentación del proceso de aprendizaje automático  

En esta sección se presenta el **Canvas de aprendizaje automático** como herramienta de documentación del proceso seguido en el proyecto.  

El Canvas recoge de manera estructurada:  
- El tipo de tarea de aprendizaje (clasificación supervisada de texto).  
- Las decisiones que se derivan de los resultados del modelo.  
- La propuesta de valor para los beneficiarios.  
- Las fuentes de datos utilizadas.  
- El impacto esperado de las decisiones correctas e incorrectas.  
- El uso del modelo en el tiempo (tiempo real y por lotes).  
- La construcción de los modelos y la ingeniería de características aplicada.  

Este documento permite asegurar que la solución analítica esté alineada con los objetivos de negocio y con las necesidades de la organización, además de facilitar la comunicación clara de los alcances y riesgos del modelo.  

---

## CanvasML – Machine Learning Canvas  

Aquí se incluye el archivo PDF con el Canvas completado:  

➡️ **[CanvasML](https://github.com/user-attachments/files/22316351/CanvasML.v1.2.1.G2.1.pdf)**  

*(Sube el archivo al repositorio y actualiza el link con la ruta correcta en GitHub)*  

---

## Resumen de los puntos principales  

- **Tarea de aprendizaje:** Clasificación supervisada de opiniones ciudadanas hacia los ODS 1, 3 y 4.  
- **Decisiones:** Los resultados permiten identificar si las opiniones se relacionan con pobreza, salud o educación, orientando recursos y políticas públicas.  
- **Propuesta de valor:** Benefician a comunidades locales y a tomadores de decisiones (UNFPA, gobiernos locales).  
- **Fuentes de datos:** Opiniones recolectadas en talleres, encuestas y plataformas de participación comunitaria, complementadas con corpus etiquetados.  
- **Simulación de impacto:** Una clasificación correcta mejora eficiencia y confianza en los procesos participativos; una incorrecta puede desviar recursos o invisibilizar necesidades.  
- **Uso del modelo:** Principalmente en tiempo real, pero también en modo batch para análisis masivos.  
- **Construcción de modelos:** Clasificadores supervisados basados en TF-IDF.  
- **Ingeniería de características:** Limpieza y normalización de texto, tokenización, lematización, vectorización TF-IDF, n-gramas y análisis de frecuencia de palabras clave.  

---
