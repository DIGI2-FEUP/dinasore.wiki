To create a function block you need to develop 2 different files:
* [XML file](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/wiki/Build-new-Function-Blocks/#xml-file) - used to define the function block interface;
* [Python file](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/wiki/Build-new-Function-Blocks/#python-file) - used to code the function block processing modules.

## XML File
The function block interface is composed by 1) events and 2) variables, both of them can be both inputs and outputs. 
The difference between an event and a variable is that the event triggers the execution of a certain functionality and variables are used to exchange data like any ordinary function in your C#, Python ou Java code.

Each function block has also a unique type that identifies it (**FB type**) (present in the 'FBType' tag, e.g. Moving Average or Sensor Simulator), and a specific **general categories** to organize a group of function blocks. As an example, according to the specific behavior of your function block, you might choose the category **DEVICE.SENSOR** (if you FB is acquiring and providing data) or a **SERVICE** that represents a Moving Average or Normalization function. Moreover, each function block should be seen as a "module" that can be instantiated as many times you want. So, if you have three Moving Average function blocks in your configuration, you have three instances of FB Type "MOVING_AVERAGE" and general category **SERVICE**.
You can specify both FB Type and general category inside the XML file. You must use also the FB type as name of the Python file (FB_TYPE_EXAMPLE.py) and the XML file (FB_TYPE_EXAMPLE.fbt)

The category of the function block is present in the 'FBType' tag in the 'OpcUa' attribute.
There are 4 different general categories of function blocks:
* **DEVICE.SENSOR** - represents a **sensor** (e.g. temperature, voltage);
* **SERVICE** - represents a **processing module** (e.g. moving average, normalization);
* **POINT.STARTPOINT** - represents a protocol that **receives data** (e.g mqtt, http);
* **POINT.ENDPOINT** - represents a protocol that **sends data** (e.g. mqtt, http).

### Loop Function Blocks
The **DEVICE.SENSOR** and the **POINT.STARTPOINT** automatically **execute in loop**, because they need to get data continuously both from sensors or protocols. 
For that are used 2 default input events (**INIT** and **READ**) and 2 default output events (**INIT_O** and **READ_O**), you only need to link connections in the READ_O event because the others are trigger automatically by the DINASORE engine.

```xml
<FBType Name="FB_TYPE_EXAMPLE" OpcUa="POINT.STARTPOINT">
    <InterfaceList>
        <EventInputs>
            <Event Name="INIT" Type="Event"/>
            <Event Name="READ" Type="Event"/>
        </EventInputs>
        <EventOutputs>
            <Event Name="INIT_O" Type="Event"/>
            <Event Name="READ_O" Type="Event">
                <With Var="VAR_EXAMPLE"/>
            </Event>
        </EventOutputs>
        <InputVars>
            <VarDeclaration Name="CONST_EXAMPLE" Type="STRING" OpcUa="Constant"/>
        </InputVars>
        <OutputVars>
            <VarDeclaration Name="VAR_EXAMPLE" Type="REAL" OpcUa="Variable"/>
        </OutputVars>
    </InterfaceList>
</FBType>
```

To virtualize some variables, it is needed in the *InputVars* and *OutputVars* declaration to specify the type of the **'OpcUa'** attribute (OpcUa=**"Variable"**, OpcUa=**"Constant"**).
It's also important to add in the events tag the variables that are related with them (e.g. READ_O event produces data related with the VAR_EXAMPLE (**'With Var'** tag)).

### Trigger Function Blocks with OPC-UA
Before we start this sub-section, you be aware by now that all function blocks have an automatic representation in OPC-UA. This OPC-UA representation is mainly focused on providing information and data to outside information systems, such as MES and ERPs. However, in order to perform a bi-directional communication, it should be also possible to send some information to the DINASORE. This can be achieved by creating a "Method" that can be called by outside apps and send data via the arguments of this "Method".

The **SERVICE** and the **POINT.ENDPOINT** general categories **execute only when triggered** by other function blocks. 
They use also 4 default events, but in this case the name of the READ/READ_O events are replaced by RUN/RUN_O.

```xml
<FBType Name="FB_TYPE_EXAMPLE" OpcUa="SERVICE">
    <InterfaceList>
        <EventInputs>
            <Event Name="INIT" Type="Event"/>
            <Event Name="RUN" Type="Event" OpcUa="Method">
                <With Var="VAR1_EXAMPLE"/>
            </Event>
        </EventInputs>
        <EventOutputs>
            <Event Name="INIT_O" Type="Event"/>
            <Event Name="RUN_O" Type="Event">
                <With Var="VAR2_EXAMPLE"/>
            </Event>
        </EventOutputs>
        <InputVars>
            <VarDeclaration Name="CONST_EXAMPLE" Type="INT" OpcUa="Constant.RUN"/>
            <VarDeclaration Name="VAR1_EXAMPLE" Type="REAL" OpcUa="Variable.RUN"/>
        </InputVars>
        <OutputVars>
            <VarDeclaration Name="VAR2_EXAMPLE" Type="REAL" OpcUa="Variable.RUN"/>
        </OutputVars>
    </InterfaceList>
</FBType>
```

In this case we have created an OPC-UA method (associated with the RUN event attribute) by adding **OpcUa="Method"** attribute in the event tag. The variables used by each method, both inputs and outputs, must be defined *InputVars* and *OutputVars* with the variables tag (e.g OpcUa="Constant.**RUN**").

For the **SERVICE** category you need to guarantee that the function block name (specified in the 4DIAC-IDE) is not the same as the function block type.

## Python File
The second step to make a function block is to encapsulate the code that you develop, inside a Python class.
1. First you must replace the class name (FB_NAME) by your new function block type.
2. Implement the state machine (inside schedule method) that checks what event was received and them execute the respective method.
3. Specify the returned attributes (output_events and output_variables) according to the order specified in the definition file.
4. Integrate the developed methods (if the method is shared between the function block instances use a static attribute in the class).

```python
class FB_TYPE_EXAMPLE:
    VAR2_EXAMPLE = 0

    def schedule(self, event_input_name, event_input_value, CONST_EXAMPLE, VAR1_EXAMPLE):
        # Checks what events receive
        if event_input_name == 'INIT':
            # Example of code
            self.VAR2_EXAMPLE = CONST_EXAMPLE
            # Returns all the events values and all the variable values
            # The order most be the same like the xml events/variables order
            return [event_input_value, None, self.VAR2_EXAMPLE]
            
        elif event_input_name == 'RUN':
            # Example of code
            self.VAR2_EXAMPLE += VAR1_EXAMPLE
            # Returns all the events values and all the variable values
            # The order most be the same like the xml events/variables order
            return [None, event_input_value, self.VAR2_EXAMPLE]
```

## Examples

| Function Block | Resources | Description |
| :------------: | :-------: | :---------- |
| Sensor Simulator | [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/SENSOR_SIMULATOR.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/SENSOR_SIMULATOR.py)] | simulates the sensor values according one offset |
| Moving Average | [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MOVING_AVERAGE.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MOVING_AVERAGE.py)] | calculates the average of the last N values |
| MQTT Publisher (1v) | [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_PUBLISHER.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_PUBLISHER.py)] | publishes a message with 1 value in the MQTT Broker |
| MQTT Subscriber (1v) | [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_SUBSCRIBER.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_SUBSCRIBER.py)] | subscribes a message with 1 value from the MQTT Broker |
| MQTT Publisher (2v) | [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_PUBLISHER_2.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_PUBLISHER_2.py)] | publishes a message with 2 values in the MQTT Broker |
| MQTT Subscriber (2v) | [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_SUBSCRIBER_2.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/MQTT_SUBSCRIBER_2.py)] | subscribes a message with 2 values from the MQTT Broker |
| Influx DB Writer | [[XML](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/INFLUX_DB_2.fbt)] [[Python](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/tree/master/resources/function_blocks/INFLUX_DB_2.py)] | writes 2 values in a time series database |

