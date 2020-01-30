![logo](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/blob/master/resources/images/logo.png)

**D**ynamic **IN**telligent **A**rchitecture for **S**oftware and M**O**dular **RE**configuration - **DINASORE** - is a distributed platform that runs at the fog computing level, enabling the pre-processing of data using algorithms, that are encapsulated inside modules (function blocks).

The principal advantage of this platform is the redistribution of the running modules across a **Cyber Physical System** (CPS). So the user can develop their own code, in Python, and them upload it to the different DINASORE nodes in the CPS. To draw the system it's used the **4DIAC-IDE** witch is according the **IEC61499** standards. This version is targeted to the **Industry4.0** applications, for that it also use the **UPC-UA** protocol to allow the communication with the other industrial components.

In this wiki you can find some documentation about the DINASORE installation and some tutorials showing how to use it. The first tutorial is based in the **sensorization** of a industrial process, simulating sensors and integrating them with a database, the second tutorial uses optimization algorithms to find the best solutions for the **energy efficiency** problem. 

## Content

* [Install](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/wiki/1.-Install)
* [Function Blocks and 4DIAC-IDE](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/wiki/2.-Function-Blocks-and-4DIAC)
* Tutorials
  * [Sensorization - "Hello World!"](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/wiki/3.1.-Hands-On:-Sensorization-%22Hello-World!%22)
  * [Sensorization - CPS](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/wiki/3.2.-Hands-On:-Sensorization)
  * [Optimization](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/wiki/3.3.-Hands-On:-Optimization)
* [Build new Function Blocks](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/wiki/4.-Build-new-Function-Blocks)
* Use Cases
  * [Painting Area Simulation](https://github.com/SYSTEC-FoF-FEUP/dinasore-ua/wiki/5.1.-Painting-Area-Simulation)
  * Industrial Sensorization using Modbus
  * Universal Robots and 3D printed Gripper Control
  * Anomaly Detection in a Servo Motor Robotic Arm

## Architecture
The general architecture contains devices, who execute a DINASORE instance, and a remote Graphical User Interface, where the user draw its function block configuration and deploys it to the devices network.

![arch](https://github.com/DIGI2-FEUP/dinasore-ua/blob/master/resources/images/din_arch.png)
