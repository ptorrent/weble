---
title: "oBIX"
description: "Open Building Information Exchange REST protocol driver for building automation integration."
path: iot/drivers/obix
---

oBIX (Open Building Information Exchange) is a REST-based protocol for building automation systems. It provides a standardized way to access building data via HTTP/XML, making it interoperable with web technologies. oBIX is used by several building automation vendors including Tridium Niagara, Honeywell, and Siemens.

The *Weble* universal gateway oBIX driver acts as an **oBIX client** that connects to an oBIX server via HTTP to read and write building automation data points.

The driver supports:

- **Automatic topology discovery** — browse and import the oBIX server's address space.
- **Per-address polling** — each data point can have its own refresh interval.
- **Parallel queries** — configurable number of simultaneous HTTP requests.
- **Type-aware editing** — boolean, real, and string values are handled with appropriate editors.
- **Drag-and-drop to BACnet** — addresses can be dragged onto a BACnet gateway to automatically create routes with unit and description mapping.

&nbsp;

# 1. Getting started

Create a new gateway and select the **Obix** driver. Configure:

- **Host**: the URL of the oBIX server (e.g. ``http://192.168.1.100``).
- **Servlet name**: the oBIX servlet path (default: ``obix``).
- **Username** / **Password**: credentials for the oBIX server (if authentication is required).

Once connected, addresses can be manually created or discovered by browsing the oBIX topology.

&nbsp;

# 2. Gateway parameters

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Name | name | A descriptive name. |
| Cluster&nbsp;ID | cluster | Cluster identifier. |
| Description | description | Optional description. |
| Username | username | oBIX server username. |
| Password | password | oBIX server password. |
| Host | host | oBIX server URL (e.g. ``http://192.168.1.100``). |
| Servlet&nbsp;name | servletName | oBIX servlet path. Default: ``obix``. The full URL is built as ``<host>/<servletName>/...``. |
| Port | port | Optional port override. Leave empty to use the port from the host URL. |
| Parallel&nbsp;queries | parallelQueries | Number of simultaneous HTTP requests. Default: ``10``. |
| Default&nbsp;Polling | defaultPolling | Default polling interval in milliseconds for all addresses. ``0`` = no polling. |
| Topology&nbsp;refresh | refreshInterval | Interval in milliseconds for automatic topology refresh. ``0`` = disabled. |
| ASCII&nbsp;Path | asciiPath | If enabled (default), encodes address paths as ASCII for compatibility. |

&nbsp;

# 3. Addresses

## 3.1 Address format

Addresses use the prefix ``%obix:`` followed by the oBIX object path:

- ``%obix:Building/Floor1/Room101/Temperature`` — a temperature point
- ``%obix:Building/Floor1/Room101/Setpoint`` — a writable setpoint

Addresses are displayed in a tree structure based on the ``/`` path separator.

## 3.2 Address parameters

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Name | name | The oBIX address path. |
| Polling | polling | Per-address polling interval in milliseconds. Overrides the gateway default. |
| Description | description | Optional description. |
| Log | log | Logging mode. |

## 3.3 Address tabs

| Tab | Description |
|---|---|
| **Addresses** | Building automation data points. |
| **Driver** | Driver system information and status. |

## 3.4 Address properties

Writable addresses have ``json.writable = true``. The value editor adapts automatically to the data type:
- **Boolean** values → checkbox editor
- **Real** values → float number editor
- **String** values → text editor

| Property | Value |
|---|---|
| Readable | Yes (for top-level addresses) |
| Writable | Depends on the oBIX object (``json.writable``) |
| Routable | Yes |
| Loggable | Yes |

## 3.5 Drag-and-drop to BACnet

oBIX addresses can be dragged onto a BACnet gateway grid to automatically create routes. The driver automatically maps oBIX metadata (unit, description, object name) to the corresponding BACnet object properties.

