---
title: "Bacnet"
description: "A popular standardized communication protocol used for building automation."
path: iot/drivers/bacnet
---


<center>
<img src="../../assets/drivers/bacnet_1.png" width=350>
</center>




BACnet was developed by the American Society of Heating, Refrigeration and Air Conditioning Engineers Inc., abbreviated as ASHRAE. Published as an American standard in 1995, BACnet has been an ISO 16484-5 standard since 2003. BACnet offers open and interoperable building automation. Many technologies and network topologies are supported such as ETHERNET, ARCNET LAN, MS/TP, or PTP. It offers great flexibility as well as lower maintenance and installation costs in building automation and control. 


This driver supports both **Bacnet IP** and **Bacnet MSTP**. Most bacnet features are supported including **COV subscriptions**, **alarms**, **BBMD**, and **foreign devices registration**, and **trend logs**. 


# 1. Getting started

This tutorial showcases the configuration of the **Bacnet IP** on the *Universal IoT Gateway*. In the  topology, there is 2 other bacnet devices on the local network area (LAN), and on the VPN interface one foreign bacnet device. In this example, it will be shown how to route a value from the foreign device (26.0.0.77) to one of the local devices (192.168.178.66).

<center>
<img src=/drivers/bacnet_2.png width=670/>
</center>

## 1.1 Inserting the bacnet driver

The first step is to insert the Bacnet IP/MSTP gateway. Each bacnet gateway is one bacnet device, and the bacnet device can interact on multiple IP and/or MSTP interfaces. Here we setup the bacnet device name to **Universal IoT Gateway** and the bacnet device id to **888**. By clicking on the highlighted ```+``` button, multiple IP interfaces can be added. Here 2 interfaces are used, one on **192.168.178.67/24** the **LAN** (note that here the **/24** netmask must be correct because the bacnet protocol uses multicast packets for device discovery), and **26.0.25.114** for the **VPN** interface. 
&nbsp;
<center>
<img src=/drivers/bacnet_3.png width=400/>
</center>





## 1.2 Inserting local objects

When the bacnet driver is started for the first time, the ```%bac:local``` is created and contains the general information about the local device (i.e. the bacnet driver process itself). By right-clicking on this address, it is possible to insert local objects. 

&nbsp;
<center>
<img src=/drivers/bacnet_4.png width=650/>
</center>


## 1.3 Bacnet devices discovery

The bacnet driver administration interface is separated in two parts, the **Local server** tab, where objects were added in previous section, and the **Clients** tab.
In order to discover devices on the same network, the bacnet broadcasts a ```who-is``` packet on all its interfaces. Note that in this example, the multicast works only on the **LAN** interface and is blocked on the **VPN** interface. Once the ```who-is``` packet is sent, bacnet devices receiving it will reply by broadcasting the bacnet ```i-am``` packet, which contains the bacnet  identifier (integer), the vendor identifier (integer), and technical information regarding the supported packets segmentation methods and their maximum length.
&nbsp;
<center>
<img src=/drivers/bacnet_5.png width=700/>
</center>

## 1.4 Manual device insertion
As the VPN IP interface **26.x.x.x** does not support the multicast traffic, it is not possible to add the devices automatically with the discovery. In this context, it is needed to do a manual insertion of this device. 
&nbsp;
<center>
<img src=/drivers/bacnet_12.png width=650/>
</center>

After the insertion, the driver tries to get the bacnet device id by sending unicast bacnet requests. If the bacnet device id cannot be retrieved automatically, it may be necessary to define it manually. To do so, the Instance column can be edited as shown below. When the communication with the device works, the bacnet device name should appear.
&nbsp;
<center>
<img src=/drivers/bacnet_13.png width=400/>
</center>



## 1.5 Import bacnet objects

Each bacnet device has one special object of type **Device** whose instance is the bacnet device id. That device object contains many information about the device such as its name and its supported bacnet services / features. One of these properties is the bacnet device **objectList**. This property is particulary useful because it contains the list of all the objects present on that device. By reading this property, it is possible to browse the device, e.g. to retrieve the list and import all its bacnet objects. In the web interface objects are imported by right-clicking on the device and then in the context menu by clicking on "**Import objects**" as shown in the screenshot below. Once the list of objects is received, the corresponding object addresses are inserted along with their bacnet properties.
&nbsp;
<center>
<img src=/drivers/bacnet_6.png width=800/>
</center>


## 1.6 COV subscriptions

In this tutorial the local bacnet device on **192.168.178.67** acts as a data client and subscribe to an object for **COV** (**C**hange **O**f **V**alue) reporting. The target device, here **192.168.178.66**, monitors the present value of the object property and checks the subscription list and the change criteria. When the change criteria are met the target device sends notifications of the new value to the subscriber(s) (here **192.168.178.67**). As shown in the screenshot below, each object has a **COV** column which can be set to true to subscribe to the object change of value.
&nbsp;
<center>
<img src=/drivers/bacnet_7.png width=800/>
</center>

## 1.7 Polling properties

As not all devices support **COV** subscriptions, it is sometimes needed to poll bacnet objects. Each bacnet object property can be polled independently, but usually only the **presentValue** is polled. The polling is configured in the **Polling** column. That column is hidden by default and need to be displayed in the table. In this tutorial, the bacnet device with ip address **192.168.178.99** is polled every minutes to update its present values as shown in the screenshot below. Note that the polling should be used as sparsely as possible because it can cause **traffic congestion**, especially when using  **bacnet MSTP**. 
&nbsp;
<center>
<img src=/drivers/bacnet_8.png width=800/>
</center>


## 1.8 Create a route

In this example we create a route between the source address ```%bac:26.0.0.77/analogValue:133``` and the destination address ```%bac:192.168.178.66/analogValue:1```. Note that in this case only the object values are routed, but for other use cases it is also possible to route the other object properties. 

<center>
<img src=/drivers/bacnet_9.png width=800/>
</center>

## 1.9 The bacnetName View

While the default addressing scheme is good for the bacnet internal communication, humans enjoy visualizing their bacnet network using the bacnet device names and bacnet object names. The screenshot below shows how to activate this alternative view. Note that it is possible to do routings and build logic circuits using this simplified address naming scheme. 
&nbsp;
<center>
<img src=/drivers/bacnet_10.png width=800/>
</center>

<center>
<img src=/drivers/bacnet_11.png width=800/>
</center>


# 2. Gateway

The bacnet gateway has many parameters. 

| Label |  JSON Key | Description |
|---|---|---|
| Device ID | id | Unique identifier of the device on the BACnet network. It is the instance number of the object of type **device**. The standard specifies that the instance number range is 22 bits: 0-4194303 and that no objects should have an instance number of 4194303. |
| Vendor ID | vendorId | The vendor id as defined in the list of  <a href="https://bacnet.org/assigned-vendor-ids/" target="_blank">assigned vendors.</a> |
| Vendor name | vendorName | Note that the vendor name should match the assigned vendor id. |
| Model name | modelName | Model name of this bacnet device. |  
| COV Lifetime | covLifetime | Lifetime in seconds of the change of value subscriptions. Each subscription is automatically renewed when it expires. Devices that execute SubscribeCOV or SubscribeCOVProperty (COV servers) accept all lifetime values in the range 1 through 28800 seconds (8 hours). |
| Manage status flags | manageStatusFlags | Specifies wether the local objects **statusFlags** property is automatically managed (1) or not (0). The value is an array with 4 booleans (one for each status flag) such as ```[1,0,1,1]```.  If it is set to 1 for alarms, which is the first boolean flag, then it is automatically updated to 1 when the object is in alarm. |
| Send "Iam" at start | sendIamAtStart | Broadcasts or not the "iam" packet at startup. Note that frequent automatic broadcasts are discouraged in order to avoid traffic congestion. |
| Default priority | defaultPriority | Defines the default write priority (ranging from 1 to 16) when a value is written to a device supporting the **priorityArray** property. | 
| On error value | onErrorValue | If the bacnet client replies to a read request by an error, or if it ends up in timeout, then the default error value (if defined) is emitted on the client object **presentValue** property address. |
| Error retries | errorRetries | Number of request retries in case of errors. | 
| Object value | objectValue | Determines wether bacnet object addresses hold only the **presentValue** property or a JSON object containing **all properties**. |
| IP interfaces | ip |  A list (array) of IP interfaces as described in the following section. |
| MSTP interfaces | mstp |  A list (array) of MSTP interfaces as described in the following section. |



## 2.1 IP interface
BACnet can communicate on several different networks, so a list of multiple IP interfaces can be configured with the following parameters.

| IP Label | JSON Key | Description |
|---|---|---|
| Interface | ip[<span style="color:#FF4500">n</span>].interface | The IP interface identifier, either the interface name such as ```eth0``` or the ip address and mask such as ```192.168.1.99/24```.  |
| Port      | ip[<span style="color:#FF4500">n</span>].port | The IP port (usually ```47808```) |
| Network number | ip[<span style="color:#FF4500">n</span>].networkNumber | 16-bit decimal value (1–65534). Each BACnet network, regardless of technology, must have a unique network number. By retaining the default value of 0, BACnet routing is disabled. |
| Time sync mode | ip[<span style="color:#FF4500">n</span>].timeSyncMode | ```none```, ```client``` or ```server```. Specifies wether the device acts as a time synchronization server or client on this interface. |
| Broadcast interval(ms) | ip[<span style="color:#FF4500">n</span>].timeSyncBroadcastMs | Only applies if the time sync mode is ```server```. The time synchronization server broadcasts the current time peridocally. The period is defined by this milliseconds interval. |
| UTC time format | ip[<span style="color:#FF4500">n</span>].timeSyncUtc | When using UTC time synchronization (UTC=Universal Time Coordinated) the time is transmitted as GMT (Greenwich Mean Time = local time London). The timer converts the time to GMT before sending. |
| BBMD enabled | ip[<span style="color:#FF4500">n</span>].bbmd | If activated, the device acts on the interface as a BACnet Broadcast Management Device (BBMD). It is used to forward multicast/broadcast messages to other BBMDs lying on different networks. |
| BBMD peers | ip[<span style="color:#FF4500">n</span>].bbmds | The list of BBMD peers. Their parameters are desribed in the BBMD table below. |
| Foreign registrations | ip[<span style="color:#FF4500">n</span>].foreignRegistrations | This device registers itself as a foreign device to the BBMDs listed in this parameter. Upon receipt of the message, the BBMD adds this device as a foreign device to its Foreign-Device-Table (FDT) and starts a timer equal to the Time-to-Live parameter (hereafter "ttl"). Their parameters are described in the Foreign registration table below.  |


| BBMD Label | JSON Key | Description |
|---|---|---|
| Address | ip[<span style="color:#FF4500">n</span>].bbmds[<span style="color:#FF4500">m</span>].address | The IP address of the BBMD peer. |
| Netmask | ip[<span style="color:#FF4500">n</span>].bbmds[<span style="color:#FF4500">m</span>].netmask | The IP netmask of the BBMD peer. |
| Port | ip[<span style="color:#FF4500">n</span>].bbmds[<span style="color:#FF4500">m</span>].port | The IP port of the BBMD peer. |


| Foreign Registration Label | JSON Key | Description |
|---|---|---|
| Address | ip[<span style="color:#FF4500">n</span>].foreignRegistrations[<span style="color:#FF4500">m</span>].address | The IP address of the BBMD to which this device registers itself as a foreign device. |
| Port | ip[<span style="color:#FF4500">n</span>].foreignRegistrations[<span style="color:#FF4500">m</span>].port | The IP port of the BBMD to which this device registers itself as a foreign device. |
| TTL (seconds) | ip[<span style="color:#FF4500">n</span>].foreignRegistrations[<span style="color:#FF4500">m</span>].ttl | The time to live in seconds of the foreign device registration (additionnaly there is an additional grace period of 30 seconds). |


## 2.2 MSTP interface
BACnet can communicate on several different networks, so a list of MSTP interfaces can configured with the following parameters.

| MSTP Label | JSON Key | Description |
|---|---|---|
| Serial Port | mstp[<span style="color:#FF4500">n</span>].port | Serial port of the MSTP rs485 line. |
| BaudRate | mstp[<span style="color:#FF4500">n</span>].baudRate | Typical baud rates used for BACnet MSTP are ```9600```, ```19200```, ```38400```, and ```76800```. |
| Serial ID | mstp[<span style="color:#FF4500">n</span>].serialId | A valid MAC address for a passive slave node on the BACnet MSTP network may range between MAC addresses ```0``` to ```254```. The MAC addresses range ```0``` to ```127``` is a shared address range between both master and passive slave nodes. |
| Max Masters | mstp[<span style="color:#FF4500">n</span>].maxMasters | Setting this parameter permits to limit unecessary MSPT polls sent to find new masters that do not exist. This is especially important when this device has the highest mac address / serial id on the serial line.
| Network number | mstp[<span style="color:#FF4500">n</span>].networkNumber |  16-bit decimal value (1–65534). Each BACnet network, regardless of technology, must have a unique network number. By retaining the default value of 0, BACnet routing is disabled. |
| Time sync mode | mstp[<span style="color:#FF4500">n</span>].timeSyncMode | ```none```, ```client``` or ```server```. Specifies wether the device acts as a time synchronization server or client on this interface. |
| UTC time format | mstp[<span style="color:#FF4500">n</span>].timeSyncUtc | When using UTC time synchronization (UTC=Universal Time Coordinated) the time is transmitted as GMT (Greenwich Mean Time = local time London). The timer converts the time to GMT before sending. |
| Broadcast interval(ms) | mstp[<span style="color:#FF4500">n</span>].timeSyncBroadcastMs |  Only applies if the time sync mode is ```server```. The time synchronization server broadcasts the current time peridocally. The period is defined by this milliseconds interval. |



## 2.3 Gateway JSON examples
```json
{
	"name": "Bacnet Device 1",
	"driver": "bacnet",
	"description": "",
	"active": 1,
	"json": {
		"vendorId": 80,
		"vendorName": "Weble",
		"modelName": "EY-GTW103S",
		"id": 777,
		"covLifetime": 600,
		"manageStatusFlags": [
			1,
			1,
			1,
			1
		],
		"sendIamAtStart": false,
		"defaultPriority": 16,
		"onErrorValue": "",
		"errorRetries": 0,
		"objectValue": "presentValue",
		"ip": [
			{
				"interface": "eth0",
				"port": 47808,
				"networkNumber": 0,
				"timeSyncBroadcastMs": "",
				"bbmds": [],
				"foreignRegistrations": []
			}
		],
		"mstp": []
	}
}
```

```json
{
	"name": "Bacnet Foreign Device",
	"driver": "bacnet",
	"description": "",
	"active": 1,
	"json": {
		"vendorId": 80,
		"vendorName": "Weble",
		"modelName": "EY-GTW103S",
		"id": 1239,
		"covLifetime": 600,
		"manageStatusFlags": [
			1,
			1,
			1,
			1
		],
		"sendIamAtStart": false,
		"defaultPriority": 16,
		"onErrorValue": "",
		"errorRetries": 0,
		"objectValue": "presentValue",
		"ip": [
			{
				"interface": "26.0.0.77/8",
				"port": 47808,
				"networkNumber": 0,
				"timeSyncBroadcastMs": "",
				"bbmds": [],
				"foreignRegistrations": []
			}
		],
		"mstp": []
	}
}

```

# 3. Addresses

Bacnet addresses name all start with the ```%bac:``` prefix.  There is 3 types / levels of bacnet addresses
1) **Devices** : BACnet devices communicate to one another over a network. The gateway bacnet device is named ```local``` as it can operate over multiple networks, while client devices are identifier either by the ```[ip address][:optional udp port]``` (the port is 47808 if omitted) for **Bacnet IP** and the MSTP mac address ```[0-254]``` for **Bacnet MSTP**. Note that if the client bacnet device is behind a **bacnet router**, the address of the device contains the routing addresses chain. Example of a chained address : ```%bac:192.168.1.2>2```, where ```192.168.1.2``` is the bacnet ip to mstp router, and ```2``` is the final client MSTP mac address.
2) **Objects** :  The objects in bacnet are addressed by their object type (```analogValue```, ```binaryValue```, ...) coupled with their instance number ranging from ```0```, ```1```, ```2```,  ... up to ```4194302```. Example : ```multistateValue:44```.
3) **Properties** : The bacnet properties such as ```presentValue```, ```objectName```, ```description```, etc... 

The table below shows examples of addresses of different types

| prefix | device | object | property | description |
|---|---|---|---|---|
| ```%bac:``` | ```local``` |  |  | The local bacnet device of the bacnet driver. | 
| ```%bac:``` | ```192.168.178.66``` |   |  | Another bacnet device on the local ip address 192.168.178.66. | 
| ```%bac:``` | ```12``` |   |  | The bacnet serial MSTP device with MSTP MAC address 12. |
| ```%bac:``` | ```local``` |  ```/analogValue:1``` |  | The analog value object with instance 1 of the local bacnet device. | 
| ```%bac:``` | ```local``` | ```/analogValue:1```  | ``/presentValue`` | The present value property of the analog value object with instance 1 of the local bacnet device. | 
| ```%bac:```  | ```12``` | ```/binaryValue:4``` | ```/objectName``` | The object name property of the binary value object with instance 4 of the MSTP bacnet device with MAC address 12. |


## 3.1 Supported object types

New bacnet objects types can be added on customer request. Please find below the list of currently supported bacnet object types.
&nbsp;
| Object type | Local bacnet device | Clients bacnet devices | Description |
|---|---|---|---|
| **device** | <center>:heavy_check_mark:</center>  | <center>:heavy_check_mark:</center>  | Device objects are special, each bacnet device has one device object whose instance is the device id. This object will contain a note of who made it (the vendor), and often a firmware version. |
| **analogInput** | <center>:heavy_check_mark:</center>  | <center>:heavy_check_mark:</center>  | Analog inputs are typically sensor values. You can’t write to an analog input, they are read-only. |
| **analogOutput** |<center>:heavy_check_mark:</center>  | <center>:heavy_check_mark:</center> | Analog outputs are typically physical outputs that touch the field and often can be overridden by a user. Valve commands, fan speeds, and boiler fire rate outputs are represented as Analog Outputs.|
| **analogValue** |<center>:heavy_check_mark:</center>  | <center>:heavy_check_mark:</center> | An analog value can be thought of as an  internal point; they don’t typically represent a physical value. You can read and write analog value points. They could be setpoints, override commands, or anything else the programmer decided.  |
| **largeAnalogValue** |<center>:heavy_check_mark:</center>  | <center>:heavy_check_mark:</center> | Same as an standard analogValue object, but the presentValue is encoded with double precision (64 bits instead of the 32 bits floating point).  |
| **integerValue** |<center>:heavy_check_mark:</center>  | <center>:heavy_check_mark:</center> | A 32-bit signed integer value ranging from -2147483648 to 2147483647  |
| **postiveIntegerValue** |<center>:heavy_check_mark:</center>  | <center>:heavy_check_mark:</center> | A 32-bit unsigned integer value ranging from 0 to 4294967295  |
| **binaryInput** |<center>:heavy_check_mark:</center>  | <center>:heavy_check_mark:</center> | Binary inputs are typically used to represent a physically measured two-position state of something. They are read-only BACnet objects. |
| **binaryOutput** | <center>:heavy_check_mark:</center> | <center>:heavy_check_mark:</center> | Binary outputs typically represent a physical digital output. |
| **binaryValue** | <center>:heavy_check_mark:</center> | <center>:heavy_check_mark:</center> | These are internal points that don’t typically represent a physical value. This could be used to “enable” a heating system by operator control, or maybe to represent some internal logic in a way that can be overridden by the operator. A nice thing about BACnet objects and binary values is that the “text” can be something other than “ON” and “OFF”.  |
| **bitstringValue** |<center>:heavy_check_mark:</center>  | <center>:heavy_check_mark:</center> | A bitstring value object is used to represent a sequence of single bit 1/0 values/flags that are always taken together as a group. |
| **mutliStateInput** |<center>:heavy_check_mark:</center>  |<center>:heavy_check_mark:</center> | These are just like binary inputs, except they can represent many states. Each can be descriptively labelled, allowing a system to distill the mode of a complicated sequence with one simple point. These are less likely to represent physical points, and more likely to represent some state of a process that cannot be changed by the user. |
| **mutliStateOutput** | <center>:heavy_check_mark:</center> | <center>:heavy_check_mark:</center>| Just like binary outputs, but for more states. These can often be overridden by a user. Useful for process states, like “morning warm up”, “normal”, “standby”, etc. |
| **mutliStateValue** |<center>:heavy_check_mark:</center>  |<center>:heavy_check_mark:</center> | Just like binary values, but for more states. |
| **notificationClass** |<center>:heavy_check_mark:</center>  | <center>:heavy_check_mark:</center>| This object provides a means to send alarm messages (Event Notification Messages) that are generated by other objects to any BACnet device. |
| **trendLog** |<center>:heavy_check_mark:</center>  | <center>:heavy_check_mark:</center>| This object type archives a property of a referenced object (typically **analog** objects) . |
| **trendLogMultiple** |<center>:heavy_check_mark:</center>  |<center>:heavy_check_mark:</center> | Same as the **trendLog** object, but can log multiple objects instead of 1. |
| **schedule** |<center>:heavy_check_mark:</center>  |<center>:heavy_check_mark:</center> | The **schedule** object is defined by the standard as a periodic schedule of events that may repeat within a range of dates. The schedule object is categorized into two types of days: Normal Days in a Week and Exception Days |
| **calendar** |<center>:heavy_check_mark:</center>  |<center>:heavy_check_mark:</center> | The **calendar** object type defines a list of calendar dates, which might be thought of as "holidays," "special events," or simply as a list of dates. Those can be refered to in the schedule object exceptionDays property. |
| **accumulator** | <center><b>&cross;</b></center> |   <center>:heavy_check_mark:</center> | The accumulator object allows you to count pulses, which are often provided by energy meters. The accumulator objects can feed their Present Values to the Pulse Meter Object. |
| **lifeSafetyPoint** | <center><b>&cross;</b></center>  | <center>:heavy_check_mark:</center>| The Life Safety Point object type defines a standardized object whose properties represent the externally visible characteristics associated with initiating and indicating devices in fire, life safety and security applications.  |
| **lifeSafetyZone** | <center><b>&cross;</b></center> | <center>:heavy_check_mark:</center> | The Life Safety Zone object type defines a standardized object whose properties represent the externally visible characteristics associated with an arbitrary group of BACnet Life Safety Point and Life Safety Zone objects in fire, life safety and security applications.  |
| **lightingOutput** | <center><b>&cross;</b></center>| <center>:heavy_check_mark:</center> | The lighting output is analog in nature. The physical output level, or nonnormal- ized range, is specified as the linearized percentage (0% to 100%).  It allows a third-party bacnet devic eto control lights. |



## 3.2 Supported properties

The table below is the list of exploitable bacnet properties. Note that some other properties are supported by the bacnet device itself in order to comply with the bacnet protocol, but not present in the software user interface for exploitation.

| Property | Description |
|---|---|
| <b><u>GENERAL CATEGORY</u></b> | 
| **objectIdentifier** | The object identifier in bacnet is the coupling of of the object type and its instance number. This property is used in the address name structure such as in ```%bac:local/analogValue:2```, the object identifier is ```analogValue:2```. |
| **objectName** | This is the name of the bacnet object. It is mandatory and should be unique. | 
| **description** | A text description of the bacnet object, it normally has no impact on the operations and solely there as an additional information / documentation for technicians or users. | 
| **statusFlags** | Contains four Boolean flags such as ```[1,0,1,0]```that indicate the general health of the object. By reading these attributes, you can achieve a clearer picture of the object status. The four flags meaning are in order **"In Alarm"**, **"Fault"**, **"Overridden"**, and **"Out of Service"**. 
| **presentValue** | The current value of the object. Bacnet has ways of telling you if the present value is valid – it uses a property called **Reliability**. | 
| **priorityArray** | Applies to all objects that are writeable by client devices such all object types ending with **Value** or **Output**. An object can be written at different priorities ranging from **1** (higher priority) to **16** (lower priority). The actual value of the object is the highest defined priority. Priorities without values have the ``null`` value in the priority array. | 
| **relinquishDefault** | The default **presentValue** when the **priorityArray** has only ```null``` values. | 
| **units** | The Bacnet engineering **units** of the **presentValue** such as ```degreesCelsius``` (**C°**) for a temperature in Celsius.<details><summary><b>List of Bacnet engineering units</b></summary>metersPerSecondPerSecond : 166<br>squareMeters : 0<br>squareCentimeters : 116<br>squareFeet : 1<br>squareInches : 115<br>currency1 : 105<br>currency2 : 106<br>currency3 : 107<br>currency4 : 108<br>currency5 : 109<br>currency6 : 110<br>currency7 : 111<br>currency8 : 112<br>currency9 : 113<br>currency10 : 114<br>milliamperes : 2<br>amperes : 3<br>amperesPerMeter : 167<br>amperesPerSquareMeter : 168<br>ampereSquareMeters : 169<br>decibels : 199<br>decibelsMillivolt : 200<br>decibelsVolt : 201<br>farads : 170<br>henrys : 171<br>ohms : 4<br>ohmMeters : 172<br>ohmMeterPerSquareMeter : 237<br>milliohms : 145<br>kilohms : 122<br>megohms : 123<br>microSiemens : 190<br>millisiemens : 202<br>siemens : 173<br>siemensPerMeter : 174<br>teslas : 175<br>volts : 5<br>millivolts : 124<br>kilovolts : 6<br>megavolts : 7<br>voltAmperes : 8<br>kilovoltAmperes : 9<br>megavoltAmperes : 10<br>ampereSeconds : 238<br>ampereSquareHours : 246<br>voltAmpereHours : 239 <br>kilovoltAmpereHours : 240 <br>megavoltAmpereHours : 241 <br>voltAmperesReactive : 11<br>kilovoltAmperesReactive : 12<br>megavoltAmperesReactive : 13<br>voltAmpereHoursReactive : 242<br>kilovoltAmpereHoursReactive : 243<br>megavoltAmpereHoursReactive : 244<br>voltsPerDegreeKelvin : 176<br>voltsPerMeter : 177<br>voltsSquareHours : 245<br>degreesPhase : 14<br>powerFactor : 15<br>webers : 178<br>joules : 16<br>kilojoules : 17<br>kilojoulesPerKilogram : 125<br>megajoules : 126<br>joulesPerHours : 247<br>wattHours : 18<br>kilowattHours : 19<br>megawattHours : 146<br>wattHoursReactive : 203<br>kilowattHoursReactive : 204<br>megawattHoursReactive : 205<br>btus : 20<br>kiloBtus : 147<br>megaBtus : 148<br>therms : 21<br>tonHours : 22<br>joulesPerKilogramDryAir : 23<br>kilojoulesPerKilogramDryAir : 149<br>megajoulesPerKilogramDryAir : 150<br>btusPerPoundDryAir : 24<br>btusPerPound : 117<br>joulesPerDegreeKelvin : 127<br>kilojoulesPerDegreeKelvin : 151<br>megajoulesPerDegreeKelvin : 152<br>joulesPerKilogramDegreeKelvin : 128<br>newton : 153<br>cyclesPerHour : 25<br>cyclesPerMinute : 26<br>hertz : 27<br>kilohertz : 129<br>megahertz : 130<br>perHour : 131<br>gramsOfWaterPerKilogramDryAir : 28<br>percentRelativeHumidity : 29<br>micrometers : 194<br>millimeters : 30<br>centimeters : 118<br>kilometers : 193<br>meters : 31<br>inches : 32<br>feet : 33<br>candelas : 179<br>candelasPerSquareMeter : 180<br>wattsPerSquareFoot : 34<br>wattsPerSquareMeter : 35<br>lumens : 36<br>luxes : 37<br>footCandles : 38<br>milligrams : 196<br>grams : 195<br>kilograms : 39<br>poundsMass : 40<br>tons : 41<br>gramsPerSecond : 154<br>gramsPerMinute : 155<br>kilogramsPerSecond : 42<br>kilogramsPerMinute : 43<br>kilogramsPerHour : 44<br>poundsMassPerSecond : 119<br>poundsMassPerMinute : 45<br>poundsMassPerHour : 46<br>tonsPerHour : 156<br>milliwatts : 132<br>watts : 47<br>kilowatts : 48<br>megawatts : 49<br>btusPerHour : 50<br>kiloBtusPerHour : 157<br>horsepower : 51<br>tonsRefrigeration : 52<br>pascals : 53<br>hectopascals : 133<br>kilopascals : 54<br>pascalSeconds : 253<br>millibars : 134<br>bars : 55<br>poundsForcePerSquareInch : 56<br>millimetersOfWater : 206<br>centimetersOfWater : 57<br>inchesOfWater : 58<br>millimetersOfMercury : 59<br>centimetersOfMercury : 60<br>inchesOfMercury : 61<br>degreesCelsius : 62<br>degreesKelvin : 63<br>degreesKelvinPerHour : 181<br>degreesKelvinPerMinute : 182<br>degreesFahrenheit : 64<br>degreeDaysCelsius : 65<br>degreeDaysFahrenheit : 66<br>deltaDegreesFahrenheit : 120<br>deltaDegreesKelvin : 121<br>years : 67<br>months : 68<br>weeks : 69<br>days : 70<br>hours : 71<br>minutes : 72<br>seconds : 73<br>hundredthsSeconds : 158<br>milliseconds : 159<br>newtonMeters : 160<br>millimetersPerSecond : 161<br>millimetersPerMinute : 162<br>metersPerSecond : 74<br>metersPerMinute : 163<br>metersPerHour : 164<br>kilometersPerHour : 75<br>feetPerSecond : 76<br>feetPerMinute : 77<br>milesPerHour : 78<br>cubicFeet : 79<br>cubicFeetPerDay : 248<br>cubicMeters : 80<br>cubicMetersPerDay : 249<br>imperialGallons : 81<br>milliliters : 197<br>liters : 82<br>usGallons : 83<br>cubicFeetPerSecond : 142<br>cubicFeetPerMinute : 84<br>cubicFeetPerHour : 191<br>cubicMetersPerSecond : 85<br>cubicMetersPerMinute : 165<br>cubicMetersPerHour : 135<br>imperialGallonsPerMinute : 86<br>millilitersPerSecond : 198<br>litersPerSecond : 87<br>litersPerMinute : 88<br>litersPerHour : 136<br>usGallonsPerMinute : 89<br>usGallonsPerHour : 192<br>degreesAngular : 90<br>degreesCelsiusPerHour : 91<br>degreesCelsiusPerMinute : 92<br>degreesFahrenheitPerHour : 93<br>degreesFahrenheitPerMinute : 94<br>jouleSeconds : 183<br>kilogramsPerCubicMeter : 186<br>kilowattHoursPerSquareMeter : 137<br>kilowattHoursPerSquareFoot : 138<br>megajoulesPerSquareMeter : 139<br>megajoulesPerSquareFoot : 140<br>noUnits : 95<br>newtonSeconds : 187<br>newtonsPerMeter : 188<br>partsPerMillion : 96<br>partsPerBillion : 97<br>percent : 98<br>percentObscurationPerFoot : 143<br>percentObscurationPerMeter : 144<br>percentPerSecond : 99<br>perMinute : 100<br>perSecond : 101<br>psiPerDegreeFahrenheit : 102<br>radians : 103<br>radiansPerSecond : 184<br>revolutionsPerMinute : 104<br>squareMetersPerNewton : 185<br>wattsPerMeterPerDegreeKelvin : 189<br>wattsPerSquareMeterDegreeKelvin : 141<br>perMille : 207<br>gramsPerGram : 208<br>kilogramsPerKilogram : 209<br>gramsPerKilogram : 210<br>milligramsPerGram : 211<br>milligramsPerKilogram : 212<br>gramsPerMilliliter : 213<br>gramsPerLiter : 214<br>milligramsPerLiter : 215<br>microgramsPerLiter : 216<br>gramsPerCubicMeter : 217<br>milligramsPerCubicMeter : 218<br>microgramsPerCubicMeter : 219<br>nanogramsPerCubicMeter : 220<br>gramsPerCubicCentimeter : 221<br>wattHoursPerCubicMeter : 250<br>joulesPerCubicMeter : 251<br>becquerels : 222<br>kilobecquerels : 223<br>megabecquerels : 224<br>gray : 225<br>milligray : 226<br>microgray : 227<br>sieverts : 228<br>millisieverts : 229<br>microsieverts : 230<br>microsievertsPerHour : 231<br>decibelsA : 232<br>nephelometricTurbidityUnit : 233<br>pH : 234<br>gramsPerSquareMeter : 235<br>minutesPerDegreeKelvin : 236</details>|
| **reliability** | This property provides an indication of whether the **presentValue** or the operation of the physical I/O in question is “reliable” as far as the BACnet Device or operator can determine and, if not, why. It can be used to indicate errors when routing from some other protocol such as modbus to bacnet. <details><summary><b>List of reliability values</b></summary>0 : NO_FAULT_DETECTED<br>1 : NO_SENSOR<br>2 : OVER_RANGE<br>3 : UNDER_RANGE<br>4 : OPEN_LOOP<br>5 : SHORTED_LOOP<br>6 : NO_OUTPUT<br>7 : UNRELIABLE_OTHER<br>8 : PROCESS_ERROR<br>9 : MULTI_STATE_FAULT<br>10 : CONFIGURATION_ERROR<br>11 : MEMBER_FAULT<br>12 : COMMUNICATION_FAILURE<br>13 : TRIPPED</details> | 
|**activeText**<br>**inactiveText** | The **activeText** property contains the text to used by visualization softwares for **binaryInput**, **binaryOutput**, and **binaryValue** objects when their presentValue is equal to **1**. The **inactiveText** property contains the text displayed when the presentValue is equal to **0**. |
| **stateText** | For **multistate** objects it defines the text of each state in an array. Example : ```["OFF", "LOW", "MED", "HIGH"]```. According to the standard, the series should start with the **presentValue** number 1 (not zero) and continue to the highest state, ie here 1 = "OFF", 2 = "LOW", 3 = "MED", and 4 = "HIGH". | 
| <b><u>EVENTS CATEGORY</u></b> | 
| **covIncrement** | For **analogInput**, **analogOutput**, and **analogValue** defines the minimum change of value (COV) between the last published value and the new value necessary to send to the subscribed bacnet devices the new value in the **COV** notification. Example: ```0.01```. | 
| **alarmValue** | For **binaryInput**, **binaryOutput**, and **binaryValue** objects, it defines the OFFNORMAL value (**1** or **0**) for alarms / events.  |
| **highLimit**<br>**lowLimit**<br>**deadband** | The concept is that the **analog** object’s **presentValue** is continuously compared with **highLimit** and **lowLimit**. If the **presentValue** becomes less than the **lowLimit**, or greater than the **highLimit**, then the object changes from the normal state to the high limit or low limit state. Once the value becomes greater than the (**lowLimit** + **deadband**) or less than the (**highLimit** - **deadband**) then the object returns to the normal state. | 
| **limitEnable** | Specifies wether the **lowLimit** and **highLimit** properties apply (1) or not (0). Example : ```[1,0]``` enables the lowLimit but disables highLimit. | 
| **eventEnable** | EventEnable is used for notifications and it consists of 3 bits indicating if the 3 type of state transitions [**OFFNORMAL**, **FAULT**, **NORMAL**] do trigger (1) or do not trigger (0) an event/alarm notification. Example: ```[1,1,0]```. | 
| **eventMessageTexts** | This property is used to construct the text appearing in state transition events [**OFFNORMAL**, **FAULT**, **NORMAL**]. The default value is ```["off-normal", "fault", "normal"]``` | 
| **notificationClass** | Specifies the notification class object id used to send events / alarms. | 
| **notifyType** | Defines the type of notifications between ```alarm```, ```event```, or ```ack_notification```.  | 
| <b><u>NOTIFICATION CLASS&nbsp;CATEGORY</u></b> |
|**ackRequired** | It is an array of 3 booleans such as ```[1,1,0]``` stored in **notificationClass** objects (alarms / events) that specifies wether or not acknowledgments are expected for event state transitions [**OFFNORMAL**, **FAULT**, **NORMAL**]. |
| **priority** | Priorities for event state notification transitions [**OFFNORMAL**, **FAULT**, **NORMAL**]. Example : ```[0, 255, 127]```. The range of priorities spans from **0** (high priority) to **255** (low priority).| 
| **recipientList** | Applies to **notificationClass** objects. This property lists all the bacnet client devices subscribed to this notification class. When events / alarms class are triggered, those are sent to the list of recipients.| 
| <b><u>TRENDLOGS CATEGORY</u></b> | 
| **logDeviceObjectProperty** | Applies to **trendlog** objects, defines the object identifier to record values from. Example : ```{"device":888,"type":"analogValue", "instance":1, "property":"presentValue"}``` here logs values for the **presentValue** of the analogValue object with instance **1** of device id **888** (could be our own local device or another device in the network). | 
| **logInterval** | Interval in seconds to add new values in the trendlog buffer. If configured to **60**, it will take new samples every minutes. Only applies if the logging type is polling. | 
| **loggingType** | POLLING (**0**) or COV (**1**). Logs values at specific time intervals or on change of values. | 
| **recordCount** | It defines for **trendLog** objects the number of data points present in the record buffer.  | 
| **stopWhenFull** | It defines for **trendLog objects** wether the recording stops or continues when the buffer is full. | 
| **totalRecordCount** | It defines for **trendLog** objects the total number of recorded points since the process started (can be higher than the **bufferSize**). | 
| **bufferSize** | It defines for **trendLog** objects the maximum number of recorded values kept in the buffer (maximum number of data points in the trend plot). | 
| <b><u>SCHEDULE CATEGORY</u></b> | 
| **weeklySchedule** | Each day of the week has its own schedule that may be different from the schedule for other days. BACnet calls these weekly schedules. A weekly schedule is used every week throughout the year and represents "normal" operation. <details><summary>Example</summary><br>{<br>&nbsp;&nbsp;&nbsp;"monday":[<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"08:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":1<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"17:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":0<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;],<br>&nbsp;&nbsp;&nbsp;"tuesday":[<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"08:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":1<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;],<br>&nbsp;&nbsp;&nbsp;"wednesday":[<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"08:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":1<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"17:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":0<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;],<br>&nbsp;&nbsp;&nbsp;"thursday":[<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"08:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":1<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"17:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":0<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"19:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":1<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"23:30",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":0<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;],<br>&nbsp;&nbsp;&nbsp;"friday":[<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"08:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":1<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"17:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":0<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;],<br>&nbsp;&nbsp;&nbsp;"saturday":[<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"00:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":0<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;],<br>&nbsp;&nbsp;&nbsp;"sunday":[<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"10:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":1<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"17:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":0<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;]<br>}</details> | 
| **exceptionDays** | Exception days are days when you do not want the weekly schedule to operate, such as holidays. They can be defined as specific dates, ranges of dates, or by reference to a Calendar object.  <details><summary>Example</summary>[<br>&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"type":"date",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"year":2025,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"month":"january",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"date":1,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"day":"any",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"priority":8,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"schedule":[<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"00:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":1<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"13:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":0<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]<br>&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"type":"range",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"start_date":{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"date":1,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"day":"any",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"month":"january",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"year":2024<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"end_date":{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"date":"last",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"day":"any",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"month":"december",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"year":2024<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"priority":8,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"schedule":[<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"00:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":0<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"08:30",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":null<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"09:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":1<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"18:55",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":null<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]<br>&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"type":"weekAndDay",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"month":"any",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"week":"any",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"day":"monday",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"priority":8,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"schedule":[<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"04:30",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":1<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"11:00",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":0<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time":"21:30",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":null<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]<br>&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"type":"calendar",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"instance":1,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"priority":4<br>&nbsp;&nbsp;&nbsp;}<br>]</details> | 
| **effectivePeriod** | Defines the range of dates within which the Schedule object is active. | 
| **listOfObjectPropertyReferences** | List of objects and their properties that are updated by the schedule. | 
| **priorityForWriting** | Defines the priority at which the referenced attributes are commanded. The priority defined here corresponds to the Priority parameter of the Write Property service. **1** is the highest priority and **16** is the lowest.| 
| **dateList** | List of dates defined as entries to the **calendar** object. Each entry is either an individual date, range of dates, or month/week-of-month/day-of-week specification. If the current date matches any calendar entry, the Present Value is set to **1**. Should be used as a reference in the **schedule** object **exceptionDays** property. | 

## 3.3 Custom properties
<details>
<summary><b>Bacnet property ids full list for reference</b></summary>  
  
```C#
absenteeLimit:244
acceptedModes:175
accessAlarmEvents:245
accessDoors:246
accessEvent:247
accessEventAuthenticationFactor:248
accessEventCredential:249
accessEventTag:322
accessEventTime:250
accessTransactionEvents:251
accompaniment:252
accompanimentTime:253
ackRequired:1
ackedTransitions:0
action:2
actionText:3
activationTime:254
activeAuthenticationPolicy:255
activeCovSubscriptions:152
activeText:4
activeVtSessions:5
actualShedLevel:212
adjustValue:176
alarmValue:6
alarmValues:7
alignIntervals:193
all:8
allWritesSuccessful:9
allowGroupDelayInhibit:365
apduSegmentTimeout:10
apduTimeout:11
applicationSoftwareVersion:12
archive:13
assignedAccessRights:256
attemptedSamples:124
authenticationFactors:257
authenticationPolicyList:258
authenticationPolicyNames:259
authenticationStatus:260
authorizationExemptions:364
authorizationMode:261
autoSlaveDiscovery:169
averageValue:125
backupAndRestoreState:338
backupFailureTimeout:153
backupPreparationTime:339
baseDeviceSecurityPolicy:327
belongsTo:262
bias:14
bitMask:342
bitText:343
blinkWarnEnable:373
bufferSize:126
changeOfStateCount:15
changeOfStateTime:16
channelNumber:366
clientCovIncrement:127
configurationFiles:154
controlGroups:367
controlledVariableReference:19
controlledVariableUnits:20
controlledVariableValue:21
count:177
countBeforeChange:178
countChangeTime:179
covIncrement:22
covPeriod:180
covResubscriptionInterval:128
covuPeriod:349
covuRecipients:350
credentialDisable:263
credentialStatus:264
credentials:265
credentialsInZone:266
databaseRevision:155
dateList:23
daylightSavingsStatus:24
daysRemaining:267
deadband:25
defaultFadeTime:374
defaultRampRate:375
defaultStepIncrement:376
derivativeConstant:26
derivativeConstantUnits:27
description:28
descriptionOfHalt:29
deviceAddressBinding:30
deviceType:31
directReading:156
distributionKeyRevision:328
doNotHide:329
doorAlarmState:226
doorExtendedPulseTime:227
doorMembers:228
doorOpenTooLongTime:229
doorPulseTime:230
doorStatus:231
doorUnlockDelayTime:232
dutyWindow:213
effectivePeriod:32
egressActive:386
egressTime:377
elapsedActiveTime:33
entryPoints:268
enable:133
errorLimit:34
eventAlgorithmInhibit:354
eventAlgorithmInhibitRef:355
eventDetectionEnable:353
eventEnable:35
eventMessageTexts:351
eventMessageTextsConfig:352
eventState:36
eventTimeStamps:130
eventType:37
eventParameters:83
exceptionSchedule:38
executionDelay:368
exitPoints:269
expectedShedLevel:214
expiryTime:270
extendedTimeEnable:271
failedAttemptEvents:272
failedAttempts:273
failedAttemptsTime:274
faultParameters:358
faultType:359
faultValues:39
feedbackValue:40
fileAccessMethod:41
fileSize:42
fileType:43
firmwareRevision:44
fullDutyBaseline:215
globalIdentifier:323
groupMembers:345
groupMemberNames:346
highLimit:45
inactiveText:46
inProcess:47
inProgress:378
inputReference:181
instanceOf:48
instantaneousPower:379
integralConstant:49
integralConstantUnits:50
intervalOffset:195
isUtc:344
keySets:330
lastAccessEvent:275
lastAccessPoint:276
lastCredentialAdded:277
lastCredentialAddedTime:278
lastCredentialRemoved:279
lastCredentialRemovedTime:280
lastKeyServer:331
lastNotifyRecord:173
lastPriority:369
lastRestartReason:196
lastRestoreTime:157
lastUseTime:281
lifeSafetyAlarmValues:166
lightingCommand:380
lightingCommandDefaultPriority:381
limitEnable:52
limitMonitoringInterval:182
listOfGroupMembers:53
listOfObjectPropertyReferences:54
listOfSessionKeys:55
localDate:56
localForwardingOnly:360
localTime:57
location:58
lockStatus:233
lockout:282
lockoutRelinquishTime:283
logBuffer:131
logDeviceObjectProperty:132
logInterval:134
loggingObject:183
loggingRecord:184
loggingType:197
lowLimit:59
maintenanceRequired:158
manipulatedVariableReference:60
manualSlaveAddressBinding:170
maskedAlarmValues:234
masterExemption:284
maximumOutput:61
maximumValue:135
maximumValueTimestamp:149
maxActualValue:382
maxApduLengthAccepted:62
maxFailedAttempts:285
maxInfoFrames:63
maxMaster:64
maxPresValue:65
maxSegmentsAccepted:167
memberOf:159
memberStatusFlags:347
members:286
minimumOffTime:66
minimumOnTime:67
minimumOutput:68
minimumValue:136
minimumValueTimestamp:150
minActualValue:383
minPresValue:69
mode:160
modelName:70
modificationDate:71
musterPoint:287
negativeAccessRules:288
networkAccessSecurityPolicies:332
nodeSubtype:207
nodeType:208
notificationClass:17
notificationThreshold:137
notifyType:72
numberOfApduRetries:73
numberOfAuthenticationPolicies:289
numberOfStates:74
objectIdentifier:75
objectList:76
objectName:77
objectPropertyReference:78
objectType:79
occupancyCount:290
occupancyCountAdjust:291
occupancyCountEnable:292
occupancyExemption:293
occupancyLowerLimit:294
occupancyLowerLimitEnforced:295
occupancyState:296
occupancyUpperLimit:297
occupancyUpperLimitEnforced:298
operationExpected:161
optional:80
outOfService:81
outputUnits:82
packetReorderTime:333
passbackExemption:299
passbackMode:300
passbackTimeout:301
polarity:84
portFilter:363
positiveAccessRules:302
power:384
prescale:185
presentValue:85
priority:86
priorityArray:87
priorityForWriting:88
processIdentifier:89
processIdentifierFilter:361
profileName:168
programChange:90
programLocation:91
programState:92
propertyList:371
proportionalConstant:93
proportionalConstantUnits:94
protocolObjectTypesSupported:96
protocolRevision:139
protocolServicesSupported:97
protocolVersion:98
pulseRate:186
readOnly:99
reasonForDisable:303
reasonForHalt:100
recipientList:102
recordsSinceNotification:140
recordCount:141
reliability:103
reliabilityEvaluationInhibit:357
relinquishDefault:104
requestedShedLevel:218
requestedUpdateInterval:348
required:105
resolution:106
restartNotificationRecipients:202
restoreCompletionTime:340
restorePreparationTime:341
scale:187
scaleFactor:188
scheduleDefault:174
securedStatus:235
securityPDUTimeout:334
securityTimeWindow:335
segmentationSupported:107
serialNumber:372
setpoint:108
setpointReference:109
setting:162
shedDuration:219
shedLevelDescriptions:220
shedLevels:221
silenced:163
slaveAddressBinding:171
slaveProxyEnable:172
startTime:142
stateDescription:222
stateText:110
statusFlags:111
stopTime:143
stopWhenFull:144
structuredObjectList:209
subordinateAnnotations:210
subordinateList:211
subscribedRecipients:362
supportedFormats:304
supportedFormatClasses:305
supportedSecurityAlgorithms:336
systemStatus:112
threatAuthority:306
threatLevel:307
timeDelay:113
timeDelayNormal:356
timeOfActiveTimeReset:114
timeOfDeviceRestart:203
timeOfStateCountReset:115
timeSynchronizationInterval:204
timeSynchronizationRecipients:116
totalRecordCount:145
traceFlag:308
trackingValue:164
transactionNotificationClass:309
transition:385
trigger:205
units:117
updateInterval:118
updateKeySetTimeout:337
updateTime:189
userExternalIdentifier:310
userInformationReference:311
userName:317
userType:318
usesRemaining:319
utcOffset:119
utcTimeSynchronizationRecipients:206
validSamples:146
valueBeforeChange:190
valueSet:191
valueChangeTime:192
varianceValue:151
vendorIdentifier:120
vendorName:121
verificationTime:326
vtClassesSupported:122
weeklySchedule:123
windowInterval:147
windowSamples:148
writeStatus:370
zoneFrom:320
zoneMembers:165
zoneTo:321
```
</details>

In bacnet clients devices, it is possible to insert custom properties by  entering the property id and its datatype for encoding/decoding. The example below shows the insertion of one custom property with property id **85** (presentValue) and datatype **float**.

&nbsp;
<center>
<img src=/drivers/bacnet_14.png width=800/>
</center>

## 3.4 Priorities

The **priority array** is a special property that applies to all objects that are writeable by client devices such all object types ending with **Value** or **Output**. There are 16 priorities, 16 being the lowest. On restart, each slot in the array is set to a **null** (unused) state. When the command is received the BACnet device updates the slot in the Priority Array that corresponds to the commanded priority with the new value. The device continuously looks through the priority array of each commandable property and looks for the highest priority slot that is not **null**. It uses that value to update the Present Value. For example the following **priorityArray**:  **[null, null, null, null, null, null, null, 3, null, null, null, null, null, null, null, 1]** has the value **3** on priority 8 and the value **1** on priority **16**, so its actual **presentValue** is **3** (the one with the highest priority). To reset or empty a priority slot (set to NULL), it's required to send a command to the point to relinquish (give up control). This is like a normal write command, but with the specific **null** value and the priority to reset.

<details><summary><b>Priority Levels List</b></summary><table>
  <tbody>
    <tr><th align="center">&nbsp;&nbsp;&nbsp;Priority Level&nbsp;&nbsp;&nbsp;</th><th align="center" >Application</th></tr>
    <tr><td align="center">1</td>  <td align="center">    <b>Manual-Life Safety</b>        </td></tr>
    <tr><td align="center">2</td>  <td align="center">    <b>Automatic-Life Safety</b>     </td></tr> 
    <tr><td align="center">3</td>  <td align="center">    Available                        </td></tr>
    <tr><td align="center">4</td>  <td align="center">    Available                        </td></tr>
	<tr><td align="center">5</td>  <td align="center">   <b>Critical Equipment Control</b> </td></tr>
	<tr><td align="center">6</td>  <td align="center">   <b>Minimum On/Off</b>             </td></tr>
	<tr><td align="center">7</td>  <td align="center">   Available                         </td></tr>
	<tr><td align="center">8</td>  <td align="center">   <b>Manual Operator</b>            </td></tr>
	<tr><td align="center">9</td>  <td align="center">   Available                         </td></tr>
	<tr><td align="center">10</td> <td align="center">   Available                         </td></tr>
	<tr><td align="center">11</td> <td align="center">   Available                         </td></tr>
	<tr><td align="center">12</td> <td align="center">   Available                         </td></tr>
	<tr><td align="center">13</td> <td align="center">   Available                         </td></tr>
	<tr><td align="center">14</td> <td align="center">   Available                         </td></tr>
	<tr><td align="center">15</td> <td align="center">   Available                         </td></tr>
	<tr><td align="center">16</td> <td align="center">   Available                         </td></tr>
  </tbody>
</table></details>


### 3.4.1 Setting the write priority

By default when writing a value to objects supporting the **priorityArray** property the default priority defined in the gateway **"Default priority"** is used. 

However it is possible to write on any priority by wrapping the value into an object and defining the priority in the **"priority"** key, and the value in the **"value"** key as shown in the screenshot below for priority **8**.
&nbsp;
<center>
<img src=/drivers/bacnet_16.png/>
</center>

In order to write at another specific priority in a route, the **source value** transform function can be defined to wrap the value in an object and specify the priority. It can be done either using graphical blocks, 
&nbsp;
<center>
<img src=/drivers/bacnet_15.png/>
</center>

or directly as a *Javascript* function.

```javascript
function writeAtPriority8(v){
	return { 
    "priority" : 8,
    "value"    : v
  }
}
```
### 3.4.2 Reset a priority

In order to reset a priority, it is the same as writing a value except the value must be ```null``` (either the raw ```null``` value or the string ```"null"```). 

```javascript
{
	 "priority" : 8,
   "value"    : null
}
```

Here is below an example of a *Javascript* routing function writing at priority 8 and reseting the priority after 10 minutes.

```javascript

function resetAfter10min(v, source, destination, infos){
  var self = this;
  clearTimeout(infos.context.timeout)
  infos.context.timeout = setTimeout(function(){
    // no new value has been routed for 10 minutes, automatically
    // reset the priority.
    self.writeValue(destination, {
      	"priority" : 8,
      	"value"    : null
    },
  }, 1000*60*10)
    
  return {
		"priority" : 8
		"value" : v
  }  
}
```

Priorities can also be automatically reseted by specifying a delay in millesconds in the address **resetPriority** parameter has explained in the next section below 


## 3.6 Addresses parameters

The bacnet addresses are mainly defined by their address name and don't have many custom parameters.

|  Label | JSON Key | Description |
|---|---|---|
| Store value | remanent | This parameter is not specific to bacnet but general across all drivers and defines wether the last known value is stored or not on the permanent storage (disk) in case of reboot. By default the **present value**  and **statusFlags** properties are ```never``` stored (```false```) and other properties are ```always``` stored (```true```) upon changes. |
| DefaultPriority | defaultPriority | Only applies to the **presentValue** property and only lif the object supports the **priortyArray** property. Permits to define different writing default priorities on different bacnet objects. If this parameter is not defined,  then the default priority defined in the gateway parameters is taken instead. |
| ResetPriority | resetPriority    |  Only applies to the **presentValue** property and only if the object supports the **priortyArray** property. This parameter is a JSON object defining delays in milliseconds for each priority before reseting the priority. If no delay is defined, then the priority is never reset.  For example ```{"16" : 40000, "8" : 16000}``` defines a reset after 40 seconds when writing on the priority 16, and a reset after 16 seconds when writing on the priority 8. 


## 3.7 Addresses JSON examples

```json
{
	"alias": null,
	"name": "%bac:local/analogValue:1/presentValue",
  "description": null,
	"log": null,
	"json": {
		"remanent": false
	}
}
```
```json
{
	"alias": null,
	"name": "%bac:local/binaryValue:32/relinquishDefault",
	"description": null,
	"log": null,
	"json": {
		"remanent": true
	},
	"value_string": "0"
}
```
```json
{
	"name": "%bac:192.168.178.67/analogValue:3/objectName",
	"json": {},
	"value_string": "\"analogValue:3\""
}
```

