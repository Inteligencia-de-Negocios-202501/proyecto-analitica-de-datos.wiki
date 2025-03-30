

## Contexto y Justificación
La proliferación de noticias falsas sobre política, tanto a nivel local como internacional, afecta la confianza en las instituciones democráticas y debilita la estabilidad social. Para afrontar esta problemática, se decidió aplicar técnicas de aprendizaje automático al análisis de noticias, permitiendo procesar grandes volúmenes de texto y detectar rápidamente contenido engañoso.

## Motivación
La necesidad de un sistema automatizado surge debido a la gran cantidad de noticias generadas en múltiples plataformas. Un modelo de aprendizaje automático mejora la precisión de la clasificación, reduciendo el riesgo de desinformación y polarización social.

## Objetivos
- **Análisis automatizado:** Implementar un _pipeline_ que realice preprocesamiento y clasificación de noticias.  
- **Actualización continua:** Reentrenar el modelo con nuevos datos para mantener una predicción precisa.  
- **API accesible:** Exponer las funcionalidades del modelo mediante FastAPI, facilitando su integración en diversos entornos.

## Alcance
El proyecto comprende el desarrollo de un prototipo para clasificar noticias (reales/falsas) con enfoque orientado al ámbito político, que incluye un flujo completo de preprocesamiento y un servicio de inferencia y reentrenamiento desplegado como API.

# Índice de Archivos y Documentos Relacionados

1. **Documento PDF con toda la explicación del proyecto (Etapa 2)  
   [Proyecto_BI - Documentación Etapa 2.pdf](https://github.com/Inteligencia-de-Negocios-202501/proyecto-analitica-de-datos/blob/main/app/docs/Proyecto_BI%20-%20Documentaci%C3%B3n%20Etapa%202.pdf)**  
   Explica de manera más extensa el desarrollo, la arquitectura y los resultados del proyecto.

2. **Código principal de la aplicación (API con FastAPI)  
   [main.py](https://github.com/Inteligencia-de-Negocios-202501/proyecto-analitica-de-datos/blob/main/app/api/main.py)**  
   Contiene los endpoints para realizar predicciones y reentrenamiento.

3. **Archivos del API (directorio completo)  
   [app/api](https://github.com/Inteligencia-de-Negocios-202501/proyecto-analitica-de-datos/tree/main/app/api)**  
   Incluye todos los módulos y dependencias necesarias para el correcto funcionamiento de la aplicación.

4. **Funciones auxiliares (Utils del API)  
   [utils.py](https://github.com/Inteligencia-de-Negocios-202501/proyecto-analitica-de-datos/blob/main/app/api/utils.py)**  
   Contiene las rutinas para preprocesar datos, entrenar modelos y cargar recursos utilizados por la API.

5. **Modelo de Machine Learning utilizado (persistido en formato `.joblib`)  
   [Predictor.joblib](https://github.com/Inteligencia-de-Negocios-202501/proyecto-analitica-de-datos/blob/main/app/models/Predictor.joblib)**  
   Archivo persistido que se carga al iniciar la aplicación para realizar predicciones.

6. **Notebooks de modelos realizados en la Etapa 1  
   [app/notebooks](https://github.com/Inteligencia-de-Negocios-202501/proyecto-analitica-de-datos/tree/main/app/notebooks)**  
   Cuadernos de Jupyter con experimentos previos, incluyendo ajustes de hiperparámetros y validación inicial.

7. **Conjunto de datos y CSV utilizados para pruebas (principalmente `fake news spanish`)  
   [app/data](https://github.com/Inteligencia-de-Negocios-202501/proyecto-analitica-de-datos/tree/main/app/data)**  
   Contiene diversos CSV (incluyendo el de Fake News español) y otros archivos usados en la fase de entrenamiento y validación.

