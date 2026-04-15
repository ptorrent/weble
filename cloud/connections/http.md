---
title: "HTTP/HTTPS"
description: "HTTP/HTTPS connection through the Weble Cloud"
path: cloud/connections/http
---

# HTTP/HTTPS Connection

The HTTP/HTTPS connection type creates a **web proxy** to a remote web server on the host network. This allows users to access web interfaces (e.g. device configuration pages, web-based HMIs, internal web applications) running on the remote network through the Weble Cloud, without needing direct VPN access.

&nbsp;

## Parameters

| Parameter | Description | Default |
|---|---|---|
| address | IP address or hostname of the remote web server on the host network. | ``192.168.1.99`` |
| port | Port of the remote web server. | ``80`` |
| path | When a GET request is received on ``/``, it is redirected to this path on the remote server. | ``/`` |
| isHttps | Use HTTPS instead of HTTP to connect to the remote web server. | disabled |
| forwardCookies | Forward browser cookies to the remote web server. Required for web applications that use session cookies. | enabled |

## How it works

When a user opens an HTTP connection from their dashboard, the Weble Cloud acts as a **reverse proxy**:

1. The user's browser connects to the Weble Cloud (HTTPS).
2. The Cloud forwards the request to the remote web server on the host network via the VPN tunnel.
3. The response from the remote server is forwarded back to the user's browser.

This allows secure access to internal web services without exposing them directly to the internet.

