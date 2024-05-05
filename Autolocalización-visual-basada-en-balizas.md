# Práctica 3. Autolocalización visual basada en balizas
## Objetivo
En el presente ejercicio, se ha desarrollado un algoritmo en Python3 de autolocalización visual 3D de una cámara en tiempo real, basado en balizas tipo ArUcO. El resultado final muestra la orientación y el movimiento de la cámara en cada momento a partir de la detección de la baliza. Para ello, se ha localizado la posición de la cámara en el espacio mediante la identificación de una baliza con la técnica Perspective-n-Point.

## Entorno de desarrollo
Para la realización de este ejercicio, se ha utilizado la cámara del dispositivo móvil Galaxy S20 FE con el objetivo de obtener una calidad superior respecto a la de la iamgen capturada por la la cámara web integrada en el ordenador. Para realizar la conexión del móvil al ordenador, se ha empleado la aplicación IPWebcam, la cual convierte el móvil Android en una cámara web accesible desde el navegador web del ordenador. Este proceso se ha realizado mediante el inicio de IPWebcam en el dispositivo móvil y el acceso a la URL facilitada para obtener la imagen capturada por la cámara web. En este caso, se ha usado el formato “shot.jpg” para acceder a dicha imagen.

## Solución
### 1. Calibración de la cámara
En primer lugar, se ha calibrado la cámara utilizada en el ejercicio para determinar sus parámetros extrínsecos e intrínsecos. Este proceso se ha realizado mediante el uso de una plantilla de un tablero de ajedrez ( 8x5 vértices y tamaño 45mm). La calibración se ha desarrollado sobre una secuencia compuesta por 10 imágenes del tablero, tomadas desde distintos ángulos. Las imágenes tiene un formato _jpg_ y cuentan con una resolución de 720 x 1600 píxeles.
La calibración de la cámara se ha realizado a partir de la biblioteca OpenCV. Inicialmente, se ha detectado automáticamente el patrón de calibración utilizado mediante la función _findChessboardCorner()_, obteniendo la localización de las esquinas del tablero. Despues, se ha calibrado la cámara con dichos puntos a partir de la función _calibrateCamera()_.

![image](https://github.com/MARIAMCAA/Robotics/assets/149572556/fbe578ae-88ed-4ac8-94a8-e5ab6896d892)

### 2. Detección del marcador Aruco 
En este ejercicio, se han utilizado balizas visuales pasivas de Aruco, las cuales destacan por su capacidad para proporcionar una señalización visual clara gracias a su composición de cuadrados blancos y negros.
Para generar el marcador, se ha empleado la herramienta Online de ArUcO Markers Generator. En concreto, se ha seleccionado el marcador con identificación 0 del diccionario 4x4.
Para su detección, se han utilizado las funciones del módulo de ArUcO de OpenCV, _detectMarkers()_ y _drawDetectedMarkers()_.

![image](https://github.com/MARIAMCAA/Robotics/assets/149572556/ea764241-29eb-4993-afcf-92abab644f89)

### 3. Localización de la baliza 
Para extraer la información de la posición y orientación de la cámara con respecto a la baliza detectada, se ha empleado la técnica Perspective-n-Point de OpenCV, _solvePnp()_. A partir de los parámetros de la calibración de la cámara, los puntos de referencia en 3D del marcador y las esquinas obtenidas en la detección de la baliza, se obtienen los vectores de rotación y traslación en la escena.

![image](https://github.com/MARIAMCAA/Robotics/assets/149572556/4a09e8cb-31ca-4687-b630-73397601cf79)

### 3. Representación 3D
Finalmente, se muestra la representación 3D de la cámara con respecto al marcador detectado mediante la biblioteca matplotlib. Además, se ha trazado la trayectoria de la cámara durante la grabación en vivo. A continuación, se presentan algunas imágenes de dicha representación.

![image](https://github.com/MARIAMCAA/Robotics/assets/149572556/be7a19e8-8939-43ff-bfd2-115c3b17bf94)


Sin embargo, para visualizar la localización en tiempo real, se proporciona el siguiente enlace,"https://www.youtube.com/watch?v=gG_-MzuhcRU".

## Conclusión
Los resultados obtenidos permiten la autolocalización a partir de balizas de ArUcO. No obstante, se observan algunos breves periodos de espera, los cuales se atribuyen a la tasa de refresco y comunicación entre los frames de la cámara web utilizada.

