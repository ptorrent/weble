---
title: "SMPP"
description: "Short Message Peer-to-Peer protocol for SMS sending and receiving via SMPP server or client."
path: iot/drivers/smpp
---

SMPP (Short Message Peer-to-Peer) is a telecommunications protocol for exchanging SMS messages between SMS service centers and external applications. The *Weble* universal gateway SMPP driver can operate as both an **SMPP server** and an **SMPP client** for sending and receiving SMS messages.

The driver supports two modes:

- **SMPP Server** — the gateway acts as an SMPP server, accepting connections from SMPP clients. Incoming SMS messages can be forwarded to another gateway (e.g. the [SMS driver](/en/iot/drivers/sms) for delivery via local modem or WebleSMS). User accounts can be configured for client authentication.
- **SMPP Client** — the gateway connects to an external SMPP server (SMS aggregator) to send SMS messages.

&nbsp;

# 1. Getting started

Create a new gateway and select the **SMPP** driver. Choose the **Type**:

- ``SMPP Server`` — configure **Port** (default: ``2775``), **Accounts** (username/password pairs), and optionally **Forward SMS to** (select another gateway to forward received messages).
- ``SNPP Client`` — configure **Host**, **Port**, **System ID**, and **Password** to connect to an external SMPP server.

&nbsp;

# 2. Gateway parameters

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Name | name | A descriptive name. |
| Cluster&nbsp;ID | cluster | Cluster identifier. |
| Description | description | Optional description. |
| Type | type | Mode: ``SMPP Server`` or ``SNPP Client``. |
| Port | port | TCP port. Default: ``2775`` (SMPP standard). |
| Host | host | **Client only.** SMPP server host address. |
| System&nbsp;ID | systen_id | **Client only.** SMPP system identifier for authentication. |
| Password | password | **Client only.** SMPP password. |
| Accounts | accounts | **Server only.** List of username/password pairs for client authentication. |
| Message&nbsp;decoding | encoding | Character encoding: ``ascii``, ``utf8`` (default), ``utf16le``, ``ucs2``, ``latin1``. |
| Forward&nbsp;SMS&nbsp;to | forwardTo | **Server only.** Select another gateway to forward received SMS messages. |

&nbsp;

# 3. Addresses

Addresses use the prefix ``%smpp:`` and are created automatically when SMS messages are sent or received. The driver handles message routing between the SMPP protocol and the gateway's address system.

