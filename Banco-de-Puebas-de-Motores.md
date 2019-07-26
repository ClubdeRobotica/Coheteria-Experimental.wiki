##  Hardware: 
![Esquema de conexión](https://images-na.ssl-images-amazon.com/images/I/41QodooZd1L.jpg)
![Placa utilizada](https://www.electronicaestudio.com/wp-content/uploads/2018/09/SHT-ARDESP.jpg)
##  Firmware
El firmware actualizado el cual se comunica con el software se puede encontrar en [aquí](https://github.com/ClubdeRobotica/Coheteria-Experimental/tree/master/Motor/Banco%20de%20pruebas/Firmware). 
##  Software
Para utilizar el software es necesario que descargue todos los archivos que se encuentra [acá](https://github.com/ClubdeRobotica/Coheteria-Experimental/tree/master/Motor/Banco%20de%20pruebas/Software) y siga las instrucciones de de instalación de las bibliotecas dependiendo de su sistema operativo.

Al finalizar todos los pasos correctamente explicados en el **README.md** debe ejecutar el archivo **banco_motores.py**. Esto depende del sistema operativo pero en linux se puede hacer desde la terminal posicionándose en el directorio donde tiene el archivo y ejecutando:
``` markdown
python banco_motores.py
```
Una vez realizado esto, se debe abrir una ventana como se ve a continuación:
![](https://github.com/ClubdeRobotica/Coheteria-Experimental/blob/master/Fotos/soft_banco/1.png)
Para que se comunique con el banco de prueba de motores, es necesario configurar en el programa la ip del banco. Esto se realiza yendo a opciones y haciendo click en configuraciones. Ahi se le va a abrir una ventana como se puede ver en la siguiente imagen:
![](https://github.com/ClubdeRobotica/Coheteria-Experimental/blob/master/Fotos/soft_banco/2.png)
Una vez que se haya cargado tanto el ip como el puerto, es necesario darle a configurar y listo. Al presionar el botón iniciar, el software va a empezar a graficar los datos que le manda el banco de pruebas.