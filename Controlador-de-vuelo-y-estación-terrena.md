# Controlador de Vuelo
Se van a plantear dos etapas principales en el desarrollo del controlador de vuelo. En una primera etapa se desarrolla una interfaz de telemetria para recabar toda la informacion posible durante el vuelo, y de este modo estudiar los resultados de los diferentes modelos de cohetes y motores. En la segunda etapa se agregar una etapa de control, que permita estabilizar el cohete en tiempo real.


Para la primer version del controlador de vuelo es una placa basada en el ESP8266, al que se le agregan dos placas de expansion con los sensores necesarios para la telemetria. El firmware del controlador estara desarrollado sobre freeRTOS.


El diagrama de bloques del sistema completo es el que se puede ver en la imagen de abajo, donde se indican dentro del bloque ESP8266, lod pines de la placa a la que estan conectados cada sensor (aunque no se indica, cada sensor lleva tambien una conexion a la pila para alimentacion).



![bloques](https://raw.githubusercontent.com/ClubdeRobotica/Coheteria-Experimental/master/Fotos/controlador_vuelo/Hard1.png)

***

##  Hardware
Primer prototipo, solo barometro:


![prototipo1](https://github.com/ClubdeRobotica/Coheteria-Experimental/blob/master/Fotos/controlador_vuelo/MVIMG_20191102_162559.jpg)

##  Firmware

# Estación terrena 

##  Hardware

##  Software
