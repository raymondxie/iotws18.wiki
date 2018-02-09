## Preparation Before the Event

**1. Understand Oracle IoTCS**

Understand [device model](https://docs.oracle.com/en/cloud/paas/iot-cloud/iotgs/creating-and-managing-device-models.html), [IoT application](https://docs.oracle.com/en/cloud/paas/iot-cloud/iotgs/creating-and-managing-applications.html), and how device connecting to IoTCS. Reference documentation: [Understanding Oracle IoTCS ](https://docs.oracle.com/en/cloud/paas/iot-cloud/iotgs/understanding-oracle-iot-cloud-service1.html)

For Oracle Code events, here is [IoTCS Console](https://oc-129-144-185-165.compute.oraclecloud.com/ui/)
Ask Raymond (yuhua.xie@oracle.com) for login credentials.

[IoTCS console UI video](https://youtu.be/FxWI8M4Yr5Q) will show you IoTCS login, Oracle Code IoT App, associated device model, and its message page.

**2. Get to know IoT Asset Monitor**

For general information, please refer to official documentation [IoT Asset Monitor](https://cloud.oracle.com/en_US/iot-asset-monitoring-cloud)

We will use IoT Asset Monitor to show charts of incoming sensor data, as well as trigger an event to remote device to perform an action. You need to choose a device to show as an asset, to display that particular device data.

For Oracle Code events, here is [IoT Asset Monitor](https://oc-129-144-185-165.compute.oraclecloud.com/am/)
Ask Raymond for login credentials.

[IoT Asset Monitor video](https://youtu.be/rEwVGfTPwf8) will show you IoTAM login, navigation, create asset and pick asset device, check sensor tab, and general tab.


**3. Provision devices**

Understand how to [register a device](https://docs.oracle.com/en/cloud/paas/iot-cloud/iotgs/registering-your-devices.html), and activate device (by running client code the first time with provision secret). Also need to know where to check device activity at [monitor device message](https://docs.oracle.com/en/cloud/paas/iot-cloud/iotgs/managing-device-data-messages.html)

We will adopt a naming convention to register device for each participant at each Oracle Code event, so we can easily recognize and filter device easily. 

To register a device, please prepare the following fields:

    Activation Code:  dev-[Seq#]
    Device Name:      Code-[CityName]-dev-[Seq#]
    Location:         Latitude, Longitude

For example, if we are having an Oracle Code event in San Francisco, you can replace _[CityName]_ with _SanFrancisco_, and pick a sequence number _[Seq#]_ for each participant in that city, starting from 101.

    Activation Code:  dev-101
    Device Name:      Code-SanFrancisco-dev-101

For the location, you can use Google map to find out the latitude and longitude of the conference venue, by right-click on the map, and choose "What's here" on the popup menu, then it will should you the latitude and longitude data.

After inputting above fields, you can save it to register that device, and it will ask you for a password for encrypting the device provision file to be downloaded. To be consistent, you can just use _[CityName1]_ as the password for all participants, which would be _SanFrancisco1_ if the event is in San Francisco. The password is required later on to run device client code.

This video will show how to register a device, and check device status (registered, activated) on the device list.


## During Event Setup

1. Make sure the event venue provide a "wired" network drop at IoT Workshop area


2. Connect a 2.4GHz wifi router to **wired** network drop that the conference shall provide to you, and ensure the WiFi network has **direct internet** connection. We will provide a Netis Router, with SSID/password pre-configured as **oc-iotws/IoTWorkshop** 

3. Do a test run, going through the IoT Workshop: 
[Session Content](https://github.com/raymondxie/iotws18/wiki)


## Lead Workshop Session

1. Explain the purpose and components of Workshop to participants if needed.

2. Wio device WiFi connection setup one by one, in an common event account.

**TODO** video: create event account, add device to the account and write down the device ID

3. Use iOS or Android App to use his/her own assigned device in the event account.

4. Facilitate device registration and provision

**TODO** video:

5. Show the incoming sensor data, and trigger an event

**TODO** video:


**TODO**

Setup our own device virtualization server 

Host training (send one participant kit to trainer directly)

