---
title: "User parameters"
description: "User account parameters and preferences on the Weble Cloud"
path: cloud/user/user-parameters
---

## Firtname

This is the name of the device

## Lastname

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

## Key expiration

This option controls the time the encryption keys used to encrypt the data are valid. It is common practice to change keys at regular intervals to make it even harder for crackers, even though it is thought to be nearly impossible to crack a single key.|

## Compression

This option sets the level of compression used for UDP packets.  Possible values are 0 (off), 1 (fast zlib) and any integer up to 9 (best zlib), 10 (fast lzo) and 11 (best lzo).   |

## Sync. disable

If this option is enabled, no synchronization will be performed when the host connects to the platform. Therefore, the host will not be aware of new accesses and will not be able to communicate with all new hosts since the activation of this setting.|

## Non-authenticated access

This option allows access to the remote webserver without authentication. Access to the remote host is done via this URL: **[host_id].proxy.[cloud-url]**. Please note that this option makes your remote host accessible from the internet. It is necessary to define a secure password on the remote webserver

