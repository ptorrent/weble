---
title: "Meteomatics"
description: "Professional weather API with 100+ parameters, flexible time references, and per-address polling."
path: iot/drivers/meteomatics
---

The Meteomatics driver connects to the [Meteomatics Weather API](https://www.meteomatics.com/) to retrieve high-precision weather data, forecasts, and historical weather information. Meteomatics provides professional-grade weather data used in energy, agriculture, aviation, and building management.

The driver supports:

- **Flexible time references** — query data for ``now``, ``today``, ``yesterday``, ``tomorrow``, or custom date/time offsets.
- **100+ weather parameters** — temperature, wind, precipitation, solar radiation, humidity, pressure, and more.
- **Per-address polling** — each parameter can have its own refresh interval.
- **Parallel queries** — configurable number of simultaneous API requests for fast data retrieval.

&nbsp;

# 1. Getting started

Create a new gateway and select the **Meteo Matics** driver. Configure:

- **Username** / **Password**: your Meteomatics API credentials.
- **Latitude** / **Longitude**: the geographic coordinates for weather data.

Once started, insert addresses for the weather parameters you need. The address builder provides a searchable list of all available Meteomatics parameters.

&nbsp;

# 2. Gateway parameters

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Name | name | A descriptive name. |
| Cluster&nbsp;ID | cluster | Cluster identifier. |
| Description | description | Optional description. |
| Username | username | Meteomatics API username. |
| Password | password | Meteomatics API password. |
| Parallel&nbsp;queries | parallelReads | Number of simultaneous API requests. Default: ``10``. |
| Latitude | latitude | Geographic latitude of the location (e.g. ``46.9481``). |
| Longitude | longitude | Geographic longitude of the location (e.g. ``7.4474``). |

&nbsp;

# 3. Addresses

## 3.1 Address format

Addresses use the prefix ``%meteomatics:`` followed by a time reference and parameter path:

``%meteomatics:<dateRef><operator><delta><unit>/<parameter>``

**Preset format examples:**
- ``%meteomatics:now/t_2m:C`` — current temperature at 2m in Celsius
- ``%meteomatics:now+1H/wind_speed_10m:ms`` — wind speed 1 hour from now
- ``%meteomatics:today/sunshine_duration_1h:min`` — today's sunshine duration
- ``%meteomatics:now/*`` — all available parameters for current time

**Time references:** ``now``, ``today``, ``yesterday``, ``tomorrow``, or custom date/time.

**Operators:** ``+`` or ``-`` with a delta value and unit (``H`` = hours, ``M`` = minutes).

The address builder in the UI provides a searchable modal to browse and select from all available Meteomatics parameters.

## 3.2 Address parameters

| Label | JSON&nbsp;Key | Description |
|---|---|---|
| Name | name | The Meteomatics address (built using the preset or custom format). |
| Description | description | Optional description. |
| Polling | polling | Refresh interval in milliseconds. |

## 3.3 Address tabs

| Tab | Description |
|---|---|
| **Addresses** | Weather data addresses. |
| **Statistics** | Statistical/aggregated data. |
| **Driver** | Driver system information. |

