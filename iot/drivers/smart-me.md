---
title: "Smart-me"
description: "Smart-me cloud energy monitoring platform — meter import, consumption data, and device management."
path: iot/drivers/smart-me
---

The Smart-me driver connects to the [smart-me](https://smart-me.com) cloud platform for energy monitoring and management. Smart-me provides smart energy meters and a cloud API for reading meter data, monitoring consumption, and managing devices remotely.

The driver connects to the smart-me REST API and imports all registered meters and their properties as gateway addresses.

&nbsp;

# 1. Getting started

Create a new gateway and select the **Smart-me** driver. Configure:

- **Username** / **Password**: your smart-me account credentials.
- **Server URL**: the API endpoint (default: ``https://smart-me.com/api``).

Once started, use the context menu **Smart-me** > **Import devices** to discover and import all meters registered on your smart-me account. Each meter and its properties are created as addresses.

&nbsp;

# 2. Gateway parameters

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Name | name | A descriptive name. |
| Cluster&nbsp;ID | cluster | Cluster identifier. |
| Description | description | Optional description. |
| Username | username | smart-me account username. |
| Password | password | smart-me account password. |
| Simultaneous&nbsp;requests | simultaneousRequests | Number of parallel API requests. Default: ``5``. |
| Request&nbsp;timeout | requestTimeout | API request timeout in milliseconds. Default: ``15000``. |
| Server&nbsp;URL | url | smart-me API endpoint. Default: ``https://smart-me.com/api``. |

&nbsp;

# 3. Addresses

## 3.1 Address format

Addresses use the prefix ``%smart-me:`` followed by the device ID and property path:

- ``%smart-me:<deviceId>`` — the main meter address (polling is configured here)
- ``%smart-me:<deviceId>/CounterReading`` — current counter reading
- ``%smart-me:<deviceId>/Voltage`` — voltage
- ``%smart-me:<deviceId>/Current`` — current
- ``%smart-me:<deviceId>/ActivePower`` — active power

## 3.2 Address parameters

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Name | name | The smart-me address. |
| Polling | polling | Refresh interval in milliseconds. Only configurable on the main device address (not sub-properties). |
| Description | description | Optional description. |
| Log | log | Logging mode. |

## 3.3 Device management

Via the context menu **Smart-me**, you can:

- **Import devices** — discover and import all meters from your smart-me account. An optional filter can be applied to import only specific devices.
- **Create device** — register a new virtual meter on the smart-me platform by selecting the energy type and entering the serial number.

Addresses are automatically created during import. Manual address insertion is not available.

