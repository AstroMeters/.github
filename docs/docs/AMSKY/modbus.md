---
layout: page
title: AMSKY02 Modbus Register Map and USB Commands
subtitle: 'Settings, measured values, thermal image and alert output'
description: 'AMSKY02 cloud sensor: Modbus RTU register map, USB serial messages and commands, cloud threshold, thermal image readout and alert output logic.'
keywords: 'AMSKY02 Modbus, cloud sensor Modbus RTU, RS485 cloud sensor, cloud sensor register map, sky quality meter RS485, thermal image Modbus, observatory automation, roof controller cloud signal'
menubar: docs_menu
show_sidebar: false
toc: false
nav_order: 4
hero_image: '/images/am_amsky_hero.webp'
---

<style>@media (max-width: 768px) { .table-container table { min-width: 620px; } }</style>

# AMSKY02 Modbus Register Map and USB Commands

The [AMSKY02](/docs/AMSKY/) cloud and sky quality sensor can be read and configured in two ways: over RS-485 with Modbus RTU, or over USB-C with text commands. Both give the same measured values, thermal image and settings. The sensor also has an alert output, which is closed only when the sky is clear.

<div class="notification is-info is-light">
  <strong>Note:</strong> Register map version 0.2, draft. It can change.
</div>

 * [How clouds are detected](#how-clouds-are-detected)
 * [Alert output](#alert-output)
 * [Set up the sensor over USB](#set-up-the-sensor-over-usb)
 * [Read data over USB](#read-data-over-usb)
 * [Modbus communication](#modbus-communication)
 * [Input registers](#input-registers): measured values and status
 * [Thermal image over Modbus](#thermal-image-over-modbus)
 * [Holding registers](#holding-registers): settings and commands
 * [Modbus examples](#modbus-examples)

## How Clouds Are Detected

Clouds are warmer than a clear sky. The sensor takes the median sky temperature in the middle of its field of view, where the two thermal sensors overlap, and subtracts the ambient temperature. It reports clouds when the difference is above the threshold.

With the factory settings the threshold is −15 °C and the hysteresis is 1 °C:

 * A difference above −15 °C, for example −9 °C, means clouds.
 * After clouds, the sky is clear again when the difference falls below −16 °C.

The evaluation runs about 2 times per second. To adjust the threshold for your site, compare the difference on clear and cloudy nights and set `ALERT_CLOUD_TEMP` between them.

## Alert Output

The open-collector output OUT is connected to GND only when the sky is clear and the data are valid. A controller therefore sees a fault or a broken wire the same way as clouds.

<div class="table-container" markdown="1">

|Situation|OUT|
|---|---|
| Clear sky, valid data | Closed (connected to GND) |
| Clouds | Open |
| Fault or no valid data | Open |
| Start, no power, broken wire | Open |
| Output disabled (`ALERT_ENABLED` or `ALERT_ON_CLOUD` is 0) | Open |

</div>

<div class="notification is-warning is-light">
  <strong>Warning:</strong> The output and the <code>SAFE</code> bit describe clouds only. They do not detect rain, wind or daylight. Use other sensors for these before you open a roof.
</div>

## Set Up the Sensor over USB

Connect the USB-C cable and open the virtual serial port in a terminal at 115200 Bd. On Linux it is usually `/dev/ttyACM0`, see [stable device naming](/docs/AMSKY/sw-linux/). End each command with Enter.

1. Send `regs` to print the present settings.
2. Change a setting with `set <REGISTER_NAME> <value>`. Names, units and ranges are in [Holding registers](#holding-registers).
3. Send `config_save`. Without it, the sensor returns to the last saved settings after a restart.

This example sets the cloud threshold to −18 °C:

```
set ALERT_CLOUD_TEMP -1800
config_save
```

<div class="table-container" markdown="1">

|Command|Function|
|---|---|
| `hello` | Print the model, serial number and firmware build |
| `regs` | Print all settings except the device name |
| `set <REGISTER_NAME> <value>` | Change a setting, in the units of the register table |
| `set device_label <name>` | Set the name of the device, up to 31 characters without spaces |
| `apply` | Use the new Modbus address, speed and format (registers 0 to 2) |
| `config_save` | Save the settings (registers 0 to 47) |
| `config_reset` | Load the factory settings and save them. The all-sky constants do not change |
| `allsky_save` | Save the all-sky constants (registers 48 to 63) |
| `thrmap_on`, `thrmap_off` | Start or stop sending the thermal image. Off after each start |
| `mb <hex without CRC>` | Send a Modbus request over USB and print the reply |

</div>

Lowercase names also work for the cloud settings and use °C, for example `set alert_cloud_temp -18.0`.

## Read Data over USB

The sensor sends its data without a request, one message per line, with values separated by commas. Ignore lines that start with `#`.

<div class="table-container" markdown="1">

|Message|Values|Sent|
|---|---|---|
| `$HELLO` | Model, serial number, firmware version, build, branch | At start and after `hello` |
| `$alert` | State, sky minus ambient temperature, sky temperature, ambient temperature (°C), data status | About 2 times per second |
| `$hygro` | Ambient temperature (°C), relative humidity (%), dew point (°C) | About 2 times per second |
| `$cloud` | Thermal sensor (1 or 2), temperature in the top left, top right, bottom left and bottom right corner and in the center (°C) | About 2 times per second |
| `$cloud_meta` | Thermal sensor (1 or 2), supply voltage (V), chip temperature (°C) | About 2 times per second |
| `$light` | Light sensor (0 or 1), illuminance (0.000001 lx), full spectrum counts, infrared counts, gain, integration time (ms), sky brightness (mag/arcsec²) | Every 2 s |
| `$thrmap` | Thermal sensor (1 or 2), 768 temperatures (°C) | With each `$cloud`, after `thrmap_on` |

</div>

The state in `$alert` is 1 for clouds or no valid data and 0 for a clear sky. The data status is `ok`, or the missing sensor: `no_mlx0`, `no_mlx1` or `no_ambient`. This message is not sent when the output is disabled.

Example from a sensor on an indoor bench, which reports clouds:

```
$alert,1,-9.41,23.24,32.65,ok
$hygro,32.66,22.94,8.76
$cloud,1,32.69,23.62,29.33,22.98,25.65
$light,0,8930185,15065,5863,428,600,10.46
```

## Modbus Communication

 * **Protocol:** Modbus RTU on RS-485. The sensor is a server (slave).
 * **Factory settings:** address 1, 19200 Bd, 8 data bits, even parity, 1 stop bit (8E1).
 * **Function codes:** 0x03 read holding registers, 0x04 read input registers, 0x06 write one register, 0x10 write more registers.
 * **Addresses** on this page start at 0, as they are sent on the bus. Some programs add 1.
 * **32-bit and 64-bit values** have the highest word first.
 * **Not available:** int16 -32768 (0x8000), uint16 65535 or uint32 0xFFFFFFFF, where the description says so.
 * **Reserved registers** between the listed ones read as 0 and cannot be written.
 * **One read is one snapshot:** all registers in one reply come from the same moment.
 * **Broadcast** (address 0) is ignored.

<div class="table-container" markdown="1">

|Exception|Meaning|
|---|---|
| 01 | Function code is not supported |
| 02 | Register does not exist or cannot be written |
| 03 | Value is out of range. Nothing is changed |
| 06 | The sensor is busy with another command |

</div>

## Input Registers

Read with function code 0x04. For normal operation, read registers 0 to 10. All int16 values read -32768 when the value is not available.

<div class="table-container" markdown="1">

|Address|Name|Type|Unit|Description|
|---|---|---|---|---|
| 0 | `STATUS` | bits |  | Status bits, see below |
| 1 | `FAULTS` | bits |  | Fault bits, see below |
| 2 | `HEARTBEAT` | uint16 |  | Goes up by 1 after every cloud evaluation, about 2 times per second, then wraps to 0 |
| 3 | `SKY_AMBIENT_DELTA` | int16 | 0.01 °C | Sky temperature minus ambient temperature, the value compared with the cloud threshold |
| 4 | `SKY_TEMPERATURE` | int16 | 0.01 °C | Median of the evaluated region |
| 5 | `ENV_TEMPERATURE` | int16 | 0.01 °C | Ambient temperature |
| 6 | `ENV_HUMIDITY` | uint16 | 0.01 % | Relative humidity. 65535: not available |
| 7 | `ENV_DEW_POINT` | int16 | 0.01 °C | Dew point |
| 8, 9 | `SQM1`, `SQM2` | int16 | 0.01 mag/arcsec² | Sky brightness, light sensor 1 and 2 |
| 10 | `WARNINGS` | bits |  | Warning bits, see below |
| 12–13 | `UPTIME` | uint32 | s | Time since start |
| 16–17 | `LIGHT1_ILLUMINANCE` | uint32 | 0.000001 lx | Light sensor 1. Stops at 4294.97 lx. 0xFFFFFFFF: not available |
| 18–19 | `LIGHT2_ILLUMINANCE` | uint32 | 0.000001 lx | Light sensor 2, same |
| 20–23 | `LIGHT1_FULL`, `LIGHT1_IR`, `LIGHT1_GAIN`, `LIGHT1_INTEGRATION` | uint16 | counts, counts, x, ms | Raw values of light sensor 1. Valid only if `LIGHT1_ILLUMINANCE` is available |
| 24–27 | `LIGHT2_FULL` to `LIGHT2_INTEGRATION` | uint16 |  | Light sensor 2, same |
| 32–37 | `THERMAL1_CENTER`, `_TL`, `_TR`, `_BL`, `_BR`, `_CHIP` | int16 | 0.01 °C | Thermal sensor 1: average of 4×4 pixels in the center and in the four corners, and the chip temperature |
| 40–45 | `THERMAL2_CENTER` to `THERMAL2_CHIP` | int16 | 0.01 °C | Thermal sensor 2, same |
| 48 | `IMAGE_NUMBER` | uint16 |  | Number of the stored thermal image. 0: no image yet |
| 49 | `IMAGE_AGE` | uint16 | s | Age of the stored image. 65535: no image yet |
| 1024–1791 | `IMAGE1` | int16 | 0.01 °C | Image of thermal sensor 1, see [Thermal image](#thermal-image-over-modbus) |
| 1792–2559 | `IMAGE2` | int16 | 0.01 °C | Image of thermal sensor 2 |

</div>

### STATUS bits

<div class="table-container" markdown="1">

|Bit|Meaning|
|---|---|
| 0 | CLOUD: clouds are detected from valid data |
| 4 | OUTPUT_CLOSED: OUT is connected to GND |
| 6 | NOT_READY: no evaluation since start |
| 7 | FAULT: at least one bit in FAULTS is set |
| 8 | SAFE: valid data and no clouds. Does not depend on the alert settings |

</div>

### FAULTS bits

With any fault the `SAFE` bit is 0. With bits 0 to 2 the output is open. With bit 3 the output keeps its last state until the watchdog restarts the sensor, about 8 s after the measurement stopped.

<div class="table-container" markdown="1">

|Bit|Meaning|
|---|---|
| 0 | Thermal sensor 1: no data for 5 s |
| 1 | Thermal sensor 2: no data for 5 s |
| 2 | Ambient temperature sensor: no data for 5 s |
| 3 | The measurement has not run for more than 5 s. The other input registers are old |

</div>

### WARNINGS bits

A warning does not change the cloud evaluation.

<div class="table-container" markdown="1">

|Bit|Meaning|
|---|---|
| 0 | Light sensor 1: no data for 15 s |
| 1 | Light sensor 2: no data for 15 s |
| 2 | The saved settings were not valid at start, factory settings are used |
| 3 | The alert output is disabled in the settings |
| 4 | The last restart was made by the watchdog |

</div>

### Identification

<div class="table-container" markdown="1">

|Address|Name|Type|Description|
|---|---|---|---|
| 256–259 | `PRODUCT_CODE` | ASCII | `AMSKY02B`, two characters per register, first character in the high byte |
| 260 | `MAP_VERSION` | uint16 | High byte: major, low byte: minor |
| 262 | `HARDWARE_REVISION` | uint16 | 2: AMSKY02B |
| 263–266 | `SERIAL_NUMBER` | uint64 | Same as in the `$HELLO` message |
| 267–268 | `FIRMWARE_BUILD` | uint32 | Firmware build, for example 0x09DDE3DA for `9dde3da` |

</div>

## Thermal Image over Modbus

The thermal image has 32×48 pixels, 32×24 from each thermal sensor. To read it:

1. Write command 0x5A10 to holding register 64. The sensor stores one image from both thermal sensors.
2. Read holding register 65 until it is 0. This can take up to about 2 s, because the sensor first finishes the current measurement.
3. Read input registers 1024 to 2559, at most 125 in one request. This takes 13 requests, about 2 s at 19200 Bd.

The stored image does not change until the next command, so all parts belong together. Cloud detection continues during the reading. If more masters use the bus, compare `IMAGE_NUMBER` before and after the reading.

Each sensor has 24 rows with 32 pixels, sent row by row in the same order as `$thrmap` on USB. With rows and columns numbered from 0, a pixel is at address:

```
1024 + 768 * (sensor - 1) + 32 * row + column
```

Pixels of a sensor without data are 0x8000.

## Holding Registers

Read with function code 0x03, write with 0x06 or 0x10. A new value works at once, except registers 0 to 2, which need command 0x5A02. After a restart the sensor uses the last saved settings, so save them with command 0x5A01.

### Communication

<div class="table-container" markdown="1">

|Address|Name|Range|Default|Unit|Description|
|---|---|---|---|---|---|
| 0 | `MODBUS_ADDRESS` | 1–247 | 1 |  | Address of the sensor |
| 1 | `BAUD_RATE` | 96–1152 | 192 | 100 Bd | 96, 192, 384, 576 or 1152 |
| 2 | `SERIAL_FORMAT` | 0–3 | 1 |  | 0: 8N1, 1: 8E1, 2: 8O1, 3: 8N2 |

</div>

### Cloud detection and alert output

<div class="table-container" markdown="1">

|Address|Name|Range|Default|Unit|Description|
|---|---|---|---|---|---|
| 8 | `ALERT_ENABLED` | 0–1 | 1 |  | 0: the output is always open |
| 9 | `ALERT_ON_CLOUD` | 0–1 | 1 |  | 0: the output is always open |
| 10 | `ALERT_CLOUD_TEMP` | -10000–10000 | -1500 | 0.01 °C | int16, threshold of `SKY_AMBIENT_DELTA` |
| 11 | `ALERT_CLOUD_BELOW` | 0–1 | 0 |  | 0: a value above the threshold means clouds, 1: below. Keep 0, because clouds are warmer than a clear sky |
| 12 | `ALERT_CLOUD_HYST` | 0–5000 | 100 | 0.01 °C | Hysteresis |
| 13 | `ALERT_REGION_ROWS` | 1–24 | 6 |  | Rows of each thermal sensor used for the evaluation |
| 14 | `ALERT_REGION_COLS` | 1–32 | 8 |  | Columns used for the evaluation |
| 16–18 | `ALERT_ON_LIGHT`, `ALERT_LIGHT_LUX`, `ALERT_LIGHT_ABOVE` |  |  |  | No effect in the current firmware |

</div>

### Sky brightness

<div class="table-container" markdown="1">

|Address|Name|Range|Default|Unit|Description|
|---|---|---|---|---|---|
| 24 | `SQM_OFFSET` | 0–65535 | 8527 | 0.001 | No effect in the current firmware |
| 25 | `SQM_OFFSET_BASE` | 0–65535 | 12600 | 0.001 | Zero point of the sky brightness calculation, for both light sensors |
| 26 | `SQM_MAGNITUDE_CONST` | 0–65535 | 1086 | 0.001 | Magnitude constant of the calculation |

</div>

### Device name

Registers 32 to 47 `DEVICE_LABEL` hold the name of the device in ASCII, two characters per register. It has up to 31 characters and ends with 0.

### All-sky projection

These constants describe the geometry of the two thermal sensors. The sensor only stores them, and the viewer uses them to draw the sky map. Angles are in 0.01°, `ALLSKY_K_X` and `ALLSKY_K_Y` in 0.0001.

<div class="table-container" markdown="1">

|Address|Name|Default|
|---|---|---|
| 48 | `ALLSKY_OVERLAP` | 1800 |
| 49 | `ALLSKY_NORTH_AZ` (uint16, 0–35999) | 0 |
| 50, 51 | `ALLSKY_HALF_X`, `ALLSKY_HALF_Y` | 5450, 4150 |
| 52, 53 | `ALLSKY_K_X`, `ALLSKY_K_Y` | 850, 700 |
| 54–58 | `ALLSKY_S1_TILT`, `_CROSS`, `_ROLL`, `_POINT_X`, `_POINT_Y` | 0 |
| 59–63 | `ALLSKY_S2_TILT` to `ALLSKY_S2_POINT_Y` | 0 |

</div>

### Commands

Write a command to register 64 `COMMAND`, then read register 65 `COMMAND_RESULT`: 0 is done, 1 is running, 2 is failed.

<div class="table-container" markdown="1">

|Value|Command|
|---|---|
| 0x5A01 | Save all settings |
| 0x5A02 | Apply registers 0 to 2, after the reply is sent |
| 0x5A04 | Load factory settings, except registers 48 to 63. Registers 0 to 2 change after command 0x5A02 |
| 0x5A10 | Store a new thermal image |
| 0x5A11 | Load the default constants of the all-sky projection (registers 48 to 63) |

</div>

## Safe Use

A roof controller that uses Modbus must treat the state as unsafe when:

 * the `SAFE` bit is 0,
 * the sensor does not reply several times in a row,
 * `HEARTBEAT` does not change for several seconds.

## Modbus Examples

All values are hexadecimal and the last two bytes are the CRC.

### Read the status

Read input registers 0 to 10 from address 1:

```
Request:  01 04 00 00 00 0B B1 CD
Reply:    01 04 16 00 01 00 00 01 66 FC 57 09 1A 0C C3 08 F9 03 6F 04 17 04 3C 00 00 A2 76
```

In this reply `STATUS` is 0x0001: CLOUD. The sky has 23.30 °C and the ambient air 32.67 °C, so the difference is −9.37 °C, above the threshold of −15 °C. The reply comes from a sensor on an indoor bench.

The same with the `mbpoll` program on Linux:

```bash
mbpoll -m rtu -a 1 -b 19200 -P even -t 3 -0 -r 0 -c 11 -1 /dev/ttyUSB0
```

### Change the cloud threshold

Set `ALERT_CLOUD_TEMP` to −12 °C (-1200) and save:

```
01 06 00 0A FB 50 EA C4
01 06 00 40 5A 01 73 7E
```

### Change the address from 1 to 5

Connect only one sensor with address 1 to the bus. The last command already uses the new address:

```
01 06 00 00 00 05 49 C9     write the new address
01 06 00 40 5A 02 33 7F     apply
05 06 00 40 5A 01 72 FA     save, sent to address 5
```

If the settings are not saved, a restart returns the old address.

### Python script

The script [amsky_modbus.py](https://github.com/roman-dvorak/AMSKY02/blob/main/sw/tools/amsky_modbus.py) reads the values, saves the thermal image to a CSV file and changes the settings. It needs Python 3 and `pyserial`:

```bash
python3 amsky_modbus.py -p /dev/ttyUSB0 status
python3 amsky_modbus.py -p /dev/ttyUSB0 image sky.csv
python3 amsky_modbus.py -p /dev/ttyUSB0 set ALERT_CLOUD_TEMP -1800
python3 amsky_modbus.py -p /dev/ttyUSB0 save
```

To use the USB port of the sensor instead of RS-485, add `--usb` and its port, for example `-p /dev/ttyACM0 --usb`.
