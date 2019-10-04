Welcome to the dinasore-ua wiki!

## Installation

### Requirements

* [[Python 3.6 or 3.7](https://www.python.org/downloads/)] - component needed to run the DINASORE project;
* [[4DIAC-IDE](https://www.eclipse.org/4diac/en_dow.php)] - component needed to draw the graphic configuration, based in function blocks.

### DINASORE Installation 
To install the DINASORE project using Python, you must use the following commands:

```bash
git clone https://github.com/SYSTEC-FoF-FEUP/dinasore-ua.git

cd dinasore-ua
# Install the requirements
pip install -r requirements.txt

# OPTIONAL: takes approx. 1 min
python tests/__init__.py

# Default values: <ip_address>=localhost, <port_diac>=61499, <port_opc>=4840 and <log_level>=ERROR
python core/main.py -a <ip_address> -p <port_diac> -u <port_opc> -l <log_level>
```

### 4DIAC-IDE Installation 

## Resources

| IP Address    | Applications                 | Ports             |
| ------------  | :--------------------------: | ----------------: |
| 192.168.0.115 | InfluxDB, Grafana            | 8086, 3000        |
| 192.168.0.116 | DINASORE+OPC-UA, MQTT Broker | 61499, 4840, 1883 |
| 192.168.0.117 | DINASORE+OPC-UA, MQTT Broker | 61499, 4840, 1883 |
| 192.168.0.118 | DINASORE+OPC-UA, MQTT Broker | 61499, 4840, 1883 |
| 192.168.0.119 | DINASORE+OPC-UA, MQTT Broker | 61499, 4840, 1883 |
| 192.168.0.120 | DINASORE+OPC-UA, MQTT Broker | 61499, 4840, 1883 |
| 192.168.0.121 | DINASORE+OPC-UA, MQTT Broker | 61499, 4840, 1883 |

## Hands-On
In this hands-on we gonna use the DINASORE and the 4DIAC-IDE to solve 2 different problems, one related with optimization algorithms and another related with device sensorization.

* [Optimization](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/wiki/Hands-On:-Optimization) - 
* [Sensorization](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/wiki/Hands-On:-Sensorization) - 
