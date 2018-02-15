## IoT Workshop Refreshed for 2018

We had a successful year of running IoT Workshop, at [Oracle Code 2017](https://developer.oracle.com/code/past-developer-events) events and other conferences, based on Arduino/NodeMCU devices, communicating sensor data and messages to Oracle IoT Cloud Service. Now we are back for IoT Workshop v2.0, for [Oracle Code 2018](https://developer.oracle.com/code) events.

While we focused on device side programming last year, such as hardware board, pin connection, Arduino IDE programming, etc, we will focus "inter-connected-ness" of things, such as collecting data from virtualized sensor, which is a reflection of physical sensor, and feeding meaningful sensor reading into IoT cloud service.

We will utilize [Wio Node](http://wiki.seeed.cc/Wio_Node/), which is the popular ESP8266 chip with Grove connector, so it will simplify the wiring for us, and we can really focus on building out the functional use scenarios. Instead of programming Arduino board in the workshops last year, we will be developing Javascript (Node.js) program on your computer, which can read the sensor data or send actuator signals on Wio-Node through the Wio virtualization server in the Cloud. 

![Wio Node connectors](https://raw.githubusercontent.com/SeeedDocument/Wio_Node/master/pictures/Wio_Node_illustrate.jpg)

## Components

Each participant will receive a package consists of a Wio Node board, and 4 grove parts.
The grove parts include two sensors as input: light sensor, temperature & humidity sensor; and two output components: buzzer, LED bar.
![grove components](https://github.com/raymondxie/iotws18/blob/master/images/grove-parts.jpg)

## Diagram

The following overall diagram explains how all the pieces come together for IoT Workshop.
![diagram](https://github.com/raymondxie/iotws18/blob/master/images/diagram.png)

1. Grove sensors (input) and actuators (output) are connected to Wio Node;
2. Wio virtualization server, where Wio Node is registered, then virtualizes the connected sensors/actuators as REST endpoints; 
3. On cellphone (Wio App), or computer (Node.js programs) can access the REST endpoints to read data or control an output;
4. On computer, Node.js program with Oracle IoTCS client, communicates with Oracle IoTCS, to record sensor data or receive control command.
