---
title: "Connection"
description: "Connection types overview — VPN, HTTP, FTP, RDP, tunnels"
path: cloud/connections/connection
---

# Connections

Connections provide remote access to services running on gateway host networks through the Weble Cloud. Administrators can create connections for various protocols and assign them to users via their dashboard.

## Connection types

| Type | Description |
|---|---|
| [FTP](/en/cloud/connections/ftp) | File transfer access to a remote FTP/SFTP server on the host network. |
| [RDP](/en/cloud/connections/rdp) | Remote Desktop access to a Windows machine on the host network. |
| [HTTP/HTTPS](/en/cloud/connections/http) | Web proxy access to a remote web server or interface on the host network. |
| [Tunnel](/en/cloud/connections/tunnel) | Network tunnel (Switch or Tunnel mode) via Tinc VPN for direct network access. |
| [IKEv2 VPN](/en/cloud/connections/ikev2) | IKEv2 VPN configuration downloadable for native OS VPN clients. |
| [L2TP VPN](/en/cloud/connections/l2tp) | L2TP VPN configuration for native OS VPN clients. |
| [PPTP](/en/cloud/connections/pptp) | PPTP VPN configuration (legacy, less secure). |

&nbsp;

# Dashboard connections

Each user has a personal **dashboard** displaying the connections they have been granted access to.

## Accessing your dashboard

1. Log in to the Weble Cloud.
2. Click on **Dashboard** in the left panel.

![cloud-session-dashboard.png](../../assets/connection/cloud-session-dashboard.png)

&nbsp;

# Host connections

## Creating a host connection

There are several ways to create connections. The first method is through the **Host Management** page:

1. Navigate to the **Host management** page.

![host-connection.png](../../assets/connection/host-connection.png)

2. Click on **Connections** in the host actions menu.

![host-connection-2.png](../../assets/connection/host-connection-2.png)

3. Configure the connection parameters.

![host-connection-3.png](../../assets/connection/host-connection-3.png)

![host-connection-4.png](../../assets/connection/host-connection-4.png)

For protocol-specific configuration details, refer to: [FTP](/en/cloud/connections/ftp), [RDP](/en/cloud/connections/rdp), [HTTP](/en/cloud/connections/http), [Tunnel](/en/cloud/connections/tunnel).

&nbsp;

# Assigning connections to users

By default, users do not have access to any connection unless they have full access to the host. To grant access, you need to link the connection to the user's dashboard.

## Linking a connection to a user

1. Go to **Users management**.
2. Right-click on the user and select **Edit dashboards**.

![cloud-host-dashboard.png](../../assets/connection/cloud-host-dashboard.png)

3. A panel opens showing available connections for this user.
4. Search for the connection you want to assign.
5. **Drag and drop** the connection onto the user's dashboard table.

![cloud-host-connection-to-dashboard.png](../../assets/connection/cloud-host-connection-to-dashboard.png)

The user will now see this connection on their dashboard.

## Linking a connection to a group

A connection can be associated with a **group**. Once linked, all users in the group will have access to the connection through their dashboards.

&nbsp;

# Native connection access

When the **native connection** option is enabled on a connection, users can use their operating system's built-in client to connect to the service directly.

For example, with an RDP connection and native access enabled, users can connect using the Windows Remote Desktop client directly from the Weble Connect application.

