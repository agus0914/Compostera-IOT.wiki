# Bienvenidos al proyecto final **Compostera-IOT wiki!**
## Proyecto
El proyecto elegido para el TP Final es la realización de una Compostera IOT. El agregado de esta tecnología permite mantener las condiciones óptimas para la descomposición y degradación de los residuos orgánicos durante el proceso del compostaje de manera automatizada. De esta manera le permite a el usuario tomar determinadas decisiones de acuerdo a los valores registrados por los sensores.

## Sensores y actuadores del sistema
El sistema posee un sensor de temperatura, humedad y uno de medición de PH en el compost.
También posee, un motor para generar una buena homogeneidad en la mezcla y una bomba de agua que servirá para humedecer en caso de que esta se encuentre por debajo de los valores óptimos. En el caso de exceso de humedad, el sistema posee de un aireador que se encargara de bajar su nivel. 

## Diagrama de conexiones


## Funcionamiento del sistema
El sistema se encarga de realizar el censado de Temperatura, Humedad y PH de la mezcla compostada.
Cuando se detecta que la humedad es inferior al porcentaje sugerido, se activa la bomba de agua junto con el motor para humedecer la mezcla de forma pareja. De lo contrario, cuando el índice de humedad es demasiado alto, se activa el aireador para ventilar la mezcla y se enciende el motor para bajar los niveles de humedad.

## Datos almacenados
Se almacenarán los datos promedios en el tiempo tanto de humedad, PH y como de temperatura para poder tener registros de los mismos y su evolución.
Los datos se almacenan en una tabla "mediciones" en el que el tipo de datos almacenado se identifica por el campo "medición" y el valor leído se almacena en campo "valor".

![](https://github.com/agus0914/Compostera-IOT/blob/0f2789a9ad94cdd30b8548d94acac6159d79fd71/imagenes-iot/sql-iot.jpeg)

## Ampliación del proyecto
* El proyecto tiene la posibilidad de ampliación de varias partes:
* El motor mezclador pueda tener dos velocidades, una velocidad baja como mezclador y una velocidad alta como triturador de los componentes a compostar.
* Sumar fiabilidad a los valores obtenidos al agregar una medición delta de los mismos.
* Agregar un sensor de ultrasonido. Este medirá el nivel de abono orgánico y mediante un mensaje de advertencia sugerirá al usuario el retiro del  compost ya listo para ser utilizado.
* Sumar a través de una interfaz gráfica la posibilidad de poder enviar mensajes de alertas de temperaturas máximas y mínimas extremas, para que el usuario pueda cambiar de ubicación la compostera. También se advertirá los niveles altos de PH para prevenir el proceso de degradación, recomendando evitar 
 el ingreso de restos orgánicos alcalinos (cítricos). Otra alarma advertirá acerca de los niveles bajos de humedad indicando así un problema en el sistema de agua.