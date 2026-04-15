---
title: "Gateways"
description: "Gateway management — insert, edit, start, stop, and restart driver instances"
path: iot/gateways
---

# Gateways

Gateways are the central element of the Universal IoT Gateway. Each gateway can integrate different elements based on various communication protocols. The settings are also specific to each protocol.

There is no inherent limit on the number of gateways, but it is advisable to consider resource usage. However, it is possible to create "clusters" to group certain processes related to gateways with one or more of them.

The operation of gateways requires licensing, and command references are separate, except for the F099 version, which includes all protocols available for unrestricted use.

Routes and gateway monitoring are also available from this menu.

![gateways-pannel.png](../assets/gateways/gateways-pannel.png)

## Insert a gateway

To create a new gateway, click the **+ Add gateway** button at the top of the gateway list. A wizard opens where you:

1. **Pick a driver** — select the communication protocol the gateway will speak (Modbus, BACnet, KNX, MQTT, …). The full list of available drivers is on the [Drivers](/iot/drivers) page.
2. **Name the gateway** — give it a short, descriptive name. The name is used in dashboards, routes, and the API.
3. **Fill in the driver-specific configuration** — host/port, serial settings, credentials, polling intervals, etc. The fields shown depend on the selected driver — see the corresponding driver page for the meaning of each field.
4. **Save** — the gateway is created in the inactive state. Use **Start** to bring it online.

You can also create gateways programmatically through the [`gateways.insertGateway`](/iot/api/peers/gateways#43-insertgatewaygateway-callback-updategatewaygateway-callback-deletegatewaygatewaykey-callback) peers API method or the equivalent [REST endpoint](/iot/api/rest/peers).

## Edit a gateway

Click an existing gateway in the list to open its configuration form. Every field is editable except the driver type — to change protocols you must delete the gateway and create a new one.

> After confirming the modifications made to a gateway, the gateway will automatically restart if it is active.
{.is-warning}


![gateways-edit-2.png](../assets/gateways/gateways-edit-2.png)

## Start a gateway
![gateways-start.png](../assets/gateways/gateways-start.png)

By starting a gateway, it means that the gateway is now active. When the system restarts, the gateway will be automatically restarted.

> A gateway that has started correctly will have a green background.
> {.is-success}


## Restart a gateway
![gateways-restart.png](../assets/gateways/gateways-restart.png)


## Stop a gateway
![gateways-stop.png](../assets/gateways/gateways-stop.png)

> A stopped gateway will have a red background.
> {.is-info}


