---
title: "Routes"
description: "Describes the univseral (protocol agnostic) routing table and each of the routes parameters."
path: iot/routes
---

The routing table permits to transfer any type of serializable data (numerical values, strings, json objects, etc..) between all building automation and IoT protocols supported by the gateway software. Main standard open protocols are supported: KNX, Bacnet, Modbus, m-bus, MQTT, and more. The routing feature supports plain 1 to 1 routing between 2 addresses, but also more complex routing patterns detailed in this document. Due to the complex nature of universal/multi-protocol routing, advanced use cases often require basic programming skills.

<a href="#HEADER1">Chapter 1</a> introduces quickly the gateways and the routing table. It describes how to setup step by step a simple route through the user interface.

<a href="#HEADER2">Chapter 2</a> explains in details all the routes parameters. 

<a href="#HEADER3">Chapter 3</a> concludes with advanced routing examples using *JavaScript* and *regular expressions*. 

<h1 id="HEADER1" class="line">1.	Getting Started</h1>

This chapter is a beginner tutorial that shows how to route values between different protocols. It is assumed that the gateways (Modbus and Bacnet in this tutorial) are already configured and properly working. If needed please refer to the user manual for the gateways configuration.

## 1.1 The Gateways Pannel

The gateways pannel is the heart of the product, it permits to insert new gateways, many protocols are supported (KNX, MQTT, Modbus, Bacnet, Mbus, OPCUA, ADS, SMTP, ...) and new ones are regulary added into the software updates. The list of all gateways is displayed on the left pannel, and appears in green color if they are active and connected. By clicking on a gateway, it opens the selected gateway tab which lets you see and configure its addresses. There is no fixed limit in the number of gateways or addresses, although they do consume *RAM* and *CPU* ressources. At the bottom of the gateway list, there is a button `Routes list` which lets you open the routing table.

![routes_4.png](../assets/routes/routes_4.png)

## 1.2 Creating a Route with drag & drop

For beginners it is easy to create new routes by drag & dropping the source address on the destination address. To do so you source gateway tab (here the **modbus** tab) and your destination gateway tab (here the **bacnet** tab). It is possible to layout the tabs in two different pannels as shown in the screenshot  below, and then to drag your source address (here `%M1`) to your destination address (here `%bac:local/analogValue:1`).

![routes_5.png](../assets/routes/routes_5.png)

Once you the drag & drop is released, a popup window containing the route creation menu appears. From this menu, you can configure the different parameters of the route. Once your route is configured, you can click the **Save** button to validate the creation of the route, or the **Cancel** button to abort the operation.

![routes_6.png](../assets/routes/routes_6.png)

After creation, the route appears in the routing table. The routing table can contain any number of routes. In this example, the modbus register is simply routed to the bacnet analogValue object:
`%M1 → %bac:local/analogValue:1`

![routes_7.png](../assets/routes/routes_7.png)

## 1.3 The Routing Table

route parameters can be updated directly from the routing table (live updates)

![routes_8.png](../assets/routes/routes_8.png)

From the route context menu (right click), it is possible to delete the route, update the route (it opens the route update popup window), or duplicate the route. 
![routes_9.png](../assets/routes/routes_9.png)

The routes can be edited by selecting multiple routes (ticks on the **Name** column) and then by opening the **Selection** menu. It is useful to remove or update multiple routes at once (bulk updates).


![routes_10.png](../assets/routes/routes_10.png)

There is two main views for the routing table, the default **Live table**, and  the **Spreadsheet**. The spreadsheet is similar to **Microsoft Excel** spreadsheets and is useful to update multiple parameters at once, or to copy paste routes.

![routes_12.png](../assets/routes/routes_12.png)
![routes_13.png](../assets/routes/routes_13.png)


The **import** and **export** supports two file formats : `CSV` and `JSON`. From the export menu it is possible to export uniquely the selected routes, or all the routes. 

![routes_11.png](../assets/routes/routes_11.png)

Some technicians update their routing file with *Microsoft Excel* by importing and editing the `CSV` file. Once the work is finished, they can exort the file from *Excel* and then import it back into the device. The screenshot below shows the procedure to import the CSV data into *Excel*.

![routes_14.png](../assets/routes/routes_14.png)

The figure below is the `JSON` file generated when exporting the routes. This file format can be used for backups or by programmers to process the data in custom scripts.



```json
[
  {
    "name": "route example",
    "type": "value",
    "direction": "right",
    "disableDelay": "",
    "repeat": 0,
    "minimumDiff": 0,
    "buffer": 0,
    "active": true,
    "source": {
      "address": "%M1",
      "gateway": "modbus"
    },
    "destination": {
      "address": "%bac:local/analogValue:1",
      "gateway": "bacnet"
    },
    "id": "cf408b70-4e3d-454c-a16b-6d7b4a7c2fd8",
    "index": 0
  },
  {
    "name": "route example copy",
    "type": "value",
    "direction": "right",
    "disableDelay": "",
    "repeat": 0,
    "minimumDiff": 0,
    "buffer": 0,
    "active": true,
    "source": {
      "address": "%M1",
      "gateway": "modbus"
    },
    "destination": {
      "address": "%bac:local/analogValue:1",
      "gateway": "bacnet"
    },
    "id": "519fc9b8-b483-4d6b-b7de-8ef1e7edcaa5",
    "index": 1
  }
]
```



<h1 id="HEADER2" class="line">2.	Routes Parameters</h1>

Routes have several parameters described in this section. Main parameters are the source address, destination address, and direction of the routing. Source addresses listen to data-points change of values, and send those to the corresponding destination address. Routing can be performed from source to destination (default behaviour), reversed (destination to source), or bidirectional. Other parameters can be useful to transform the value before routing it, or to configure hysteresis to limit the traffic induced by frequent value updates. 

<h2 id="HEADER2_1" class="line">2.1	Name</h2>

A name can be configured for each route. It is an optional parameter that is used as a description. It has no functional implications. 

<h2 id="HEADER2_2" class="line">2.2	Type</h2>

There is 4 type of data/values that can be routed from a source address:
1.	The source address value: usual value point. For Modbus for example it could be the integer value contained in a register. 
2.	The source address status: each address has also a status, indicating if its data-point value is available or not. The status is often used to trigger alarms if there is a communication issue. Main statuses are
a.	`online`: means the source value is up to date and readable. 
b.	`offline`: means the driver process is not running, hence the source value is not up to date and readable.
c.	`pending`: means the driver process is starting, so the address is not ready yet.
d.	Other: driver depending error messages. Custom status are implemented depending each communication protocol. As an example, the Modbus protocol exposes Modbus specific error codes like `!timeout`, `!ILLEGAL_DATA_VALUE`, `!ILLEGAL FUNCTION`, etc…

Based on the value, and status, there is 4 types of possible routes: 
1.	**value** : normal routes, the values are routed from one address to another. It is possible to change the direction of the routing.
2.	**status** : satus routes are routing a source address status, to a destination address value. This is useful to detect communication issues on an address, and trigger some events / alarms by writing a value to another protocol / device. As an example you could listen a Modbus status address, and if there is an error, send an alarm on Bacnet, or write a Bacnet object. Because the status is always read-only, the routing cannot be reversed or bidirectional: it is always routing a source status to a destination value. A detailed use case is described at <a href="#HEADER3_2">section 3.2</a>.
3.	**value/status** : in this case, both the source address value and source address status are triggering the route. Like for status routes, the direction of the routing cannot be changed. It is always routing from source to destination. The routed object encapsulates both the value and the status.
```javascript
{
		"value" : 33,
    "status" : "online"
}
```
4. **gateway status** : this is a special type of route which does not require a source address to be defined. Instead this route is automatically triggered when the **source gateway status** is updated to one of the following strings : `disconnected`, `pending`, `connecting`, or `connected`.

<h2 id="HEADER2_3" class="line">2.3	Source Gateway</h2>

For each route, it is possible to precise the source gateway. If a device is running multiple gateways of the same protocol (e.g. 4 Modbus masters connecting to 4 different slaves), the system may end up with 4 occurrences of the same address name. In such cases the source gateway can be specified in the route. So if you have 4 Modbus masters, you would be able to select the correct one. (Note that the routes are not always 1-1 mappings. If the source gateway is left empty, all matching addresses trigger the route. For advanced use cases, instead of selecting a single gateway, or all gateways by leaving the field empty, it is also possible to use a *regular expression* or a *JavaScript* function to select a subset of matching gateways.)

<h2 id="HEADER2_4" class="line">2.4	Source Address</h2>

The source address parameter defines the address that triggers the routing by listening new value changes on it. It can either be a single fixed address defined by its address name (simple case), or multiple addresses matching a pattern like a regular expression. All possible types of source address definition are listed below:
1.	Single address numerical identifier. The address is identified with its internal id. This unique id is generated automatically by the system at address creation. Usually it is advised to use the address name instead. 
2.	Single address name. It is the usual way to design a single address. The address name is unique within its gateway, but if there is multiple gateways running the same protocol, it is possible to have colliding address names. To avoid this situation, the source gateway (<a href="#HEADER2_3">section 2.3</a>) can be specified. 
3.	Multiple addresses using a regular expression (Regex) pattern. This permits to have n-1 and n-m mappings. The route is triggered by all source addresses matching the regular expression (it lists all system addresses and test the regular expression against each address name). It permits to route multiple addresses with a single route. The computation of the destination address mapping is done using the pattern defined by the JavaScript string replace method  (see use case at <a href="#HEADER3_1">section 3.1</a>).
4.	JavaScript function pattern. With the online code editor, it is possible for programmers/advanced users to define a function that filters which addresses are triggering the route or not. Here is an example of a destination address function: 

```javascript
function isSource(adrName, adrId, adr, info){
	// first argument is the name of the address,
  // second argument is the numerical id of the address,
  // third argument is the full address object.
  // last argument is additional info about the route and its context.
  // returns to accept an address, or false to reject it.
  if(adrName.startsWith("%M300")){
  	// accepts all modbus register starting with "%M300"
    // it could include %M300, %M3000, %M3001, %M30000, etc...
    return true
  }else{
  	// rejects the address: it will never trigger the route.
    return false
  }
}
```

<h2 id="HEADER2_5" class="line">2.5	Source Value</h2>

The source value field has 2 main use cases that can be combined together:
1.	Conditional routing by filtering values that should not be routed. 
2.	Transformation of the value before writing it to the destination address.

If the field is left empty, then the original value is simply routed without alterations. When defined, it can take the following forms:

1.	**Constant** : the source address value is replaced (overwritten) by a constant fixed value. This constant can be a binary, a numerical value, a string, or a `JSON` object. 
2.	**Address** : the source address value is replaced by the present value of another address (such as `%M3` or `%bac:local/analogValue:2`).
3. 	**Blockly diagram** : the  [Blockly page](/iot/blockly)  describes how to use block diagrams to design routing functions without having programming language skills. The diagram below simply divides the routed value by *100* (unit conversions).
![blockly_3.png](../assets/blockly/blockly_3.png)
4.	**JavaScript function** : in this case the source is a function that takes as parameter the routed value, process it, and returns the new transformed value. If the function returns nothing, the routing is aborted (conditional routing). Here is below a function that doesn’t route values smaller or equal to 0, and multiple by 2 values greater than 0 (it means that a source value of 2 becomes 4 at the destination, and so on). 

```javascript
function functionXYZ(newValue, sourceAddress, destinationAddress, info){
	// first argument is the new value being routed,
  // second argument is the source address object,
  // third argument is the destination address object,
  // last argument contains additional info about the route and its context.
  
  if(newValue > 0){
    // if the routed value is greater than 0
    return newValue * 2 //returns the routed value multiplied by 2.
  }else{
    // if the routed value is smaller or equal to 0
    return null // returns nothing => cancels the route execution.
  }
}
```

Note that functions can be stored in a gateway of type **internal** in addresses starting with `$` as such as `$functionXYZ`. To ensure that your function is not lost after a device reboot, it is needed to set the address **Store Value** parameter to **always**. Once the function is stored inside the address, it can be used in multiple routes by writing the name of the address (`$functionXYZ`) in the route **source value** parameter. 

![routes_2.png](../assets/routes/routes_2.png)

![routes_3.png](../assets/routes/routes_3.png)


The source value is only used when the routing direction is from source to destination (see <a href="#HEADER2_6">next section 2.6</a>). Note that reversed routing (from destination to source) uses the opposite parameter **Destination Value** (<a href="#HEADER2_9">section 2.9</a>).



<h2 id="HEADER2_6" class="line">2.6	Direction</h2>

When the route type (<a href="#HEADER2_2">section 2.2</a>) is value, you can choose the route direction. The default direction is from source to destination. The following directions are possible:
1. **right** (→). This is the default, normal routing from source to destination. 
2. **left** (←). This is the reversed routing from destination to source. 
3. **bidirectional** (↔). This is bidirectional routing. Values are routed in both ways. This routing mode, depending on the protocols / situations, can generate ping pong loops. To avoid the loops, the Disable Delay (<a href="#HEADER2_11">section 2.11</a>) and Minimum Difference (<a href="#HEADER2_12">section 2.12</a>) parameters are useful.
4. **bidirectional initialize with source** (⇄). Bidirectional but guarentees to route from source to destination for the first route execution. 
5. **bidirectional initialize with destination** (⇆). Bidirectional but guarentees to route from destination to source for the first route execution. 

When the route type is **status** or **value/status**, the route direction is forced to **right** (→). It is due to the address status being a read-only property.

<h2 id="HEADER2_7" class="line">2.7	Destination Gateway</h2>

Same as Source Gateway (<a href="#HEADER2_3">section 2.3</a>), but applied to the destination address gateway. As an example, it is useful when routing Modbus register `%M100` of a given Modbus gateway **modbusGwA**, to Modbus register `%M100` of another Modbus gateway **modbusGwB**. In this scenario the source and destination addresses share the same name (`%M100`), so specifying which gateway is the source or destination is important.  Here the source gateway would be defined in the route as **modbusGwA**, and the destination gateway as **modbusGwB**. 

<h2 id="HEADER2_8" class="line">2.8	Destination Address</h2>

The destination address is the data-point to which the routed value is written/sent.  It can either be a single fixed address defined by its address name (simple case), or multiple addresses matching a pattern. All possible types of destination address definition are listed below: 
1.	**address numerical identifier** : the address is identified by its internal id. This unique id is generated automatically by the system at address creation. Usually it is advised to use the address name instead. 
2.	**address name** : the address is identified by its textual label. The address name is unique within its own gateway. If there is multiple gateways running on the same protocol, it is possible to have colliding addresses names. If multiple addresses have the same name, the correct destination gateway (<a href="#HEADER2_7">section 2.7</a>) should be specified in the route. 
3.	**addresses names computed by the replace pattern** : this option needs to have the source address to be defined as a **regular expression**. The computation of the destination address mapping is done using the pattern defined by the *JavaScript* string replace method. (See use case <a href="#HEADER3_1">section 3.1</a>). 
4.	**JavaScript function** : it is possible for programmers to define a function that maps a given source address to a destination. The function returns the identifier of the destination address (or an array of identifiers if the source is mapped to multiple destinations). See examples below.
```javascript
function sourceToDestination(srcName, srcId, src, info){
	// first argument is the source address name,
  // second argument is the source address numerical id,
  // third argument is the full source address object,
  // last argument contains additional info about the route and its context.
  
  if(srcName == "%M100"){
    	return "%M200" // maps source %M100 to destination %M200.
  }else{
   		return "%M0" // maps all other sources to destination %M0.
  }
}
```
```javascript
// same mapping as example above, but implemented using nested functions.

function sourceToDestination2(srcName, srcId, src, info){
	// Instead of returning the destination address identifier, it is possible
  // to return a boolean function that checks each destination candidates.
  return function booleanCheck(destName, destId, dest){
		return (srcName == "%M100" && destName == "%M200") || destName == "%M0"
  }
}
```

<h2 id="HEADER2_9" class="line">2.9	Destination Value</h2>

The **destination value** parameter is equivalent to the **source value** (<a href="#HEADER2_5">section 2.5</a>) parameter, but used only when the route is executed in the reversed direction, from **destination to source**. When routing in the normal direction from **source to destination**, the **source value** parameter is used instead. Note that the **destination value** parameter can only apply if the route direction (<a href="#HEADER2_6">section 2.6</a>) is left (←) or bidirectional.

<h2 id="HEADER2_10" class="line">2.10 Repeat</h2>


The **repeat** parameter permits to regularly (every *x* milliseconds) re-trigger / re-execute automatically the route when the source value does not change regularly. It guarentees that the destination address is written at least every *x* milliseconds. Note that if there is a communication failure on the destination gateway, the protocol driver process is restarted and retries to establish the connection. Once the gateway is connected, routes are automatically refreshed and executed. So it is not necessary to configure the repeat parameter for this use case.

<h2 id="HEADER2_11" class="line">2.11 Disable Delay</h2>

Once a route is triggered and executed, it can be deactivated for a small duration like 100 milliseconds. It means that when the route is executed and the destination address written, potential new values coming from the source will be ignored during 100 *ms*. This permits to limit excessive traffic (CPU & network usage) and prevent potential routing loops.


<h2 id="HEADER2_12" class="line">2.12 Minimum Difference</h2>

The **minimum diff** parameter permits to define a hysteresis threshold for routing numerical values. This concept is the same as the *BACnet* change-of-value (COV) increment. Assuming that the minimum difference is set to 0.1, then the source value must vary by an increment superior to 0.1 to be routed to destination. Small routed value variations are ignored. Using this parmater can be can be a good strategy to decrease the CPU and network usage. 

<h2 id="HEADER2_13" class="line">2.13 Buffer</h2>

The **buffer** parameter is hidden by default. In case of communication issues with the destination gateway, the routing will fail until reconnection. By specifying a buffer size, it guarentees that the last *x* messages / values sent by the source address will be kept in memory and transmitted in order to their destination once the communication is re-established.

<h1 id="HEADER3" class="line">3. Advanced Routing Examples</h1>

This chapter focuses on advanced routing examples. Note that simple routes can be easily configured using the web interface by drag & dropping an address on another, as shown in chapter 1.

<h2 id="HEADER3_1" class="line">3.1 Regular Expression Route</h2>

This section demonstrates how to route multiple Bacnet objects to OPC UA with a single route. To achieve it, a regular expression is used. Regular expression is a simple language/parser which permits to describe, capture, and replace patterns in any string of characters. In this use case it is used to identify matching source addresses, and transform each matching source address to the proper destination address. For a comprehensive description, please refer to [Javascript regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions).
The following paragraph shows how to configure the route to map all Bacnet analog values properties to an OPC UA tree structure. 
Route configuration:  	
1.	**Source address regex** :  `\%bac:local\/analogValue:(\d)\/(.*)`. This regex matches all Bacnet analog values properties. The regex above include 2 capturing groups: `(\d)\/(.*)`. The first one captures the Bacnet object instance number (1,2,3, ...) , and the second one the Bacnet property name (presentValue, objectName, description, ...). The capture groups can be used to determine the corresponding destination address. The below address names are matching the regex. A change of value in any of the matching addresses will trigger the route. The figure below shows some addresses that matches the regular expression.
```j
%bac:local/analogValue:1/presentValue
%bac:local/analogValue:1/objectName
%bac:local/analogValue:1/description
%bac:local/analogValue:1/…
%bac:local/analogValue:2/…
%bac:local/analogValue:3/…
```

2.	**Destination address string (replace pattern)** : `%opc/analogValue/$1/$2`
The prefix `%opc` of the destination address indicates that it is an OPC address. The `$1` pattern refers to the first capturing of the source address regex, which is the bacnet object instance number. The `$2` pattern refers to the second capturing group, which is the bacnet property name. Each destination address is computed by the route using the [JavaScript String replace function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace). The figure below shows some mapping examples.
```j
%bac:local/analogValue:1/presentValue   -> %opc/analogValue/1/presentValue
%bac:local/analogValue:1/objectName     -> %opc/analogValue/1/objectName
%bac:local/analogValue:2/presentValue   -> %opc/analogValue/2/presentValue
%bac:local/analogValue:[instance]/[prop] -> %opc/analogValue/[instance]/[prop]
```

<h2 id="HEADER3_2" class="line">3.2 Status Route For Alerts</h2>

This section demonstrate how to create a route able to detect communication issues on a Modbus register and to trigger an email alert (SMTP driver). 

For this use case we will have to use a route of type **status** (<a href="#HEADER2_2">section 2.2</a>). The status is interesting to trigger alerts when a given address is not responding or in faulty state. There exists 3 main address statuses: `offline`, `pending`, and `online`. The Modbus driver also emits Modbus specific errors such as `!timeout`, `!ILLEGAL_FUNCTION`, `!ILLEGAL_DATA_VALUE`, ... .These specific errors can be used to detect configuration or communication issues and they start with the exclamation mark `!`.

Now let’s assume that the gateway device is acting as a Modbus RTU master. The master  is gathering multiple values from different Modbus slaves. Each Modbus slave has a slave id. This id can be specified in the Modbus master address: `%M1-100` represents the holding register number **100** of the slave with id **1**. `%M2-100` represents the same register number, but on the slave **2**.  If one of the slaves has a problem, its addresses status will emit the error. The route receives the status changes, checks if it is an error, and eventually sends an email alert stating that the concerned Modbus slave is not responding. 

The route configuration for such use case is the following: 

1.	**Type**. The route type must be specified to **status**. 
2.	**Direction**. The direction is **right** (→).
3.	**Source Address**. For simplicity, a single `%M1-100` Modbus register address (Modbus slave 1) is used. Note that a regex could be used to have a single route covering all the slave statuses.
4.	**Destination Address**. A single email address (SMTP driver) **alert@weble.ch** is configured.  
5.	**Source Value**. The function returns the email text to be sent when the status indicates an error. If the status is normal, nothing is returned by the function and no email is sent.  
```javascript
function statusToEmail(status, src){
 	if(status == "online" || status == "pending" || status == "offline"){
    //those are normal statuses sent when the modbus master is (re)starting.
    return; // returns nothing => cancels the route execution.
  }else{
   	//there is a modbus communication issue such as timeout
    return "Modbus communication problem with address " + src.name + "\n"+
      		 "Error : " + status
  }
}
```

<h2 id="HEADER3_3" class="line">3.3	Bacnet Object to MQTT JSON</h2>

The following example will demonstrate how to route a full **Bacnet** object with some of its properties into **MQTT** `JSON` messages. **MQTT** messaging protocol is lightweight and often used in IoT applications, like Amazon IoT cloud, Google IoT cloud, and other companies services.
The route will convert a **Bacnet** analogValue object presentValue, objectName, and units, to the following `JSON` format: 
 
```json
{
	"properties" : {
		"objectName" : "BTU DELTA TEMP",
		"unit"			 : "degreesCelsius"
  },
  "value" : 3,
  "timestamp" : "2023-10-28 18:49:39"
}
```
Note that a timestamp is added to the `JSON`. It corresponds to the date & time of the routing (when the analogValue object presentValue changes and triggers the route).
Route configuration:
1.	**Source Address** : `%bac:local/analogValue:1` is the source address. It is a single local Bacnet object (the bacnet device is the weble gateway itself) of type analogValue. The value emitted on this address is the bacnet presentValue.
2.	**Destination Address** :  `%mqtt:analogValue_1` is the single destination MQTT topic. (The MQTT address datatype must be configured as **json** for serialization.) 
3.	**Source Value**. The transform function is triggered whenever the Bacnet object present-value changes. The object name and units are stored in its children: `%bac:local/analogValue:1/objectName`, and  `%bac:local/analogValue:1/units`. These properties can be accessed in the route using our gateways API: https://api.weble.ch/module-core_gateways.html. The source value transform function is bound to the API (it means that the JavaScript “this” keyword refers to the API object).

```javascript
function bacnetToJson(value, sourceAddress, destinationAddress){
  // value here is the bacnet object presentValue
  var gwId = sourceAddress.gateway_id //get the bacnet gateway id.
  var boa  = sourceAddress.name //e.g. %bac:local/analogValue:1

  // get the bacnet object properties, those are stored in children
  // addresses. Those can be fetched using the gateway api (this).
  // https://api.weble.ch/module-core_gateways.html
  var objectName = this.getAddress({
    gateway_id:gwId, 
    name : boa + "/objectName
  }).value

  var objectUnit = this.getAddress({
    gateway_id:gwId, 
    name : boa + "/units
  }).value
  
  
  return {
   	 "properties" : {
      	"objectName" : objectName,
        "unit" : objectUnit
     },
    "value" : value,
    "timestamp" : new Date().toLocaleString() //adds a timestamp
  }
}
```





