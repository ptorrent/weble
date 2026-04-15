---
title: "Host synchronisation"
description: "Host synchronization across the VPN mesh"
path: cloud/vpn/synchronization
---

When a node connects to the VPN, the server to which the node connects initiates a synchronization procedure. Here are the steps:

1. Retrieval of version information from the remote node.
1. Verification if the node is authorized to connect to the VPN (see [Disable access](/cloud/vpn/hosts) ). If not, the node is disconnected, and the node's public key is removed from the server.
1. Checking if data synchronization is enabled (see [Sync. disable](/cloud/vpn/hosts) ). If not, the node remains connected, but no synchronization is performed.
1. The server requests the remote node to generate a hash with all nodes/public keys that the node has access to.
1. The server generates a hash of all nodes/public keys that the node has access to, based on the topology.
1. If the hashes are different, the server sends the list of all nodes the node has access to and restarts the remote VPN service.


## What happens if topology access change for a node?

The server responsible for this node will send the command to restart the remote VPN service to force a new synchronization.

> If [Synchronization is disable](/cloud/vpn/hosts), nothing happend.
{.is-info}


## What happens if I [disable access](/cloud/vpn/hosts)


All servers will remove the public key of the node. Consequently, the affected node will no longer be able to connect to the VPN.




