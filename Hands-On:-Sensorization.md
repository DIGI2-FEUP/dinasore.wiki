This example is based in the sensorization of a process. For that we gonna simulate a sensor witch produces values with a certain range and offset, this values values are processed by a method (e.g. moving average) and them both value and his moving average value are published in a MQTT Broker. In another machine are running 2 modules one subscribes the messages from the Broker and the other writes these messages in a time series database. For that we gonna use 5 function blocks:
- Sensor Simulator [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/SENSOR_SIMULATOR.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/SENSOR_SIMULATOR.py)] - function block that simulates the sensor values according one offset;
- Moving Average [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MOVING_AVERAGE.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MOVING_AVERAGE.py)] - function block that calculates the average of the last N values;
- MQTT Publisher [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_PUBLISHER_2.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_PUBLISHER_2.py)] - function block that publishes a message with 2 values in the MQTT Broker;
- MQTT Subscriber [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_SUBSCRIBER_2.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_SUBSCRIBER_2.py)] - function block that subscribes a message with 2 values from the MQTT Broker;
- Influx DB Writer [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/INFLUX_DB_2.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/INFLUX_DB_2.py)] - function block that writes 2 values in a time series database.

The process that we want to develop is the following:

**Sensor Simulator** -> **Moving Average** -> **MQTT Publisher** -> **MQTT Subscriber** -> **Influx DB**

For that we gonna build a mini CPS, where the Sensor Simulator, the Moving Average and the MQTT Publisher function blocks are running in a **Raspberry Pi** and the MQTT Subscriber and the Influx DB Writer are running in your **PC**.

To develop this mini CPS are needed some extra resources: 1) MQTT Broker, that runs in your Raspberry Pi; 2) InfluxDB and Grafana Server (graphics visualization, alarms), that are running in an extra Raspberry Pi (192.168.0.115). The IP address and ports used by these applications are:

| Applications    | IP Address    | Port   |
| --------------- |:-------------:| ------:|
| MQTT Broker     | (rasp_ip)     |   1883 |
| InfluxDB        | 192.168.0.115 |   8086 |
| Grafana Server  | 192.168.0.115 |   3000 |



