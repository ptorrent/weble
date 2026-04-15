---
title: "First start"
description: "First start — connect to the gateway, default credentials, and initial setup"
path: iot/first-start
---

# First start
When the equipment is powered on, you can connect using the default static IP address through your web browser:

> With the "WebleFinder" tool, you can scan your network to find all connected Weble devices. The tool is available [here](www.weble.ch/downloads/WebleFinder.exe)
{.is-info}


> http://192.168.1.99
> Default netmask : 255.255.255.0
> Default gateway : none
> username : admin
> password : admin
> default port : ETH0
{.is-info}

Once the page is loaded, you will be able to enter the default credentials.

![first-step.png](../assets/first-step/first-step.png)


> During the startup phase, the device will have the IP address 20.20.20.21 for approximately 20 seconds.
{.is-info}



# Weble Finder

The Weble Finder is a tool that facilitates the detection of Weble devices within a network, even in cases where they possess distinct IP address ranges. This functionality is achieved by leveraging multicast, a networking technique that enables the transmission of a single packet to multiple destinations simultaneously. By utilizing multicast, the Weble Finder can dispatch discovery requests to all devices across the network, irrespective of their IP address range. Consequently, it becomes possible to locate Weble devices that may exist on diverse subnets or address ranges.

Upon receiving the multicast discovery request, a Weble device responds by sharing its identification information. This response enables the Weble Finder to recognize and pinpoint the device's location within the network. By employing multicast, the Weble Finder ensures that it can successfully discover Weble devices, regardless of the particular configuration of their network. As a result, it proves to be an invaluable tool for network administrators, facilitating the efficient identification and management of these devices.

To summarize, the Weble Finder utilizes multicast to locate Weble devices within a network, even if they possess different IP address ranges. It achieves this by sending discovery requests to all devices via multicast and subsequently receiving responses from Weble devices. This functionality empowers administrators to effectively locate and manage these devices.

> Multicast address 224.0.0.236
> Port 60540
{.is-info}

The tool can be downloaded here [Weble Finder](https://www.weble.ch/downloads/WebleFinder.exe)

