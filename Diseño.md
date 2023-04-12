## Diseño codesys
Para poder hacer la simulación en codesys, se decidió mostrar la parte del conteo de las mandarinas y como entran a las cajas. Un botón de stop para parar el sistema en caso de emergencia y un botón de play para iniciarlo. El conteo llega hasta 4 mandarinas que es la representación de las 50 mandarinas por caja y al caer la última mandarina la caja se mueve dando paso a la siguiente.
![image](https://user-images.githubusercontent.com/82399387/231360805-1a29b8eb-e8d9-4d69-a140-af2bc6f7053c.png)
<p align="center"> Figura 1 - Diseño HMI codesys </p>

## Componentes
Por el diseño de codesys se puede tener un ligero acercamiento sobre los sensores y actuadores que se van a usar como por ejemplo 2 sensores infrarrojos, uno de color y 2 motores. Estos componentes cambiaron a la hora de realizar la maqueta puesto que los motores que se tenían no tenían la fuerza suficiente para mover las bandas transportadoras. Estos cambios se verán reflejados en la página de procedimiento.
## Diseño parte física
De acuerdo a los componentes que se van a usar, se ideó una forma para que la maqueta funcione. Se planteó producirla con una orientación vertical para generar movimiento a través de la gravedad proporcionada por una inclinación al inicio del proceso en vez de hacer uso de más actuadores que pueden afectar el presupuesto en la parte de la separación por tamaños, dejando 2 palos de balso con una separación específica donde las mandarinas pequeñas caerán primero y las grandes después. El diseño es el siguiente:

![image](https://user-images.githubusercontent.com/82399387/231333858-93d2399f-f202-4f55-8c72-cd6903755d04.png)
<p align="center"> Figura 2 - Diseño maqueta </p>

Como se ve, se ideó con los 3 sensores mencionados anteriormente y 2 bandas transportadoras, incluso se ideó la escala de la maqueta con la propuesta de que las 50 mandarinas por caja serán representadas por 3 esferas de icopor y las 100 cajas son representadas por 3 cajas de exportación. Las mandarinas para el consumo local caen en dos cajas diferentes con suficiente espacio para que no se caigan de la maqueta.

## Diagrama de actividades
Gracias al diseño de la parte física, el proceso que manejará la maqueta está representado por el siguiente diagrama de actividades:
![Blank diagram (2)](https://user-images.githubusercontent.com/82399387/231326035-3fb79fba-68c0-4ac8-9911-4223d7c69381.png)
<p align="center"> Figura 3 - Diagrama de actividades del proceso </p>

## Diagrama circuito
El siguiente diagrama es el circuito implementado donde se pueden observar los distintos componentes mencionados anteriormente y como será implementado en físico.
![Circuitp](https://user-images.githubusercontent.com/82399387/231358194-d6827e86-1cb2-4f04-b6cf-69ec79923f38.png)
<p align="center"> Figura 4 - Diagrama del circuito implementado </p>

