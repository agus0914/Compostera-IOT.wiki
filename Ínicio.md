# Bienvenidos al Compostera-IOT wiki!
## Proyecto
El proyecto elegido para el TP Final es la realización de una Compostera IOT. El agregado de esta tecnología permite mantener las condiciones optimas para la mezcla durante todo el periodo de realización del compost de manera automatizada, pudiendo el usuario final tomar determinadas decisiones de acuerdo a los valores registrados por los sensores.

## Sensores y actuadores del sistema
El sistema posee un sensor de temperatura y humedad de la mezcla y un sensor de medición de PH.
Además posee de un motor de velocidad variable por PWM que actúa como mezclador o triturador (Dependiendo de la velocidad de funcionamiento) y una bomba de agua que servirá para humedecer la mezcla en caso de que la humedad este por debajo de los valores óptimos, para el caso de exceso de humedad, el sistema posee de un aireador que se encargara de bajar el nivel de humedad de la mezcla. 

## Diagrama de conexiones


## Funcionamiento del sistema
El sistema se encarga de realizar el sensado de Temperatura, Humedad y PH de la mezcla compostada.
Cuando el sistema detecta que la humedad es inferior al porcentaje sugerido activa la bomba para humedecer la mezcla y el motor a baja velocidad. Contrario cuando el indice de humedad es demasiado alto y aerea la mezcla y enciende el motor para liberar humedad.
## Datos almacenados