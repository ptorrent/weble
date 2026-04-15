---
title: "system"
description: "Reference for the system module: hardware metrics, configuration, PM2, upgrades, reboot"
path: iot/api/peers/system
---

The `system` module exposes **gateway-level information and control**: hardware metrics (memory, CPU, uptime, load), network configuration toggles, firmware/supervision upgrades, reboot, and access to the underlying PM2 process manager that supervises every running driver.

Load it with:

```js
peer('supervision').require('system', function(err, system){
    // system.totalmem(...), system.reboot(...), system.PM2GetInfos(...)
})
```

&nbsp;

# 1. Hardware metrics

These methods return live hardware information about the gateway machine.

## 1.1 `totalmem(callback)` / `freemem(callback)`

Total and free memory, in bytes.

```js
system.totalmem(function(err, bytes){ console.log('total:', bytes) })
system.freemem(function(err, bytes){ console.log('free:', bytes) })
```

## 1.2 `uptime(callback)`

System uptime in seconds.

## 1.3 `loadavg(callback)`

Returns the standard 1, 5, and 15 minute load averages as an array of three numbers.

```js
system.loadavg(function(err, loads){
    console.log('1m =', loads[0], '5m =', loads[1], '15m =', loads[2])
})
```

## 1.4 `cpus(callback)`

Per-CPU information including utilization. Each entry has a `percent` field with the current CPU usage.

```js
system.cpus(function(err, cpus){
    cpus.forEach(function(c, i){
        console.log('cpu' + i, c.model, c.percent + '%')
    })
})
```

## 1.5 `getInformations(callback)`

Return a snapshot of static system information (machine model, base device type, OS version, hardware id).

## 1.6 `networkInterfaces(callback)` / `getSerialPorts(callback)`

List network interfaces (with IP, MAC, status) and available serial ports on the gateway hardware.

&nbsp;

# 2. Configuration

## 2.1 `getConfig(callback)`

Return the full system configuration object — the persisted settings used by every subsystem.

```js
system.getConfig(function(err, config){
    console.log(config.SUPERVISION_NAME, config.HTTP_ENABLE, config.HTTPS_ENABLE)
})
```

## 2.2 `writeConfig(obj, callback)` / `readConfig(callback)`

Write a partial configuration update or re-read the configuration file from disk.

```js
system.writeConfig({ SUPERVISION_NAME: 'Boiler Room Gateway' }, function(err){
    if(err) console.error(err)
})
```

## 2.3 Service toggles

Enable or disable individual services. Each setter takes a boolean and a callback that returns `(err, hasChanged)`.

| Method | Service |
|---|---|
| `setHttpEnable(enabled, callback)` | HTTP server |
| `setHttpsEnable(enabled, callback)` | HTTPS server |
| `setModemEnable(enabled, callback)` | 4G/LTE modem |
| `setTincEnable(enabled, callback)` | Tinc VPN mesh |

```js
system.setHttpsEnable(true, function(err, changed){
    if(changed) console.log('HTTPS toggled')
})
```

&nbsp;

# 3. Process control

## 3.1 `reboot(callback)`

Reboot the gateway machine. Use with care — every running driver will be killed and restarted.

## 3.2 `restartWebserver(callback)`

Restart only the web server process, leaving drivers and routes untouched. Useful after changing certificates or webserver-only configuration.

## 3.3 `rebootPM2(callback)`

Restart the PM2 process manager and every process it supervises (drivers, loggers, logics, webserver). Less invasive than a full machine reboot.

## 3.4 `optimizeMemory(optMem, callback)`

Trigger a memory optimization pass — flushes caches and forces garbage collection.

&nbsp;

# 4. Firmware and supervision upgrade

The gateway distinguishes two upgrade tracks:

- **Firmware** — the OS-level system image (kernel, drivers, base services).
- **Supervision** — the gateway application itself (the JavaScript codebase implementing all the modules and drivers).

## 4.1 `getLocalFirmwareRevision(callback)` / `getLocalSupervisionRevision(callback)`

Return the currently-installed revision strings.

## 4.2 `compareFirmwareRevision(callback)` / `compareSupervisionRevision(callback)`

Compare the local revision against the available release on the upgrade server. Use this to know whether an upgrade is available.

## 4.3 `upgradeFirmwareRevision(type, callback)` / `upgradeSupervisionRevision(type, callback)`

Trigger an upgrade of the firmware or supervision. The gateway downloads the new version, stops all drivers cleanly, applies the upgrade, and reboots.

```js
system.upgradeSupervisionRevision('latest', function(err){
    if(err) console.error('upgrade failed', err)
})
```

&nbsp;

# 5. PM2 process manager

PM2 supervises every driver process running on the gateway. The system module proxies a few PM2 methods so you can introspect and tail logs without touching the local PM2 daemon directly.

## 5.1 `PM2GetInfos(callback)`

Return per-process information for everything PM2 is currently supervising — CPU, memory, restart count, uptime, and current state.

```js
system.PM2GetInfos(function(err, infos){
    infos.forEach(function(p){
        console.log(p.name, p.status, p.cpu + '%', p.memory)
    })
})
```

## 5.2 `PM2subscribe(callback)`

Subscribe to the **live PM2 log stream**. The callback fires for every log line emitted by any process.

```js
system.PM2subscribe(function(err, log){
    if(err) return console.error(err)
    console.log('[' + log.process + ']', log.line)
})
```

The function returns an opaque subscriber id that you can pass to `PM2listen` to detach later.

## 5.3 `PM2listen(peersId, callback)`

Lower-level subscription used internally by `PM2subscribe`. Most clients should use `PM2subscribe`.

&nbsp;

# 6. Crash logs

## 6.1 `getCrashLogs(callback)`

Return the list of all crash dumps currently stored on the gateway.

## 6.2 `getCrashLog(moduleName, driverKey, callback)`

Return the contents of a specific crash dump.

```js
system.getCrashLog('gateways', 12, function(err, log){
    console.log(log)
})
```

## 6.3 `deleteCrashLog(name, callback)`

Remove a crash dump from disk.

&nbsp;

# 7. Date and time

## 7.1 `getDate(emitter, callback)` / `initializeDate(callback)`

Return the current system date or initialize it from the configured time source. Used internally by gateways during boot synchronization.

&nbsp;

# 8. Diagnostics

## 8.1 `gps(callback)`

Return the latest GPS coordinates if a GPS receiver is attached.

## 8.2 `crl(callback)`

Return the certificate revocation list known to the gateway.

## 8.3 `showDriver(driverName, callback)`

Return the driver source code — used by the UI for inspection and debugging.

&nbsp;

# 9. Quick recipes

## 9.1 Show a hardware health summary

```js
system.totalmem(function(err, total){
    system.freemem(function(err, free){
        system.loadavg(function(err, loads){
            system.uptime(function(err, up){
                console.log('memory:', Math.round((1 - free/total) * 100) + '% used')
                console.log('load:  ', loads.join(' / '))
                console.log('uptime:', Math.round(up / 86400) + ' days')
            })
        })
    })
})
```

## 9.2 Tail every PM2 log line

```js
system.PM2subscribe(function(err, log){
    if(err) return console.error(err)
    process.stdout.write('[' + log.process + '] ' + log.line + '\n')
})
```

## 9.3 Toggle the HTTPS server

```js
system.setHttpsEnable(true, function(err, changed){
    if(err) return console.error(err)
    if(changed) system.restartWebserver(function(){ console.log('https enabled') })
})
```

