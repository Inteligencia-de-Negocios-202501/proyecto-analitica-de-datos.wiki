<html><head></head><body><p>Aquí tienes la <strong>Sección 5: Trabajo en equipo</strong>, basada en la estructura solicitada:</p>
<hr>
<h2><strong>Sección 5: Trabajo en equipo</strong></h2>
<p>En esta sección se detallan los roles, tareas realizadas por cada integrante del equipo, el tiempo invertido en cada actividad, los algoritmos trabajados, los retos enfrentados y las soluciones propuestas. También se asigna la distribución de 100 puntos entre los miembros del grupo, considerando su compromiso, calidad de contribución y participación equitativa.</p>
<h3><strong>Roles y tareas del equipo</strong></h3>

Integrante | Rol | Tarea realizada | Tiempo dedicado (horas) | Algoritmo trabajado | Puntos repartidos
-- | -- | -- | -- | -- | --
Tomás Alberto Rodríguez Peña | Líder de Proyecto y Líder de Analítica | Coordinación del equipo, definición de cronograma y asignación de tareas. Desarrollo de la Sección 3 (Modelado y Evaluación), incluyendo la implementación del Decision Tree Classifier y la comparación de métricas. Supervisión de la Sección 4 (Resultados), asegurando que la interpretación de los modelos fuera clara y alineada con los objetivos del proyecto. | 6.5 | Decision Tree Classifier | 35
Andrés Caballero | Líder de Datos | Desarrollo de la Sección 2 (Entendimiento y preparación de los datos), incluyendo la limpieza, transformación y análisis exploratorio del dataset. Extracción de palabras clave más frecuentes en las noticias falsas y verdaderas, apoyo en la evaluación del modelo y optimización de datos de entrada. | 5 | Random Forest Classifier | 33
Adriana Sofía Rozo Cepeda | Líder de Negocio | Elaboración de la Sección 1 (Entendimiento del negocio y enfoque analítico), identificando oportunidades de aplicación del modelo y su impacto en medios de comunicación. Desarrollo de la Sección 5 (Mapa de Actores), detallando los posibles beneficiarios del modelo y los riesgos asociados. Participación en la Sección 3 con el ajuste y evaluación del modelo de Regresión Logística. | 5 | Logistic Regression | 32


<hr>
<h3><strong>Retos enfrentados y soluciones planteadas</strong></h3>
<ol>
<li>
<p><strong>Balance de clases en el dataset:</strong> Se encontró un ligero desbalance en la distribución de noticias falsas y verdaderas, lo que afectaba el rendimiento del modelo. Se aplicaron técnicas de <strong>submuestreo y sobremuestreo</strong> para mejorar la representatividad de ambas clases y evitar sesgos en la predicción.</p>
</li>
<li>
<p><strong>Ruido en los datos textuales:</strong> Algunas noticias contenían errores tipográficos y palabras en otros idiomas que afectaban la tokenización. Se implementó una <strong>normalización de texto y eliminación de stopwords</strong> para mejorar la calidad de los datos antes del entrenamiento del modelo.</p>
</li>
<li>
<p><strong>Selección del mejor modelo:</strong> Se probaron múltiples algoritmos de clasificación para determinar cuál ofrecía el mejor balance entre precisión y recall. Finalmente, el <strong>Random Forest y Decision Tree</strong> demostraron ser más interpretables y eficaces en este contexto, mientras que la <strong>Regresión Logística</strong> sirvió como referencia base.</p>
</li>
<li>
<p><strong>Interpretabilidad de resultados:</strong> Dado que uno de los objetivos del proyecto era comprender los patrones detrás de la desinformación, se utilizaron gráficos de <strong>palabras más frecuentes</strong> en noticias falsas y verdaderas para proporcionar una visión cualitativa de los resultados.</p>
</li>
</ol>
<hr>
<h3><strong>Uso de ChatGPT en el proceso</strong></h3>
<p>ChatGPT se utilizó en distintas fases del proyecto para:</p>
<ul>
<li><strong>Optimización del código</strong>, mejorando la eficiencia en la implementación de modelos de clasificación.</li>
<li><strong>Análisis de métricas</strong>, proporcionando explicaciones claras sobre la interpretación de precisión, recall y F1-score.</li>
<li><strong>Estructuración de la documentación</strong>, ayudando a organizar y redactar secciones clave del informe.</li>
<li><strong>Generación de gráficos y análisis de palabras clave</strong>, facilitando la identificación de términos recurrentes en noticias falsas y verdaderas.</li>
</ul>
<hr>
<h3><strong>Distribución de puntos y áreas de mejora</strong></h3>
<p>Se realizó la siguiente distribución de 100 puntos basada en el compromiso, calidad de la contribución y cumplimiento de las tareas asignadas:</p>
<ul>
<li><strong>Tomás Alberto Rodríguez Peña:</strong> 35 puntos</li>
<li><strong>Andrés Caballero:</strong> 33 puntos</li>
<li><strong>Adriana Sofía Rozo Cepeda:</strong> 32 puntos</li>
</ul>
<h4><strong>Áreas de mejora para futuras entregas:</strong></h4>
<ul>
<li><strong>Mayor automatización en la preparación de datos</strong>: Optimizar el pipeline de preprocesamiento para reducir el tiempo dedicado a la limpieza de texto.</li>
<li><strong>Explorar más técnicas de ajuste de hiperparámetros</strong>: Profundizar en técnicas como GridSearch o Bayesian Optimization para mejorar el rendimiento del modelo.</li>
<li><strong>Mejor gestión del tiempo y reuniones de sincronización</strong>: Establecer reuniones más frecuentes para asegurar un avance homogéneo entre las secciones del proyecto.</li>
</ul>
<hr>
<p>Con esta estructura, la documentación refleja el esfuerzo del equipo, los desafíos superados y el impacto del modelo en el contexto del proyecto. 🚀</p></body></html>