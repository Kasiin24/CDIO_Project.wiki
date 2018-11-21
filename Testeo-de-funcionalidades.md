**Testeo del sensor de humedad sen0193 de DFRobot.**

Para la realización del testeo del sensor de humedad se ha utilizado un recipiente con agua.
Comprobamos que cuando el sensor está seco devuelve un valor de 0% y cuando el sensor se introduce en un vaso con agua, el valor va ascendiendo hasta el 100%.


**Testeo de sensor de salinidad.**

Para la realización del testeo del sensor de salinidad se ha utilizado un recipiente con agua y otro con agua salada. 
Introducimos el sensor en el recipiente que no tiene sal. El valor debe estar al mínimo (0%), aunque el agua sea un conductor, para ello hemos calibrado el sensor anteriormente.
Introducimos el sensor en el recipiente con sal. Al tener este recipiente mayor conductividad debido a la sal, el valor debe ser mayor dependiendo de la cantidad de sal en el recipiente.


**Testeo del sensor de temperatura.**

Para la realización del testeo del sensor de salinidad se ha utilizado un recipiente con agua templada(20), otro con agua fría(0) y otro con agua caliente(40). 
Introducimos el sensor en el recipiente con agua a temperatura ambiente. El valor debe estar al 50%, indicando una temperatura normal.
Sumergimos el sensor en agua fría(3) y obtenemos una medida de 9000 equivalente a 3 
Sumergimos el sensor en agua caliente(40) y obtenemos una medida de 17050 equivalente a 40 

**Testeo del sensor de temperatura.**

En las pruebas realizadas estábamos recibiendo unos valores mas bajos de los deseados, sabíamos cual era el valor que queríamos obtener gracias al medidor de presión del teléfono móvil, que nos marcaba 998 milibares mientras que nuestro sensor BMP180 nos estaba dando 958 milibares. De ahi deducimos que podría ser un fallo del sensor, ya que habíamos revisado el código y estaba correcto. En efecto, el sensor estaba dando unos valores mas bajos, cambiamos el dispositivo BMP180 por uno nuevo, y ya recibíamos 998 milibares desde nuestro sensor.
Como observación podríamos comentar que los valores recibidos principalmente, aunque erróneos, eran estables, por lo que se podría recalibrar el sensor añadiendo una suma de 40 milibares en sus medidas.