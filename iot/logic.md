---
title: "Logic Module"
description: "Programmable visual logical circuits"
path: iot/logic
---

The logic module, by the elaboration of simplified logic circuits, is a powerful tool that lets you program the **universal IoT gateway** as a **PLC** (Programmable Logic Controller). There is no fixed hard limits in terms of logic gates and number of circuits. With the aid of our interface web, it is easy to construct circuits which perform complexe operations / interactions between different IoT/building automation protocols. The example below ( <a href="#FIGURE_1">Figure 1</a> ) illustrates how a simple task can be performed easily without requiring prior knowledge in computer programming.

&nbsp;

<center>
<figure>

  <img id="FIGURE_1" src="../assets/logic/logic_1.png" width="600">

  <figcaption   style="line-height:0.8" align = "center"><b><sup><sub>Figure 1: an email alert containing the text « Storm Alert » is automatically sent when the wind speed measured by the anemometer circulating on the KNX group address KNX 0/2/0 exceeds 30 m/s</sub></sup></b></figcaption>

</figure>
  </center>

&nbsp;

Main functionalities offered by the logic module : 
-	Edition/Import/Export of logic circuits for automatisms (recurring actions).
-	Design visual event based interactions between different building automation protocols / field buses (**KNX**, **Modbus**, **SMTP**, **BACnet**, **MQTT**, **ADS**, etc...).
- Task scheduling, using a simple date like format or using a **CRON** (linux format for task scheduling).
- Powerful custom **JavaScript** coding for developers using the **programmable gate** and the universal IoT gateway **API**.

This manual is divided in two main chapters, first a quick introduction to the logic module web interface to get started, followed by a complete explanation of the logic circuits and their operations.


**Table of content :**

-	<a href="#HEADER1">1. Getting started</a>

-	<a href="#HEADER1">2. Logic circuits</a>
	- <a href="#HEADER2_1">2.1 Gates</a>
		-	<a href="#HEADER2_1_1">2.1.1 Standard Logic Gates</a>
		-	<a href="#HEADER2_1_2">2.1.2 Extended Logic Gates</a>
		-	<a href="#HEADER2_1_3">2.1.3 Triggers</a>
		-	<a href="#HEADER2_1_4">2.1.4 Actuators</a>
		-	<a href="#HEADER2_1_5">2.1.5 Flow Controllers</a>
		-	<a href="#HEADER2_1_6">2.1.6 Other Gates</a>
	- <a href="#HEADER2_2">2.2 Links</a>
		-	<a href="#HEADER2_2_1">2.2.1 Memory Links</a>
		-	<a href="#HEADER2_2_2">2.2.2 Passive Memory Links</a>
		-	<a href="#HEADER2_2_3">2.2.3 Consumable Links</a>
		-	<a href="#HEADER2_2_4">2.2.4 Synchronization</a>
	- <a href="#HEADER2_3">2.3 Values</a>
		-	<a href="#HEADER2_3_1">2.3.1 Numbers</a>
		-	<a href="#HEADER2_3_2">2.3.2 Strings</a>
		-	<a href="#HEADER2_3_3">2.3.3 Arrays</a>
		-	<a href="#HEADER2_3_4">2.3.4 Inversion of the values</a>
	- <a href="#HEADER2_4">2.4 Addresses</a>
		-	<a href="#HEADER2_4_1">2.4.1 KNX group addresses</a>
		-	<a href="#HEADER2_4_2">2.4.2 KNX physical addresses</a>
		-	<a href="#HEADER2_4_3">2.4.3 Modbus addresses</a>
		-	<a href="#HEADER2_4_4">2.4.4 Internal addresses</a>
		-	<a href="#HEADER2_4_5">2.4.5 Aliases</a>
	- <a href="#HEADER2_5">2.5 Advanced Functionalities</a>
		-	<a href="#HEADER2_5_1">2.5.1 Advanced Mode</a>
		-	<a href="#HEADER2_5_2">2.5.2 Task Scheduling</a>
		-	<a href="#HEADER2_5_3">2.5.3 Advanced Expressions</a>
		-	<a href="#HEADER2_5_4">2.5.4 Programmable Gate</a>
    
<h1 id="HEADER1" class="line">1.	Getting started</h1>

The following serie of screenshots is a quick tutorial that shows in a step by step manner how to use the interface to create a new logic circuit. In this tutorial a counter incrementing its value every 10 seconds is implemented. The counter value is stored in the internal address ```$counter```, so to make the circuit work without errors it is necessary to first insert a **gateway** of type **internal**, and then start it (refer to the [gateways introduction page](./gateways.md)  for this preliminary step).

![logic_86.png](../assets/logic/logic_86.png)

![logic_87.png](../assets/logic/logic_87.png)

![logic_88.png](../assets/logic/logic_88.png)

![logic_89.png](../assets/logic/logic_89.png)

![logic_90.png](../assets/logic/logic_90.png)

![logic_91.png](../assets/logic/logic_91.png)

![logic_92.png](../assets/logic/logic_92.png)

![logic_93.png](../assets/logic/logic_93.png)


<h1 id="HEADER2" class="line">2.	Logic circuits</h1>

The *Weble* circuits are an extension of standard logic circuits. They take and extend their functionalities by using simple but effective mechanisms. 

The circuits are composed of gates ( <a href="#HEADER2_1">Section 2.1</a> ) connected together by directional links ( <a href="#HEADER2_2">Section 2.2</a> ), carrying values ( <a href="#HEADER2_3">Section 2.3</a> ) and hence triggering the execution. 

The interaction with the sensors and the actuators of the KNX bus or the digital inputs /outputs (GPIO) are done through an address system ( <a href="#HEADER2_4">Section 2.4</a> ). 

The advanced applications are showed on the last section of this chapter ( <a href="#HEADER2_5">Section 2.5</a> ). Their utilization requires some programmation skills, but allows to solve any use case.


<h2 id="HEADER2_1" class="line">2.1	Gates</h2>

The circuits include around twenty different gates ( <a href="#TABLE_1">Table 1</a> ), each having several configurable parameters. This flexibility of configuration allows to easily create complex automatisms. 
The gates are divided into the following categories :
- **Logic gates** :
	- **Standard logic gates** ( <a href="#HEADER2_1_1">Section 2.1.1</a> ) : basic logic functions as OR/AND.
	- **Extended logic gates** ( <a href="#HEADER2_1_2">Section 2.1.2</a> ) : logic functions which can handle more than boolean values (<span style="color:#FF4500">1</span>/<span style="color:#FF4500">0</span>) such as numerical values (e.g. <span style="color:#FF4500">1.234</span>) and text.

- **Triggers** ( <a href="#HEADER2_1_3">Section 2.1.3</a> ) : the triggers wait the realization of an event to start the execution of actions. Moreover, they allow to perform scheduled tasks or to capture telegrams passing on the KNX bus.

- **Actuators** ( <a href="#HEADER2_1_4">Section 2.1.4</a> ): the actuators allow performing concrete actions as writing on the KNX bus and sending SMS and/or emailing alerts.

- **Flow controllers** ( <a href="#HEADER2_1_5">Section 2.1.5</a> ) : the flow controllers act as referrals, helping to control and synchronize the execution flows on the circuit.

- **Other gates** ( <a href="#HEADER2_1_6">Section 2.1.6</a> ) : this last category includes annotations (visual and informative effects) and more advanced gates as the programmable gate ( <a href="#HEADER2_5_4">Section 2.5.4</a> ).

&nbsp;

<center>
<span id="TABLE_1"></span>
  
|Gates by Groups  |      |      |      |      |
|------|------|------|------|------|
| **Logic gates**  |   ![logic_2.png](../assets/logic/logic_2.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>AND</sub></sup></b></figcaption>   |    ![logic_3.png](../assets/logic/logic_3.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>OR</sub></sup></b></figcaption>      |  ![logic_4.png](../assets/logic/logic_4.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>XOR</sub></sup></b></figcaption>   |  ![logic_5.png](../assets/logic/logic_5.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>NOT</sub></sup></b></figcaption>   |
|      |  ![logic_6.png](../assets/logic/logic_6.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Constant</sub></sup></b></figcaption>    |    ![logic_7.png](../assets/logic/logic_7.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Calculus</sub></sup></b></figcaption>       |  ![logic_8.png](../assets/logic/logic_8.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Expression</sub></sup></b></figcaption> |   |
|  **Triggers**    |  ![logic_9.png](../assets/logic/logic_9.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Address</sub></sup></b></figcaption>    |      ![logic_10.png](../assets/logic/logic_10.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Timer</sub></sup></b></figcaption>      |  ![logic_11.png](../assets/logic/logic_11.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Receiver</sub></sup></b></figcaption>   |   |
|  **Actuators**    |  ![logic_12.png](../assets/logic/logic_12.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Write</sub></sup></b></figcaption>    |      ![logic_13.png](../assets/logic/logic_13.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Read</sub></sup></b></figcaption>     |  ![logic_14.png](../assets/logic/logic_14.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Emitter</sub></sup></b></figcaption> |   |
|  **Flow Controllers**    |  ![logic_15.png](../assets/logic/logic_15.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Join</sub></sup></b></figcaption>    |      ![logic_16.png](../assets/logic/logic_16.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Split</sub></sup></b></figcaption>     |  ![logic_17.png](../assets/logic/logic_17.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Switch</sub></sup></b></figcaption> |    ![logic_18.png](../assets/logic/logic_18.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Output Selection</sub></sup></b></figcaption> |
|    |  ![logic_19.png](../assets/logic/logic_19.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Input Selection</sub></sup></b></figcaption>    |      ![logic_20.png](../assets/logic/logic_20.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Filter</sub></sup></b></figcaption>     |  ![logic_21.png](../assets/logic/logic_21.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Delay</sub></sup></b></figcaption> |    ![logic_22.png](../assets/logic/logic_22.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Buffer</sub></sup></b></figcaption> |
|  **Other Gates**    |  ![logic_23.png](../assets/logic/logic_23.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Group</sub></sup></b></figcaption>    |      ![logic_24.png](../assets/logic/logic_24.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Fusion</sub></sup></b></figcaption>     |  ![logic_25.png](../assets/logic/logic_25.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Scission</sub></sup></b></figcaption> |  ![logic_26.png](../assets/logic/logic_26.png)<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Programmable</sub></sup></b></figcaption> |

<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Table 1: overview by categories of all available gates.</sub></sup></b></figcaption>

</center>


<h3 id="HEADER2_1_1" class="line">2.1.1	Standard Logic Gates</h3>

The standard logic gates are the graphical representation of basic logic functions. Performing these logic operations, you can check whether some conditions have been filled before initiating an action.

Traditionally, in the Boolean algebra, both input and output data can only have two values : <span style="color:#FF4500">1</span>/<span style="color:#FF4500">0</span>. <a href="#TABLE_2">Table 2</a> presents the gates AND, OR, and exclusive OR as well as their truth tables, describing the output value according to the input values. 

As you can notice on <a href="#FIGURE_2">Figure 2</a>, it is possible to reverse the inputs and outputs of these gates as well as include additional inputs.


  
<center>

<span id="TABLE_2"></span>
| Logic Function | European Style | American Style |  Truth table 
|---|---|---|---|
| AND (n → <b><span style="color:#FF4500">1</span></b>) <figcaption style="line-height:0.8"><b><sup><sub><br>Outputs <b><span style="color:#FF4500">1</span></b> only if all inputs equals <span style="color:#FF4500">1</span>.</sub></sup></b></figcaption>| ![logic_27.png](../assets/logic/logic_27.png) | ![logic_28.png](../assets/logic/logic_28.png)  | <b><sup><sub><table><td>a</td><td>b</td><td>s</td></tr><tr style="color:#FF4500"><td>0</td><td>0</td><td>0</td></tr><tr style="color:#FF4500"><td>0</td><td>1</td><td>0</td></tr><tr style="color:#FF4500"><td>1</td><td>0</td><td>0</td></tr><tr style="color:#FF4500"><td>1</td><td>1</td><td>1</td></tr></table></sub></sup></b> | 
| OR (n → <b><span style="color:#FF4500">1</span></b>) <figcaption style="line-height:0.8"><b><sup><sub><br>Outputs <b><span style="color:#FF4500">1</span></b> only if at least one of the inputs equals <b><span style="color:#FF4500">1</span>.</b></sub></sup></b></figcaption>| ![logic_29.png](../assets/logic/logic_29.png) | ![logic_30.png](../assets/logic/logic_30.png)  | <b><sup><sub><table><td>a</td><td>b</td><td>s</td></tr><tr style="color:#FF4500"><td>0</td><td>0</td><td>0</td></tr><tr style="color:#FF4500"><td>0</td><td>1</td><td>1</td></tr><tr style="color:#FF4500"><td>1</td><td>0</td><td>1</td></tr><tr style="color:#FF4500"><td>1</td><td>1</td><td>1</td></tr></table></sub></sup></b> | 
| XOR (n → <b><span style="color:#FF4500">1</span></b>) <figcaption style="line-height:0.8"><b><sup><sub><br>Exclusive OR. Outputs <b><span style="color:#FF4500">1</span></b> if exactly one of the inputs equals <b><span style="color:#FF4500">1</span></b>.</sub></sup></b></figcaption> | ![logic_31.png](../assets/logic/logic_31.png) | ![logic_32.png](../assets/logic/logic_32.png)  | <b><sup><sub><table><td>a</td><td>b</td><td>s</td></tr><tr style="color:#FF4500"><td>0</td><td>0</td><td>0</td></tr><tr style="color:#FF4500"><td>0</td><td>1</td><td>1</td></tr><tr style="color:#FF4500"><td>1</td><td>0</td><td>1</td></tr><tr style="color:#FF4500"><td>1</td><td>1</td><td>0</td></tr></table></sub></sup></b> | 

<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Table 2: definition of the standard logic gates. The European and American formats are both supported by the interface.</sub></sup></b></figcaption>

&nbsp;
<span id="FIGURE_2"/>

![logic_33.png](../assets/logic/logic_33.png)



<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 2: shows how it is possible to invert the inputs and the outputs of the logic gates, either adding a reverser (NOT gate) or acting directly on the inputs and outputs of the gate. Note that here two additional inputs have been added to the AND gate.</sub></sup></b></figcaption>


</center>

&nbsp;

<h3 id="HEADER2_1_2" class="line">2.1.2	Extended Logic Gates</h3>

The logic circuits not only can treat Boolean values. Also, the links connecting the different gates can carry other kinds of values, such as numbers (integers or rationales) and text strings. The extended logic gates, described in <a href="#TABLE_3">Table 3</a>, offer more flexibility when the standard logic gates cannot fulfil some use case. <a href="#FIGURE_3">Figure 3</a> showcases concactenation of strings for email alerts.

&nbsp;

<center>
<span id="TABLE_3"/>
  
| Description of the logic gate | Graphic  |
|---|---|
| NOT (<span style="font-weight:bold;color:#FF4500">1</span> → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>The inverter gate allows inverting the value circulating on the link. <span style="color:#FF4500">3</span> different kinds of inversion are possible. The binary reverse is <span style="color:#FF4500">0</span> if the input is different from <span style="color:#FF4500">0</span>, and <span style="color:#FF4500">1</span> if the input equals <span style="color:#FF4500">0</span>. The additional inversion is the equivalent of resending on the output –x, where x is the input value. Similarly, the multiplicative inversion equals to resend  <span style="color:#FF4500">1/x</span>.</sub></sup></b></figcaption> | ![logic_34.png](../assets/logic/logic_34.png) |
| Constant (<span style="font-weight:bold;color:#FF4500">1</span> → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>The constant overwrites the value currently circulating on the link, by setting a constant, default value on the parameters of the gate. <br><br>Parameters:<br><br><li style="line-height:1.3">Constant value: any kind of value (binary, numerical, string, ...)</li></sub></sup></b></figcaption>| ![logic_35.png](../assets/logic/logic_35.png)  |
| Calculus (n → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>The computation gate performs a sum (+), a multiplication (×), an arithmetic mean (μ), or even finds the minimum value (min) or the maximum (max) within the inputs. The comparison operators &lt;, &gt;, ≤, ≥, =, ≠ can also be used. In the case of a comparison, the output provides the result on a binary form : 1 (true) / 0 (false). Note : the sum (+) has a double use as it allows also to concatenate different strings (Exhibit 5). <br><br>Parameters:<br><br><li style="line-height:1.3">Operation : sum (+) / multiplication (×) / average (μ) / maximum (max)   / minimum (min)  / less than (&lt;) / more than (&gt;) / smaller or equal than (≤) / more or equal than (≥) / equal (=) / different (≠)</li></sub></sup></b></figcaption> |![logic_36.png](../assets/logic/logic_36.png) |
| Expression (n → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>The expression gate is less constrained than the Calculus gate, and supports the creation of mathematical equations. You can assign to each input an identifier and hence refer to them in the computation. However, the functionality of this gate is not limited just to mathematical formulas, it can perform a variety of other operations (see Section 2.5.2). <br><br>Parameters:<br><br><li style="line-height:1.3">Expression: here we put the formula  (a+b)/c</li></sub></sup></b></figcaption> | ![logic_41.png](../assets/logic/logic_41.png) |

  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Table 3: overview of extended logic gates.</sub></sup></b></figcaption>
  
  &nbsp;
  
  
   <img id="FIGURE_3" src="../assets/logic/logic_37.png" width="600">

   &nbsp;
<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 3: the « + » operator of the computation gate allows to concatenate strings and hence to send by SMS/email the message “wind speed at 31 m/s" when the wind speed is measured at 31 m/s.</sub></sup></b></figcaption>
  
 </center>
    &nbsp;
 <h3 id="HEADER2_1_3" class="line">2.1.3	Triggers</h3>
 
 Through the use of triggers, you can react to external events (for instance, to telegrams circulating on the KNX module). When the event happens then the output of the trigger is executed. By convention, all triggers are represented as a circle. <a href="#TABLE_4">Table 4</a> below describes the triggers.
 
 
<center>
 &nbsp;
 <span id="TABLE_4"/>
  
 | Description of the Trigger | Graphic  |
|---|---|
| Timer (<span style="font-weight:bold;color:#FF4500">0</span> → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>The timer starts a new execution sending a span <span style="color:#FF4500">1</span> on the link at regular time intervals. It also supports execution at a give date (date format), recurring dates, or other recurring occurences specified using the CRON format.<br><br>Parameters:<br><br><li style="line-height:1.3">Repeat: yes/no.</li><li style="line-height:1.3">Time: number of units of time (e.g. 10 secondes). </li><li style="line-height:1.3">Time Unit: second / minute / hour / day.</li></sub></sup></b></figcaption> |  ![logic_38.png](../assets/logic/logic_38.png)|
| Address (<span style="font-weight:bold;color:#FF4500">0</span> → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>This gate listens to changes on the configured address (here KNX address 0/2/0). It sends to the output the last value emitted by the communication/bus driver.<br><br>Parameters:<br><br><li style="line-height:1.3">Send value at boot: yes/no.</li><li style="line-height:1.3">Play mode: each value / each value change.</li><li style="line-height:1.3">Address: address id or name to listen to.</li></sub></sup></b></figcaption> |  ![logic_39.png](../assets/logic/logic_39.png)|
  | Receiver (<span style="font-weight:bold;color:#FF4500">0</span> → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>The « Emitter » and « Receiver » gates couple allows the creation of "wireless" links. The Receiver gate captures the values transmitted on the channel given by the configured identifier. As soon as a value is emitted by the Emitter gate on the channel, that value is replicated to the Receiver(s) gate output.<br><br>Parameters:<br><br><li style="line-height:1.3">Channel: text key identifying  the reception channel (here "temp").</li><li style="line-height:1.3">Propagation: Internal / External. Defines whether values transmitted by all circuits are captured (External) or, instead, only those transmitted from the same circuit (Internal).</li></sub></sup></b></figcaption> |  ![logic_40.png](../assets/logic/logic_40.png)|
  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Table 4: overview of the Triggers.</sub></sup></b></figcaption>
  
  &nbsp;
 </center>
 
 <h3 id="HEADER2_1_4" class="line">2.1.4	Actuators</h3>
 
 Concretely, the actuators are used to interact (read / write values on addresses) independtly of the protocol / field bus (KNX, Modbus, BACnet, SMTP, ...) such as writing a KNX group address, or sending SMS/email alerts. Actuators have a diamond shape. <a href="#TABLE_5">Table 5</a> below describes the main actuators.
 
 <center>
 &nbsp;
 <span id="TABLE_5"/>
  
| Description of the Actuator | Graphic  |
|---|---|
| Read (<span style="font-weight:bold;color:#FF4500">1</span> → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>As soon as the Read gate receives a new input signal, it reads the address (here KNX group address 0/2/0) from the corresponding driver (API call) and sends the respond value to its output.<br><br>Parameters:<br><br><li style="line-height:1.3">Read mode: performs the read request on the "field bus" (driver) or only gets the "last known value".</li><li style="line-height:1.3">Address: any type of address (KNX, Modbus, Bacnet, ...). Here 0/2/0 is a KNX group address.</li></sub></sup></b></figcaption> |  ![logic_42.png](../assets/logic/logic_42.png)|
| Write (<span style="font-weight:bold;color:#FF4500">1</span> → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>The Write actuator gate takes as input the value (here <span style="font-weight:bold;color:#FF4500">23</span>) to be written on the configured address (here KNX group address 0/2/0). If the telegram has been correctly sent to the bus, the writing value is transcribed on the output. <br><br>Parameters:<br><br><li style="line-height:1.3">Address: any type of address (KNX, Modbus, Bacnet, ...). Here 0/2/0 is a KNX group address.</li></sub></sup></b></figcaption> |  ![logic_43.png](../assets/logic/logic_43.png)|
  | Emitter (<span style="font-weight:bold;color:#FF4500">1</span> → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>The « Emitter » and « Receiver » gates couple allows the creation of "wireless" links. The Emitter gate transmits values on the channel given by the configured identifier. As soon as a value is emitted by the Emitter gate on the channel, that value is replicated to the Receiver(s) gate output.<br><br>Parameters:<br><br><li style="line-height:1.3">Channel: text key identifying  the reception channel (here "temp").</li><li style="line-height:1.3">Propagation: Internal / External. Defines whether values transmitted by all circuits are captured (External) or, instead, only those transmitted from the same circuit (Internal).</li></sub></sup></b></figcaption> |  ![logic_40.png](../assets/logic/logic_40.png)|
  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Table 5: overview of the Actuators.</sub></sup></b></figcaption>
  
  &nbsp;
 </center>
 
 
<h3 id="HEADER2_1_5" class="line">2.1.5	Flow Controllers</h3>

The flow controllers gates permit to connect gates together and to control the execution flow of the circuit. They play a fundamental role by influencing how the values are treated and spread across the circuit. <a href="#TABLE_6">Table 6</a> describes the flow controllers and the figures below ( <a href="#FIGURE_4">Figure 4</a>, <a href="#FIGURE_5">Figure 5</a>, <a href="#FIGURE_6">Figure 6</a>) provide practical examples.

 <center>
&nbsp;
<span id="TABLE_6"/>
  
| Description of the Flow Controllers | Graphic  |
|---|---|
| Join (n → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>The Join gate ties several inputs on the same output. The input values received are directly transmitted to the gate output.</sub></sup></b></figcaption> |  ![logic_44.png](../assets/logic/logic_44.png)|
| Split (<span style="font-weight:bold;color:#FF4500">1</span> → n) <figcaption style="line-height:0.8"><b><sup><sub><br>When an input value is received, it gets replicated and sent simultaneously to all outputs.</sub></sup></b></figcaption> |  ![logic_45.png](../assets/logic/logic_45.png)|
  | Input Selection (n → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>The upper input of the referral allows to select the operating input. The left inputs are indexed starting from 0. For instance, if the referral is configured as 1, then the second input is selected.<br><br>Parameters:<br><br><li style="line-height:1.3">Executes when the selection changes: yes/no. Defines whether the output is executed when the upper selection input is modified.</li><li style="line-height:1.3">Synchronisation: yes/no. Defines if all inputs must have a defined value (no empty values) in order to allow the continuation of the execution (see Section 2.2.4).</li></sub></sup></b></figcaption> |  ![logic_46.png](../assets/logic/logic_46.png)|
| Output Selection (<span style="font-weight:bold;color:#FF4500">1</span> → n) <figcaption style="line-height:0.8"><b><sup><sub><br>The upper input allows to select the chosen output. For instance, if the referral is set as 1, then the value of the second input (counting from the top towards the bottom, starting from 0) is linked to the output.<br><br>Parameters:<br><br><li style="line-height:1.3">Executes when the selection changes: yes/no. Defines whether the output is executed when the upper selection input is modified.</li></sub></sup></b></figcaption> |  ![logic_47.png](../assets/logic/logic_47.png)|
| Switch (<span style="font-weight:bold;color:#FF4500">1</span> → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>If the input of the push button is 1, then the execution of the standard input (on the left) can be transmitted to the output. Instead, if the push button is set as 0, the execution is prevented. <br><br>Parameters:<br><br><li style="line-height:1.3">Executes when activated: yes/no. Determines whether the output is executed or not when the upper input is activated.</li></sub></sup></b></figcaption> |  ![logic_48.png](../assets/logic/logic_48.png)|
| Filter (<span style="font-weight:bold;color:#FF4500">1</span> → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>The upper input is compared to the standard input (left), and if the filter condition is not verified, then the execution is prevented (filtered out).<br><br>Parameters:<br><br><li style="line-height:1.3">Executes when filter changes: yes/no. Defines whether the output is executed or not when the upper input changes and the filter condition becomes verified.</li></sub></sup></b></figcaption> |  ![logic_49.png](../assets/logic/logic_49.png)|
| Delay (<span style="font-weight:bold;color:#FF4500">1</span> → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>The delay gate delays the transmission of the execution by a defined timeframe. Different reactions are possible when the gate is reactivated by a new input value before the previous delay has expired.<br><br>Parameters:<br><br><li style="line-height:1.3">Delay: time duration of the delay (number of millisecond/second/minute/hour/day).</li><li style="line-height:1.3">Delay unit: millisecond / second / minute / hour/ day.</li><li style="line-height:1.3">Concurrents execution: Ignore input / Reset the delay / Parallel execution / Sum delays.</li></sub></sup></b></figcaption> |  ![logic_50.png](../assets/logic/logic_50.png)|
| Buffer (<span style="font-weight:bold;color:#FF4500">1</span> → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>The buffer gate allows to access to values previously passed through the link. As soon as a new input arrives, the Buffer gate memorizes the new value and sends the previous value to its output, thus introducing a lag effect on the output.<br><br>Parameters:<br><br><li style="line-height:1.3">Buffer size: number of values stored/stacked between the input and the output. Note on the right the graphic difference between a Buffer gate with a buffer size of 1 and one with a buffer size of 2.</li></sub></sup></b></figcaption> |  ![logic_51.png](../assets/logic/logic_51.png)|

  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Table 6: overview of the Flow Controllers.</sub></sup></b></figcaption>
  
  &nbsp;
 
 <span id="FIGURE_4"/>
  
 ![logic_52.png](../assets/logic/logic_52.png)
 
  &nbsp;
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 4: The circuit distinguishes a long button push from a short one. In this figure, the push button communicates on the KNX group address 1/2/3. The value <span style="font-weight:bold;color:#FF4500">1</span> is sent when the button is pressed and <span style="font-weight:bold;color:#FF4500">0</span> when the button is released.</sub></sup></b></figcaption>
  
&nbsp;
  <span id="FIGURE_5"/>
  
![logic_53.png](../assets/logic/logic_53.png)
 
  &nbsp;
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 5: sends the email alert only when the mean of the three last wind speed samples is bigger or equal to 30 m/s.</sub></sup></b></figcaption>
  
&nbsp;
  
   <span id="FIGURE_6"/>
 
![logic_54.png](../assets/logic/logic_54.png)

 
  &nbsp;
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 6: limits the number of sent email alerts to one per hour.</sub></sup></b></figcaption>
 
 </center>

&nbsp;
<h3 id="HEADER2_1_6" class="line">2.1.6	Other Gates</h3>

This category includes some annotation gates (having only a graphical and informative purpose) and more advanced gates such as the programmable gate ( <a href="#HEADER2_5_4">Section 2.5.4</a> ). <a href="#TABLE_7">Table 7</a>  below describes those gates.


 <center>
 &nbsp;
  <span id="TABLE_7"/>

| Description of the Gate (other category) | Graphic  |
|---|---|
| Group (<span style="font-weight:bold;color:#FF4500">0</span> → <span style="font-weight:bold;color:#FF4500">0</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>Can be used to group visually different parts of the logic circuit. This gate is only visual and has no impacts on the circuit function and execution. It has no inputs / outputs.</sub></sup></b></figcaption> |  ![logic_55.png](../assets/logic/logic_55.png)|
| Fusion (n → <span style="font-weight:bold;color:#FF4500">1</span>) <figcaption style="line-height:0.8"><b><sup><sub><br>Merges together the values received in input on a table (see Section 2.3.3).<br><br>Parameters:<br><br><li style="line-height:1.3">Associative array: yes/no. Defines whether the output of the gate is an array with entries identified by their position (no labels), or an associative array with entries identified by configurable text labels (here "a" and "b").</li><li style="line-height:1.3">Synchronisation: yes/no. Defines if all inputs must have a defined value (no empty values) in order to allow the continuation of the execution (see Section 2.2.4).</li></sub></sup></b></figcaption> |  ![logic_56.png](../assets/logic/logic_56.png)|
| Scission (<span style="font-weight:bold;color:#FF4500">1</span> → n) <figcaption style="line-height:0.8"><b><sup><sub><br>The upper input of the referral allows to select the operating input. The left inputs are indexed starting from 0. For instance, if the referral is configured as 1, then the second input is selected.<br><br>Parameters:<br><br><li style="line-height:1.3">Associative array: yes/no. Defines whether the input of the gate is expected to be an array with entries identified by their position (no labels), or an associative array with entries identified by configurable text labels (here "a" and "b").</li></sub></sup></b></figcaption> |  ![logic_57.png](../assets/logic/logic_57.png)|
| Programmable (n → m) <figcaption style="line-height:0.8"><b><sup><sub><br>The programmable gate (Section 2.5.4) is an advanced gate whose logic functionalities can be implemented by using the JavaScript programming language. Its inputs/outputs and its parameters are totally configurable.</sub></sup></b></figcaption> | ![logic_58.png](../assets/logic/logic_58.png)|

<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Table 7: description of the gates belonging to the category "other".</sub></sup></b></figcaption>

&nbsp;
 </center>
  
<h2 id="HEADER2_2" class="line">2.2	Links</h2>

  The links connect the different ports and transmit the execution through the circuit. There are three kinds of links:
- Memory links ( <a href="#HEADER2_2_1">Section 2.2.1</a> )
- Passive memory links ( <a href="#HEADER2_2_2">Section 2.2.2</a> )
- Consumable links ( <a href="#HEADER2_2_3">Section 2.2.3</a>  )

These three link types have different properties that can importantly impact the  synchronization of the circuit execution flow ( <a href="#HEADER2_2_4">Section 2.2.4</a> ).

<h3 id="HEADER2_2_1" class="line">2.2.1	Memory Links	</h3>

![logic_59.png](../assets/logic/logic_59.png)
The memory link stores always its current value. Once executed, the old value is overwritten by the new one.

<h3 id="HEADER2_2_2" class="line">2.2.2	Passive Memory Links	</h3>

![logic_60.png](../assets/logic/logic_60.png)
The passive memory link is similar to the normal memory link, but it transmits the execution only if the new value received is different from the old one. For instance, switch of <span style="font-weight:bold;color:#FF4500">0</span> → <span style="font-weight:bold;color:#FF4500">1</span> (incremental flow) or of <span style="font-weight:bold;color:#FF4500">1</span> → <span style="font-weight:bold;color:#FF4500">0</span> (reducing flow) are executed, but repeated executions of the same value such as <span style="font-weight:bold;color:#FF4500">1</span> → <span style="font-weight:bold;color:#FF4500">1</span> are prevented.

<h3 id="HEADER2_2_3" class="line">2.2.3 Consumable Links	</h3>

![logic_61.png](../assets/logic/logic_61.png)

The links connecting the gates can be empty. In this case, the absence of values is marked with the sign <span style="font-weight:bold;color:grey">∅</span>.  The consumable links, (contrary to the memory links), lose their value (it becomes <span style="font-weight:bold;color:grey">∅</span>) when the value is consumed by the targeted gate (i.e. the gate receiving the link end on one of its inputs). A gate normally consumes its inputs when it gets executed and outputs a value, which resets all the consumable links connected to its inputs.

<h3 id="HEADER2_2_4" class="line">2.2.4 Synchronization</h3>

Before the execution, the gates have to wait for each of their inputs to have a defined value. In other words, if one of the inputs of a given gate is not defined (<span style="font-weight:bold;color:grey">∅</span>), then its output is not executed (the execution is not propagated to the output link). <a href="#FIGURE_7">Figure 7</a> below shows the use of consumable links to implement a counter.

<center>

<span id="FIGURE_7"/>
  
![logic_62.png](../assets/logic/logic_62.png)



<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 7: this figure details the execution of a counter incremented by 1 at every second. Note that the consumable link loses its value once the addition has been performed. This forces the computation gate to wait the following impulse before acting another increment of the counter (to avoid a never-ending loop). The memory link stores the current value of the counter (here 68).</sub></sup></b></figcaption>

</center>

<h2 id="HEADER2_3" class="line">2.3	Values</h2>

The circuits are not only limited to Boolean values (<span style="font-weight:bold;color:#FF4500">0</span>, <span style="font-weight:bold;color:#FF4500">1</span>). Three main types of values can transit through the links :

- **Numbers** : binary (<span style="font-weight:bold;color:#FF4500">0</span>, <span style="font-weight:bold;color:#FF4500">1</span>), integers, or real numbers such as <span style="font-weight:bold;color:#FF4500">-1.23</span> ( <a href="#HEADER2_3_1">Section 2.3.1</a> )

- **Strings** : textual values such as "<span style="font-weight:bold;color:#2B579B">example of string</span>" ( <a href="#HEADER2_3_2">Section 2.3.2</a> )

- **Arrays** : JSON like objects (arrays and associative arrays) such as [<span style="font-weight:bold;color:#FF4500">0</span>, <span style="font-weight:bold;color:#FF4500">1</span>, <span style="font-weight:bold;color:#2B579B">example of string</span>] ( <a href="#HEADER2_3_3">Section 2.3.3</a> )

As for the industry traditional logic circuits, these values can be reverted on the inputs and outputs of the ports ( <a href="#HEADER2_3_4">Section 2.3.4</a> ).


<h3 id="HEADER2_3_1" class="line">2.3.1 Numbers</h3>

The internal representation of the numbers is always in a double-precision binary floating-point format (64 bits) according to the international standard IEEE 754. In the UI, it is coloured in <span style="font-weight:bold;color:#FF4500">red</span>. 

Regarding the syntax, many different notations are possible :

- **Relative numbers** : <span style="font-weight:bold;color:#FF4500">0.01</span>, <span style="font-weight:bold;color:#FF4500">10.00</span>, <span style="font-weight:bold;color:#FF4500">-10.505</span>

- **Integers** (base 10) : <span style="font-weight:bold;color:#FF4500">0</span>, <span style="font-weight:bold;color:#FF4500">1</span>, <span style="font-weight:bold;color:#FF4500">2</span>, <span style="font-weight:bold;color:#FF4500">-2</span>, <span style="font-weight:bold;color:#FF4500">123456</span>

- **Hexadecimal integers** (base 16) : <span style="font-weight:bold;color:#FF4500">0xFF</span> ( = 255), 0x12 ( = 18), <span style="font-weight:bold;color:#FF4500">0xA</span> ( = 10), <span style="font-weight:bold;color:#FF4500">-0xA</span> ( = -10)

- **Octodecimal integers** (base 8) :   <span style="font-weight:bold;color:#FF4500">001</span> ( = 1), <span style="font-weight:bold;color:#FF4500">00100</span> ( = 64), <span style="font-weight:bold;color:#FF4500">0077</span> ( = 63), <span style="font-weight:bold;color:#FF4500">-0077</span> ( = -63)

- **Scientific notation** : <span style="font-weight:bold;color:#FF4500">1e2</span> ( = 100), <span style="font-weight:bold;color:#FF4500">-1.2e-2</span> (= -0.012), <span style="font-weight:bold;color:#FF4500">0.0023e+4</span> (= 23)

- **Special values** : <span style="font-weight:bold;color:#FF4500">PI</span> ( = 3.141…), <span style="font-weight:bold;color:#FF4500">E</span> ( = 2.718…), <span style="font-weight:bold;color:#FF4500">∞</span>, <span style="font-weight:bold;color:#FF4500">Infinity</span>, <span style="font-weight:bold;color:#FF4500">NaN</span> (Not a Number)

- **Computational expressions** : <span style="font-weight:bold;color:#FF4500">(sin(PI/4)+0.5)*2</span> ( = 2.414…), <span style="font-weight:bold;color:#FF4500">sqrt(5)+log(10)</span> ( = 4.538…). Available functions : https://www.w3schools.com/js/js_math.asp


<h3 id="HEADER2_3_2" class="line">2.3.2 Strings</h3>

Strings are used to represent textual values. In the UI, it is for most cases **strings** coloured in <span style="font-weight:bold;color:#2B579B">blue</span>.

Strings representing system gateway (KNX, modbus, Bacnet, ...) **addresses** are coloured in <span style="font-weight:bold;color:#008C00">green</span> such as the KNX group address <span style="font-weight:bold;color:#008C00">3/2/1</span> or the modbus register <span style="font-weight:bold;color:#008C00">%M1</span> (see Section <a href="#HEADER2_4">Section 2.4</a> for more information about addresses).

The date format used for the planification of the tasks ( <a href="#HEADER2_5_2">Section 2.5.2</a> ) is also a string. Those dates are coloured in <span style="font-weight:bold;color:#9932CC">violet</span> such as <span style="font-weight:bold;color:#9932CC">14:00 7.09.2023</span>.

When a string can be mistaken for a number, it is necessary to encompass it between quotation marks (**"** or **'**) in order to avoid ambiguities: <span style="font-weight:bold;color:#FF4500">PI</span> vs "<span style="font-weight:bold;color:#2B579B">PI</span>",  <span style="font-weight:bold;color:#FF4500">1.23</span> vs '<span style="font-weight:bold;color:#2B579B">1.23</span>', <span style="font-weight:bold;color:#FF4500">sqrt(5)+log(10)</span> vs '<span style="font-weight:bold;color:#2B579B">sqrt(5)+log(10)</span>'.

Strings, using the addition sign (+), can be concatenated to one another, or with numbers, in order to compose new dynamic strings ( <a href="#FIGURE_3">Figure 3</a>, <a href="#FIGURE_5">Figure 5</a> ). 


<h3 id="HEADER2_3_3" class="line">2.3.3 Arrays</h3>

Arrays allow to transmit several values through the same link. There is two different kind of arrays :
- **Simple arrays** : those are delimited by square brackets **[** … **]**. The value are separated by commas and each value is referenced according to its position on the table. 
Example: **[** <span style="font-weight:bold;color:#FF4500">1</span>, <span style="font-weight:bold;color:#FF4500">2</span>, <span style="font-weight:bold;color:#008C00">%M2</span>, **[** <span style="font-weight:bold;color:#FF4500">3</span>, <span style="font-weight:bold;color:#FF4500">4</span> **]** **]**.

- **Associative arrays** : those are delimited by curly brackets **{** … **}**. The values are separated by commas and referenced by keys. 
Example : **{** n: <span style="font-weight:bold;color:#FF4500">1</span>, m: <span style="font-weight:bold;color:#FF4500">2</span>, modbusRegister: <span style="font-weight:bold;color:#008C00">%M2</span>, subArray: **[** <span style="font-weight:bold;color:#FF4500">3</span>, <span style="font-weight:bold;color:#FF4500">4</span> **]** **}**.

&nbsp;

<h3 id="HEADER2_3_4" class="line">2.3.4	Inversion of the values</h3>


By extension of the standard logic circuits, you can revert the values received as inputs of the ports as well as those sent as outputs.

There are three kinds of inversion :
- **Binary** inversion : <span style="font-weight:bold;color:#FF4500">1</span> → <span style="font-weight:bold;color:#FF4500">0</span>, <span style="font-weight:bold;color:#FF4500">0</span> → <span style="font-weight:bold;color:#FF4500">1</span>. By extension a value that is defined and not empty or 0 is transformed to <span style="font-weight:bold;color:#FF4500">1</span>, and a value that is not defined or empty or 0 is transformed to <span style="font-weight:bold;color:#FF4500">0</span>.

- **Additive** inversion : <span style="font-weight:bold;color:#FF4500">x</span> → <span style="font-weight:bold;color:#FF4500">-x</span>. Adds the minus sign in front of the number (only works with values of type number).

- **Multiplicative** inversion : <span style="font-weight:bold;color:#FF4500">x</span> → <span style="font-weight:bold;color:#FF4500">1/x</span>. Returns <span style="font-weight:bold;color:#FF4500">1</span> divided by the value <span style="font-weight:bold;color:#FF4500">x</span> (only works with values of type number).

&nbsp; 	
<center>
  
| Value | Binary inversion | Additive inversion | Multiplicative inversion
|---|---|---|---|
| <center><span style="font-weight:bold;color:#FF4500">0</span></center> | <center><span style="font-weight:bold;color:#FF4500">1</span></center>  | <center><span style="font-weight:bold;color:#FF4500">0</span></center>  | <center><span style="font-weight:bold;color:#FF4500">∞</span></center>  |
| <center><span style="font-weight:bold;color:#FF4500">1</span></center> | <center><span style="font-weight:bold;color:#FF4500">0</span></center>  | <center><span style="font-weight:bold;color:#FF4500">-1</span></center>  | <center><span style="font-weight:bold;color:#FF4500">1</span></center>  |
| <center><span style="font-weight:bold;color:#FF4500">2</span></center> | <center><span style="font-weight:bold;color:#FF4500">0</span></center>  | <center><span style="font-weight:bold;color:#FF4500">-2</span></center>  | <center><span style="font-weight:bold;color:#FF4500">0.5</span></center>  |
| <center><span style="font-weight:bold;color:#2B579B">String example</span></center> | <center><span style="font-weight:bold;color:#FF4500">0</span></center>  | <center><span style="font-weight:bold;color:#FF4500">NaN</span></center>  | <center><span style="font-weight:bold;color:#FF4500">NaN</span></center>  |
| <center>[ <span style="font-weight:bold;color:#FF4500">2</span>, { a:<span style="font-weight:bold;color:#FF4500">0</span>, b:<span style="font-weight:bold;color:#2B579B">text</span> } ]</center> | <center>[ <span style="font-weight:bold;color:#FF4500">0</span>, { a:<span style="font-weight:bold;color:#FF4500">1</span>, b:<span style="font-weight:bold;color:#FF4500">0</span> } ]</center>  | <center>[ <span style="font-weight:bold;color:#FF4500">-2</span>, { a:<span style="font-weight:bold;color:#FF4500">0</span>, b:<span style="font-weight:bold;color:#FF4500">NaN</span> } ]</center>  | <center>[ <span style="font-weight:bold;color:#FF4500">0.5</span>, { a:<span style="font-weight:bold;color:#FF4500">∞</span>, b:<span style="font-weight:bold;color:#FF4500">NaN</span> } ]</center>  |
  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Table 8: inversions examples (binary, additional and multiplicative) with different values. Note that in case of arrays, the inversion is applied to each sub values.</sub></sup></b></figcaption>
  
</center>

&nbsp; 

<h2 id="HEADER2_4" class="line">2.4	Addresses</h2>

The « Write » and « Read » actuator gates allow to read and write on the addresses. Using logic module you can treat any address types (refer to [the drivers page](./drivers.md) for the complete list). The following sections shows simple examples using various kind of addresses: 

- KNX addresses (Sections <a href="#HEADER2_4_1">2.4.1</a> et <a href="#HEADER2_4_2">2.4.2</a>) : reads, writes, and captures KNX telegrams on the bus.

- Modbus addresses ( <a href="#HEADER2_4_3">Section 2.4.3</a> ) : supports modbus RTU, modbus ASCII, and modbus TCP, and both roles (slave or master).

- Internal addresses ( <a href="#HEADER2_4_4">Section 2.4.4</a> ) : permits to store any kind of values internally.

- Finally  the last section ( <a href="#HEADER2_4_5">Section 2.4.5</a> ) describes how to give an address an **alias** (alternative name) and discusses the advantages of using **aliases** in place of raw address names.

&nbsp;

<h3 id="HEADER2_4_1" class="line">2.4.1	KNX group addresses</h3>

KNX, also named Konnex, is a fieldbus and a protocol of automatisms for the building. The KNX protocol is a protocol with a distributed logic. Contrarily to many other automatism protocols, it does not work in a master/slave mode, as each KNX device (sensor or actuator) is mostly independent from the others.

The KNX driver can connect to the KNX bus either through an USB-KNX gateway, a TCP-KNX gateway or directly on the twisted pair (TP) bus if the hardware supports it such as our S485-KNX model ( <a href="#FIGURE_8">Figure 8</a> ).

<center>
<img id="FIGURE_8" src="../assets/hardware/s485-knx-avantconnect-768x695.webp" width="430">

   <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 8: the S485-KNX universal gateway hardware supports the iconic red and black KNX connector. This permits to connect directly to the KNX field bus without additional USB or TCP gateways. It can also act as a KNX TCP router accessible from internet through our cloud VPN remote access solution. This feature is useful to remotely connect to your site and program you KNX bus using the ETS software.</sub></sup></b></figcaption>

 </center>
 
The communication between KNX devices is assured by telegrams sent on the group addresses. Those ones are used by the sensors and the actuators to transmit data or communicate actions. The group addresses are encoded on 2 bytes. The logic module uses the notation structured into three levels main/middle/sub : ```5/3/8``` bits respectively ( <a href="#FIGURE_9">Figure 9</a> ).
&nbsp;

<center>
  <img id="FIGURE_9" src="../assets/logic/logic_63.png" width="550">
  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 9: Three-levels KNX group address encoding. The main group ranges from 0-31, the middle group from 0-7, and the subgroup from 0-255. </sub></sup></b></figcaption>
  </center>
  
 &nbsp;
All communications transmitted on the bus amongst the different participants are captured and sent to the logic module, which then can treat the information and react accordingly by writing on the bus or doing something else. The following actions are supported on the KNX group address.
 
- Reading of the telegrams flowing through the bus. 
- Writing of telegrams on the bus.
- Sending a reading request on the bus and receiving the answer.

&nbsp;
<center>
<img src="../assets/logic/logic_64.png" width="430">
    <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 10: Turn on the lights (group address 1/1/1) when the value of the detector of presence (communicated on the group address 1/1/10) changes from 0 to 1 (raising edge).</sub></sup></b></figcaption>

&nbsp; 
 
</center>

  
<h3 id="HEADER2_4_2" class="line">2.4.2	KNX physical addresses</h3>

The participants (sensors and actuators) communicating on the KNX bus always have a physical address. A physical address is of the type n.n.n (such as ```1.2.3```) where the number usually represents a real topology of the building. A physical address is assigned to each device during the configuration / integration phase of the project. Restarting (reboot) a participant can be done from a circuit using its physical address ( <a href="#FIGURE_11">Figure 11</a> ).

<center>
<img id="FIGURE_11" src="../assets/logic/logic_65.png" width="600">
  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 11: restart of participant 1.1.1. Sends every hour a read request regarding the group address 1/2/3 on the KNX bus. If no reply is received, then the advanced error output ( <a href="#HEADER2_5_1">Section 2.5.1</a> ) is executed and the value "restart" is written to the 1.1.1 KNX physical address. A restart frame for device 1.1.1  is then sent on the bus by the KNX driver.</sub></sup></b></figcaption>
  
</center>

<h3 id="HEADER2_4_3" class="line">2.4.3	Modbus addresses</h3>

Modbus is a serial communication protocol developed by Modicon published by Modicon® in 1979 for use with its programmable logic controllers (PLCs). In simple terms, it is a method used for transmitting information over serial lines between electronic devices. The device requesting the information is called the Modbus Master and the devices supplying information are Modbus Slaves. In a standard Modbus network, there is one Master and up to 247 Slaves, each with a unique Slave Address from 1 to 247. The Master can also write information to the Slaves. Modbus is often used to connect a supervisory computer with a remote terminal unit (RTU) in supervisory control and data acquisition (SCADA) systems. Versions of the Modbus protocol exist for serial lines (Modbus RTU and Modbus ASCII) and for Ethernet (Modbus TCP). For more information, here is a good reference website for Modbus: https://www.simplymodbus.ca

Modbus has 4 types of addresses: 
- **Holding registers** : holding registers are addressed from **0 to 65535**, and each holding register contains **16 bits**. Each slave has its own holding registers, and those can be read and written from the master (read & write rights). In our addressing scheme, holding registers start with `%M` followed by the register number such as `%M0`, `%M1`, `%M2`, ..., `%M65535`. If we act as the master, the slave number can be specified in the address such as `%M1-1` is the register 1 of the slave number 1, and `%M2-1` is the register 1 of the slave number 2. 
- **Input registers** : Input registers are similar to holding registers, but the slave input registers cannot be written from the master (read only). In our addressing scheme, input registers start with `%Q` followed by the register number such as `%Q0`, `%Q1`, `%Q2`, ..., `%Q65535`. If we act as the master, the slave number can be specified followed by the register number: `%Q1-1`, `%Q2-1`, ... 
- **Coils** : coils are addressed from **0 to 65535**, and each coil contains a **single bit**. Each slave has its own coils, and those bits can be read and written from the master (read & write rights). In our addressing scheme, coils start with `%MX` followed by the coil number such as `%MX0`, `%MX1`, `%MX2`, ..., `%MX65535`. In the same way as for registers, the slave number can be added in the address.
- **Discrete inputs** : Discrete inputs are similar to coils, but the slave discrete inputs cannot be written from the master (read only). In our addressing scheme, coils start with `%QX` followed by the input number such as `%QX0`, `%QX1`, `%QX2`, ..., `%QX65535`. In the same way as for registers, the slave number can be added in the address.

<center>
  
![logic_66.png](../assets/logic/logic_66.png)
  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 12: Sums up the value of the slave 2 holding register 3 ( "%M2-3" ) and the slave 2 holding register 4 ( "%M2-4" ) to the slave 1 holding register 2 ( "%M1-2" ). Here the modbus gateway is configured as master RTU and transmits directly on the RS485 twisted pair line. </sub></sup></b></figcaption>

</center>

<h3 id="HEADER2_4_4" class="line">2.4.4	Internal addresses</h3>

Conversely to the other addresses, the virtual addresses are not transmitted on a field bus. These addresses are only for internal uses. They are useful internally to store values, computations, and transmit values between different logic circuits. The internal addresses start with a ```$``` sign, such as ```$x```, ```$y```, or ```$test123```.

<h3 id="HEADER2_4_5" class="line">2.4.5	Aliases</h3>

No matter the nature of an address (KNX, Modbus, internal, ...), it is possible to define an arbitrary **alias** (alternative name) for each address. (Note that two or more different addresses can share the same alias for grouped actions.)

Aliases are running on [Views](./views.md), which is an advanced system that permits to design dynamic alternative address names. Figures <a href="#FIGURE_13">13</a>, <a href="#FIGURE_14">14</a>, and <a href="#FIGURE_15">15</a> show how to activate and configure the aliases (here the example is on a gateway of type *internal*, but it could have been of any types (KNX, Modbus, Bacnet, ...).

<center>
  
<span id="FIGURE_13"/>

![logic_67.png](../assets/logic/logic_67.png)
  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 13: In order to activate aliases, it is necessary to start the "Alias" view from the "Views" pannel. All gateways can start or stop their own "Alias" view. </sub></sup></b></figcaption>

<span id="FIGURE_14"/>
  
![logic_68.png](../assets/logic/logic_68.png)
  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 14: By default the "Alias" column is hidden, so it is necessary to toggle it on in the table menu. Once the column is visible, it is possible to edit it and give aliases to the addresses.</sub></sup></b></figcaption>

<span id="FIGURE_15"/> 
 
![logic_69.png](../assets/logic/logic_69.png)
  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 15: The "Alias" view displays the addresses by alias and hide those without alias. </sub></sup></b></figcaption>

 </center>
  
Setting up aliases adds an extra level of indirection/abstraction to the addressing scheme. It presents the following advantages for your logic circuits:
- **Clarity**: allows to explicit the meaning of an address on the logic circuit. For instance if the KNX group address ```1/1/1``` is configured to turn on or off the lights of a room, for readability it is clearer to refer to it by using an alias ```light_room_1``` which conveys more information to the user / technician.

- **Portability**: allows to transfer the logic circuits from one location to another, even if the KNX addresses used are different. For instance, if the wind speed measured by an anemometer is transmitted on ```0/2/0``` to the location ```A``` and on ```0/2/3``` to the location ```B```, then for portability reasons it is more practical, on the two cases, to access to it by using the common alias **wind** (see <a href="#FIGURE_16">Figure 16</a> below).
<center>

 <span id="FIGURE_16"/>
  
![logic_70.png](../assets/logic/logic_70.png)


 
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 16: Portability, the gate on the left refers to the KNX group address of the wind (0/2/0). This gate only works in location A. However, using an alias as on the gate on the right (wind), the same circuit can be used (exported and imported) for the two locations (A & B) without modifications. </sub></sup></b></figcaption>
  </center>

- **Solves address name conflicts** : when several gateways have addresses with same names, it becomes necessary to differentiate those. For instance if there is 2 KNX gateways (gateway ```A```, and gateway ```B```), and in each of the two buses the wind speed is measured and communicated on the group address ```0/2/0```, then it is possible to distinguish the addresses by assigning  to each a different alias, as shown in <a href="#FIGURE_17">Figure 17</a>. (Note that it is also possible to solve a name conflict without aliases. With the special character ```¬``` it is possible to define the gateway name in the address name, such as ```A¬0/2/0``` is the knx group address ```0/2/0``` of the gateway named `A`, and ```B¬0/2/0``` is the same address, but the one used on the KNX line ```B```).

<center>

 <span id="FIGURE_17"/>
  
![logic_71.png](../assets/logic/logic_71.png)

  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 17: The alias solves an address conflict. The aliases A_wind and B_wind permit to distinguish wind speeds transmitted on the same KNX group address (0/2/0), but coming from two distinct KNX lines (gateways KNX A and KNX B). The circuit here selects the maximum of the two values. </sub></sup></b></figcaption>

 </center>

- **Grouped actions** : it is possible to assign the same alias to different addresses, and then use that single alias in the logic circuit to perform group actions on all the addresses having that common alias. Note that a single address can have multiple aliases by using the separator character ```¬``` between each alias when editing the alias column (i.e. if an address has the alias ```X¬Y¬Z```, it has in fact 3 different aliases: ```X```, ```Y```,and ```Z```). 



&nbsp;

<h2 id="HEADER2_5" class="line">2.5	Advanced Functionalities</h2>

The command of the advanced features requires more skills but allows to operate in all kinds of situations. The following topics will be covered :

- The advanced mode ( <a href="#HEADER2_5_1">Section 2.5.1</a> ), which is present on some of the gates, displays previously hidden advanced inputs/outputs. The advanced mode enables more features and dynamic control of some gate parameters.

- The tasks scheduling ( <a href="#HEADER2_5_2">Section 2.5.2</a> ), which explains how to schedule unique or periodic tasks.

- The advanced expressions ( <a href="#HEADER2_5_3">Section 2.5.3</a> ). This section shows more powerful ways of using the « Expression » gate. 

- The programmable gate ( <a href="#HEADER2_5_4">Section 2.5.4</a> ), with which you can create your own custom gates in JavaScript.

&nbsp;

<h3 id="HEADER2_5_1" class="line">2.5.1 Advanced Mode</h3>


The advanced mode, when it is activated on a gate, adds inputs/output to the gate. It lets you dynamically control the gate during the circuit execution : enable it, disable it, pause it, or change its parameters. The following gates support the advanced mode :
- The triggers ( <a href="#FIGURE_18">Figure 18</a> )
- Les actuators (  <a href="#FIGURE_19">Figure 19</a> ,  <a href="#FIGURE_20">Figure 20</a> ) 
- The delay gate ( <a href="#FIGURE_21">Figure 21</a>  )

&nbsp;

<center>
 
<span id="FIGURE_18"/>
  
![logic_72.png](../assets/logic/logic_72.png)

<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 18: Triggers in advanced mode. The gates can be dynamically activated / deactivated and parameters such as the address being listened to (here 2/2/2) can be modified during execution. </sub></sup></b></figcaption>

  &nbsp;
<span id="FIGURE_19"/>
  
![logic_73.png](../assets/logic/logic_73.png)

<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 19: Actuators in advanced mode. </sub></sup></b></figcaption>

  &nbsp;

  <span id="FIGURE_20"/>
  
  ![logic_74.png](../assets/logic/logic_74.png)

<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 20: Multiple writings. Writes a value (here 1) on multiple addresses using a table of addresses (here [2/2/0,2/2/1,2/2/2,2/2/3]). Using the  "Scission" gate it is possible to retrieve the result of each write operations (success or error). </sub></sup></b></figcaption>
  
&nbsp;
  
  
  <img id="FIGURE_21" src="../assets/logic/logic_75.png" width="500">
  

<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 21: The "Delay" gate in advanced mode. Allows to pause and modify the delay dynamically. </sub></sup></b></figcaption>
  
  
</center>

&nbsp;

<h3 id="HEADER2_5_2" class="line">2.5.2 Task Scheduling</h3>

The task scheduling can be done by using the « timer » gate. The timer gate includes different kinds of values ( <a href="#FIGURE_22">Figure 22</a> ) :

- The number (positive integers), allows to repeat an action each  x milliseconds/seconds/minutes/hours/days.

- The dates ( <a href="#TABLE_10">Table 10</a> ), allowing the scheduling of a task at a defined date.

- The cron format ( <a href="#FIGURE_23">Figure 23</a>,  <a href="#TABLE_11">Table 11</a> ), which is the format used by UNIX OS for scheduling recurring tasks.

&nbsp;

<center>

<img id="FIGURE_22" src="../assets/logic/logic_76.png" width="600">
 


<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 22: The "Timer" gate in advanced mode allows to pause and modify the schedule dynamically. </sub></sup></b></figcaption>
  
  &nbsp;
 
 <img id="TABLE_10" src="../assets/logic/logic_79.png" width="600">
 
   <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Table 10: Examples of Crons. </sub></sup></b></figcaption>
  
  &nbsp;
  

 <img id="FIGURE_23" src="../assets/logic/logic_77.png" width="400">
  
  
 <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 23: Cron format. The days of the week are numbered from Sunday (0) to Saturday (6). </sub></sup></b></figcaption>
  
  &nbsp;
  
 <img id="TABLE_11" src="../assets/logic/logic_78.png" width="700">
  
   <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Table 11: Task scheduling by using the standard date format « hh:mm:ss jj.mm.aaaa ». The recurring tasks are scheduled with the joker character « * ».. </sub></sup></b></figcaption>
  

  
</center>

&nbsp;


<h3 id="HEADER2_5_3" class="line">2.5.3	Advanced Expressions</h3>


The expression gate is not limited only to simple formulas as ```(a+b)/2```. Instead, an expression actually is a line of code interpreted by the **JavaScript** engine. This gate makes possible a number of operations on the values :  
- Logic operations and comparisons. For instance : ```(a > b && a > c) || a == 0``` returns ```1``` if a is bigger than ```b``` and ```c```, or if ```a``` equals ```0```. Otherwise it returns ```0```.

- Ternary operator: ```a == b ? 10 : -10``` returns ```10``` if ```a``` equals ```b```, and otherwise ```0```

- Call native JavaScript mathematical functions such as : ```acos(x) asin(x) atan(x) atan2(y,x) ceil(x) cos(x) exp(x) floor(x) log(x) max(x,y,z,...,n) min(x,y,z,...,n) pow(x,y) random() round(x) sin(x) sqrt(x) tan(x)```

- Call string functions such as : ```charAt() concat() indexOf() lastIndexOf() match() replace() search() slice() split() substr() substring() toLowerCase() toUpperCase() trim()```

- Use regular expressions : ```/eat.*cheese/.test("I eat swiss cheese")``` returns 1.

- Call functions  to work on arrays : ```concat() every() filter() join() map() reduce() reduceRight() reverse() slice() some() sort() …```  
<a href="#FIGURE_24">Figure 24</a> shows how to work on an array of values using expressions.

- And many other applications...

<center>
 
  <span id="FIGURE_24"/>
  
![logic_80.png](../assets/logic/logic_80.png)

   <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 24: The upper part illustrates an interesting way of implementing a stack. The stack is modified by using the "push" function to add a new value and the  "pop" function to remove its last added value. In the lower part, values are randomly piled on the stack and then removed from the stack. Note that the  « expressions » gates uses native JavaScript functions "concat()", "slice()", "floor()", and "random()" to build the stack and generate random numbers. </sub></sup></b></figcaption>
  
  
</center>

&nbsp;

<h3 id="HEADER2_5_4" class="line">2.5.4	Programmable Gate</h3>


The programmable gate permits to create custom made gates using the **JavaScript** programming language. This powerful programming tool can be used to fullfill virtualy any tasks / use cases. 

The list below goes through some key features offered by the programmable gates : 
- **Export** & **Import** capabilities let you re-use implemented gates across different projects.

- Unlimited number of custom inputs and outputs.

- Unlimited number of custom configurable parameters.

- Access to **JavaScript** native objects (```Object```, ```Array```, ```Buffer```, ```Math```, ```String```, ```Date```, …).

- Access to useful **node.js** modules such as: ```assert```, ```buffer```, ```crypto```, ```dgram```, ```dns```, ```domain```, ```events```, ```http```, ```https```, ```later```, ```net```, ```os```, ```path```, ```stream```, ```string_decoder```, ```suncalc```, ```tty```, ```url```, ```util```, ```zlib``` and more.

- [Ace code editor](https://ace.c9.io/) (a web-based **JavaScript** code editor) integrated with the automatic detection of errors and auto-completion.

- A **console** showing information useful for the debugging.

The following figures demonstrate multiples use-cases:


- <a href="#FIGURE_25">Figure 25</a> shows the basic implementation of a counter, and <a href="#TABLE_12">Table 12</a> explains how to access the value of an input and execute an output from the programmable gate code.
- <a href="#FIGURE_26">Figure 26</a> (PID controller) and <a href="#FIGURE_27">Figure 27</a> (Pulse Width Modulation) show two examples of the use of programmable gates for room temperature regulation.
- <a href="#FIGURE_28">Figure 28</a> illustrates a gate useful in home automation which calculates the time of sunrise and sunset from the latitude and longitude. This gate is practical for carrying out actions at particular times of the day (raising blinds in the morning, lowering the blinds in the evening, turning on lights, closing a door, etc.). The implementation ( <a href="#TABLE_13">Table 13</a> ) uses the ```suncalc``` module to perform solar calculations. Note: the calculations do not take into account the relief which could, for example, delay sunrise by a few minutes. If this is the case, a delay can be added using a ```delay``` gate ( <a href="#FIGURE_29">Figure 29</a> ) or directly in the code.

<center>

<span id="FIGURE_25"/>
  
![logic_81.png](../assets/logic/logic_81.png)
  
 
<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 25 : Implementation of a counter. Open the code editor by double clicking on the gate from the interface. On the « Context » tab you can find some code valued at the start of the circuit. The other tabs contain code called when a new value is received on the corresponding input (here « a »).  Note : the function console.log() allows to keep track of the execution of a log window linked to the gate.</sub></sup></b></figcaption>
  


&nbsp;
  
<span id="TABLE_12"/>

| Access to the input ```a``` value | Executes <span style="font-weight:bold;color:#FF4500">1</span> on the output  ```c```  |
|---|---|
| ```Gate.inputs.a.value``` | ```Gate.outputs.c.exec(```<span style="font-weight:bold;color:#FF4500">1</span>```)``` |
| ```inputs.a.value``` | ```outputs.c.exec(```<span style="font-weight:bold;color:#FF4500">1</span>```)``` |
| ```a``` | ```c(```<span style="font-weight:bold;color:#FF4500">1</span>```)``` |

<figcaption style="line-height:0.8" align = "center"><b><sup><sub>Table 12 : Three alternative ways of accessing the value of an input and execute an output from the code of a programmable gate.</sub></sup></b></figcaption>
    
  &nbsp;
  
  <span id="FIGURE_26"/>
  
 ![logic_82.png](../assets/logic/logic_82.png)
  
  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 26: Simple implementation of a PID regulator (Proportional, Integral, and Derivative actions). In this loop of
regulation, the PID adjusts the opening of the valve (+0.3%) so that the temperature measured in the room (17°C) approaches the
set temperature (20°C).
</sub></sup></b></figcaption>
  
&nbsp;
  
  <span id="FIGURE_27"/>
  
  ![logic_83.png](../assets/logic/logic_83.png)
  
  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 27: Implementation of a PWM (Pulse Width Modulation) gate. In this regulation loop, the PWM gate allows
to open (1) / close (0) the heating valve for a certain period of time defined by the period (here 60 seconds) and the
percentage (here 50.3%) of the time the valve must remain open. Pulse width modulation is useful in the case
where the opening degree of the valve is not adjustable and only accepts a binary value: open or closed.</sub></sup></b></figcaption>
  
  &nbsp;
  
  <img id="FIGURE_28" src="../assets/logic/logic_84.png" width="500">
 
  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 28 “Sun” gate. Executions (right outputs) are triggered when the sun rises (sunrise), is at its highest
(solorNoon), sets (sunset), etc… the bottom outputs indicate the next event and the remaining time (here dawn is expected
in 9 hours 47 minutes and 10 seconds). In order to be able to carry out the calculations, two parameters were added to this gate: the
latitude and longitude (here 46°12'N, 06°09'E corresponding to the location of Geneva).</sub></sup></b></figcaption>

  &nbsp;
  
  <img id="FIGURE_29" src="../assets/logic/logic_85.png" width="400">
  
  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Figure 29 “Sun” gate. Here, due to the relief, a delay of 10 minutes is added to the sunrise calculation.
</sub></sup></b></figcaption>
  
  
 </center>
 
 
&nbsp;

<span id="TABLE_13"/>
 
```javascript
var suncalc = require('suncalc'); //https://github.com/mourner/suncalc
var nextTimer = null;
//schedules execution of next event (sunrise/sunset/...)
function scheduleNextEvent(startTs){
	var now = Date.now();
	//compute events timestamps based on latitude and longitude parameters
	var res = suncalc.getTimes(startTs ? startTs : now,latitude,longitude);
	var keys = outputs.filter(function(o){return o.position == 'right'}).
								map(function(o){return o.name});
	var tss = keys.map(function(k){return res[k].getTime()});
	var tsMin = tss.map(function(ts){return ts < now ? Number.MAX_VALUE :ts}).
								reduce(function(a,b){return Math.min(a,b)});

	if(tsMin !== Number.MAX_VALUE){ //timestamp of the next event found
		var indexMin = tss.indexOf(tsMin);
		var output = outputs[keys[indexMin]];

		nextTimer = setTimeout(function(){ //executed when the event happens
			output.exec(1); //send an impulsion to the correct output.
			scheduleNextEvent();
		},tsMin-now);

		next(keys[indexMin]); //indicates the next event(sunrise/sunset/...)
	}
	else{ //all the events (sunrise/sunset/..) are past for today
		scheduleNextEvent(now+1000*60*60*24); //find tomorrow next event
	}
}
//countdown until next event (sunrise/sunset/...)
function countdown(){
	var tsl = Math.round(nextTimer.next()/1000); // total seconds left
	var s = tsl % 60; // seconds left
	var m = Math.floor(tsl/60) % 60; //minutes left
	var h = Math.floor(tsl/3600); // hours left
	seconds(s); //outputs the seconds left
	if(this.m != m){ //outputs the minutes left (when it changes)
		this.m = m;
		minutes(m);
	}
	if(this.h != h){ //outputs the hours left (when it changes)
		this.h = h;
		hours(h);
	}
}
scheduleNextEvent(); //start at initialization
countdown(); //update coutdown at initialization
setInterval(countdown,1000); // update countdown every seconds
```

  <figcaption style="line-height:0.8" align = "center"><b><sup><sub>Table 13 : Implementation of the “Sun” gate (calculation of sunrises and sunsets) using the nodejs suncalc module. This code is executed once when the circuit starts.</sub></sup></b></figcaption>


                                                  
                                     
