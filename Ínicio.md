# Bienvenidos al Compostera-IOT wiki!
## Proyecto
El proyecto elegido para el TP Final es la realización de una Compostera IOT. El agregado de esta tecnología permite mantener las condiciones óptimas para la mezcla durante todo el periodo de realización del compost de manera automatizada, pudiendo el usuario final tomar determinadas decisiones de acuerdo a los valores registrados por los sensores.

## Sensores y actuadores del sistema
El sistema posee un sensor de temperatura y humedad de la mezcla y un sensor de medición de PH.
Además, posee de un motor para generar una buena homogeneidad y una bomba de agua que servirá para humedecer la mezcla en caso de que la humedad este por debajo de los valores óptimos, para el caso de exceso de humedad, el sistema posee de un aireador que se encargara de bajar el nivel de humedad de la mezcla. 

## Diagrama de conexiones


## Funcionamiento del sistema
El sistema se encarga de realizar el sensado de Temperatura, Humedad y PH de la mezcla compostada.
Cuando el sistema detecta que la humedad es inferior al porcentaje sugerido activa la bomba para humedecer la mezcla y el motor para hacerlo de forma pareja. Contrario cuando el índice de humedad es demasiado alto, activa el aererador para ventilar la mezcla y enciende el motor para bajar los niveles de humedad.

## Datos almacenados
Se almacenarán los datos promediados en el tiempo de humedad, PH y temperatura para poder tener registros de los mismos en el tiempo.
Los datos se almacenan en una tabla "mediciones" en el que el tipo de datos almacenado se identifica por el campo "medición" y el valor leído se almacena en "valor"

![](https://github.com/agus0914/Compostera-IOT/blob/0f2789a9ad94cdd30b8548d94acac6159d79fd71/imagenes-iot/sql-iot.jpeg)

## Ampliación del proyecto
* El proyecto tiene la posibilidad de ampliación de varias partes:
* El motor mezclador pueda tener dos velocidades, una velocidad baja como mezclador y una velocidad alta como triturador de los componentes a compostar.
* Sumar fiabilidad a los valores obtenidos al agregar una medición delta de los mismos.
* Poder sumarle un sensor de ultrasonido para poder tomar el nivel de la composta para, mediante un mensaje de advertencia al usuario, poder confirmarle cuando complete el ciclo.
* Sumarle a través de una interfaz gráfica la posibilidad de poder enviar mensajes de alertas de temperaturas máximas y mínimas extremas para que el usuario busque otra ubicación de la compostera de acuerdo a cada una, niveles altos de PH para evitar cortar proceso de degradación recomendando evitar ingresar restos de comidas alcalinos (restos de cítricos), niveles bajos de humedad indicando algún problema en el sistema de agua.

