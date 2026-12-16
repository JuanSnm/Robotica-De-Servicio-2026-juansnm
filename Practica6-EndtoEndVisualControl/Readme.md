# PRACTICA 6

El objetivo de esta práctica es desarrollar un sistema de conducción autónoma mediante técnicas de Deep Learning, utilizando una metodología denominada Behavior Cloning o Imitation Learning.

El problema consiste en programar un coche de Fórmula1 equipado con una cámara frontal para que recorra diferentes circuitos siguiendo una línea roja situada en el centro de la pista. A diferencia de una solución tradicional, en la que se programan explícitamente algoritmos de visión artificial y controladores PID, en esta práctica queremos que una red neuronal aprenda a conducir imitando el comportamiento de un experto.

Para ello hemos desarrollado dos grandes bloques de trabajo:

- Entrenamiento con el dataset de JdeRobot donde desarrollamos preparación de los datos, entrenamiento de una primera red neuronal y exportación del modelo.

- Generación de nuestro propio dataset donde se lleva a cabo un desarrollo de un controlador experto FollowLine, recopilación de imágenes y etiquetas en diferentes circuitos, entrenamiento de una segunda red neuronal y evaluación de sus resultados.

En ambos experimentos, la red neuronal aprende a transformar directamente una imagen de la cámara en dos órdenes de movimiento:
| Entrada                      | Salidas                |
| ----------------------------- | ---------------------- |
| Imagen de la cámara frontal  | Velocidad lineal (`v`) |
|                              | Velocidad angular (`w`) |


El proyecto abarca desde la preparación de los datos y el entrenamiento hasta la integración de los modelos en Robotics Academy y la evaluación de la conducción autónoma en simulación.

<br>
<br>

# ENTRENAMIENTO CON EL DATASET DE JDEROBOT

En esta primera parte utilizamos un conjunto de datos proporcionado por JdeRobot para entrenar nuestra primera red neuronal. El objetivo es familiarizarnos con el aprendizaje supervisado y conseguir un modelo capaz de imitar las órdenes de conducción almacenadas en el dataset.

## Descarga y preparación del dataset

Utilizamos el dataset e2e-visual-control-combined-dataset, proporcionado por JdeRobot y disponible en Hugging Face.

Este conjunto de datos contiene aproximadamente 50.000 archivos y ocupa alrededor de 4,8 GB. Los datos están formados por imágenes capturadas por la cámara frontal del vehículo, así como etiquetas que contienen las velocidades lineales y angulares correspondientes a cada imagen.

Para trabajar con este volumen de información utilizamos Google Colab, que nos permite preparar los datos y entrenar la red neuronal.

### Vídeo de descarga y carga de imágenes:



https://github.com/user-attachments/assets/8d0f1597-2d06-468c-afbd-84a5a8a80cb6



## División de los datos

Antes de comenzar el entrenamiento, dividimos el dataset en dos conjuntos:

Cada conjunto tiene una finalidad diferente:

| Conjunto      | Número de imágenes | Porcentaje |
| ------------- | -----------------: | ---------: |
| Entrenamiento |             40.000 |       80 % |
| Validación    |             10.000 |       20 % |
| **Total**     |         **50.000** |   **100 %** |

- `Entrenamiento`: proporciona los ejemplos que utiliza la red neuronal para aprender y ajustar sus parámetros.

- `Validación`: permite comprobar cómo se comporta el modelo ante imágenes que no utiliza para actualizar sus pesos.

Esta separación permite evaluar la evolución del aprendizaje y detectar posibles problemas de generalización.

## Entrenamiento de la red neuronal

Utilizamos aprendizaje supervisado (Supervised Learning).

Cada ejemplo está compuesto por una imagen de entrada y dos etiquetas asociadas que son la velocidad lineal y la velocidad angular correspondientes a esa imagen. De esta forma el proceso de aprendizaje se desarrolla de la siguiente manera:

1. La red recibe una imagen de la cámara.

2. Procesa la información visual y genera una predicción de las velocidades v y w.

3. Compara las predicciones con las etiquetas reales del dataset.

4. Calcula el error mediante una función de pérdida.

5. Utiliza Backpropagation para calcular cómo deben modificarse los pesos de la red.

6. El optimizador actualiza los parámetros para reducir el error.

Este procedimiento se repite durante las diferentes épocas de entrenamiento.

### Función de pérdida MSE

Para medir la diferencia entre las predicciones y los valores reales utilizamos el error cuadrático medio (MSE, Mean Squared Error). Esta función calcula el cuadrado de las diferencias entre los valores predichos y los valores reales, obteniendo posteriormente su promedio, de esta manera, los errores grandes reciben una penalización mayor.

Un MSE reducido indica que las predicciones están próximas a las etiquetas originales.

## Resultados del entrenamiento

El entrenamiento se ha realizado durante 20 épocas, registrando la evolución de las pérdidas de entrenamiento y validación.

### Gráfica de pérdidas del entrenamiento con JdeRobot:

<img width="640" height="480" alt="perdidas" src="https://github.com/user-attachments/assets/fe7407c3-3122-42b1-9e94-d595d8d82ace" />


### Interpretación de los resultados:

La pérdida de entrenamiento disminuye considerablemente durante las primeras épocas. La pérdida de validación también presenta una tendencia descendente. Además a partir de las primeras épocas, ambas curvas se estabilizan.

Al finalizar, los valores de entrenamiento y validación son próximos entre sí, lo que nos indica que la red ha aprendido las relaciones entre las imágenes y las órdenes de movimiento del dataset, es decir que la proximidad de ambas curvas es un indicador favorable del aprendizaje, aunque la capacidad de generalización debe comprobarse posteriormente mediante pruebas de conducción.

### Vídeo del entrenamiento inicial en Google Colab:



https://github.com/user-attachments/assets/63968905-bbae-4117-bef3-b07d50fbb52b



## Exportación e integración del modelo

Una vez finalizado el entrenamiento, exportamos la red neuronal al formato ONNX (Open Neural Network Exchange), lo que nos permite utilizar el modelo fuera del entorno en el que ha sido entrenado y facilita su integración en Robotics Academy.

La ejecución del modelo se realiza mediante inferencia, es decir, la red recibe una imagen, procesa la información y devuelve las velocidades lineal y angular. Durante la conducción autónoma, el sistema funciona mediante un bucle continuo:

1. Obtener una imagen de la cámara frontal.

2. Preparar la imagen siguiendo el formato esperado por la red.

3. Ejecutar la inferencia del modelo ONNX.

4. Obtener las predicciones de v y w.

4. Enviar las órdenes a los actuadores mediante HAL.

5. Repetir el proceso en la siguiente iteración.

En esta fase, la red neuronal sustituye al controlador PID como sistema encargado de calcular las órdenes de conducción.

### Pruebas de conducción autónoma

Una vez integrado el modelo neuronal en Robotics Academy, realizamos diferentes pruebas para comprobar su funcionamiento en los circuitos disponibles.


**Prueba 1: Simple**






https://github.com/user-attachments/assets/679d5b28-76fa-4ce2-b4e6-68f1bdfd8d35


**Prueba 2: Nurburgrin**



https://github.com/user-attachments/assets/482286c9-1d90-42c3-a4bd-75dd94295c9f



**Prueba 3: Montreal**


https://github.com/user-attachments/assets/de9a5470-0b53-4ece-b918-bd5dc26ffd35



<br>
<br>

# GENERACIÓN DE NUESTRO PROPIO DATASET


Después del primer entrenamiento, decidimos desarrollar nuestro propio conjunto de datos para entrenar una segunda red neuronal.

Esta parte constituye una de las principales aportaciones del proyecto, ya que no nos limitamos a utilizar datos proporcionados, sino que desarrollamos nuestro propio experto capaz de conducir y registrar automáticamente las imágenes y las órdenes de movimiento.

Para ello reutilizamos nuestro algoritmo FollowLine, desarrollado anteriormente mediante OpenCV y controladores PID. La idea es utilizar este algoritmo como experto: primero conduce el vehículo de forma autónoma y, mientras lo hace, genera los ejemplos que posteriormente utilizaremos para entrenar la nueva red neuronal.

## Desarrollo del controlador experto FollowLine


## Generación automática del dataset

La principal modificación respecto a nuestro FollowLine original consiste en incorporar un sistema de grabación automática.

Mientras el vehículo conduce, guardamos:

- La imagen original de la cámara en formato PNG.

- La velocidad lineal calculada por el controlador.

- La velocidad angular calculada por el controlador.

El proceso funciona de la siguiente manera:

1. Se obtiene una imagen de la cámara.

2. OpenCV detecta la línea roja y calcula su posición.

3. El controlador PID calcula las órdenes de movimiento.

4. El vehículo recibe las velocidades lineal y angular.

5. Se comprueba que la imagen sea diferente a la anterior.

6. Se almacena la imagen original y sus correspondientes etiquetas.

### Organización del dataset

Las imágenes se almacenan en carpetas independientes para cada grabación, de forma que el archivo `label.csv` contiene la ruta de cada imagen y sus correspondientes velocidades.

Estructura del dataset:

      dataset_propio/
      │
      ├── label.csv
      │
      ├── nurburgring_normal/
      │   ├── imagen1.png
      │   ├── imagen2.png
      │   └── ...
      │
      ├── montreal_normal/
      │   ├── imagen1.png
      │   └── ...
      │
      └── otras_grabaciones/
          └── ...

Formato del CSV:

| Columna | Descripción                           |
| ------- | ------------------------------------- |
| `image` | Ruta de la imagen.                    |
| `v`     | Velocidad lineal generada por el PID. |
| `w`     | Velocidad angular generada por el PID. |

Ejemplo:

      image,v,w
      nurburgring_normal/imagen1.png,7.2,-0.35
      nurburgring_normal/imagen2.png,6.8,-0.52
      nurburgring_normal/imagen3.png,8.1,0.12


### Detalles importantes de la implementación

Las imágenes se guardan sin los dibujos de depuración de la ROI y del centro de la línea, además se comprueba que la imagen sea diferente a la anterior para evitar duplicados.

La cámara proporciona imágenes a una frecuencia aproximada de 20 FPS, mientras que el bucle de control funciona a 50 Hz. Las etiquetas se escriben inmediatamente en el CSV para evitar perder datos y las grabaciones se almacenan fuera de /workspace/code, ya que este directorio se limpia al iniciar una nueva ejecución.

Cada grabación dispone de su propia carpeta.


##  Recuperación cuando se pierde la línea

En nuestro controlador experto también contemplamos la situación en la que no se detecta la línea roja. Cuando los momentos de la máscara no permiten localizarla, el controlador reinicia los estados de control y aplica una maniobra de búsqueda. De esta forma, el vehículo gira hacia la izquierda intentando volver a encontrar la línea.

Esta estrategia pertenece al controlador FollowLine utilizado para generar los datos. No significa que la red neuronal haya aprendido necesariamente esta recuperación, ya que debe comprobarse mediante pruebas independientes.

## Recopilación de datos en diferentes circuitos

Para mejorar la variedad del dataset utilizamos grabaciones de diferentes circuitos, incluyendo Nürburgring y Montreal.

También incorporamos la posibilidad de realizar grabaciones en sentido contrario para ampliar la variedad de situaciones de conducción. La finalidad es evitar que el modelo aprenda únicamente una situación concreta.

También es importante mencionar que el circuito Simple no se utiliza para generar el dataset propio. Se reserva exclusivamente para evaluar el modelo neuronal entrenado con nuestros datos.


## Entrenamiento de la nueva red neuronal

Una vez generadas las imágenes y las etiquetas, utilizamos nuestro propio dataset para entrenar una nueva red neuronal. El objetivo es que la red aprenda a imitar el comportamiento de nuestro FollowLine. El procedimiento de aprendizaje es el mismo que en el primer experimento, la red genera predicciones, las compara con las etiquetas reales y ajusta sus parámetros para reducir el error.

### Gráfica de pérdidas del entrenamiento con nuestro dataset:

<img width="640" height="480" alt="perdidas_propio" src="https://github.com/user-attachments/assets/2962ad08-7a68-4c26-84ed-5c25cc9cb27d" />


### Interpretación de los resultados:

La pérdida de entrenamiento comienza en un valor elevado.

Durante las primeras épocas se produce una reducción muy importante del error. La pérdida de validación también disminuye, aunque presenta algunas oscilaciones. En las últimas épocas ambas curvas se mantienen en valores muy bajos y próximos entre sí. Esto indica que la red ha aprendido a relacionar las imágenes con las órdenes de movimiento generadas por nuestro controlador experto.

La comparación de las curvas permite observar la evolución del aprendizaje y comprobar que no existe una separación importante entre los errores de entrenamiento y validación.

### Vídeo del entrenamiento propio:



https://github.com/user-attachments/assets/30a1a560-1dec-4023-b3df-ae754045ec51


## Exportación e integración del modelo propio

Una vez finalizado el segundo entrenamiento, exportamos la nueva red neuronal al formato ONNX. De esta forma podemos utilizarla en Robotics Academy sin tener que ejecutar el proceso de entrenamiento durante la simulación.

La integración sigue el mismo procedimiento que en el primer experimento:

1. Obtener la imagen de la cámara.

2. Aplicar el preprocesamiento correspondiente.

3. Ejecutar la inferencia del modelo ONNX.

4. Obtener las velocidades v y w.

5. Enviar las órdenes mediante HAL.

6. Repetir el proceso continuamente.

La diferencia es que ahora las predicciones proceden de una red neuronal entrenada con nuestro propio controlador experto.

Para comprobar el funcionamiento de los modelos hemos realizado pruebas en el mundos Simple ya que es el unico que no hemos usado para entrenar.

**Prueba 1: Simple**



https://github.com/user-attachments/assets/9a948205-cd2e-4931-a192-3229ba08a536



<br>
<br>

# CONCLUSIONES

En esta práctica hemos desarrollado un sistema de conducción autónoma mediante Behavior Cloning, abordando dos aproximaciones diferentes de aprendizaje.

En primer lugar, hemos entrenado una red neuronal utilizando el dataset proporcionado por JdeRobot. Esto nos ha permitido comprender el proceso de aprendizaje supervisado y la relación entre las imágenes de cámara y las órdenes de movimiento. Posteriormente, hemos desarrollado nuestro propio controlador experto FollowLine para generar un dataset desde cero. Esta parte ha combinado visión artificial con OpenCV, detección de color mediante HSV, regiones de interés, cálculo de momentos y controladores PID.

La generación de nuestro propio dataset ha sido especialmente relevante porque nos ha permitido controlar cómo se recopilan los ejemplos de conducción y entrenar una nueva red neuronal a partir del comportamiento de nuestro propio controlador. Para ello hemos utilizado los circuitos Nürburgring y Montreal durante la recopilación de datos y hemos reservado Simple para evaluar el modelo propio en un entorno diferente.

Finalmente, hemos exportado los modelos a ONNX y los hemos integrado en Robotics Academy, permitiendo que el vehículo utilice las predicciones de la red neuronal para controlar sus movimientos en tiempo real.

El proyecto nos ha permitido recorrer el ciclo completo de desarrollo de un sistema de conducción autónoma basado en aprendizaje por imitación: desde la generación de datos y el entrenamiento hasta la inferencia y evaluación de un vehículo en simulación.
