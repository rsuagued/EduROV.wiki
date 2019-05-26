# ¡Bienvenidos a la wiki de la librería EduROV!
Vamos a ver los ejemplos la configuración de los puentes H para los ejemplos de la librería.
Hay que tener en cuenta los tipos de puente que podemos usar, definiéndose los siguientes:

***

### PUENTE_EDUSHIELD_CANARIAS
Realmente es un montaje de un puente convencional con dos entradas y un enable para cada motor, en el cual se le invierte la entrada 2 con respecto a la entrada 1. En consecuencia, controlamos el motor con un pin de control para ambos terminales del motor y un enable.
<div align="center"><img src="https://onedrive.live.com/download.aspx?authkey=%21ABSD4CXBeAIu5-I&cid=013EF063343DB390&resid=13EF063343DB390%211048&parId=13EF063343DB390%211046&o=OneUp" width="400"></div>
La configuracón base del objeto para este puente será (NC = no conectado): 

* Motor izquierdo (7,NC,5) 
* Motor derecho (4,NC,6) 
* Motor central (12,NC,11)

***

### PUENTE_LM298N
Es unos de los puentes más usados y en la librería se denomina así, siempre que se queden los enables activados por hardware (los jumpers que está al lado de los pines de control). Por lo que, se utilizará con los pines de control directamente pin1 y pin2 para cada motor.
La configuracón base del objeto para este puente será (NC = no conectado): 

* Motor izquierdo (5,4,NC) 
* Motor derecho (6,7,NC) 
* Motor central (11,12,NC)

<div align="center"><img src="https://onedrive.live.com/download.aspx?authkey=%21ALDFxX8mRUkTx-w&cid=013EF063343DB390&resid=13EF063343DB390%211050&parId=13EF063343DB390%211046&o=OneUp" width="400"></div>

***

### PUENTE_LM298N_HEX
Es el mismo que el anterior pero con los enables conectados directamente al Arduino. Por lo que, se utilizará el pin Enable, que habilita el funcionamiento de los dos motores, el pin1 y el pin2 para cada motor.
La configuracón base del objeto para este puente será: 

* Motor izquierdo (3,4,5) 
* Motor derecho (8,7,6) 
* Motor central (13,12,11)

<div align="center"><img src="https://onedrive.live.com/download.aspx?authkey=%21AHgFUTXFK7r5XTQ&cid=013EF063343DB390&resid=13EF063343DB390%211049&parId=13EF063343DB390%211046&o=OneUp" width="400"></div>

***

Para cambiar los pines del objeto, se tendrá que usar el método _darPinesMotor(int motor,uint8_t pines[3])_

### [Ejemplo Chasis2MotoresYPuenteLM298N](https://github.com/rsuagued/EduROV/wiki/Robot-con-LM298N-y-dos-motores-DC)
