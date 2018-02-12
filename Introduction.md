## IoT Workshop Refreshed for 2018

After a successful year of running IoT Workshop based on Arduino/NodeMCU devices, communicating sensor data and messages to Oracle IoT Cloud Service, we are back for IoT Workshop v2.0.

While we focused on device side programming last year, such as hardware board, pin connection, Arduino IDE programming, etc, we will focus "inter-connected-ness" of things, such as introducing IFTTT channels, collecting data from virtualized sensor, and feeding meaningful sensor reading into IoT cloud service.

We will utilize [Wio platform](http://wiki.seeed.cc/Wio/) (either [Wio Node](http://wiki.seeed.cc/Wio_Node/), or [Wio Link](http://wiki.seeed.cc/Wio_Link/) device) which is the popular ESP8266 chip with Grove connector, so it will simplify the wiring for us, and we can really focus on building out the functional use scenarios. Instead of programming Arduino board in the workshops last year, we will be developing Javascript (NodeJS) program on your computer, which can read the sensor data or send actuator signals on Wio-Node through the virtualization of Seeed cloud. 

## Components

Each participant will receive a package consists of a board and some grove parts.
The board could be either a Wio-Node or Wio-Link:
![board](https://github.com/raymondxie/iotws18/blob/master/images/wio-board.jpg)
Wio-Node has two connectors, and Wio-Link has six connectors.

Grove parts include two sensors as input: light sensor, temperature & humidity sensor; and two output components: buzzer, LED light or LED bar.
![grove components](https://github.com/raymondxie/iotws18/blob/master/images/grove-parts.jpg)

## Diagram

The following overall diagram explains how all the pieces come together for IoT Workshop.
![diagram](https://github.com/raymondxie/iotws18/blob/master/images/diagram.png)

1. Grove sensors (input) and actuators (output) are connected to Wio Node;
2. Seeed cloud (need an account and register the Wio Node) then virtualizes the connected sensors/actuators as REST endpoints; 
3. On cellphone (Wio App), or computer (NodeJS/Java programs) can access the REST endpoints to read data or control an output;
4. On computer, NodeJS program (IoTCS client) communicates with Oracle IoTCS, to record sensor data or receive control command.

## Setup
**1. NodeJS**

Download NodeJS for your computer platform at: [https://nodejs.org/en/download/](https://nodejs.org/en/download/)

**2. Device Setup**

**NOTE: during Workshop session, host instructor will create one account and register devices in that account, you can just install Wio App on iPhone or Android phone, set Wio server to this customized server: _http://129.150.86.239:8080_, login to the event account which host instructor can tell you, and choose the device based on the serial number, because host instructor has added that device for you already.**  When you get home, please follow this setup instruction: [Getting started with Wio Node ](http://wiki.seeed.cc/Wio_Node/#get-started) to use the Wio App to perform "read"/"write" with Wio board. Please follow step 1 to step 5, and you can replace the Grove LED used in the example, with LED Bar we supplied. 

If you have a Wio Link board, please connect LED Bar to UART pin (or connector), please check this image: [Wio-link with sensors](https://github.com/raymondxie/iotws18/blob/master/images/wiolink-all.jpg). <br/> If you have a Wio Node board, please check this image: [Wio-node with light sensor and LED bar](https://github.com/raymondxie/iotws18/blob/master/images/wionode-light-bar.jpg) <br/>

**3. IoTCS Setup**

During this IoT Workshop, we will provide all participants the IoTCS instance and sample client code to jump start the process. We will help you to provision your device, and you will just need to modify a little bit to reflect your project setup. Please ask us when you get to this step.

If you are interested in knowing Oracle IoT Cloud Service, please refer to Oracle IoTCS official documentation for your general understanding: [Getting started with Oracle IoT Cloud Service](https://docs.oracle.com/en/cloud/paas/iot-cloud/iotgs/getting-started.html)

If you are interested in creating NodeJS client from scratch, you can find instruction here: [Writing NodeJS client for IoT Cloud Service](http://www.oracle.com/webfolder/technetwork/tutorials/obe/cloud/iot/IoT%20Quick%20Start%20JavaScript/IoTQuickStartJavaScript.html#overview)

