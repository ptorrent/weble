---
title: "Drivers"
description: "Catalog of all communication drivers supported by the Weble IoT Universal Gateway"
path: iot/drivers
---

<center>
<img src="../assets/drivers/drivers_overview.svg" width=750/>
</center>

The Weble IoT Universal Gateway communicates with external devices and services through **drivers**. Each driver implements a specific communication protocol and exposes the data it exchanges as **addresses** — protocol-agnostic data points that can be read, written, routed, logged, and visualized like any other.

&nbsp;

# How drivers work

1. **Gateways** — a *gateway* is one running instance of a driver, configured to talk to a specific device or service. You can run multiple gateways of the same driver in parallel (e.g. two Modbus masters connecting to two different PLCs).

2. **Addresses** — each gateway exposes its data as addresses. Depending on the protocol, the driver either **polls** the device to fetch values (Modbus master), **receives** values pushed by the device (BACnet COV, EnOcean radio, MQTT), or **sends** values when written to (SMTP, SMS).

3. **Inter-protocol routing** — addresses from any driver can be routed to addresses of any other driver. A Modbus temperature register can feed a BACnet analog value, an MQTT topic, a CSV export and an email alert simultaneously. The [routing engine](/iot/routes) supports value transformations via JavaScript or [Blockly](/iot/blockly) visual programming.

4. **Logic module** — the [logic module](/iot/logic) provides programmable logical circuits for complex automation scenarios using visual block diagrams.

5. **Logging & monitoring** — any address value can be logged for historical analysis, energy dashboards, and trend visualization through the [views](/iot/views) system.

6. **API access** — the entire system can be controlled programmatically via the [JavaScript peers API](/iot/api/peers) and the [REST API](/iot/api/rest).

&nbsp;

# Building automation

Field-bus and BACS protocols for HVAC, lighting, metering, and industrial control.

| Driver | Description |
|---|---|
| [Modbus](/iot/drivers/modbus) | The ubiquitous master-slave protocol for industrial devices. Supports RTU (serial RS485) and TCP/IP, both master and slave roles. |
| [BACnet](/iot/drivers/bacnet) | Building Automation and Control Network — the standard for HVAC, lighting, and access control systems. Client and server. |
| [KNX](/iot/drivers/knx) | German open standard for commercial and residential building automation (lighting, heating, blinds). |
| [OPC UA](/iot/drivers/opcua) | Industrial communication standard (Industry 4.0). Client and server with COV subscriptions, security, and historical data. |
| [DALI 1 / DALI 2](/iot/drivers/dali) | Digital Addressable Lighting Interface for professional lighting control. |
| [M-Bus](/iot/drivers/mbus) | European standard (EN 13757) for remote reading of utility meters (water, gas, heat, electricity). Serial, TCP, and wireless. |
| [SAIA S-Bus](/iot/drivers/saia) | Saia-Burgess PCD controller communication via Ether S-Bus UDP protocol. |
| [ADS (Beckhoff)](/iot/drivers/ads) | Beckhoff TwinCAT ADS protocol for PLC communication with symbol and raw addressing. |
| [EnOcean](/iot/drivers/enocean) | Battery-free wireless sensors and switches using energy harvesting technology (868 MHz). |
| [Luxmate (Zumtobel)](/iot/drivers/luxmate) | Zumtobel/Tridonic Luxmate lighting control system via TCP/IP or serial. |
| [OBIS / IEC 62056](/iot/drivers/obis) | Energy meter reading via D0, SML, DLMS/COSEM, and EFR protocols with OBIS code addressing. |
| [Impulse](/iot/drivers/impulse) | Pulse counter for energy meters with configurable increment, offset, and instantaneous rate calculation. |
| [IO](/iot/drivers/io) | Physical inputs/outputs of the gateway hardware — digital I/O, analog I/O, LEDs, 1-Wire temperature sensors. |
| [SNMP](/iot/drivers/snmp) | Simple Network Management Protocol for monitoring network infrastructure and devices. |

&nbsp;

# IoT & cloud

Cloud platforms, wireless networks, web protocols, and consumer IoT integrations.

| Driver | Description |
|---|---|
| [MQTT](/iot/drivers/mqtt) | The standard IoT messaging protocol. Client and broker modes for pub/sub communication with any MQTT-compatible platform. |
| [HTTP / HTTPS](/iot/drivers/http) | Versatile HTTP server and client with REST API, WebSocket, OAuth2, static file serving, and custom web visualizations. |
| [Zigbee](/iot/drivers/zigbee) | Zigbee mesh network via zigbee2mqtt — supports hundreds of Zigbee sensors, lights, and actuators. |
| [LoRaWAN](/iot/drivers/lorawan) | Long-range low-power wireless — the gateway acts as a LoRaWAN end-device transmitter via USB module. |
| [Smart-me](/iot/drivers/smart-me) | Swiss cloud platform for smart energy meters — import devices, monitor consumption, and manage meters remotely. |
| [Meteomatics](/iot/drivers/meteomatics) | Professional weather API with 100+ parameters, forecasts, and historical data for energy optimization. |
| [Weather (CH/FR/BE)](/iot/drivers/weather) | Free weather forecast data for Switzerland, France, and Belgium via prevision-meteo.ch. |
| [oBIX](/iot/drivers/obix) | Open Building Information Exchange — REST/HTTP protocol for building automation systems (Niagara, Honeywell). |
| [Velux KLF-200](/iot/drivers/velux) | Control Velux windows, blinds, and shutters via the KLF-200 io-homecontrol gateway. |
| [Remote Gateway](/iot/drivers/remote) | Proxy/replica of a gateway running on another Weble device — access remote site data via VPN as if local. |
| [API](/iot/drivers/api) | Exposes the gateway's data through a JSON API for custom integrations and external applications. |

&nbsp;

# Alarming & notifications

Outbound channels for alerting and operator notification.

| Driver | Description |
|---|---|
| [SMTP](/iot/drivers/smtp) | Send alert emails via any SMTP server with support for attachments and HTML content. |
| [SMS](/iot/drivers/sms) | Send and receive SMS via local SIM modem or Weble cloud SMS service, with automatic failover. |
| [SMPP](/iot/drivers/smpp) | Short Message Peer-to-Peer protocol — SMPP server and client for professional SMS gateway integration. |
| [Notification](/iot/drivers/notification) | Push notifications to Android and iOS devices via the Weble mobile application. |

&nbsp;

# System & data management

Internal services for scheduling, storage, file handling, and system control.

| Driver | Description |
|---|---|
| [Cron](/iot/drivers/cron) | Time-based task scheduler using cron expressions for periodic automation, scheduled reads, and HVAC schedules. |
| [Internal](/iot/drivers/internal) | Virtual addresses for storing values, intermediate routing variables, configuration parameters, and route functions. |
| [System](/iot/drivers/system) | Gateway hardware monitoring (CPU, memory, temperature, disk, network) and process control. |
| [FTP](/iot/drivers/ftp) | FTP/SFTP client for browsing, uploading, downloading, and managing files on remote servers. |
| [CSV](/iot/drivers/csv) | Generate and export CSV data files for energy reporting and historical data archival. |

&nbsp;

# Additional drivers

The following drivers are available on the gateway for specific integrations and niche systems. They are fully functional but do not yet have their own documentation page — contact Weble for usage details and configuration examples.

**Building automation**

Sauter Vision Center · MaxComm · USS · Thies Clima · Synaptiq · Gestinergie Canbus · DMX · Sonos · Z-Wave · MyStrom · Luxtronik

**IoT & cloud**

AWS IoT · Microsoft Azure IoT · Google Cloud IoT · ClearBlade IoT Core · BMW ConnectedDrive · Philips Hue · Google Nest · Home Connect (Bosch / Siemens) · uHoo · 75F · Locatee · Gat Relaxx · Altis · OZW Siemens · Philips SICP

**Alarming**

eAlarm · ESPA 4.4.4 · ICX

**System & data**

File System · Sick

&nbsp;

# Custom driver development

If the protocol or device you need is not listed above, **Weble develops custom drivers on request**. Whether it is a proprietary PLC protocol, a specific cloud API, or a niche building automation system — contact us to discuss your integration needs.

