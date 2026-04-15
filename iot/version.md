---
title: "Releases"
description: "IoT Universal Gateway release notes"
path: iot/version
---

r711 (2026-04-01)

---

Log Corrections \& Recompute



New background task system for correcting historical log data — supports programmatic rules, manual edits, and full aggregate recomputation

Tasks can target specific addresses or all addresses automatically

Built-in crash recovery with automatic resume after restart

Protects against conflicting data insertions during corrections



Query System



Counter jump correction at query time — automatically adjusts for meter replacements without modifying stored data

New first\_last\_ts parameter returns actual timestamps of first/last measurements within aggregated intervals

Fixed a long-standing bug where filtered reproduction rows could cause out-of-order stream errors on multi-address queries



Cloud Logging



Automatic reconnection in cloud.js after network drops (no more manual restart needed)

Fixed boxes connecting to wrong cloud server after network recovery

Fixed dead TCP connection detection (reduced from 2+ hours to 30 seconds)

Migrated standalone cloud log server to shared library for easier maintenance

Fixed latent crash in server startup when TLS/TCP config is undefined



Data Integrity



Fixed aggregate recomputation getting stuck after process restart (timestamps blocked at intermediate state)

Fixed tick\_time + cron logging breaking after address cache update

Fixed stale reproduction rows not being cleaned up when real data arrives retroactively



Routing



Fixed routes with buffer not propagating values after congestion (deadlock between buffer and congestion queue)

Fixed deleted routes still executing until process restart



Drivers



MQTT: added remanent (persistent value storage) support for broker mode

Zigbee2MQTT: improved error visibility with recent output capture in crash logs

Modbus RTU decoder: fixed monitor not displaying RX packets during continuous polling

ExportCSV: fixed special characters in address names breaking CSV routing

## r710 (2026-01-28)

## r709 (2026-01-22)

## r708 (2026-01-22)

Added mbus siemens rvd25xx.
Added monitor interface for bacnet.
Improved monitor interface for modbus.
Fixed a bug in routing when the destination does not exists and the gateway destination is defined.

## r707 (2026-01-09)

fixed syntax for node8

## r706 (2026-01-09)


Logged time-series / sensor data waiting to be sent to the database is now automatically saved to disk during connection issues, preventing loss until delivery resumes.

## r705 (2025-12-17)

* fix CSV import for OPC nodeId
* fix Not supported address family on internet statut check



Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate\_v705.wu or online from the webinterface.

## r704 (2025-12-12)



* fix modem IP resolution for S167 kernel 5



Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate\_v704.wu or online from the webinterface.

## r703 (2025-12-10)


Improved modbus loop in case of random timeouts on a slave.

Fixed a bug in SQL logging driver happening when max number of partitions is reached.

Added the status flag in local bacnet trend log objects. 

Fixed an interface bug in the serial <-> TCP bridge configuration. 

Fixed the obis driver to recognize the new serial port unique id format (usb or native serial).

Improved pm2 to kill processes less agressively by letting them close gracefully before force closing the process and sub processes.

## r702 (2025-11-24)

* Remote services : Optimizing VPN parameters for connections to Azure servers 
* Logger : Changing some form parameters



Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate\_v702.wu or online from the webinterface.

## r700 (2025-11-11)


KNX: fixed an issue related to multicast communication



DALI: added holdTimer and resetTimer parameters for DALI2 sensors



BACnet: added important schema updates



BACnet: implemented EDE file import for client devices



BACnet: added the option to enforce text encoding per client device – useful for Chinese BACnet devices that use foreign encodings



Cloud Logger: fixed a bug that caused sporadic crashes



Logging: added tick\_time for log acquisition – allows data to be recorded with the exact sampling timestamp rather than the timestamp of the last value change



For example:



"\* \* \* \* \* tick\_time" → logs every minute with the timestamp exactly matching each minute (e.g. 12:00:00, 12:01:00, 12:02:00, …)



"\* \* \* \* \* \[without tick\_time]" → logs every minute with the real timestamp of the last value received from the driver; if no new value is received, logs at the sampling time (here at the beginning of each minute)



Modbus Monitor: integrated interface to monitor raw and decoded Modbus packets for debugging purposes

## r699 (2025-09-25)


fixed compilation issues with node8 on release r698

## r698 (2025-09-23)


Added modbus packet monitor

## r697 (2025-09-08)

* fix (driver OPC): Blablalbal
* fix (remote services): ...
* new feature (driver Bacnet): Blablabal 


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v697.wu or online from the webinterface.

## r696 (2025-09-08)


fix performance bugs when deleting addresses

## r694 (2025-08-26)


improved routing functions optional asynchronous callbacks management

## r693 (2025-08-21)

## r692 (2025-08-21)


- web interface bugs correction (duplicate Gateway).
- improved wifi hotspot security parameters.
- improved modbus write for routing when the slave supports writes but not reads.

## r691 (2025-07-29)


fixed a bug in routes "buffer" parameter.
fixed a bug in backup feature (fixed missing address values).

## r690 (2025-07-10)

## r689 (2025-07-10)

##

## r687 (2025-06-26)

* various fixes related to the logs subscriptions
* memory optimisations for gateways interface schemas
* fix (VPN) : HTTP2 tunneling were not correctly close.
* new feature (webinterface) : Now exporting json.private

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v687.wu or online from the webinterface.

## r686 (2025-06-02)

* fix (webinterface): Some interface issue
* new feature: Dasbhoard, charts 
* fix (IO driver) : New implementation for One wire bus and IOs (unipi)
* new feature (API driver) : New driver [API](https://wiki.weble.ch/en/iot/api)


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v686.wu or online from the webinterface.

## r684 (2025-06-01)

* Unipi Patron kernel 6.1.55 support


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v683.wu or online from the webinterface.

## r682 (2025-05-22)

* fix (driver KNX): Issue when write was on timeout


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v682.wu or online from the webinterface.

## r681 (2025-05-19)

* fix (driver KNX): Support knxproj import



Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v681.wu or online from the webinterface.

## r680 (2025-04-02)

Added subscriptions API 
Added logs correction in time series database
Added dashboards for Energy monitoring

## r678 (2025-03-03)

* fixed a bug with vpn client startup on some hardwares

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v678.wu or online from the webinterface.

## r676 (2025-02-07)

* feature (driver http) : add oAuth2 support
* feature (driver http) : add WS support

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v676.wu or online from the webinterface.

## r667 (2024-11-27)

* fix (driver KNX) : In tunneling mode, the gateway status was set to connected even if the KNX IP gateway could not be reached.
* fix snapshot : If snapshot was to big, webserver was crashing.
* fix upgrade : It is possible to update a device offline even if its image is corrupted.

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v667.wu or online from the webinterface.

## r674 (2025-01-28)

* Fixed routing trigger in case of error or congestions
* Fixed a memory leak in case of periodic driver restart

## r674 (2025-01-28)

* Fixed routing trigger in case of error or congestions
* Fixed a memory leak in case of periodic driver restart

## r673 (2025-01-12)

* fix in peers
* fix for routes triggered by gateway status
* sends the addresses cache by chunks of 1000 within the cloud logger server.

## r671 (2024-12-18)

modbus added support for cov 0 to emit value at each read even if the value doesn't change.

Added features to the cloud logger

## r669 (2024-12-06)

* fix: symlink in snapshot
* fix (driver Bacnet): bacnet performance optimizations
* new feature (driver ESPA): adding ESPA 4.4.4 master mode
* new feature (driver Maxcomm): adding write support  for : 
 • DPR
 • DPH
 • DQR
 • RCA
 • PLR
* routes optimizations

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v668.wu or online from the webinterface.

## r667 (2024-11-27)

* fix (driver Bacnet): Some read optimization
* fix (remote services): Added show links modale
* new feature (network): A new DHCP request is send now after ethernet port up


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v667.wu or online from the webinterface.

Added route links export
Corrected a bug at driver cluster restart

## r665 (2024-11-21)

* fix (driver KNX): Read on multicast

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v665.wu or online from the webinterface.

## r664 (2024-11-20)

* fix (driver OPC): Blablalbal
* fix (remote services): ...
* new feature (driver Bacnet): Blablabal 


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v664.wu or online from the webinterface.

## r663 (2024-11-20)

* new feature (modem): Support  


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v663.wu or online from the webinterface.

## r662 (2024-11-13)

* fix (driver OPC): Blablalbal
* fix (remote services): ...
* new feature (driver Bacnet): Blablabal 


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v662.wu or online from the webinterface.

## r661 (2024-11-12)

* fix (driver MBUS): optimized secondary scan


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v661.wu or online from the webinterface.

## r660 (2024-11-11)

Added and improved parameters for the m-bus secondary address scan

## r660 (2024-11-11)

Added and improved parameters for the m-bus secondary address scan

## r659 (2024-11-01)

* fix (driver Bacnet): Writting on priority array was not working 


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v659.wu or online from the webinterface.

## r658 (2024-10-31)

* fix (driver KNX): Reading device mask Breaking GAD read



Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v658.wu or online from the webinterface.

## r657 (2024-10-25)

* fix (peers): fixed a memory leak on driver restart
* fix (driver CSV): corrected CSV driver rising edge counter
* fix (routing): fixed routeWrite event in routes when using routing buffers 


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v657.wu or online from the webinterface.

## r656 (2024-10-24)

* fix (driver OPC Server): Emitting value even if value does not change.
* fix (driver OPC): Corrected invalid nodeId on Gateway start
* fix (driver Obis d0 protocol): Corrected bugs when the serial line communication is unstable
* feature (module logger) : Added COV option for logs


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v656.wu or online from the webinterface.

## r655 (2024-10-18)

* fix (driver Obis): d0 protocol added support for old linux kernels
* fix (driver export CSV): added the "rising edge count" options to count the number of transitions from 0 to 1


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v655.wu or online from the webinterface.

## r654 (2024-10-15)

* fix (network): label issue on DHCP Server configuration
* fix (logic): issue on old logic



Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v654.wu or online from the webinterface.

## r651 (2024-10-08)

* modified the test script for KNX protocol
* Added a NORESET options in the supervision configuration file

## r650 (2024-10-07)

* Prevents m-bus driver to restart on unexpected communication on the bus. 
* Added modbus encodings for 48 bits integers

## r649 (2024-09-26)

* feature (logger): Added the "acquisition" option in data monitoring queries in order to delimit an authorized time range for each data point acquisition.

* On linux systems, added a sync after the system boot in order to save the important files into the disk and prevent data loss and potential system file corruption.

## r647 (2024-09-18)

* replaced the default debian reboot method with a safer alternative for gt100, gt110, and s485

## r645 (2024-09-12)

* fix (driver OPC): Blablalbal
* fix (remote services): ...
* new feature (driver Bacnet): Blablabal 


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v645.wu or online from the webinterface.

## r644 (2024-09-12)

* fix (peers): Memory leak in peers
* new feature (driver KNX): Support Griesser 6bytes
* new feature (network): DHCP server, address reservation
 

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v644.wu or online from the webinterface.

optimisation of the IoT Gateway memory usage of the main process by loading drivers code libraries on demand only when needed.

## r642 (2024-09-03)


* fix (NTP custom): Issue when less then 4 server was set.
* fix (update): Issue when online update over ppp0 connection.
* new feature : Added new context options when multiple addresses are selected. 
* new feature (driver USS): New driver USS 
* new feature (NTP): Added interval options for synchronization. `NTP sync. interval (ms)`

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v642.wu or online from the webinterface.

## r641 (2024-08-26)

* fixed a bug in reconnection of modbusTCP master
* fixed a socket bug when drivers connect and disconnect at the same time

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v641.wu or online from the webinterface.


## r639 (2024-08-07)

* Added support for HTTP2 tunnels for VPN connections. 
* Added support for bacnet schedule object.
* Added support for bacnet calendar object.

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v639.wu or online from the webinterface.


## r638 (2024-07-03)

* fix modbusTcpMaster : corrected a tcp connection bug happening when the slave automatically closes the connection after a short delay
* new feature (driver knx): Added watchdog on device and address
* new feature (remote services): Added watchdog for local device on network.
* fix (remote services): sign request on API was not working on old node version (8).

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v638.wu or online from the webinterface.


## r637 (2024-06-28)

* new feature (driver SAIA): Added inputs and outputs for the SAIA Burgess driver

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v637.wu or online from the webinterface.



## r635 (2024-06-23)

* fix (driver DALI): gearExists and deviceExists now set to false if bus timeout.
* fix (driver DALI): Now support `NO LUBA PROTOCOLE` transceiver.
* fix (remote services): Improved VPN initialization.
* fix (webserver): Peers streaming via HTTP was not working correctly.
* new feature (remote services): Added `only tunnel` option for VPN

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v635.wu or online from the webinterface.


## r634 (2024-05-29)

* fix (driver OPC): Remanent value was not working correctly after importAddresses.
* fix (driver Modbus): Added datatype for coils and discret inputs.
* fix (web interface): Address with offline status was not printed correctly.
* fix (api): replaceAddress was not working correctly with value + remanent.
* fix (driver UI): Interface enhancement. 


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v634.wu or online from the webinterface.

## r633 (2024-05-24)

* new feature (Driver): added driver clearblade core iot (formerly google cloud iot core).         
* fix (Drivers): corrected a driver startup failure when too many drivers are started at once.
* fix (Interface): The gateways display is now grouped/sorted by cluster id.
* fix (Network): In some cases, USBLAN was not detected correctly.

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v633.wu or online from the webinterface.

## r632 (2024-05-22)

* fix (driver HTTP): Adding "`requireWebleSession`" parameter to the gateway in server mode.
* fix (webserver): Local weeb proxy optimisations
* new feature (webserver): The local api is now available on `/api/docs` 
* new feature (driver): Driver `impusle` available

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v632.wu or online from the webinterface.

## r631 (2024-05-16)

* fix:  Fixing some locales issue on web interface.

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v631.wu or online from the webinterface.

## r630 (2024-05-15)

- updated version to 8.0
- improved the linux booting process of services on the S485 devices running debian 12 bookworm.

## r629 (2024-05-13)

* fix (PM2): Weble Service manager now supports pm2 save [process_name] for saving the state of only one process.
* fix (Modem): In some scenario, dialup was not close correctly.
* fix (Interface): Pending status was not set correctly.
* fix (gateway): Problem when calling the "stopGateway" function.

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v629.wu or online from the webinterface.

## r628 (2024-05-09)

* fixed stop gateway having to be called twice
* added sync return to gateways.getLastValue for routing functions


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v628.wu or online from the webinterface.

## r627 (2024-05-06)

* fix (driver evok): Evok driver was not starting on Unipi Patron device.
* fix (webserver): Changing snapshot/backup file name.
* fix (remote services - ftp proxy): The CHDIR command was not sent correctly on some FTP servers.


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v627.wu or online from the webinterface.

## r626 (2024-05-03)

* fix (Driver SMS): Driver was not connection to main server address
* fix (Driver ADS): Adding idleTimeout and parralels read options
* fix (Driver Bacnet): Polling was not working correctly


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v626.wu or online from the webinterface.

## r625 (2024-04-17)

* Fix (Remote Services): In tunnel bridge mode, it was possible to have the same IP address assigned twice.
* Fix (Network): Sometimes network configurations were not updated correctly.
* Fix (Network): IPv6 address was removing IPV4 address on interfaces.
* Fix (Driver Internal): Remanent function was not set correctly.
* Fix (Driver UI): Improved navigation interface.
* Fix (Driver UI): Corrected several issues.
* Fix (Backup/Snapshot): Renamed backup/snapshot names.
* Feat (Driver ZigBee): Zigbee driver is now available.
* Feat (Driver OPC UA): Added 'Use Crawler' gateway option.
* Feat (Driver OPC UA): Added 'Browse' support for nodes in client mode.
* Feat (System): Node-RED is now available if the device supports it (kernel 6.x.x).

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v625.wu or online from the webinterface.


## r624 (2024-03-14)

* feat (driver HTTP): Support CRON for polling.
* feat (driver HTTP): Add idleTimeout for request.
* feat (driver CSV): Adding row-data address for direct object mapping.
* fix (driver mbus): Scale / Offset was not editable in `only values` mode.
* fix (driver mbus): Scale was not correctly applied.
* fix (network): On **G100 Unipi** `ip rule` is now supported and `iptables -t mangle` still not. The system was generating an incorrect network route on ETH1. 
* fix (driver UI): Schedule was not correctly updated.
* fix (network): Changing wireless gateway was not restarting  the network loop.

Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v624.wu or online from the webinterface.

## r623 (2024-03-07)

* fix (driver DALI): Was not working well on uglify version.
* fix (driver FTP): Some file was send with 0 data inside.
* fix (system): Timezone was not updated correctly on some device
* new feature (network): Support WIFI dongle [network](./network.md#usb-wireless)


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v623.wu or online from the webinterface.

## r621 (2024-02-26)


* new feature (network): Support DNS from DHCP
* new feature (network): Support NTP sync from DHCP 


Windows download: https://www.weble.ch/downloads/iot-weble.exe
Linux download: https://www.weble.ch/iot/releases/softwareUpdate_v621.wu or online from the webinterface.

## r620 (2024-02-21)

* fix (driver OPC): "Remanent" was displayed incorrectly on the UI.
* fix (driver zwave): Inclusion / Exclusion node was broken. Removing some useless address. 
* fix (remote services): Site-to-site was broken between differents VPN version (removing Cipher/Digest parameters).
* new feature (UI): Adding Temperature information on the system page.
* new feature (remote services): Adding [vpn-on-demand](../cloud/vpn/on-demand.md) support.

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v620.wu) or online from the webinterface.


## r619 (2024-02-12)


* fix:  VPN Access tests optimization

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v619.wu) or online from the webinterface.

## r618 (2024-02-08)

> This release has a network issue, upgrading to r619 is recommended
{.is-warning}

* fix:  API calls with format=json was wrong
* new feature (remote services):  Removing "never connected timeout" on VPN reconnection
* new feature (remote services):  When user change group membership, now device will be removed from default group.
* new feature (driver):  Adding CRON polling for DALI
* new feature (driver):  Zwave libraries updated

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v618.wu) or online from the webinterface.

## r613 (2024-01-16)

* new feature (remote services):  Sometimes iptables rules for proxies was missing

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v613.wu) or online from the webinterface.

## r612 (2024-01-09)


[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v612.wu) or online from the webinterface.

## r610 (2024-01-04)

* fix:  Empty modale for VPN Groupmembership on first connect
* new feature (remote services):  Adding hosts database
* new feature (driver):  Bacnet : Missing row when manualy set device object

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v610.wu) or online from the webinterface.

## r609 (2023-12-04)


[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v609.wu) or online from the webinterface.

## r608 (2023-12-01)


[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v608.wu) or online from the webinterface.

## r607 (2023-12-01)

* new feature (remote services):  Bandwidth optimization
* new feature (remote services):  IndirectData set to off
* new feature (remote services):  Forwarding set to off
* new feature (remote services):  Loop connection will try harder on default server
* new feature (remote services):  Group assignment didn't work the first time
* new feature (Network):  Static routes support added
* new feature (Network):  Refreshing iptables rules in network control loop
* new feature (Routes):  After  importing routes from API, the route was parsed and some reference was changed.
* new feature (driver):  Commissioning DALI1 / 2
* new feature (driver):  Adding error address for DALI 1
* new feature (driver):  Bacnet device id can be set from the table
* new feature (Web interface):  Route table rendering for source.address, source.gateway, destination.address, destination.gateway
* new feature (Web interface):  Some translations was missing

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v607.wu) or online from the webinterface.

## r602 (2023-11-16)

* fix:  Memory leak on peers
* new feature (remote services):  Optimizing vpn events on linux / windows
* new feature (driver):  DALI 1 / DALI 2 optimization

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v602.wu) or online from the webinterface.

## r601 (2023-11-09)

* fix:  USBLAN was not correctly detected on S103 device
* new feature (remote services):  Disable Chisel HTTP/HTTPS tunnel by default, since now our own HTTPS/HTTP tunnel will be use.
* new feature (driver):  DALI 1 / DALI 2 optimization
* new feature (driver):  ADS add support for CX9020
* new feature (driver):  OBIS driver
* new feature (driver):  Luxtronik driver

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v601.wu) or online from the webinterface.

## r596 (2023-10-16)


[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v596.wu) or online from the webinterface.

## r595 (2023-10-11)

* new feature (New feature):  USBIP is now working
* new feature (New feature):  Online update works on https
* new feature (New feature):  EC6205621 MODE C driver support
* fix:  Removing the file size limit for address file import
* fix:  Web terminal cannot be reenable
* new feature (driver):  Modbus : change host parameter to accept domain
* new feature (driver):  MQTT : change gateway form fields
* new feature (driver):  System : disk value was not displayed
* new feature (driver):  EC6205621 MODE C driver support
* new feature (driver):  KNX : reconnect timeout error
* new feature (driver):  CSV : minor bug solved

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v595.wu) or online from the webinterface.

## r593 (2023-10-05)


[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v593.wu) or online from the webinterface.

## r592 (2023-09-28)

* new feature (New feature):  Introduction to System snapshot
* new feature (New feature):  ![image](https://github.com/ptorrent/weble-IoT-Gateway/assets/6083644/65ac00c4-6f21-4d54-94c7-776b9a7dc669)
* new feature (New feature):  Add factory reset function, network configuration is keeped.
* new feature (New feature):  ![image](https://github.com/ptorrent/weble-IoT-Gateway/assets/6083644/9b44d6c2-9031-412c-bc97-f5024eb8fe42)
* new feature (New feature):  Title page has system name now
* new feature (New feature):  
* fix:  System restoration is optimized
* new feature (Network):  GSM adding cache for COPS
* new feature (driver):  ADS support cron, emit value at any cycle

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v592.wu) or online from the webinterface.

## r590 (2023-09-21)


[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v590.wu) or online from the webinterface.

## r589 (2023-09-20)

* new feature (driver):  UI, some nodes in error when missing configuration
* new feature (driver):  ADS

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v589.wu) or online from the webinterface.

## r588 (2023-09-19)

* new feature (Network):  You can now enable/disable roaming for LTE connection:
* new feature (Network):  ![image](https://github.com/ptorrent/weble-IoT-Gateway/assets/6083644/bbc95be4-75e5-4e8c-a06e-7bb85609c7f9)
* new feature (Network):  modem : keep the current configuration of the modem
* new feature (Network):  enable : enable roaming
* new feature (Network):  disable : disable roaming
* new feature (driver):  Modbus loop optimization
* new feature (driver):  ADS optimization
* new feature (System):  With some anti-virus, data compression in the websocket was poorly supported. You can now remove this compression.
* new feature (System):  ![image](https://github.com/ptorrent/weble-IoT-Gateway/assets/6083644/b4eed50a-c149-4cfa-941a-b3744f172edd)

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v588.wu) or online from the webinterface.

## r587 (2023-09-13)


[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v587.wu) or online from the webinterface.

## r586 (2023-09-06)

* fix:  Modbus model link
* new feature (remote services):  TAP management for Windows client
* new feature (driver):  ADS

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v586.wu) or online from the webinterface.

## r585 (2023-08-30)

* new feature (driver):  LoraWan support unconfirmed/confirmed receive data
* new feature (driver):  ADS support twincat 2/3

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v585.wu) or online from the webinterface.

## r584 (2023-08-07)

* new feature (Modem):  ![image](https://github.com/ptorrent/weble-IoT-Gateway/assets/6083644/ef301f18-091a-4970-857b-5a3086fed534)
* new feature (Modem):  Adding some information about connection:
* new feature (Modem):  IMEI
* new feature (Modem):  DATA Consumption

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v584.wu) or online from the webinterface.

## r583 (2023-08-04)

* new feature (Network):  Proxy ARP is now disable by default
* new feature (Network):  Preferred operator selection for LTE connection
* new feature (Network):  ![image](https://github.com/ptorrent/weble-IoT-Gateway/assets/6083644/0718a346-565b-4114-9594-92e5834f8335)
* new feature (remote services):  Improving server connection
* new feature (driver):  BMW Driver new API

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v583.wu) or online from the webinterface.

## r582 (2023-07-28)

* fix:  Some minor interface issue
* new feature (SSH Terminal):  SSH terminal can be disabled
* new feature (SSH Terminal):  ![image](https://github.com/ptorrent/weble-IoT-Gateway/assets/6083644/946790dc-cd8d-4c3f-94c9-6b99a4b7ce69)
* new feature (KNX):  1. support DPT 219.001
* new feature (KNX):  2. support DPT 20.xxx
* new feature (SMS):  1. SMS reception improves when using an external modem.
* new feature (SMS):  Modbus:  introduction to Device Model
* new feature (SMS):  https://wiki.weble.ch/en/IoT/driver/Modbus
* new feature (UI):  1. Lot of improvement
* new feature (GSM):  Support COP definition
* new feature (remote services):  Support public key synchronization from host to server.

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v582.wu) or online from the webinterface.

## r580 (2023-07-03)

* new feature (undefined):  Full support of Unipi S167 Patron
* new feature (undefined):  Full support of Unipi Iris
* fix:  Routing issue on first route
* fix:  On some device, supervision was slow to start
* new feature (driver):  FTP issue with mkdir/write issue
* new feature (driver):  MBus issue with signed number
* new feature (driver):  OPC adding description / displayName for a variable
* new feature (driver):  UI general update and optimization
* new feature (driver):  IO input/ouput/1 one wire , new driver with news parameters
* new feature (driver):  https://wiki.weble.ch/en/IoT/driver/IO

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v580.wu) or online from the webinterface.

## r578 (2023-06-20)

* fix:  Routing issue with value transform
* new feature (remote services):  Sitetosite with modem in bridge mode was broken
* new feature (remote services):  Adding support for FTP proxy [more details here](https://wiki.weble.ch/en/Cloud/Connections/FTP)
* new feature (driver):  OPCUA was broken  in node v18
* new feature (driver):  DALI/DALI2 improvement

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v578.wu) or online from the webinterface.

## r570 (2023-05-27)

* new feature (Device):  New device support:
* new feature (Device):  Inputs/outpus
* new feature (Device):  LTE / SMS
* new feature (Device):  Service button
* new feature (Device):  https://www.unipi.technology/unipi-patron-s167-lte-p383?categoryId=45
* fix:  Large text in route transform issue
* fix:  Import config security issue
* fix:  View optimization
* new feature (remote services):  New server
* new feature (driver):  Exports CSV optimization
* new feature (driver):  Multiple download file for CSV driver
* new feature (driver):  ![image](https://github.com/ptorrent/weble-IoT-Gateway/assets/6083644/ece0942c-45d0-482d-aa3a-a994e8cdccd9)
* new feature (driver):  UI optimization

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v570.wu) or online from the webinterface.

## r568 (2023-05-23)

* new feature (remote services):  New servers
* new feature (driver):  CSV improvement
* new feature (driver):  FTP improvement
* new feature (driver):  Introduction to View
* new feature (driver):  UI improvement
* new feature (driver):  MBus improvement
* new feature (Loggers):  The loggers can now be configured from the UI
* new feature (Loggers):  ![image](https://github.com/ptorrent/weble-IoT-Gateway/assets/6083644/986bd4cc-1126-433a-8d58-c9165ac1eaa3)
* new feature (System):  NTP Server can be enable if you want acting as a NTP Server
* new feature (System):  ![image](https://github.com/ptorrent/weble-IoT-Gateway/assets/6083644/3d90980d-ee70-410d-9f2a-2e2d95fc1bf9)

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v568.wu) or online from the webinterface.

## r564 (2023-04-21)

* new feature (remote services):  Issue with HTTPS tunnels on Windows on host initialize
* new feature (Web interface):  WebSocket improvement, now support "secwebsocketextensions: permessagedeflate"
* new feature (driver):  MBus driver rewritten
![image](https://user-images.githubusercontent.com/6083644/233688689-bf7ea865-2954-465e-9b35-edddf03a8079.png)
		- To enable it, just disable "legacy driver" in the gateway options.
		- "Apply unit factor" Automatically apply unit conversions (m3, kWh) to meter values.
		- "Request timeout" Maximum wait time in milliseconds for counter reads.
* new feature (driver):  KNX date datatype was not written correctly
* new feature (driver):  Modbus read loop improvement
* new feature (driver):  CSV Export optimizations
* new feature (driver):  UI improvement
* new feature (Routes):  Route now support CRON format in repeat parameter:
* new feature (Routes):  ![image](https://user-images.githubusercontent.com/6083644/233689198-92fc7379-7ff1-4675-a064-322765cf0078.png)

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v564.wu) or online from the webinterface.

## r560 (2023-03-07)


[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v560.wu) or online from the webinterface.

## r559 (2023-03-07)

* new feature (remote services):  Improvement of reconnection
* new feature (remote services):  

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v559.wu) or online from the webinterface.

## r558 (2023-03-01)


[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v558.wu) or online from the webinterface.

## r557 (2023-02-27)

* fix:  New log interface for drivers (loggers/gateways/logics)
* fix:  ![image](https://user-images.githubusercontent.com/6083644/221537486-2e50a1e5-3343-4d6f-b212-fb262ab8bab8.png)
* fix:  ![image](https://user-images.githubusercontent.com/6083644/221537589-8b603315-74f7-4abd-8821-a67f5262d73a.png)
* new feature (remote services):  TINC_SERVER_RECONNECT_DELAY : Until now, if a host was not connected to its favorite server, it tried to reconnect once a day. From now on, the host will not try to reconnect to this server unless the following settings are entered in the cloud.
* new feature (remote services):  ![image](https://user-images.githubusercontent.com/6083644/221537278-eb91a3cd-0da0-4918-b353-76afa96eba4c.png)
* new feature (remote services):  Solve some issue with bridge at startup

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v557.wu) or online from the webinterface.

## r556 (2023-02-22)

* new feature (remote services):  Improve site to site preview on device
* new feature (remote services):  Solve some issue with broadcast in bridge mode
* new feature (remote services):  Solve some issue in Bridge mode
* new feature (remote services):  Removing some logs on device service
* new feature (remote services):  Save site to site configuration on device disk

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v556.wu) or online from the webinterface.

## r554 (2023-02-21)

* new feature (remote services):  TCPOnly = yes  in router mode for sitetosite
* new feature (driver):  CSV Export improvement
* new feature (driver):  UI is now available by default on the webserver
* new feature (driver):  UI improvement

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v554.wu) or online from the webinterface.

## r553 (2023-02-15)

* fix:  Cluster : if the CPU was overloaded, some clusters were in a status that did not correspond to reality
* new feature (driver):  System : Gate serie (500RAM) service button was not correctly initialised

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v553.wu) or online from the webinterface.

## r552 (2023-02-13)

* new feature (System):  Add VPN access informations
* new feature (System):  Add device informations
* new feature (System):  Add release informations
* new feature (System):  For Gate serie, you're now able to detect when a user press the service button. After 6 seconds the system will reset (normal behavior)
* new feature (System):  ![image](https://user-images.githubusercontent.com/6083644/218416751-51d7e168-7222-4572-abea-475cbdb997a3.png)

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v552.wu) or online from the webinterface.

## r551 (2023-02-08)

* fix:  The VPN network status was not displayed correctly on the device interface.

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v551.wu) or online from the webinterface.

## r550 (2023-02-06)

* new feature (remote services):  Site to site
* new feature (remote services):  Hide proxy password on UI
* new feature (remote services):  Support router mode for site-to-site. This feature is configured on the cloud.
* new feature (remote services):  ![Sans titre](https://user-images.githubusercontent.com/6083644/216916200-5ae7a467-2001-44d2-b277-b9b9a8d705ba.png)

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v549.wu) or online from the webinterface.

## r549 (2023-02-06)

* new feature (remote services):  Site to site
* new feature (remote services):  Support router mode for site-to-site. This feature is configured on the cloud.
* new feature (remote services):  ![Sans titre](https://user-images.githubusercontent.com/6083644/216916200-5ae7a467-2001-44d2-b277-b9b9a8d705ba.png)

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v549.wu) or online from the webinterface.

## r544 (2023-01-23)

* fix:  DHCP on G100/G110/G1101 ETH1 in Bridge/Splited mode
* fix:  Memory optimizations
* fix:  Extend devices API
* fix:  Cluster optimizations
* new feature (remote services):  SSH Tunnel optimization
* new feature (remote services):  Adding HTTPS authentification for first connect
* new feature (driver):  New driver Meteo Matics
* new feature (driver):  New driver CSV Export
* new feature (driver):  New driver FTP
* new feature (driver):  MQTT Client
		- Adding Retain parameter
		- Adding secp521r1 support
		- Adding wss support

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v544.wu) or online from the webinterface.

## r541 (2022-12-22)

* new feature (remote services):  Set IndirectData = yes by default for client
* new feature (driver):  Virtual
* new feature (driver):  Conflict between readOnly / remanent at system startup

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v541.wu) or online from the webinterface.

## r540 (2022-12-19)

* new feature (remote services):  VNC/RDP issue on G110/G100

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v540.wu) or online from the webinterface.

## r538 (2022-12-14)

* fix:  Solving cluster timeout issue
* new feature (driver):  New CSV Export driver


[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v538.wu) or online from the webinterface.

## r536 (2022-12-02)

* new feature (remote services):  Adding software revision and rep to the node information.

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v536.wu) or online from the webinterface.

## r535 (2022-12-02)

* fix:  Adding interface name for network (eth0/eth1)

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v535.wu) or online from the webinterface.

## r534 (2022-12-02)

* new feature (driver):  Solve KNX on G100/G110
* new feature (driver):  Support G100/G110 1G RAM

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v534.wu) or online from the webinterface.

## r526 (2022-10-16)

* fix:  G110 / G100 RS 485 port not listed

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v526.wu) or online from the webinterface.

## r525 (2022-10-16)

* new feature (remote services):  Adding TINC_FORCE_SERVER to the config.sup. This parameter will force taking a specific server for connection. All others servers will be ignored.

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v525.wu) or online from the webinterface.

## r524 (2022-10-08)

* fix:  Support RPI4
* fix:  System log disable by default on linux system
* new feature (remote services):  UDP Discovery disabled by default
* new feature (driver):  Multiple updates on UI driver

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v524.wu) or online from the webinterface.

## r523 (2022-09-29)

* new feature (driver):  Routes optimisations

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v523.wu) or online from the webinterface.

## r511 (2022-08-30)

* fix:  Better support for OEM version

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v511.wu) or online from the webinterface.

## r509 (2022-08-25)

* new feature (driver):  UI Driver released beta version

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v509.wu) or online from the webinterface.

## r508 (2022-08-25)

* new feature (remote services):  ECONNRESET on SSH Tunneling
* new feature (Routes):  Optimizations
* new feature (Routes):  Solve JSON import/export
* new feature (driver):  Bacnet driver optimizations
* new feature (driver):  ESPA 4.4.4 emit all value
* new feature (Web Interface):  Solve gateway status issue when loading page during gateway startup

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v508.wu) or online from the webinterface.

## r506 (2022-08-08)

* new feature (remote services):  ECONNRESET on Windows
* new feature (driver):  KNX minor bug update
* new feature (OS):  Support for RPI4

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v506.wu) or online from the webinterface.

## r497 (2022-06-16)

* new feature (driver):  KNX : Support 1 level / 2 level importation
* new feature (driver):  KNX : Support CSV importation
* new feature (driver):  ![image](https://user-images.githubusercontent.com/6083644/174014784-dbdd464a-fa10-4680-a62c-17a45336d24f.png)
* new feature (driver):  Bacnet : add "activeText" "inactiveText" property to the UI form

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v497.wu) or online from the webinterface.

## r495 (2022-06-09)

* new feature (Device):  Support G100 / G110
* new feature (Device):  Add service button support for G100 / G110
* new feature (driver):  Modbus default idleTimeout set to 20ms
* new feature (driver):  Modbus solving issue with unprinted addresses on UI

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v495.wu) or online from the webinterface.

## r494 (2022-06-09)

* fix:  Backup restore security issue.

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v494.wu) or online from the webinterface.

## r491 (2022-05-31)

* new feature (driver):  HTTP invalid ContentType header for number.
* new feature (driver):  Bacnet some remanent value was not write on gateway startup
* new feature (Routes):  Adding Buffer parameter for keep trying sending value on error
From the grid:
![image](https://user-images.githubusercontent.com/6083644/171107580-d3cc34f3-eb08-4cae-ad1a-e17af5ff93bb.png)
From the route form:
![image](https://user-images.githubusercontent.com/6083644/171107639-55400b5e-33ca-437a-8af2-c12bb1c562d1.png)

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v491.wu) or online from the webinterface.

## r490 (2022-05-25)

* new feature (driver):  HTTP issue when sending number.
* new feature (driver):  Bacnet solving "device list is not an array" issue when importing objects from a remote bacnet device.
* new feature (driver):  Modbus TCP Slave, adding forwading options to the gateway

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v490.wu) or online from the webinterface.

## r489 (2022-05-25)

* new feature (driver):  HTTP Post request failed when posting number
* new feature (driver):  Bacnet Importing object "device list is not an array" solved

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v489.wu) or online from the webinterface.

## r487 (2022-05-24)

* new feature (remote services):  Adding system Proxy support
* new feature (remote services):  Adding Compression parameter for VPN
* new feature (remote services):  Adding Expiration Key for VPN
* new feature (remote services):  Adding "Disable auto reload on new node".
* new feature (remote services):  ![image](https://user-images.githubusercontent.com/6083644/170014242-45028035-6995-4aef-84ef-20f753b15ec9.png)
* new feature (driver):  Bacnet : solve statusFlag issues

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v487.wu) or online from the webinterface.

## r485 (2022-05-19)

* new feature (driver):  Routes optimization

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v485.wu) or online from the webinterface.

## r484 (2022-05-19)

* fix:  Supervision restarts in some cases when the time is written on the RTC
* new feature (driver):  Automatic addition of address in case of routing on unknown address.

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v484.wu) or online from the webinterface.

## r406 (2022-05-19)

* new feature (driver):  * New driver DMX
* new feature (driver):  * New driver MAXCOMM

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v405.wu) or online from the webinterface.

## r405 (2021-07-01)

* new feature (remote services):  * Chisel HTTP tunnel removed
* new feature (remote services):  * Bridge tunnel down after ~6min (on device only)
* new feature (driver):  * New driver Google NEST
* new feature (driver):  * New driver CRON (linux schedule system)
* new feature (driver):  * MBus driver scan issue when some address already exists

[Windows download](https://www.weble.ch/downloads/iot-weble.exe)
[Device download](https://www.weble.ch/iot/releases/softwareUpdate_v405.wu) or online from the webinterface.
