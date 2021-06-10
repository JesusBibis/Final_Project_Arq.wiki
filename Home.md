 Instituto Tecnológico y de Estudios Superiores de Monterrey

 Arquitectura de computadoras

 Profesor: Dr. Emmanuel Torres Rios

 Proyecto Final 

 Raymundo Ortiz Salazar A01731327 Jesús Flores Bibiano A01327143 Juvenal Rafael Mercado Cano A01730700

## Introducción 

En este proyecto vamos a trabajar con diversos sensores y buscando formas de estar pendientes de la información recibida por medio de múltiples representación graficas que resulten al usuario mas fácil de entender, a su vez permitir que estos sensores tengan un buen funcionamiento y los datos presentados sea lo mas precisos posibles.

## Desarrollo

### Actividad a desarrollar

Usando los elementos analizados a lo largo del semestre, se debe diseñar un sistema de monitoreo para alguna aplicación específica (usando raspberry como la computadora del sistema), con las siguientes características:

* Lectura de 3 variables físicas diferentes: Los sensores deben de comunicarse por alguno de los protocolos analizados en la clase (I2C, UART). Las variables a medir puede ser humedad, temperatura, posición (GPS), etc.
* La lectura de cada sensor debe de aparecer en la matriz de LEDS o en la pantalla OLED, además de en la interfaz de su proyecto (se especifica más adelante).
* Se debe de incluir una interfaz gráfica para la selección del sensor. Cada elemento gráfico de selección del sensor debe de activarse al hacer click en el ícono. La interfaz gráfica habilita la opción de monitorear cada segundo la medición del valor del sensor y lo despliega en una lista o en una gráfica. La lista o gráfica contiene el valor del sensor y el día y la hora de la medición. Este monitoreo permanece activo hasta que el usuario seleccione un nuevo sensor.
* Todos los valores son publicados en una aplicación dentro de WIA (wia.io) y se actualizan cada 10 segundos en algún elemento gráfico que prefiera (gráfica, tabla, letrero, etc.).
* La documentación del proyecto se deberá hacer en github. Deberán agregar videos demostrativos y una buena descripción de los códigos empleados, así como un diagrama de conexiones, secuencia de configuración y guía de uso.

### Hardware

* Raspberry Pi 3
* Sensor DTH11
* Acelerómetro MPU6050
* Arduino Uno 
* Pantalla Oled
 
### Software

* Python
* PyQt5
* Unidots 

Los diagramas se anexaran en la sección de código

### Codigo

* [Python](https://github.com/JesusBibis/Final_Project_Arq/wiki/Anexo-Codigo-Python)
* [PyQt](https://github.com/JesusBibis/Final_Project_Arq/wiki/Anexo-Codigo-PyQt)

### Enlace a los videos

https://drive.google.com/drive/folders/1FXnE4ru_8Sk1QTbvB6Wq0fjgN7-4QUNT?usp=sharing

## Conclusión

Al finalizar este proyecto hemos encontrado muchas dificultades al entrar con diferentes usos de una mismo concepto, al tener que implementar nuevas librerías en la raspberry no hemos encontrado con errores al momento de detallar los lugares donde colocar los documentos necesarios para que funcionara en general, y aun cuando creíamos resolverlo seguía siendo un error, aun cuando todo se pudo resolver de manera satisfactoria al final, no podemos dar cuenta de lo muchos que nos falta por mejorar.
