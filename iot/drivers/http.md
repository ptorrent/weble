---
title: "HTTP / HTTPS"
description: "HTTP server and client driver with REST API, WebSocket, OAuth2, and static file serving capabilities."
path: iot/drivers/http
---

<center>
<img src="../../assets/drivers/http_logo.svg" width=400/>
</center>

The HTTP/HTTPS driver provides a versatile HTTP **server** and **client** implementation for the *Weble* universal gateway. It enables bidirectional communication over HTTP and WebSocket protocols, making it ideal for REST API integrations, webhook receivers, real-time data streaming, and **custom web-based visualizations**.

The driver supports two main modes:

- **Server mode**: creates an HTTP server that listens for incoming requests (GET, POST, PUT, DELETE, PATCH) and WebSocket connections. It can also serve **static files** (HTML, CSS, JS) for building custom dashboards and visualizations, with optional FTP/SFTP servers for file management.
- **Client mode**: sends HTTP requests to external APIs and services, with support for polling, custom headers, and multiple authentication methods (Basic, OAuth2).

<center>
<img src="../../assets/drivers/http_1.svg" width=700/>
</center>

&nbsp;

# 1. Getting started

## 1.1 Server mode

Create a new gateway with the HTTP driver. Set the **Type** to ``server`` and configure the **Port** on which the server will listen (default: ``80``).

Once the gateway is started, the HTTP server begins listening for incoming requests. Each incoming request automatically creates an address with the received data. For example, a POST request to ``/sensors/temperature`` will create the address ``%http-post:#/sensors/temperature`` with the request body as its value.

The server responds with the current stored value of the address. This makes it easy to build simple REST APIs where external devices or services push data into the gateway.

## 1.2 Client mode

Set the **Type** to ``client`` and configure the **URL** of the target API endpoint. The driver will send HTTP requests to this URL based on the configured addresses.

Each address represents an API endpoint with a specific HTTP method. For example, the address ``%http-get:/api/data`` will send a GET request to the configured base URL appended with ``/api/data``. A **Polling** interval can be set on each address to periodically fetch data from the remote API.

## 1.3 WebSocket support

The HTTP server also supports **WebSocket** connections. Clients can connect via WebSocket to any path on the server. Each WebSocket path creates a set of addresses for managing connections and messages:

- ``%http-ws:/path`` — the base WebSocket address
- ``%http-ws:/path/message`` — receives incoming messages from connected clients
- ``%http-ws:/path/clients`` — lists currently connected clients
- ``%http-ws:activeClients`` — lists all active WebSocket clients across all paths

&nbsp;

# 2. Gateway parameters

## 2.1 General parameters

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Name | name | A descriptive name for this HTTP gateway instance. |
| Cluster&nbsp;ID | cluster | Cluster identifier (integer). Use ``0`` for single-gateway setups. |
| Description | description | Optional description for this gateway. |
| Type | type | Operating mode: ``server`` (HTTP server listening for requests) or ``client`` (HTTP client sending requests to a remote API). |
| Port | port | **Server only.** TCP port on which the HTTP server listens. Default: ``80``. |
| URL | url | **Client only.** Base URL of the remote API endpoint (e.g. ``https://api.example.com``). |

## 2.2 Client authentication

These parameters are only visible when the **Type** is set to ``client``.

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Auth.&nbsp;Method | authentificationMethod | Authentication method: ``none``, ``Bearer basic`` (HTTP Basic Auth), or ``oAuth2``. |
| Username | username | **Bearer basic only.** Username for HTTP Basic authentication. |
| Password | password | **Bearer basic only.** Password for HTTP Basic authentication. |

### OAuth2 parameters

These parameters are visible when the authentication method is set to ``oAuth2``.

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| oAuth2&nbsp;url | oAuth2_host | The OAuth2 token endpoint URL (e.g. ``https://auth.example.com/oauth/token``). |
| Client_id | oAuth2_client_id | The OAuth2 client identifier. |
| Client_secret | oAuth2_client_password | The OAuth2 client secret. |
| Scope | oAuth2_scope | The OAuth2 scope to request (optional). |
| Grant&nbsp;type | oAuth2_grant_type | The OAuth2 grant type. Currently supported: ``client_credentials``. |
| Request&nbsp;type | oAuth2_request_type | How the token request is sent: ``POST/x-www-form-urlencoded`` or ``POST/body`` (JSON). |

## 2.3 Client request parameters

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Headers | headers | **Client only.** Custom HTTP headers to include with every request. Each header is a key/value pair (e.g. ``Content-Type: application/json``). |
| Idle&nbsp;timeout | idleTimeout | **Client only.** Pause in milliseconds between each sequential request when polling multiple addresses. Set to ``0`` for parallel requests. |

## 2.4 Server parameters

These parameters are only visible when the **Type** is set to ``server``.

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Basic&nbsp;authorization | authorizations | List of username/password pairs for HTTP Basic authentication. If empty, no authentication is required. |
| Require&nbsp;Weble&nbsp;Session | requireWebleSession | If enabled, incoming requests must include a valid Weble session. |
| Restrict&nbsp;to&nbsp;existing&nbsp;path | restrictToAddressPath | If enabled, WebSocket connections are only accepted on paths that already have a corresponding address. |
| Websocket&nbsp;inactivity&nbsp;timeout | websocketInactivityTimeout | Time in milliseconds before an inactive WebSocket connection is automatically closed. Set to ``0`` to disable. |

## 2.5 Static file server parameters

When the **Type** is ``server``, an optional static file server can be enabled.

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Serv&nbsp;static&nbsp;file | staticFileServer | Enable serving static files from the gateway's data directory. |
| Root&nbsp;path | rootPath | URL prefix path for the server (e.g. ``/myapp``). |
| FTP&nbsp;Enable | ftpEnable | Enable an FTP server for uploading/managing static files. |
| FTP&nbsp;Port | ftpPort | FTP server port. Default: ``2121``. |
| SFTP&nbsp;Enable | sftpEnable | Enable an SFTP server for secure file transfers. |
| SFTP&nbsp;Port | sftpPort | SFTP server port. Default: ``2323``. |

## 2.6 Gateway JSON examples

**Server mode:**

```json
{
  "type": "server",
  "port": 8080,
  "authorizations": [],
  "headers": [],
  "staticFileServer": false,
  "ftpEnable": false,
  "sftpEnable": false,
  "ftpPort": 2121,
  "sftpPort": 2323,
  "rootPath": "",
  "requireWebleSession": false,
  "restrictToAddressPath": false,
  "websocketInactivityTimeout": 0
}
```

**Client mode with OAuth2:**

```json
{
  "type": "client",
  "url": "https://api.example.com",
  "idleTimeout": 0,
  "authentificationMethod": "oAuth2",
  "oAuth2_host": "https://auth.example.com/oauth/token",
  "oAuth2_client_id": "my_client_id",
  "oAuth2_client_password": "my_client_secret",
  "oAuth2_scope": "read write",
  "oAuth2_grant_type": "client_credentials",
  "oAuth2_request_type": "POST/body",
  "headers": [
    { "key": "Accept", "value": "application/json" }
  ]
}
```

**Client mode with Basic Auth:**

```json
{
  "type": "client",
  "url": "https://api.example.com",
  "idleTimeout": 100,
  "authentificationMethod": "Bearer basic",
  "username": "myuser",
  "password": "mypassword",
  "headers": []
}
```

&nbsp;

# 3. Addresses

## 3.1 Address format

HTTP addresses use the prefix ``%http-<method>:`` followed by the URL path:

- ``%http-get:/api/sensors`` — GET request to /api/sensors
- ``%http-post:/data/upload`` — POST request to /data/upload
- ``%http-put:/config`` — PUT request to /config
- ``%http-delete:/items/42`` — DELETE request
- ``%http-patch:/users/1`` — PATCH request
- ``%http-ws:/realtime`` — WebSocket connection path

The supported address schemas (HTTP methods) are: **GET**, **POST**, **PUT**, **DELETE**, **PATCH**, and **WS** (WebSocket).

### Server-specific auto-generated addresses

In server mode, incoming requests automatically create read-only addresses (prefixed with ``#``):

- ``%http-post:#/sensors/temp`` — stores the last received POST body on ``/sensors/temp``
- ``%http-get:#lastQuery`` — stores the last received GET request (URL, query parameters, body)

## 3.2 Address parameters

### Client mode

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Polling | polling | Polling interval in milliseconds. The client will periodically send the HTTP request at this interval to refresh the value. |
| Description | description | Optional description for this address. |
| Log | log | Logging mode: ``never``, ``on update``, ``always``, or a duration in milliseconds. |

### Server mode

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Store&nbsp;value | remanent | Value persistence: ``never`` (value lost on restart), ``always`` (value persisted to disk), or a duration in milliseconds. |
| Description | description | Optional description for this address. |
| Log | log | Logging mode: ``never``, ``on update``, ``always``, or a duration in milliseconds. |

### WebSocket address parameters (server mode)

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Message&nbsp;filter | messageFilter | Filter incoming WebSocket messages by key/value pairs (e.g. ``type=temperature``). Multiple filters can be comma-separated. Only matching messages are stored. |
| Child&nbsp;key | messageKey | Extract a nested value from the message payload using dot notation (e.g. ``data.value``). |
| Only&nbsp;payload | messageOnlyPayload | If enabled, stores only the message payload instead of the full message object (which includes client identity). |
| Store&nbsp;value | remanent | Value persistence mode. |
| Log | log | Logging mode. |

## 3.3 Writing values

When writing a value to an HTTP client address, the value is sent as the HTTP request body. The value can be structured to include additional request options:

```json
{
  "headers": { "X-Custom-Header": "value" },
  "query": { "param1": "value1" },
  "body": { "temperature": 22.5 }
}
```

- **headers**: additional HTTP headers for this specific request (merged with gateway headers).
- **query**: URL query parameters appended to the request URL.
- **body**: the actual request body. If omitted, the entire value is sent as the body.

&nbsp;

# 4. WebSocket details

## 4.1 Server-side WebSocket addresses

When a WebSocket client connects to the server, the following addresses are automatically managed:

| Address | Description |
|---|---|
| ``%http-ws:activeClients`` | Array of all active WebSocket client identifiers across all paths. |
| ``%http-ws:/path`` | Base address for a WebSocket path. |
| ``%http-ws:/path/message`` | Last received message from any client on this path. |
| ``%http-ws:/path/clients`` | Array of client identifiers connected to this specific path. |

Each connected client is assigned a unique identifier in the format ``%http-ws:/path/#<index>``.

## 4.2 Message format

Incoming WebSocket messages are wrapped in an object:

```json
{
  "payload": "<the actual message content>",
  "client": "%http-ws:/path/#0"
}
```

The **message filter** and **child key** parameters can be used to filter and extract specific data from incoming messages before storing them.

&nbsp;

# 5. Static file server and custom visualization

## 5.1 Overview

When the **Serv static file** option is enabled in server mode, the HTTP driver serves static files (HTML, CSS, JavaScript, images, etc.) from the gateway's data directory. This turns the gateway into a **lightweight web server** capable of hosting custom dashboards, visualizations, or single-page applications that interact with the gateway's data through the [API driver](/en/iot/drivers/api).

On first startup, if the data directory is empty, a default template web application is automatically copied to get you started.

## 5.2 How it works

The static file server:

- Serves files from the gateway's data directory (``/data/<gateway_id>/``).
- Supports ``index.html`` as the default file for directory requests.
- Handles ``ETag`` and ``Cache-Control`` headers for efficient caching (max-age: 1 hour).
- Supports all common file types: HTML, CSS, JS, JSON, images (PNG, JPG, SVG, WebP), fonts, PDF, video, and more.
- Blocks access to hidden files (dotfiles) for security.

When the gateway is configured to use the **same port** as the Weble web server, the driver integrates seamlessly — the static files are served under the **Root path** prefix (e.g. ``/myapp/``), and the Weble authentication session can be required via the **Require Weble Session** option.

## 5.3 File management with FTP/SFTP

To upload and manage the static files, enable the **FTP** and/or **SFTP** server options on the gateway:

- **FTP Enable** — starts an FTP server (default port ``2121``) serving the gateway's data directory.
- **SFTP Enable** — starts an SFTP server (default port ``2323``) for secure file transfers.

Connect with any FTP/SFTP client (e.g. FileZilla, WinSCP) to upload your custom HTML/CSS/JS files. Authentication uses the accounts configured in the **Access configuration** page of the gateway web interface (Administration → System → Accounts). Use the same username and password as for the web login.

## 5.4 Default template and API library

On first startup, if the data directory is empty, the driver copies a **default web application template** containing:

- ``index.html`` — entry point that loads the app module.
- ``api.js`` — **Weble JavaScript API library** for connecting to the gateway via WebSocket. Provides functions for authentication, reading/writing values, and listening to real-time updates.
- ``app.js`` — example application that authenticates and listens to all address value changes.

### api.js — Weble JavaScript API

The ``api.js`` module provides the following functions:

| Function | Description |
|---|---|
| ``connect(options, callback)`` | Establishes a WebSocket connection to the gateway. Options: ``host`` (default: current origin), ``username``, ``password``. Returns a ``peers`` object for accessing all gateway modules. |
| ``auth(options, callback)`` | Alias for ``connect()``. First tries session-based authentication, then falls back to username/password. |
| ``listenAddress(name, callback)`` | Subscribes to an address and receives real-time value updates. The callback is called with the initial value and then on every change. |
| ``writeValue(address, value, callback)`` | Writes a value to a gateway address (by name or ID). |
| ``getPeers()`` | Returns the ``peers`` object after connection for direct access to gateway modules. |
| ``onBodyReady(callback)`` | Utility — calls the callback when the DOM is ready. |

### Example: listen to a Modbus register

```javascript
import { auth, listenAddress } from './api.js';

auth({}, function(err, peers) {
  if (err) {
    // Session auth failed, try with credentials
    auth({ username: 'admin', password: 'admin' }, function(err, peers) {
      if (err) return alert(err);
      startListening();
    });
  } else {
    startListening();
  }
});

function startListening() {
  listenAddress('%M1', function(err, address) {
    if (err) return console.error(err);
    document.getElementById('temp').textContent = address.value;
  });
}
```

### Example: write a setpoint

```javascript
import { writeValue } from './api.js';

writeValue('%bac:local/analogValue:1', 22.5, function(err) {
  if (err) console.error('Write failed:', err);
  else console.log('Setpoint updated');
});
```

### Example: listen to all values

The default ``app.js`` template shows how to listen to all new values across all gateways:

```javascript
import { auth } from './api.js';

auth({}, function(err, peers) {
  if (err) return auth({ username: 'admin', password: 'admin' }, onLogin);
  onLogin(null, peers);
});

function onLogin(err, peers) {
  if (err) return alert(err);

  peers('supervision').require('gateways', function(err, gateways) {
    gateways.on('newValue', function(id, value, value_string, value_date) {
      console.log(id, value, value_date);
    });
  });
}
```

## 5.5 Building a custom visualization

A typical custom visualization setup:

1. Create an HTTP gateway in **server** mode with **Serv static file** enabled.
2. Configure the **Root path** (e.g. ``/dashboard``).
3. Enable **FTP** or **SFTP** for file management.
4. Upload your custom HTML/CSS/JS files via FTP/SFTP.
5. In your JavaScript code, import ``api.js`` to connect, listen to addresses, and write values in real-time.

The static file server also proxies **WebSocket** connections (including ``/socket.io``), allowing the ``api.js`` library to work seamlessly. The ``/auth`` path is automatically proxied to the Weble web server for session authentication.

### Authentication modes

The ``auth()`` function supports two authentication modes:

1. **Session-based** — if the user is already logged into the Weble web interface in the same browser, the session cookie is reused automatically. Call ``auth({}, callback)`` with empty options.
2. **Username/Password** — provide explicit credentials: ``auth({ username: 'admin', password: 'admin' }, callback)``.

Access the dashboard at ``http://<gateway-ip>:<port>/`` (or ``http://<gateway-ip>/<rootPath>/`` if using the Weble web server port).

&nbsp;

# 6. Developer reference

| Property | Value |
|---|---|
| Address regex | ``%http-(post|get|put|patch|delete|ws):.*`` |
| Readable | No (``acceptsRead = false``). In client mode, writing triggers the HTTP request and the response updates the address value. |
| Writable | Yes for all addresses matching the regex. |
| Remanent | Server mode: depends on ``json.remanent``. Client mode: never. Addresses starting with ``#`` after the method prefix are read-only server-side auto-generated addresses. |

### Write value format

**Simple value** — sent as HTTP body (auto ``Content-Type: application/json`` if object):

```javascript
writeValue('%http-post:/api/data', { temperature: 22.5 })
```

**Structured value** — separate headers, query parameters, and body:

```javascript
writeValue('%http-post:/api/data', {
  headers: { 'X-Custom': 'value' },
  query: { param1: 'value1' },
  body: { temperature: 22.5 }
})
```

### WebSocket message format

Incoming WebSocket messages are received on ``%http-ws:<path>/message`` as:

```json
{ "payload": "<message content>", "client": "%http-ws:/path/#0" }
```

### Server auto-generated addresses

Server mode auto-creates read-only addresses prefixed with ``#``:
- ``%http-get:#/path`` — last GET request data (with query params and body)
- ``%http-post:#lastQuery`` — last POST request received


