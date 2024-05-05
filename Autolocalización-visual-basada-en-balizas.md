# Práctica 3. Autolocalización visual basada en balizas
## Objetivo
En el presente ejercicio, se ha desarrollado un algoritmo en Python3 de autolocalización visual 3D de una cámara en tiempo real, basado en balizas tipo ArUcO. El resultado final muestra la orientación y el movimiento de la cámara en cada momento a partir de la detección de la baliza. Para ello, se ha localizado la posición de la cámara en el espacio mediante la identificación de una baliza con la técnica Perspective-n-Point.

## Entorno de desarrollo
Para la realización de este ejercicio, se ha utilizado la cámara del dispositivo móvil Galaxy S20 FE con el objetivo de obtener una calidad superior respecto a la de la iamgen capturada por la la cámara web integrada en el ordenador. Para realizar la conexión del móvil al ordenador, se ha empleado la aplicación IPWebcam, la cual convierte el móvil Android en una cámara web accesible desde el navegador web del ordenador. Este proceso se ha realizado mediante el inicio de IPWebcam en el dispositivo móvil y el acceso a la URL facilitada para obtener la imagen capturada por la cámara web. En este caso, se ha usado el formato “shot.jpg” para acceder a dicha imagen.

## Solución
### 1. Calibración de la cámara
En primer lugar, se ha calibrado la cámara utilizada en el ejercicio para determinar sus parámetros extrínsecos e intrínsecos. Este proceso se ha realizado mediante el uso de una plantilla de un tablero de ajedrez ( 8x5 vértices y tamaño 45mm). La calibración se ha desarrollado sobre una secuencia compuesta por 10 imágenes del tablero, tomadas desde distintos ángulos. Las imágenes tiene un formato .jpg y cuentan con una resolución de 720 x 1600 píxeles.

![image](https://github.com/MARIAMCAA/Robotics/assets/149572556/763bbf81-60e7-4d1e-93e1-ede860874262)
