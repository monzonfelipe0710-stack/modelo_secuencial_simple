# 🧠 Modelo Predictivo de IA: Y = 2X + 6

Este es un proyecto web interactivo que entrena un modelo de Machine Learning (Red Neuronal Secuencial) directamente en el navegador del usuario utilizando **TensorFlow.js**. 

El objetivo del modelo es descubrir e interiorizar la fórmula matemática `Y = 2X + 6` a partir de un conjunto de datos de muestra, para luego poder realizar predicciones precisas sobre nuevos valores ingresados por el usuario.

## ✨ Características

- **Entrenamiento en Tiempo Real:** El modelo entrena en el navegador del cliente durante 350 épocas sin necesidad de un backend.
- **Feedback Visual:** Incorpora una barra de progreso fluida que muestra el avance del entrenamiento.
- **Gráfica de pérdida (loss):** Captura el valor de `loss` en cada época con `onEpochEnd`, lo guarda en un arreglo y muestra una curva decreciente (épocas vs. pérdida) con Chart.js al finalizar el entrenamiento.
- **Interfaz Moderna (Clean UI):** Diseño profesional con tipografía Inter, transiciones suaves y sombras elegantes.
- **Modo Oscuro / Claro:** Un botón dinámico permite cambiar el tema visual de la página al instante mediante variables de CSS.
- **Validación y Optimización:** Uso de buenas prácticas como limpieza automática de tensores en memoria mediante `tf.tidy()` y `dispose()`.

## 🛠️ Tecnologías Utilizadas

- **HTML5 & CSS3:** Estructuración y diseño con variables CSS para el manejo de temas.
- **JavaScript (ES6):** Lógica funcional y manipulación del DOM.
- **TensorFlow.js:** Librería principal para la creación, entrenamiento y predicción del modelo secuencial.
- **Chart.js:** Visualización de la evolución de la función de pérdida a lo largo de las épocas.

## 🚀 Cómo ejecutar el proyecto

Como el proyecto no depende de un servidor ni de bases de datos, ejecutarlo es sumamente sencillo:

1. Clona este repositorio en tu máquina local:
   ```bash
   git clone https://github.com/monzonfelipe0710-stack/modelo_secuencial_simple.git
   ```
2. Navega hasta la carpeta del proyecto.
3. Haz doble clic en el archivo `index.html` para abrirlo en tu navegador web de preferencia (se recomienda Google Chrome, Firefox o Edge).

## 📊 Detalles del Modelo

- **Arquitectura:** Red neuronal secuencial (`tf.sequential`).
- **Capas:** 1 capa densa (`fully connected`) con 1 unidad neuronal.
- **Optimizador:** Descenso de gradiente estocástico (`sgd`).
- **Función de Pérdida:** Error Cuadrático Medio (`meanSquaredError`).
- **Datos de Entrenamiento:** 9 muestras de prueba partiendo desde `X = -6`, pasadas como tensores de forma `[9, 1]`.

Alumno: Felipe Monzón
