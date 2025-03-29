# Etapa 2: Documentación de la API

---

## Sección 1: Contexto del Proyecto

### Contexto y Justificación
La proliferación de noticias falsas sobre política, tanto a nivel local como internacional, afecta la confianza en las instituciones democráticas y debilita la estabilidad social. Para afrontar esta problemática, se decidió aplicar técnicas de aprendizaje automático al análisis de noticias, permitiendo procesar grandes volúmenes de texto y detectar rápidamente contenido engañoso.

### Motivación
La necesidad de un sistema automatizado surge debido a la gran cantidad de noticias generadas en múltiples plataformas. Un modelo de aprendizaje automático mejora la precisión de la clasificación, reduciendo el riesgo de desinformación y polarización social.

### Objetivos
- **Análisis automatizado:** Implementar un _pipeline_ que realice preprocesamiento y clasificación de noticias.  
- **Actualización continua:** Reentrenar el modelo con nuevos datos para mantener una predicción precisa.  
- **API accesible:** Exponer las funcionalidades del modelo mediante FastAPI, facilitando su integración en diversos entornos.

### Alcance
El proyecto comprende el desarrollo de un prototipo para clasificar noticias (reales/falsas) con enfoque orientado al ámbito político, que incluye un flujo completo de preprocesamiento y un servicio de inferencia y reentrenamiento desplegado como API.

---

## Sección 2: Proceso de Automatización del Modelo

### Creación del Pipeline

1. **Preprocesamiento de Datos**  
   - Tokenización, eliminación de puntuación, normalización de mayúsculas, reemplazo de números, eliminación de caracteres no ASCII y _stopwords_, además de _stemming_ en español.  
   - Creación de la columna combinada `Texto_Procesado` a partir de `Titulo` y `Descripcion`.  

2. **Creación y Entrenamiento del Modelo**  
   - Uso de `TfidfVectorizer` para generar representaciones numéricas.  
   - Clasificador _Random Forest_ (300 árboles, `min_samples_split=10`, sin límite de profundidad).  
   - Entrenamiento con 70% de los datos y validación con el 30% restante.  

3. **Persistencia del Modelo**  
   - El modelo entrenado se guarda en un archivo `.joblib`, permitiendo su reutilización.

### Implementación de la API
Se desarrolló con **FastAPI** y se expusieron los siguientes _endpoints_:
- **`/predict/`**: Recibe una lista de noticias y devuelve la clasificación (`Real` o `Falsa`) más la probabilidad correspondiente.  
- **`/predict_csv/`**: Procesa un archivo CSV sin columna de etiquetas y genera predicciones masivas.  
- **`/retrain/`**: Reentrena el modelo desde cero con nuevos datos, garantizando su actualización continua.

### Definiciones de Re-entrenamiento
- **Reentrenamiento completo (Implementado)**: Vuelve a entrenar el modelo utilizando todo el histórico más los nuevos datos.  
- **Aprendizaje incremental**: Actualiza el modelo usando solo los datos nuevos (no implementado en esta etapa).  
- **Enseñanza activa**: Selecciona un subconjunto “informativo” para reducir el tiempo de entrenamiento (no implementado).

---

## Sección 3: Desarrollo de la Aplicación y Justificación

### Descripción del Usuario/Rol
- **Periodistas y verificadores**: Validan la veracidad de las noticias antes de publicarlas.  
- **Entidades gubernamentales**: Evalúan la información pública y detectan campañas de desinformación.  
- **Consumidores de noticias**: Obtienen una fuente confiable y reducen el riesgo de contenido engañoso.

### Conexión con el Proceso de Negocio
La solución respalda el proceso de **verificación y moderación de contenido**, reduciendo los riesgos de desinformación para medios de comunicación y redes oficiales.

### Importancia para los Usuarios Finales
- Ahorro de tiempo para periodistas.  
- Herramientas de análisis para reguladores gubernamentales.  
- Mayor confianza para lectores en general.

---

## Sección 4: Recursos e Integración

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

## Sección 5: Resultados

### Video de Resultados
El video demostrativo se encuentra disponible en: [Ejemplo de Enlace](https://example.com/video/resultado_api)

### Impacto en Colombia
La detección temprana de noticias falsas contribuye a preservar la estabilidad social y política, al tiempo que fortalece la transparencia institucional y la confianza ciudadana.

---

## Sección 6: Trabajo en Equipo

### Roles y Tareas

1. **Adriana Sofia Rozo Cepeda (Líder de Proyecto)**
   - Definición de fechas y verificación de asignaciones.  
   - Coordinación de entregables y supervisión de la documentación.  
   - Tiempo dedicado: 15 horas.

2. **Tomas Alberto Rodriguez Peña (Ingeniero de Datos)**
   - Responsable del _pipeline_ y del modelo analítico.  
   - Implementación de transformaciones y entrenamiento del _Random Forest_.  
   - Tiempo dedicado: 15 horas.

3. **Andrés Caballero (Ingeniero de Software)**
   - Desarrollo de la API en FastAPI y creación del video de resultados.  
   - Gestión de _endpoints_ y validación de entradas/salidas.  
   - Tiempo dedicado: 15 horas.

**Distribución de 100 puntos**  
Cada integrante recibió 33.3 puntos, debido a su contribución equitativa.

### Reuniones de Grupo

- **Reunión de Lanzamiento (15/03/2025)**: Definición de roles y plan de trabajo.  
- **Reunión de Seguimiento (20/03/2025)**: Revisión del _pipeline_ de preprocesamiento y prototipo de la API.  
- **Reunión de Finalización (28/03/2025)**: Integración de la documentación y preparación de la demostración final.

**Aspectos a mejorar**  
- Explorar el aprendizaje incremental para el _retrain_.  
- Ampliar la variedad de datos para mitigar sesgos.  
- Documentar de forma más exhaustiva los experimentos de hiperparámetros.

---

## Bibliografía

1. **Bishop, C. M. (2006).** _Pattern Recognition and Machine Learning_. Springer.  
2. **Ramos Fernández, J. (2018).** _Aprendizaje automático para flujos de datos_. Universidad Politécnica de Madrid.  
3. **Settles, B. (2012).** _Active Learning_. Synthesis Lectures on Artificial Intelligence and Machine Learning, 6(1).
