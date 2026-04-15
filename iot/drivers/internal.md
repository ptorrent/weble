---
title: "Internal"
description: "Internal driver — virtual addresses for storage, intermediate variables, and route functions"
path: iot/drivers/internal
---

The Internal driver provides **virtual addresses** for storing values within the gateway. Unlike other drivers that communicate with external devices, the Internal driver operates entirely in memory — it has no physical connection and no protocol overhead. It is one of the most versatile tools in the gateway, used for:

- **Intermediate routing values** — storing computed values between route stages, or defining route functions as addresses.
- **Custom variables** — creating variables that can be read/written from routes, the logic module, or the JavaScript API.
- **Configuration storage** — persisting user-defined settings or parameters on the SD card.
- **Data aggregation** — combining values from multiple protocols into a unified set of addresses.

&nbsp;

# 1. Getting started

## 1.1 Creating an Internal gateway

Create a new gateway and select the **Internal** driver. The gateway configuration is minimal — only a **Name** and optional **Description** are needed. No connection parameters are required.

Once the gateway is started (it connects instantly), you can start inserting addresses.

<!-- screenshot: Internal gateway creation — just name and description -->

## 1.2 Inserting addresses

Insert a new address in the Internal gateway. Addresses are prefixed with ``$`` (similar to variables in programming languages):

- ``$temperature`` — a simple variable
- ``$room1/temperature`` — organized hierarchically with ``/``
- ``$config/threshold`` — a configuration value

The address tree displays all internal addresses in a hierarchical structure.

## 1.3 Important: Store value (remanent)

By default, internal addresses store values **in memory only** — values are **lost on reboot**. If a value must survive a gateway restart (e.g. a configuration parameter, a counter, a setpoint), enable **Store value** (set to ``always``) on the address. This persists the value to the **SD card**.

> **Tip:** Only enable Store value when necessary. Frequent writes to the SD card (e.g. a value changing every second) can reduce the SD card lifespan. For values that change often and don't need persistence, leave Store value on ``never``.

&nbsp;

# 2. Gateway parameters

The Internal gateway has minimal configuration:

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Name | name | A descriptive name for this Internal gateway instance. |
| Description | description | Optional description. |

No cluster, no connection parameters. The gateway runs in-process (no separate process) to save memory.

&nbsp;

# 3. Addresses

## 3.1 Address format

Internal addresses use the ``$`` prefix:

- ``$myVariable``
- ``$sensors/average``
- ``$config/alertThreshold``

Addresses can be organized hierarchically using ``/`` and are displayed as a tree in the UI. You can also **drag and drop** addresses from other drivers onto the Internal gateway — the address name is automatically converted (e.g. ``%mbus:1/0/value`` becomes ``$1/0/value``).

## 3.2 Address parameters

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Name | name | The address name, prefixed with ``$``. |
| Description | description | Optional description. |
| Datatype | datatype | Value type constraint: ``any`` (default, accepts any value), ``number`` (rejects non-numeric values), ``string`` (rejects non-string values), or ``extend`` (deep-merges JSON objects instead of replacing them). |
| Log | log | Logging mode: ``never``, ``on update``, ``always``, or a duration in milliseconds. |
| Store&nbsp;value | remanent | Value persistence: ``never`` (value lost on reboot, default), ``always`` (persisted to SD card), or a duration in milliseconds. |
| Read&nbsp;only | readOnly | If enabled, the address value cannot be modified through the UI grid (it can still be written programmatically via routes or the API). |

## 3.3 Datatypes

| Datatype | Behavior |
|---|---|
| ``any`` | Accepts any value: numbers, strings, JSON objects, arrays, etc. |
| ``number`` | Only accepts numeric values. Non-numeric writes are rejected with an error. |
| ``string`` | Only accepts string values. Non-string writes are rejected with an error. |
| ``extend`` | When a JSON object is written, it is **deep-merged** with the existing value instead of replacing it. Useful for incrementally updating complex objects. |

## 3.4 Address JSON example

```json
{
  "datatype": "number",
  "remanent": true,
  "readOnly": false
}
```

&nbsp;

# 4. Use cases

## 4.1 Intermediate routing variable

A common pattern is to use an internal address as an **intermediate variable** between two routes. For example, to convert a Modbus temperature value from Fahrenheit to Celsius before sending it to BACnet:

1. **Route 1**: ``%M1`` → ``$tempCelsius`` with a routing function ``(value - 32) * 5/9``
2. **Route 2**: ``$tempCelsius`` → ``%bac:local/analogValue:1`` (direct value routing)

This separates the conversion logic from the protocol routing and makes the intermediate value visible and loggable.

## 4.2 Route functions using internal addresses

When creating a [route](/en/iot/routes), there are two ways to define custom routing logic:

1. **Inline function** — write the JavaScript function directly in the route's function field. Simple but the function is embedded in the route and not reusable.

2. **Internal address function** — store the JavaScript function as the value of an internal address (with **Store value** enabled), then reference that address in the route. The function is reusable across multiple routes and can be updated without modifying the routes themselves.

For method 2, create an internal address (e.g. ``$fn/convertTemp``), enable **Store value**, and write a JavaScript function as its value. Then in the route, reference this address as the routing function.

## 4.3 Configuration parameters

Internal addresses with **Store value** enabled are ideal for storing configuration values that should persist across reboots:

- ``$config/alertThreshold`` — a temperature threshold (e.g. ``30``)
- ``$config/alertEmail`` — an email address for notifications
- ``$config/enabled`` — an on/off flag

These values can be used in route functions or the logic module to make the system behavior configurable without modifying routes.

## 4.4 Data aggregation

Internal addresses can be used to aggregate data from multiple protocols into a unified namespace. For example:

- Route ``%M1`` (Modbus temperature) → ``$building/floor1/temperature``
- Route ``%bac:local/analogInput:1`` (BACnet humidity) → ``$building/floor1/humidity``
- Route ``%mbus:1/0/value`` (M-Bus energy) → ``$building/floor1/energy``

The ``$building/...`` addresses provide a protocol-agnostic view of the data that can then be routed to MQTT, the cloud, or any other destination.

&nbsp;

# 5. Address properties

| Property | Value |
|---|---|
| Readable | Yes |
| Writable | Yes (unless Read only is enabled) |
| Routable | Yes |
| Loggable | Yes |
| Auto-creation | Yes — writing to a non-existing address creates it automatically |

&nbsp;

# 6. Developer reference

| Property | Value |
|---|---|
| Address regex | ``$`` prefix (any string starting with ``$``) |
| Readable | Yes — returns current cached value |
| Writable | Yes — validated by datatype |
| Internal | Yes (runs in-process, no separate process) |
| Auto-creation | Yes — writing to a non-existing address creates it with ``readOnly: false, remanent: false`` |

### Write behavior by datatype

```javascript
// datatype 'number' — rejects non-numeric, coerces strings
writeValue('$temp', 22.5)       // OK
writeValue('$temp', 'hello')    // Error: "not a number"

// datatype 'string' — rejects non-strings
writeValue('$name', 'Room 1')   // OK
writeValue('$name', 42)         // Error: "not a string"

// datatype 'extend' — deep-merges objects
writeValue('$config', { a: 1 })       // value = { a: 1 }
writeValue('$config', { b: 2 })       // value = { a: 1, b: 2 }

// datatype '' (any) — accepts anything
writeValue('$data', { complex: [1, 2, 3] })  // OK
```

### Notes

- Reads and writes are serialized to avoid race conditions
- Remanent values are stored at ``DATADIR/<gateway_id>/<address_id>``
- Values can be JavaScript functions (stored and persisted)

