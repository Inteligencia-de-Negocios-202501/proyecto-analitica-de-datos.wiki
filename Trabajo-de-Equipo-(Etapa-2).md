<html>
<head></head>
<body>
<hr>
<h2><strong>Sección 6: Trabajo en Equipo</strong></h2>
<p>En esta sección se detallan los roles, tareas realizadas por cada integrante del equipo, el tiempo invertido en cada actividad, las principales actividades de modelado o desarrollo asumidas, los retos enfrentados y las soluciones propuestas. Se asigna la distribución de 100 puntos entre los miembros del grupo, considerando su compromiso, la calidad de su contribución y la participación equitativa.</p>

<h3><strong>Roles y tareas del equipo</strong></h3>
<table>
  <tr>
    <th>Integrante</th>
    <th>Rol</th>
    <th>Tarea realizada</th>
    <th>Tiempo dedicado (horas)</th>
    <th>Área de enfoque</th>
    <th>Puntos repartidos</th>
  </tr>
  <tr>
    <td>Adriana Sofia Rozo Cepeda</td>
    <td>Líder de Proyecto</td>
    <td>
      <ul>
        <li>Definición de fechas y verificación de asignaciones.</li>
        <li>Coordinación de entregables y supervisión de la documentación.</li>
      </ul>
    </td>
    <td>15</td>
    <td>Gestión y documentación</td>
    <td>33.3</td>
  </tr>
  <tr>
    <td>Tomas Alberto Rodriguez Peña</td>
    <td>Ingeniero de Datos</td>
    <td>
      <ul>
        <li>Responsable del pipeline y del modelo analítico.</li>
        <li>Implementación de transformaciones y entrenamiento del Random Forest.</li>
      </ul>
    </td>
    <td>15</td>
    <td>Pipeline y modelo RF</td>
    <td>33.3</td>
  </tr>
  <tr>
    <td>Andrés Caballero</td>
    <td>Ingeniero de Software</td>
    <td>
      <ul>
        <li>Desarrollo de la API en FastAPI y edición del video de resultados.</li>
        <li>Gestión de endpoints y validación de entradas/salidas.</li>
      </ul>
    </td>
    <td>15</td>
    <td>Desarrollo de la API</td>
    <td>33.3</td>
  </tr>
</table>

<hr>
<h3><strong>Retos enfrentados y soluciones planteadas</strong></h3>
<ol>
  <li>
    <p><strong>Preprocesamiento exhaustivo de textos:</strong> Fue necesario establecer un pipeline robusto (limpieza, normalización, stemming) para capturar variaciones lingüísticas. La solución incluyó métodos adicionales de validación de datos para evitar inconsistencias.</p>
  </li>
  <li>
    <p><strong>Garantizar la actualización del modelo:</strong> Dada la naturaleza cambiante de las noticias políticas, se implementó un endpoint <em>/retrain/</em> que reentrena el modelo desde cero con datos recién cargados para mantener la relevancia del clasificador.</p>
  </li>
  <li>
    <p><strong>Optimización de hiperparámetros:</strong> Se realizaron experimentos para definir la cantidad de árboles (300) y el mínimo de muestras por división (10) en el Random Forest, buscando un balance entre rendimiento y velocidad de entrenamiento.</p>
  </li>
</ol>

<hr>
<h3><strong>Uso de ChatGPT en el proceso</strong></h3>
<p>ChatGPT se utilizó para:</p>
<ul>
  <li><strong>Optimización del código</strong> (sugerencias de refactorización y organización de funciones).</li>
  <li><strong>Generación de documentación</strong> más clara y concisa, reduciendo la complejidad al explicar conceptos a usuarios finales.</li>
</ul>

<hr>
<h3><strong>Distribución de puntos y áreas de mejora</strong></h3>
<p>Se asignan 100 puntos de forma equitativa, reconociendo una participación balanceada de todos los integrantes:</p>
<ul>
  <li><strong>Adriana Sofia Rozo Cepeda:</strong> 33.3 puntos</li>
  <li><strong>Tomas Alberto Rodriguez Peña:</strong> 33.3 puntos</li>
  <li><strong>Andrés Caballero:</strong> 33.3 puntos</li>
</ul>
<h4><strong>Áreas de mejora para futuras entregas:</strong></h4>
<ul>
  <li>Explorar <strong>aprendizaje incremental</strong> para adaptarse a cambios constantes en la temática de las noticias.</li>
  <li>Incorporar <strong>herramientas de monitoreo continuo</strong> para identificar rápidamente decrecimientos en el rendimiento.</li>
  <li>Documentar aún más los experimentos de <strong>hiperparámetros</strong> para optimizar la reproducibilidad.</li>
</ul>
<hr>
</body>
</html>
