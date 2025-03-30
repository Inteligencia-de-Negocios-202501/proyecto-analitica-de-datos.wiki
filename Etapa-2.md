# Sección 1: Contexto del Proyecto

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

---

# Sección 2: Proceso de Automatización del Modelo

## Creación del Pipeline

1. **Preprocesamiento de Datos**  
   - Tokenización, eliminación de puntuación, normalización de mayúsculas, reemplazo de números, eliminación de caracteres no ASCII y _stopwords_, además de _stemming_ en español.  
   - Creación de la columna combinada `Texto_Procesado` a partir de `Titulo` y `Descripcion`.  

2. **Creación y Entrenamiento del Modelo**  
   - Uso de `TfidfVectorizer` para generar representaciones numéricas.  
   - Clasificador _Random Forest_ (300 árboles, `min_samples_split=10`, sin límite de profundidad).  
   - Entrenamiento con 70% de los datos y validación con el 30% restante.  

3. **Persistencia del Modelo**  
   - El modelo entrenado se guarda en un archivo `.joblib`, permitiendo su reutilización.

## Implementación de la API
Se desarrolló con **FastAPI** y se expusieron los siguientes _endpoints_:
- **`/predict/`**: Recibe una lista de noticias y devuelve la clasificación (`Real` o `Falsa`) más la probabilidad correspondiente.  
- **`/predict_csv/`**: Procesa un archivo CSV sin columna de etiquetas y genera predicciones masivas.  
- **`/retrain/`**: Reentrena el modelo desde cero con nuevos datos, garantizando su actualización continua.

## Definiciones de Re-entrenamiento
- **Reentrenamiento completo (Implementado)**: Vuelve a entrenar el modelo utilizando todo el histórico más los nuevos datos.  
- **Aprendizaje incremental**: Actualiza el modelo usando solo los datos nuevos (no implementado en esta etapa).  
- **Enseñanza activa**: Selecciona un subconjunto “informativo” para reducir el tiempo de entrenamiento (no implementado).

---

# Sección 3: Desarrollo de la Aplicación y Justificación

## Descripción del Usuario/Rol
- **Periodistas y verificadores**: Validan la veracidad de las noticias antes de publicarlas.  
- **Entidades gubernamentales**: Evalúan la información pública y detectan campañas de desinformación.  
- **Consumidores de noticias**: Obtienen una fuente confiable y reducen el riesgo de contenido engañoso.

## Conexión con el Proceso de Negocio
La solución respalda el proceso de **verificación y moderación de contenido**, reduciendo los riesgos de desinformación para medios de comunicación y redes oficiales.

## Importancia para los Usuarios Finales
- Ahorro de tiempo para periodistas.  
- Herramientas de análisis para reguladores gubernamentales.  
- Mayor confianza para lectores en general.

---

# Sección 4: Recursos e Integración

**Recursos informáticos requeridos**  
- Servidor o entorno con CPU multinúcleo y al menos 8 GB de RAM para entrenar y ejecutar el modelo.  
- Espacio en disco para almacenar el modelo `.joblib`.  
- Servidor de aplicaciones (por ejemplo, `uvicorn`/`gunicorn`) y, opcionalmente, contenedores _Docker_ para simplificar el despliegue.

**Integración con la organización**  
- Conexión con procesos del negocio para moderar o monitorear noticias.  
- _Endpoints_ internos o externos para recibir titulares y descripciones, devolviendo la clasificación de la noticia.

**Riesgos para el usuario final**  
- **Falsos positivos/negativos**: Ningún modelo es 100% perfecto.  
- **Sesgo en los datos**: El conjunto de entrenamiento puede tener inclinaciones indeseadas.  
- **Dependencia de la herramienta**: Se recomienda complementar con revisión manual.

---

# Sección 5: Resultados

## Video de Resultados
El video demostrativo se encuentra disponible en: [Youtube](https://youtu.be/JJ9K19zuWLA)

## Impacto en Colombia
La detección temprana de noticias falsas contribuye a preservar la estabilidad social y política, al tiempo que fortalece la transparencia institucional y la confianza ciudadana.

---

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

---

# Bibliografía

1. **Bishop, C. M. (2006).** _Pattern Recognition and Machine Learning_. Springer.  
2. **Ramos Fernández, J. (2018).** _Aprendizaje automático para flujos de datos_. Universidad Politécnica de Madrid.  
3. **Settles, B. (2012).** _Active Learning_. Synthesis Lectures on Artificial Intelligence and Machine Learning, 6(1).
