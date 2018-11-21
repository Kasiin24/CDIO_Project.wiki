**Calibración del sensor de humedad sen0193 de DFRobot.**

Para conectar el sensor al Sparkfun necesitamos un convertidor analógico digital (ADC1115) el esquema de conexión está incluido en el apartado “documentación” del trello.
Para poder utilizar los valores que recibimos del sensor debemos remapear la entrada de datos, haciendo que el valor en el aire (20200) corresponda al 0% y el valor sumergido (13000) al 100%. Nos damos cuenta de que los valores mínimo y máximo pueden variar en la práctica y hemos tenido que ajustar los límites.


**Calibración del sensor de salinidad**

El sensor de salinidad consiste en dos conductores sumergidos. Donde la corriente que circula de uno a otro se encontrara con menor resistencia cuanto mayor sea la cantidad de sal en el recipiente donde se almacena el agua.
Debemos remapear los valores que mide el sensor. Estableciendo como valor mínimo (0%) la media de una serie de valores medidos en un tiempo dado habiendo introducido el sensor en un recipiente con agua.
Establecemos también el valor máximo (100%), que será la media de los valores hallados en un intervalo de tiempo, con el sensor dentro del recipiente con una cantidad de sal en el agua. La cantidad máxima de sal en el agua debe ser la que el product owner determine. 

**Calibración del sensor de temperatura**

El sensor de temperatura consiste en una resistencia NTC en serie con una resistencia R2(2.2KΩ). Donde la tensión de R2 aumenta cuanto mayor sea la temperatura.
Para poder utilizar los valores que recibimos del sensor debemos asignar la entrada de datos, haciendo que el valor mínimo (9000) corresponda a 0º y el valor máximo (17050) a 40º. 

**Calibración del sensor de presión**

Este sensor en concreto ya viene prefabricado por lo que no tenemos que analizar los voltajes de entrada, solamente debemos estudiar la librería que nos ofrece el fabricante, y utilizarla.
Para averiguar la presión, se necesita saber la temperatura ambiente, y nuestro sensor BMP180 ya mide internamente la temperatura para hacer los cálculos necesarios. Nosotros hemos sustituido esa variable interna y la hemos cambiado por el valor que nos da nuestro sensor de temperatura.
Podríamos concluir que la calibración de este sensor ha sido la sustitución de la variable que almacenaba la temperatura, ajustar la altitud para que se pueda averiguar la presión relativa respecto al nivel del mar y el uso adecuado de los métodos necesarios