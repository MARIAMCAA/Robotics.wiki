# Práctica 1. Follow Line
## Objetivo
En el presente ejercicio se pretende desarrollar un programa que habilite un coche de Formula 1 capaz de seguir de una línea roja trazada en un circuito de carreras. El propósito final es encontrar un algoritmo robusto que permita completar el circuito de forma correcta y en el menor tiempo posible.
## Entorno de desarrollo
Este ejercicio se ha resuelto con la web de Unibotics mediante un programa implementado en el lenguaje de programación Python. Unibotics utiliza el Robot Operation System (ROS), un middleware robótico de código abierto desarrollado por la Open Source Robotics Foundation (OSRF). Este sistema representa el estándar de desarrollo de aplicaciones robóticas distribuidas en nodos que se comunican entre ellos mediante topics y servicios. Para la interacción con el hardware, se emplea el simulador 3D Ignition Gazebo, desarrollado por la OSRF.

![image](https://github.com/MARIAMCAA/Robotics/assets/149572556/31081917-2aee-44fc-b903-3102802b7b81)

## Solución
### 1. Detección de la línea a seguir
Para reconocer la línea se ha utilizado un filtro de color rojo, formado por un rango mínimo y máximo para cada canal del espacio de color HSV. Se emplea el formato HSV dado que es más robusto frente a cambios de brillo.

### 2. Control de la velocidad angular y lineal
En la codificación del controlador, se ha llevado a cabo un análisis del punto de interés de la línea roja detectada, el cual informa de la orientación del vehículo. Inicialmente, se valoró la opción de utilizar centroide de la línea roja, calculando la media aritmética de todos los píxeles que componen dicha línea.
Sin embargo, se observó que esta información no resultaba ser lo suficiente previsora para tomar decisiones precisas sobre el control del coche, por lo que se propone la idea de fijar un punto específico, el cual pretende simular el horizonte del coche. 

![image](https://github.com/MARIAMCAA/Robotics/assets/149572556/7ab0a924-7ebe-41a4-9a43-b236ad6737c6)

Después, se ha evaluado la relación entre este punto y el centro de la imagen con el objetivo de desarrollar un controlador proporcional-derivativo (PD) para definir la velocidad radial del coche.
Por último, la velocidad lineal se ha regulado mediante un controlador proporcional, el cual tiene en cuenta la naturaleza de la trayectoria del vehículo; recta o curva. 
Se debe de reconocer que la velocidad lineal es prácticamente constante debido al rendimiento del ordenador utilizado para el desarrollo de esta práctica. Además, se ha utilizado el sistema operativo Windows en lugar de Linux. A medida que se aumentaba la velocidad lineal, se observó que el equipo no avanzaba y perdía la estabilidad aunque se ajustaran detenidamente las constantes de los controladores empleados.
"https://youtu.be/01QMT48PjY8"

Finalmente, se logra completar exitosamente el circuito en aproximadamente 3 minutos, en el siguiente enlace se muestra una captura del mismo desde otro ordenador. Cabe destacar que el video se ha acelerado con el objetivo de simular la respuesta del simulador utilizado.
En relación a los valores del simulador, se obtiene un rendimiento de los frames por segundo muy bajo junto al valor del tiempo real, el cual tiene la mitad de su valor máximo. Estas limitaciones se deben al uso de un hardware insuficiente.


