## Exercises

**1. Example sensor hookup for Wio-link and Wio-node**

In the Wio App, there is a list of Wio device in the event account. Choose yours based on the serial number, and then you can start hookup grove sensors.

The grove connectors on the Wio Link or Wio Node board could be digital, analog, I2C and UART etc. So they are not exactly the same, and different sensors may only connect to certain connectors.

Here are some examples of connecting various sensors to the Wio Board, for your reference:

[Wio-link with all sensors](https://github.com/raymondxie/iotws18/blob/master/images/wiolink-all.jpg) <br/>
[Wio-node with light sensor and LED bar](https://github.com/raymondxie/iotws18/blob/master/images/wionode-light-bar.jpg) <br/>
[Wio-node with temperature sensor and a buzzer](https://github.com/raymondxie/iotws18/blob/master/images/wionode-temp-buzzer.jpg) <br/>
[Wio-node with light sensor and LED light](https://github.com/raymondxie/iotws18/blob/master/images/wionode-light-light.jpg) <br/>

Some sensors may have equivalent names, for example: <br/>
**Light sensor** is the same as **Luminance Sensor**, which detects light level.<br/>
**Buzzer** and **Speaker** is equivalent,  and you may choose a frequency between 300 - 1000, for pleasant sound range<br/>

For the first practice, I would recommend that you connect light sensor and buzzer, because you can change light sensor data reading easily, and can also hear a sound on the buzzer to confirm everything works.

After you set up in the Wio App to reflect what you have actually connected, please do a firmware update. After that you can get the "View API" screen, and start to read sensor data, control buzzer and/or LED bar.

**2. Develop a feedback loop**

By now, you have practiced with Wio App built-in "View API" page, to make some readings and actions. In this exercise, you can write a NodeJS program to read sensor data (either Light or Temperature), and use the reading to control the LED bar level, or LED light blinking speed, or the sound of buzzer.  The output component should reflect the reading of inputs. Hint: use light sensor instead of temperature sensor, because you can easily change light sensor reading by block light, but can not change temperature easily. For output, you can use either buzzer or LED bar.

We have prepared sample source code, you can download, or git clone it: _git clone https://github.com/raymondxie/iotws18_ .
Please read the "README.md" page to understand the roles of each project file.

Change directory to where you just cloned the source code, and run this to install some libraries: _npm install_ 

Use [testWio.js](https://github.com/raymondxie/iotws18/blob/master/testWio.js) as starting point.
Add some logic to link the "read/stream" with "write" commands. Note that the javascript code needs to have an access_token to indicate which device you are using, you can find your device's access_token in the "View API" tab of Wio App, take that access_token, and update it in "sensor-config.js" file. Please refer next step to find out how to get your access_token, and other parameters.

**3. Connection and Configuration**  

You will need to configuration **sensor-config.js**, to reflect what sensor is connected on which pin or connector of the board, and that sensor reading is mapped to what data attribute defined in device model in IoTCS. Also you need configure the access-token to Wio virtualization server.

Here is an image to illustrate where to get the "access-server", "pin" and "property" information for the configuration: <br/>

`  {
    "type": "INPUT",
    "pin": "GroveLuminanceA0",
    "property": "luminance",
    "attr": "light",
    "val": 0
  },
`
![Information for sensor-config](https://github.com/raymondxie/iotws18/blob/master/images/api-page.jpg) <br/>


**4. Collect sensor data to IoT Cloud Service**

Great! You have connected sensors, and configured the board and sensors properly. Before you can stream sensor reading into Oracle IoT Cloud Service, we need help you to provision your device, so your device can talk to Oracle IoTCS in a secure fashion.

To facilitate the workshop, a [sensor-config.js](https://github.com/raymondxie/iotws18/blob/master/sensor-config.js) file is provided to establish the link between virtual Wio pin connector and device model attribute in IoTCS.

In most cases, you can just run: <br/>
`node wio-iotcs-client.js <provision_file> <provision_file_secret>` <br/>
and the sensor reading on your board is pushed into IoTCS. <br/>
Please ask us to show your data input in IoT Cloud Service.

**5. Control LED bar, or Buzzer through IoT Cloud Service**

We have set up IoT Cloud Service / Asset Monitoring, so that it would trigger LED Bar light, or Buzzer based on your sensor data feed into IoTCS; or we can trigger the action by manual action within IoTCS. Please ask us to show a demo.
