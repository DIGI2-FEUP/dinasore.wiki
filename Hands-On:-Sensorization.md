![sensor_arch](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/blob/master/resources/images/sensor_arch.png)

The sensorization example represents a typical industrial use case where is needed to monitor a certain process. 
To abstract this process, we will simulate and integrate a sensor with a database, at the end we will see the sensor data in a common dashboard. For that, each Raspberry Pi simulates a sensor witch produces values with a certain range and offset, these values are processed by a method (e.g. moving average) and them, both original value and his moving average are published in a MQTT Broker. Another machine is responsible for the interface between the MQTT Broker and the Time Series Database (InfluxDB), where is stored all the data from the process. For this interface is needed to subscribe the values from the MQTT Broker and them write these values in the InfluxDB, using a remote client.
Based in that, the process that we want to develop is the following:

**Sensor Simulator** -> **Moving Average** -> **MQTT Publisher** -> **MQTT Subscriber** -> **Influx DB**

For that we build a mini Cyber Physical System (CPS), where the Sensor Simulator, the Moving Average and the MQTT Publisher function blocks are running in a **Raspberry Pi** and the MQTT Subscriber and the Influx DB Writer are running in your **PC**.

![network](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/blob/master/resources/images/network_handson.png)

To develop this mini CPS are used some extra resources: 1) **MQTT Broker**, that runs in **your** Raspberry Pi and 2) **InfluxDB** and **Grafana Server** (graphics visualization, alarms), that are running in **another** Raspberry Pi (IP:192.168.0.115). 
Each one of you can use a Raspberry Pi from the lab network, the range of IP addresses goes from the 192.168.0.116 to the 192.168.0.123.

To build this solution we need to use 5 different function blocks, each function is composed by 2 files (XML and Python), where in the **XML file** is defined the interface (input/output events, input/output variables) and in the **Python file** are coded the function block functionalities. 

| Function Block | Resources | Description |
| :------------: | :-------: | :---------- |
| Sensor Simulator | [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/SENSOR_SIMULATOR.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/SENSOR_SIMULATOR.py)] | simulates the sensor values according one offset |
| Moving Average | [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MOVING_AVERAGE.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MOVING_AVERAGE.py)] | calculates the average of the last N values |
| MQTT Publisher | [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_PUBLISHER_2.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_PUBLISHER_2.py)] | publishes a message with 2 values in the MQTT Broker |
| MQTT Subscriber | [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_SUBSCRIBER_2.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_SUBSCRIBER_2.py)] | subscribes a message with 2 values from the MQTT Broker |
| Influx DB Writer | [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/INFLUX_DB_2.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/INFLUX_DB_2.py)] | writes 2 values in a time series database |

## Tutorial

0. **Connect** to the **SYSTEC-FoF_Collab** wifi network using the password **systec_collaborative** and check what is your IP address;

1. **Run** the **DINASORE** project in your computer using [these commands](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/wiki/Install);

2. **Copy** the **.fbt** files from the function blocks [DINASORE folder](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks) to a new 4DIAC-IDE function blocks folder (**.../4diac-ide/typelibrary/(new_folder)**);

3. **Run** the **4DIAC-IDE** executable (**.../4diac-ide/4diac-ide**);

4. **Create** a new system using **File->New->New System**, call the new system e.g. SensHandsOn and click Finish;

5. **Open** the **System Configuration** tab and drag and drop **2 FORTE_PC** devices and **1 Ethernet** segment, from the Palette;

![drag_drop](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/blob/master/resources/images/system_configuration.png)

6. **Change** the **IP addresses** and **component names** according with the machines that you have in the network;

7. **Double click** on the 'SensHandsOnApp' (FB Configuration) view using the left bar;

8. **Drag&Drop** the function blocks from new folder in the right Palette;

![config](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/blob/master/resources/images/configuration_sensor.png)

9. **Connect** each event and variable, and specify the hard coded value for some variables (e.g. IP address, port, DB name);

10. Each one must specify 1) a **different offset** (e.g. multiples of 10) for the sensor simulator function block and 2) a **different measurement name** (different index) (InfluxDB FB), for better visualization of all the sensors in the Grafana dashboard;

11. **Map** each function block to a network component (e.g. right click on function block them select Map to...->FORTE_PC->RASP_COMP);

![conf_complete](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/blob/master/resources/images/configuration_complete.png)

12. Change to the **Deploy View** (right corner icon or *Window->Perspective->Open Perspective->Deployment*);

13. Select your configuration and click 'Deploy' to upload the configuration to the Smart Components;

![deploy](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/blob/master/resources/images/deploy.png)

14. To **monitor** the system, change to the previous view, them right click on the project folder and select **Monitor System**. Now you can select witch variables you want to monitor, for that right click inside the variable and select **Watch**;

![watch](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/blob/master/resources/images/watch.png)

15. To **stop** the monitoring process, right click in the project folder and select **Remove Watches** and unselect **Monitor System**;

16. If you want to **reset** each component, right click in his name in the left bar and select **Delete all Resources**;

17. Alternatively, you are able to visualize the data from the sensors using the Grafana Dashboard. Open your browser and type the URL: **192.168.0.115:3000** (user:admin, password:admin);

![grafana](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/blob/master/resources/images/grafana.png)

18. In the Grafana page you are able to **plot** data columns from the InfluxDB, add alarms to the dashboard and use many other plugins;

19. The URL **192.168.0.115:8083** allow you to manage the **administration options** of the **InfluxDB**, like search queries or add/delete databases;

![influxdb](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/blob/master/resources/images/influxdb.png)

20. Finally, to check the data structure or monitor the process using **OPC-UA**, you can use the Prosys client, connecting to the component IP address at port 4840.

![opc-ua-prosys](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/blob/master/resources/images/opc-ua-prosys.png)
