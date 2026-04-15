---
title: "Views"
description: "Unleash the power of dynamic addressing"
path: iot/views
---

The **views** feature permits to add alternative names to identify addresses. Those names are dynamic (programmatic) and can be automatically updated when some specific addresses or gateways parameters change. The views are useful in the context of reading / writing addresses in the [routes](/iot/routes), in the [logic module](/iot/logic), or more rarely from external applications using the [javascript API](https://api.weble.ch/).

In the IoT universal gateway, there is 3 different ways to identify addresses: 
- by **id** : the database internal integer identifier: ```#1```, ```#2```, ```#3```, ...
- by **name** : the address name, which is unique inside a given gateway. When two or addresses from different gateways have the same name, then it is possible to add the gateway name (or id) in the address name such as in ```myBacnetDevice¬%bac:local/analogValue:1```. The gateway name is separated from the address name by the ```¬``` symbol. If the universal gateway has only one gateway of a type (here BACnet), then the short format is sufficient and the gateway name does not need to be specified (e.g. ```%bac:local/analogValue:1```).
- by **views** : dynamic programmable identifiers covered in this article. A basic example of views are **aliases** (see the [aliases](/iot/logic#HEADER2_4_5) section of the logic module documentation). Aliases permit to define manually an alternative text identifier for each address.

The screenshot below shows examples of local bacnet addresses identified by **id** in blue, and by **name** in orange. An example of **view** is given in the next section.

<br>

<center>
<img src=/views/views_1.png width=600/>
  
<figcaption   style="line-height:0.8" align = "center"><b><sup><sub>Figure 1: examples of bacnet addresses by id (blue section) and name (orange section).</sub></sup></b></figcaption>
  
</center>

# 1. Bacnet view example

This section introduces **views** with a practical example on the bacnet driver.  As you can notice in Figure1, bacnet addresses name are technical and not very user friendly. The bacnet addresses naming scheme is described below. 

- The **first level** of the address is the prefix ```%bac:``` followed by the either ```%bac:local``` for the local bacnet addresses of the Universal IoT gateway, or the physical address of an other bacnet device such as ```%bac:192.168.1.98``` for BACnet IP or the mac id for bacnet MSTP such as ```%bac:3``` for device with mac address number ```3```.
- The **second level** of the address is the bacnet object type (```binaryInput```, ```binaryOutput```, ```binaryValue```, ```analogInput```, ```analogOutput```, ```analogValue```, ```multistateInput```, ... and so on) followed by ```:``` and the bacnet object instance id (unique integer by object types) such as (```1```, ```2```, and so on). 
- The **third level** is the bacnet property name, such as ```presentValue```, ```units```, ```description```, ```objectName```, and so on.

This addressing scheme above contains all the information for the driver to build the bacnet packets and communicate with other bacnet devices. It is good from an automation point of view and does not break if a bacnet object name is modified, but it is not very user friendly. Generally technicians prefer to see and work with a bacnet structure following the three levels below.

- **1. bacnet device name** : the textual name identifier configured on the bacnet device by the technicians.
- **2. bacnet object name** : the textual object name identifier configured on the bacnet device by the technicians.
- **3. bacnet property name** : same as above, the bacnet property name, such as ```presentValue```, ```units```, ```description```, ```objectName```, and so on.

The bacnet driver includes by conception a  **native view** called **bacnetName**, which permits to use the user friendly addressing scheme described above. The screenshot below shows how to display the list of the **views** from the web interface.

<br>

<center>
<img src=/views/views_2.png width=800/>
  
<figcaption   style="line-height:0.8" align = "center"><b><sup><sub>Figure 2: The views pannel permits to see all views (here native views "Alias", and "bacnetName") and wether the view is activated or not on for each gateway driver (here the bacnet gateway "myBacnetDevice"). </sub></sup></b></figcaption>
  
</center>

By defaults, **views** are not active. Each gateway can turn on and off its compatible **views**. Some views only applies to certain types of gateways, the **alias view** is available for all gateway types, but the **bacnetName view** is only available for bacnet gateways. In order to activate the **bacnetName view** on our demo bacnet named gateway **myBacnetDevice**, the gateway menu can be used as shown below. 

<br>

<center>
<img src=/views/views_3.png width=800/>
  
<figcaption   style="line-height:0.8" align = "center"><b><sup><sub>Figure 3: Activate or deactivate a view from the gateway menu. Here the bacnetName view is running (green background) and can be stopped by clicking on the highlighted "stop" button. </sub></sup></b></figcaption>
  
</center>


Once the view is activated, it can be seen from the gateway. Here the **bacnetName view** ressembles to what bacnet explorers usually display. 

<br>

<center>
<img src=/views/views_4.png/>
  
<figcaption   style="line-height:0.8" align = "center"><b><sup><sub>Figure 4: each view has its own tab/window, here the "bacnetName" view is displayed. The highlighted arrows shows that the bacnet device name, and bacnet object names are taken to compute the "Name" column of the view. Note that if the bacnet device name ("myBacnetDevice") is changed, all the view names affected are automatically updated accordingly. The same remark holds for the bacnet object names. </sub></sup></b></figcaption>
  
</center>

The view can be used to explore the bacnet devices and their objects more easily, but it can also be used to create routes between objects. By drag & dropping ```myBacnetDevice/objName```  onto ```myBacnetDevice/objName2``` a route is created between the 2 view identifiers and the present value of ```myBacnetDevice/objName``` is routed to the destination address ```myBacnetDevice/objName2```. When routing using views it is advised to first make sure that the view name will not be modified in the future.
<br>

<center>

<img src=/views/views_5.png width=500/>
<img src=/views/views_6.png/>
  
<figcaption   style="line-height:0.8" align = "center"><b><sup><sub>Figure 5: The route creation popup appears by drag & dropping the view name "myBacnetDeviceName/objName" on "myBacnetDeviceName/objName2". In the routes list, addresses identifiers coming from a view are displayed in the orange color (see "Source address" and "Dest. address" columns).  </sub></sup></b></figcaption>
  
</center>



# 2. Custom views

A custom view is a javascript function transforming each address of one gateway to its new view name (string). Custom views can be created from the **Views list** by clicking the **Insert view** button. 

![views_7.png](../assets/views/views_7.png)

A new view is created, it is named "newView", and on the right pannel it is possible to select the target driver / gateway type. Below the gateway driver of type "internal" is selected. The function here in the example replaces the first address name character (```$``` for internals) by the prefix ```%internal:```

![views_8.png](../assets/views/views_8.png)

<figcaption   style="line-height:0.8" align = "center"><b><sup><sub>Custom view creation window. The orange highlighted text field is used to specify the name of the view. The blue area on the right permits to select to which gateways / driver type the view can apply. The bottom green zone is the code editor for the view function.</sub></sup></b></figcaption>

![views_9.png](../assets/views/views_9.png)


<figcaption   style="line-height:0.8" align = "center"><b><sup><sub>Here the custom view named "newView" is activated and compared to the default view. It replaces the first character of the address name "$" with the string "%internal:". </sub></sup></b></figcaption>

The following code snippets below show the native views implementation of the **Alias view** and the **bacnetName view**. This code can be used as a starting point for new views creation.

```javascript
function alias (adr){
	return adr.alias
}
```
<figcaption   style="line-height:0.8" align = "center"><b><sup><sub>Javascript code of the native alias view. Each address has its own alias field. Note that this alias field, which is a string (text), can contain multiple aliases by separating them with the "¬" character.</sub></sup></b></figcaption>

```javascript
function bacnetName (adr, getAddress){
  var levels = adr.name.split("/")
	var parsed = {
		'device'		: levels[0].substring("%bac:".length),
		'type'			: levels[1] && levels[1].split(":")[0],
		'instance'	: levels[1] && levels[1].split(":")[1],
		'property'	: levels[2]
	}
	var devAdrName = "%bac:"+parsed.device
	var objAdrName = parsed.type ? devAdrName + "/" + parsed.type + ":" + parsed.instance : null
	var ret = null;
	if(objAdrName){
		var devAdr = getAddress(devAdrName)
		var propAdrName = parsed.property ? (objAdrName + "/" + parsed.property) : null
		var objNameAdr = getAddress(objAdrName + "/objectName")
		if(propAdrName){
			ret = {
				view : [devAdr  && devAdr.value && devAdr.value.name,objNameAdr  && objNameAdr.value, parsed.property],
				events : ['newValue '+ (adr.gateway_id + "¬" + devAdrName),'newValue '+ (adr.gateway_id + "¬" + objAdrName + "/objectName")]
			}
		}else{
			ret = {
				view : [devAdr  && devAdr.value && devAdr.value.name, objNameAdr && objNameAdr.value],
				events : ['newValue '+ (adr.gateway_id + "¬" + devAdrName), 'newValue '+ (adr.gateway_id + "¬" + objAdrName + "/objectName")]
			}
		}
	}else{
		ret = {
			view : [adr.value && adr.value.name],
			events : ['newValue ' + adr.id]
		}
	}
	if(ret.view.findIndex(e => !e) != -1){
		ret.view = null;
		return ret;
	}
  // Escape the normal slash character "/" by the special slash "∕".
	ret.view = ret.view.map(e => e.replace(/\//g,"∕")).join("/")
	
	return ret
}
```
<figcaption   style="line-height:0.8" align = "center"><b><sup><sub>Javascript code of the native bacnetName view. The second argument "getAddress" is a function that takes as argument an address name and returns (if it exists) the corresponding full address object. Also note that the "bacnetName" view function instead of returning only the computed name of the view as a string, also returns all the events that could trigger an update in the view name. To do so it returns a JSON object with the "view" and the "events" such as {"view" : "myBacnetDevice/objName2", "events" : ["newValue myBacnetDevice¬%bac:local", "newValue myBacnetDevice¬%bac:local/analogValue:2/objectName"]}. </sub></sup></b></figcaption>



# 3. Grouping of addresses

View identifiers are different from unique identifiers such as the address **id** or address **name** in the sense that a single view identifier can refer to multiple addresses, and a single address can have multiple view identifiers. If we have the table below, writing a value to the view identifier ```A``` effectively writes to two different addresses. 

<center>
<table width=490>
<tbody>
<tr>
  <td> 
    
 | address | view&nbsp;identifier |
|---|---|
| address_1 | ```A``` |
| address_2 | ```B``` |
| address_3 | ```A```,&nbsp;```B``` |
| address_4 |  <span style="color:lightGray">none</span> |
| address_5 | ```C``` |
  
  </td>
  <td> 
    

| view&nbsp;identifier | address |
|---|---|
| ```A``` | address_1,&nbsp;address_3 |
| ```B``` | address_2 |
| ```C``` | address_5 |
  
  </td>
 </tr>
</tbody>
</table>
<figcaption   style="line-height:0.8" align = "center"><b><sup><sub>View identifiers and addresses are not necessarily a one to one mapping. Addresses can have multiple view identifiers (or none), and a single view identifier can refer to multiple addresses.</sub></sup></b></figcaption>

</center>

This fact can be used to group together addresses of the same nature and perform group actions on those. For example if you have a KNX bus with group addresses ```1/2/3```, ```1/2/4```, ```1/2/5``` managing lights, it is possible to use the **alias view** and map these addresses to the single view identifier  ```KNX_LIGHTS```. If you do so, it becomes easy to turn **on** or **off** all the lights by writing a single **1** or **0** on the ```KNX_LIGHTS``` group identifier.






