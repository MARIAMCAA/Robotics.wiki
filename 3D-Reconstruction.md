# Práctica 2. 3D Reconstruction
## Objetivo
En el presente ejercicio se pretende desarrollar un programa que sea capaz de reconstruir una escena tridimensional a partir de dos cámaras calibradas que se encuentran a la izquierda y a la derecha, enfocando a la escena a reconstruir. 

![image](https://github.com/MARIAMCAA/Robotics/assets/149572556/a6fd7b8b-4dbe-4133-a2a8-76c013acac47)

## Entorno de desarrollo
Este ejercicio se ha resuelto con la web de Unibotics mediante un programa implementado en el lenguaje de programación Python. Unibotics utiliza el Robot Operation System (ROS), un middleware robótico de código abierto desarrollado por la Open Source Robotics Foundation (OSRF). Este sistema representa el estándar de desarrollo de aplicaciones robóticas distribuidas en nodos que se comunican entre ellos mediante topics y servicios. Para la interacción con el hardware, se emplea el simulador 3D Ignition Gazebo, desarrollado por la OSRF.

## Solución
### 1. Cálculo de los puntos de interés 
Para comenzar se calculan los puntos interés que se desean reconstruir. En este caso, se han tomado los bordes de la imagen como puntos característicos. Este proceso se realiza mediante el algoritmo de detección de bordes Canny, el cual es capaz de devolver bordes finos y eliminar ruido de altas frecuencias.
Tras obtener los bordes, se aplica un filtrado para no representar todos los puntos característicos, seleccionando de forma aleatoria 10.000 pixeles de interés. Esta medida busca reducir la carga de datos a procesar, requiriendo con ello menos tiempo para ejecutarse.

![image](https://github.com/MARIAMCAA/Robotics/assets/149572556/27b1215a-0893-435f-8fed-812db921f71a)

### 2. Cálculo del rayo de retroproyección
A continuación, se ha calculado el rayo de retroproyección mediante la unión de los pixeles de interés con el centro óptico de la cámara de la izquierda. El objetivo es calcular los rayos de retroproyección de todos los puntos característicos para encontrar la posición tridimensional de cada uno de ellos.
Se inicia con los puntos característicos de la imagen izquierda, los cuales se han transformado desde el sistema de coordenadas de la imagen al sistema de la cámara (mediante HAL.graficToOptical()). Posteriormente, se han retroproyectado todos los puntos de la imagen 2D al espacio 3D (mediante HAL.backproject). Junto a la posición de la cámara definida en 3D (mediante HAL.getCameraPosition()), se ha definido el rayo de retroproyección de cada cámara.

### 3. Búsqueda del punto homólogo
Después, se procede a hacer una correspondencia entre las imágenes obtenidas por ambas cámaras, es decir la búsqueda del pixel homólogo mediante la proyección del rayo de retroproyección teniendo en cuenta la restricción epipolar. (Franja epipolar)
Se ha obtenido otro punto de la recta de retroproyección a una distancia de los puntos característicos en 3D, los cuales se han proyectado en la imagen derecha con el objetivo de calcular la línea epipolar, las cual permite realizar la búsqueda del punto homólogo en forma de máscara.

Para llevar a cabo la búsqueda del píxel homólogo, se aplica la función de OpenCV, matchTemplate(), la cual tiene como argumentos de entrada la máscara calculada a partir de la línea epipolar correspondiente a la imagen derecha y  la plantilla seleccionada de la imagen izquierda.

### Traingularización
Finalmente, se procede a la representación tridimensional. Para ello, se necesita conocer el punto 3D que se proyecta correctamente en ambas cámaras. Partiendo de los dos rayos de retroproyección generados por las cámaras, se calcula el punto medio de la recta que une los puntos más próximos de estos dos vectores, dado que dichos rayos suelen intersectarse de forma ideal.

Para llevar a cabo este proceso, se ha empleado el algoritmo de Dima, C. ([csd@cmu.edu](mailto:csd@cmu.edu)). a simple conversion to MATLAB of the C code posted by Paul Bourkef. (linelineintersect.m)
Recuperado de https://paulbourke.net/geometry/pointlineplane/

## Conclusión
La reconstrucción obtenida se puede observar en el siguiente enlace:"https://youtu.be/4Iyq0WoN5Tk"



