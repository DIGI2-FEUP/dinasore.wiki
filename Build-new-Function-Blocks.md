In this section we gonna show how you develop a new function block and after that how you develop a new configuration and upload it to the network using the 4DIAC-IDE.
To create a function block you need to develop 2 different files a **Python file** (used to code the function block processing modules) and a **XML file** (used to define the function block interface). 

### Function Block Nomenclature
To develop a new function block first we need to define the interface attributes that the function block uses. 
That interface is composed by events and variables, both of them can be inputs or outputs. 
The difference between an event and a variable is that the event triggers the execution of a certain functionality.

Each function blocks has also a unique type that identifies it (FB type) (present in the 'FBType' tag), to organize a group of function blocks, it was created general categories.
You specify both of them inside the XML file. You must use also the FB type as name of the Python file (FB_TYPE_EXAMPLE.py) and the XML file (FB_TYPE_EXAMPLE.fbt)

The category of the function block is present in the 'FBType' tag in the 'OpcUa' attribute.
There are 4 different general categories of function blocks:
* **DEVICE.SENSOR** - general category used to represent a sensor (e.g. temperature, voltage);
* **SERVICE** - general category used to represent a processing module (e.g. moving average, normalization);
* **POINT.STARTPOINT** - general category used to represent a protocol that receives data (e.g mqtt, http);
* **POINT.ENDPOINT** - general category used to represent a protocol that sends data (e.g. mqtt, http).

#### Loop Function Blocks
The **DEVICE.SENSOR** and the **POINT.STARTPOINT** automatically execute in loop, because they need to get data continuously both from sensors or protocols. 
For that are used 2 default input events ('INIT' and 'READ') and 2 default output events ('INIT_O' and 'READ_O'), you only need to link connections in the 'READ_O' event because the others are trigger automatically by the DINASORE engine.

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

To virtualize some variables, it is needed in the var declaration to specify the type of the 'OpcUa' attribute (OpcUa="Variable", OpcUa="Constant").
It's also important to add in the events tag the variables that are related with them (e.g. READ_O event produces data related with the VAR_EXAMPLE ('With Var' tag)).

#### Trigger Function Blocks
The **SERVICE** and the **POINT.ENDPOINT** general categories execute only when trigger by other function blocks. 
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

In this case we have represented an OPC-UA method (check 'RUN' event attribute) for that it is need to use a OpcUa="Method" in the event tag. 
The variables used by each method must be reference the method, in the variables tag (e.g OpcUa="Constant.RUN").

For the **SERVICE** category you need to guarantee that the function block name (specified in the 4DIAC-IDE) is not the same as the function block type. 

#### Python Code
The second step to make a function block is encapsulate the code that you develop, inside a Python class.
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

You can find some good examples of function blocks examples in these links: 
- MQTT Publisher [[XML](resources/function_blocks/MQTT_PUBLISHER.fbt)] [[Python](resources/function_blocks/MQTT_PUBLISHER.py)];
- MQTT Subscriber [[XML](resources/function_blocks/MQTT_SUBSCRIBER.fbt)] [[Python](resources/function_blocks/MQTT_SUBSCRIBER.py)];
- MQTT Publisher (2 Values) [[XML](resources/function_blocks/MQTT_PUBLISHER_2.fbt)] [[Python](resources/function_blocks/MQTT_PUBLISHER_2.py)];
- MQTT Subscriber (2 Values) [[XML](resources/function_blocks/MQTT_SUBSCRIBER_2.fbt)] [[Python](resources/function_blocks/MQTT_SUBSCRIBER_2.py)];
- Influx DB Writer (2 Values) [[XML](resources/function_blocks/INFLUX_DB_2.fbt)] [[Python](resources/function_blocks/INFLUX_DB_2.py)];
- Sensor Simulator [[XML](resources/function_blocks/SENSOR_SIMULATOR.fbt)] [[Python](resources/function_blocks/SENSOR_SIMULATOR.py)];
- Moving Average [[XML](resources/function_blocks/MOVING_AVERAGE.fbt)] [[Python](resources/function_blocks/MOVING_AVERAGE.py)].
