---
title: "Host parameters"
description: "VPN host parameters and configuration"
path: cloud/vpn/hosts
---

All the configuration settings for a VPN node can be managed and configured on the cloud. This cloud-based configuration approach offers several advantages:

1. Centralized Management: By configuring VPN node settings on the cloud, administrators can centrally manage and control the entire VPN infrastructure. They can easily make changes, update settings, and monitor the VPN nodes from a single management console.
2. Simplified Deployment: Cloud-based configuration simplifies the deployment process of VPN nodes. Instead of individually configuring each node manually, administrators can define the desired settings on the cloud and apply them to multiple nodes simultaneously, saving time and effort.
3. Scalability and Flexibility: Cloud-based configuration allows for easy scalability and flexibility. New VPN nodes can be provisioned and added to the network quickly by simply applying the desired configuration settings from the cloud. Similarly, if changes are required, they can be implemented across multiple nodes in a streamlined manner.
4. Remote Access and Control: Since the configuration settings reside on the cloud, administrators can access and manage the VPN nodes remotely from anywhere with an internet connection. This flexibility enables efficient troubleshooting, updates, and maintenance, without the need for physical access to each individual node.
5. Backup and Restore: Cloud-based configuration often includes features for backup and restore. This ensures that the configuration settings are securely stored and can be easily recovered in the event of any node failure or system disruption.

By leveraging cloud-based configuration for VPN nodes, Weble VPN provides a convenient and efficient way to manage, scale, and control the VPN infrastructure. It simplifies the deployment process, enhances flexibility, and enables remote management, making it a valuable solution for organizations requiring secure and manageable VPN networks.

# VPN parameters

## Label

This is the name of the device

## Network mask

You can change the range assigned to your host at any time. For example, if you set the range to 32, only one address will be assigned to the host. If you set a range of 28, then four addresses can be assigned to it. Please note that changing the subnet mask will result in changing the host's VPN address in the cloud, and this is irreversible. Example:

Mask of 26.0.0.77/32 : 26.0.0.77
Mask of 26.0.0.77/30 : 26.0.0.77, 26.0.0.78, 26.0.0.79, 26.0.0.80

## Preferred server

When the host has access to multiple servers and you have access to these servers, it is possible to define the host's preferred server. When the client's VPN service restarts, the host will prioritize connecting to its preferred server. When it disconnects and reconnects to another server, it will try to reconnect to its preferred server. See the '**Reconnection delay**' parameter.

## Reconnection delay

When a host disconnects from its preferred server and reconnects to another server, the time delay to reconnect to its preferred server is defined by this parameter. Here are the possible values:

- Disable : The host will not attempt to connect to its preferred server.
- 1 hour  : The host will try to reconnect to its preferred server one hour later. 
- 1 day   : The host will try to reconnect to its preferred server 1 day later.
- 2 days  : The host will try to reconnect to its preferred server 2 days later.

## VPN disable

## Key expiration

This option controls the time the encryption keys used to encrypt the data are valid. It is common practice to change keys at regular intervals to make it even harder for crackers, even though it is thought to be nearly impossible to crack a single key.|

## Compression

This option sets the level of compression used for UDP packets.  Possible values are 0 (off), 1 (fast zlib) and any integer up to 9 (best zlib), 10 (fast lzo) and 11 (best lzo).   |

## Synchronization disable

If this option is enabled, no synchronization will be performed when the host connects to the platform. 

> Therefore, the host will not be aware of new accesses and will not be able to communicate with all new hosts since the activation of this setting.|
{.is-warning}


## Non-authenticated access

This option allows access to the remote webserver without authentication. Access to the remote host is done via this URL: **[host_id].proxy.[cloud-url]**. Please note that this option makes your remote host accessible from the internet. It is necessary to define a secure password on the remote webserver

## VPN On demand

### Enable 
Activate or deactivate the VPN on demand.

### Accept connection for 
Defines how long the host can remain connected.

### tincOnDemandAllowFromDashboards
Defines whether a VPN connection can be activated / deactivated from the dashboard.

> More information about `VPN on demand` can be found here [vpn-on-demand](/cloud/vpn/on-demand)
{.is-info}


# Parameters list

|Parameter|Value|Description|
|---|---|---|
|tincOnDemand|true/false|Activate or deactivate the VPN on demand.|
|tincOnDemandAcceptUntil|timestamp milliseconds|Define the date and time until which the automation is allowed to connect.|
|tincOnDemandAllowFromDashboards|true/false|Allow VPN activation from dashboard connections|
|tincAccessControlDisable|true/false|see [Synchronization disable](#synchronization-disable)|
|tincAutoReloadDisable|true/false|Allow VPN activation from dashboard connections|
|tincCompression"|true/false|see [Compression](#compression)|
|tincDisable|true/false|see [VPN Disable](#tinc-disable)|
|tincKeyExpire"|true/false|Allow VPN activation from dashboard connections|

