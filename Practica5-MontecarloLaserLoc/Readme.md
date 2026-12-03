# PRACTICA 5

El objetivo de esta práctica es desarrollar un algoritmo de autolocalización probabilística mediante el método de Monte Carlo, utilizando un filtro de partículas y las mediciones de un sensor láser.

El robot debe ser capaz de estimar su posición y orientación dentro de un mapa conocido, incluso cuando inicialmente desconoce dónde se encuentra. Para ello, el algoritmo genera un conjunto de partículas que representan diferentes posiciones posibles del robot y actualiza progresivamente su probabilidad en función del movimiento y de las lecturas del sensor.

A medida que el robot se desplaza y obtiene nuevas observaciones, las partículas más compatibles con el entorno adquieren mayor peso, mientras que las menos probables pierden importancia. Mediante un proceso de remuestreo, las partículas tienden a concentrarse en las zonas que presentan mayor probabilidad de corresponder con la posición real.

La implementación también incorpora un mecanismo de recuperación que permite volver a explorar el mapa cuando se detecta una pérdida de localización.

<br>

## Funcionamiento del algotirmo

Cada partícula representa una posible posición del robot y contiene cuatro elementos: coordenadas X e Y, orientación (yaw) y peso o probabilidad.

El algoritmo sigue las siguientes etapas:

1. `Inicialización`: se generan 300 partículas aleatorias en las zonas libres del mapa, con orientaciones y pesos iniciales iguales.

2. `Movimiento`: se actualizan las partículas según el desplazamiento obtenido mediante la odometría, incorporando ruido para representar sus errores.

3. `Observación`: se compara el láser real con las distancias teóricas que se obtendrían desde cada partícula.

4. `Actualización`: las partículas cuyas mediciones se parecen más a las reales reciben mayor probabilidad.

5. `Remuestreo`: mediante el algoritmo de la ruleta, las partículas con mayor peso tienen más posibilidades de generar descendientes. Se introduce ruido para mantener cierta diversidad.

6. `Estimación`: se calcula la posición mediante una media ponderada y la orientación mediante una media circular.

7. `Recuperación`: si se detecta una pérdida de localización, se generan nuevamente 300 partículas por todo el mapa.

El número de partículas se adapta a la dispersión de la población: se utilizan 300 cuando existe incertidumbre y 100 cuando se considera que el robot está localizado.


<br>

## Implementación del código


<br>

## Casos de prueba y resultados 

Hemos realizado tres pruebas en Gazebo para evaluar diferentes aspectos del algoritmo.

### CASO_1: Localización inicial

`Objetivo`: comprobar la capacidad de localización global.

`Procedimiento`: iniciamos el robot sin una posición conocida por el algoritmo y se distribuyen 300 partículas aleatoriamente por las zonas libres del mapa.

`Resultados`: inicialmente las partículas aparecen dispersas, pero mediante las mediciones del láser y el remuestreo comienzan a concentrarse alrededor de una posición.

`Conclusión`: el algoritmo consigue localizar al robot partiendo de una distribución inicial desconocida.

#### Video



https://github.com/user-attachments/assets/53027beb-f888-474a-92e8-d23cab24d3ac



### CASO_2: Aumento de velocidad

`Objetivo`: comprobar la robustez del algoritmo ante movimientos más rápidos.

`Procedimiento`: aumentamos la velocidad del robot manteniendo el resto de la configuración del filtro.

`Resultados`: observamos una mayor exigencia para mantener las partículas concentradas, debido a los errores de movimiento y odometría. El algoritmo puede experimentar dispersiones y activar mecanismos de recuperación.

`Conclusión`: la prueba permite evaluar el comportamiento del filtro ante movimientos más exigentes.

#### Video 



https://github.com/user-attachments/assets/3d8733cd-baa7-419d-80fb-2da60af384d7



### CASO_3: Secuestro del robot 

`Objetivo`: comprobar la recuperación tras una pérdida brusca de localización.

`Procedimiento`: una vez localizado el robot, modificamos bruscamente su posición para comprobar la respuesta del algoritmo.

`Resultados`: las partículas dejan de representar correctamente la nueva posición y se activa el mecanismo de recuperación, generando una nueva población distribuida por el mapa. Posteriormente, vuelven a concentrarse mediante las observaciones del láser.

`Conclusión`: el algoritmo es capaz de detectar la pérdida de localización e iniciar una nueva búsqueda global.

#### Video 




https://github.com/user-attachments/assets/f1128d6c-3a71-47e3-b518-1eab794dd57e



<br>

# Conclusiones 









