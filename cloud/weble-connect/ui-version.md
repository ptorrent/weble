---
title: "UI version"
description: "Weble Connect UI version"
path: cloud/weble-connect/ui-version
---

## 0.5.4

* feat: Adding new menu "settings". The settings menu lets you select the server and the server connection mode.

## 0.5.3 (2024-05-16)

* fix: `Group dashboards` did not display the host name correctly.

## 0.5.2 (2024-05-03)

* fix: OTP request was not made correctly.


## 0.5.1 (2024-03-10)

* fix: When a tunnel was ready, the static IP address was not displayed correctly in DHCP mode (bridge).
* fix: When the static ip address of a tunnel is already in use, an error is now displayed and the tunnel is closed.
* feat: You can now force a PLC's web page to be opened via the proxy by clicking on the node's id in the list of nodes.


## 0.5.0 (2024-02-29)

* fix: Websocket headers are now set correctly on `Weble Connect Proxy`
* feat: `HTTP connection` (group dashboard / dashboard / host connection / host) are now open on default browser instead of `Weble Connect Proxy`
* feat: Possibility to open [session on browser](/cloud/weble-connect#profile) allowing the user to auto-login into the cloud platform.

## 0.4.0 (2024-02-22)
* feat: Adding VPN on demand [vpn-on-demand](/cloud/vpn/on-demand) for dashboards / group dashboards and hosts
* fix: Filter in hosts table
* fix: Removing `resend code` button when OTP is selected
* fix: Filter in dashboards and group dashboards table
* fix: 2FA request was hiding header making the windows non-movable and non-closable

## 0.3.0 (2024-02-01)
* feat: UI improvements
* feat: Adding support for service connection (RDP/SSH/VNC) allowing dashboards / group dashboards access with native client [weble-connect](/cloud/weble-connect?#native-connection)
* fix: Adding 2FA modale when session expire

## 0.1.0 (2024-02-01)
* feat: UI improvements
