Tal como se comenta, el sistema utiliza un servidor **MQTT** basado en **NODE-RED** y almacena datos en una Base MySQL, la cual es utilizada por **Grafana** para desplegar los datos en los paneles.

## Flujo de Node-RED
![NodeRED Compostera IoT](imagenes-iot/nodered-compost.jpeg)

## Dashboard Node-RED
![Dashboard  Node Red](imagenes-iot/dashboard-compost.jpeg)

En este Dashboard ademas de visualizarse los datos de Humedad, Temperatura y PH se despliega una alerta en caso de que el nivel de PH sea inapropiado para la mezcla

## Grafana

![](imagenes-iot/grafana-compost.jpeg)