---
layout: page
title: AMRAIN01 Modbus Register Map
subtitle: 'AMRAIN01: Modbus RTU registers and output logic'
description: 'Modbus RTU register map of the AMRAIN01 rain sensor: status, drops, temperatures, output logic, heater and communication settings, with examples.'
keywords: 'AMRAIN01 Modbus, Modbus RTU rain sensor, RS485 rain sensor registers, rain sensor register map, observatory automation, open-drain output logic'
menubar: docs_menu
show_sidebar: false
toc: false
nav_order: 4
hero_image: '/images/products/AMRAIN01/AMRAIN01_hero.webp'
---

{% include amrain01-hero.html %}

<style>@media (max-width: 768px) { .table-container table { min-width: 620px; } }</style>

# AMRAIN01 Modbus Register Map

This page describes the Modbus RTU registers of the [AMRAIN01](/docs/AMRAIN01/) rain sensor. The settings have the same names in the web app and in the serial interface.

<div class="notification is-info is-light">
  <strong>Note:</strong> Register map version 0.2, draft. It can change before the first firmware release.
</div>

## Communication

 * **Protocol:** Modbus RTU on RS485. The sensor is a server (slave).
 * **Factory settings:** address 1, 19200 Bd, 8 data bits, even parity, 1 stop bit (8E1).
 * **Function codes:** 0x03 read holding registers, 0x04 read input registers, 0x06 write one register, 0x10 write more registers.
 * **Addresses** on this page start at 0, as they are sent on the bus. Some programs add 1.
 * **32-bit and 64-bit values** have the highest word first.
 * **Not available:** a signed value of -32768 (0x8000), or `ENV_HUMIDITY` of 65535.
 * **Reserved registers** between the listed ones read as 0 and cannot be written.
 * **One read is one snapshot:** all registers in one reply come from the same moment.
 * **Broadcast** (address 0) is ignored, so that several sensors cannot get the same address by mistake.

| Exception | Meaning |
|---|---|
| 01 | Function code is not supported |
| 02 | Register does not exist or cannot be written |
| 03 | Value is out of range. Nothing is changed |
| 04 | The command failed |
| 06 | The sensor is busy with another command |

## Input Registers

Read with function code 0x04. For normal operation, read registers 0 to 9 about once per second.

<div class="table-container" markdown="1">

|Address|Name|Type|Unit|Description|
|---|---|---|---|---|
| 0 | `STATUS` | bits |  | Status bits, see below |
| 1 | `FAULTS` | bits |  | Fault bits, see below |
| 2 | `HEARTBEAT` | uint16 |  | Goes up by 1 after every second of completed measurement, then wraps to 0 |
| 3 | `ZONES` | bits |  | Bits 0 to 3: zone 1 to 4 is wet. Bits 4 to 7: zone 1 to 4 is in its clean range now. Bits 8 to 11: zone 1 to 4 is dirty. Bits 12 to 15: zone 1 to 4 is not used |
| 4 | `SECONDS_SINCE_DROP` | uint16 | s | Stops at 65534. 65535: no drop since start |
| 5 | `DROP_RATE` | uint16 | 1/min | Drops per minute, all zones |
| 6 | `SURFACE_TEMPERATURE` | int16 | 0.01 °C | Temperature of the sensing board |
| 7 | `HEATER_TARGET` | int16 | 0.01 °C | Temperature that the heater holds now |
| 8 | `HEATER_DUTY` | uint16 | 0.1 % | Heater power, 1000 = always on |
| 9 | `HEATER_POWER` | uint16 | 0.01 W | Present heater power, calculated from the duty and the nominal power at 12 V |
| 10–11 | `DROP_COUNT` | uint32 |  | Drops since start |
| 12–13 | `UPTIME` | uint32 | s | Time since start |
| 16 | `ENV_TEMPERATURE` | int16 | 0.01 °C | Air temperature, SHT41 sensor in the housing |
| 17 | `ENV_HUMIDITY` | uint16 | 0.01 % | Relative humidity, SHT41 sensor in the housing |
| 18 | `ENV_DEW_POINT` | int16 | 0.01 °C | Dew point, calculated from ENV_TEMPERATURE and ENV_HUMIDITY |
| 19 | `WARNINGS` | bits |  | Warning bits, see below |

</div>

The environmental sensor (SHT41) is inside the housing and is warmed by the electronics and the heater. Do not use the `ENV_` registers as a weather measurement.

### STATUS bits

<div class="table-container" markdown="1">

|Bit|Meaning|
|---|---|
| 0 | RAIN: rain is detected, including the hold time. Unsafe |
| 1 | WET: water on at least one enabled zone |
| 2 | HEATER_ON: the heater is working |
| 3 | DRYING: the surface is being dried after rain |
| 4 | OUTPUT_CLOSED: OUT is connected to GND |
| 5 | CLEANING: at least one zone is dirty, cleaning is recommended |
| 6 | NOT_READY: the sensor is starting up. Unsafe |
| 7 | FAULT: at least one bit in FAULTS is set. Unsafe |
| 8 | SAFE: ready, no fault, no rain, and the output delay is over. Does not depend on the output mode |

</div>

### FAULTS bits

A fault changes the state to unsafe.

<div class="table-container" markdown="1">

|Bit|Meaning|
|---|---|
| 0 | Capacitance measurement |
| 1 | Temperature sensor |
| 2 | Heater does not warm the surface at all |
| 3 | Over-temperature cut-off is active |
| 4 | Too few usable zones, see MIN_CLEAN_ZONES |
| 5 | Configuration is not valid, factory settings are used |

</div>

### WARNINGS bits

A warning does not change the output.

<div class="table-container" markdown="1">

|Bit|Meaning|
|---|---|
| 0 | At least one zone is dirty |
| 1 | At least one zone is below its clean range: electrode or connection fault |
| 2 | Environmental sensor (SHT41) |
| 3 | The heater is at its limit and does not reach the set temperature |
| 4 | The last restart was made by the watchdog |

</div>

### Identification

<div class="table-container" markdown="1">

|Address|Name|Type|Unit|Description|
|---|---|---|---|---|
| 256–259 | `PRODUCT_CODE` | ASCII |  | `AMRAIN01`, two characters per register, first character in the high byte |
| 260 | `MAP_VERSION` | uint16 |  | High byte: major, low byte: minor |
| 261 | `FIRMWARE_VERSION` | uint16 |  | High byte: major, low byte: minor |
| 262 | `HARDWARE_REVISION` | uint16 |  | Hardware revision |
| 263–266 | `SERIAL_NUMBER` | uint64 |  | Serial number, highest word first |

</div>

### Diagnostics

These values help with tuning and service.

<div class="table-container" markdown="1">

|Address|Name|Type|Unit|Description|
|---|---|---|---|---|
| 20 | `HEATER_P` | int16 | 0.1 % | Proportional part of the heater controller |
| 21 | `HEATER_I` | int16 | 0.1 % | Integral part |
| 22 | `HEATER_D` | int16 | 0.1 % | Derivative part |
| 23 | `MCU_TEMPERATURE` | int16 | 0.01 °C | Approximate temperature of the controller chip |
| 24 | `ZONE1_DROP_RATE` | uint16 | 1/min | Zone 1, drops per minute |
| 25 | `ZONE2_DROP_RATE` | uint16 | 1/min | Zone 2, same |
| 26 | `ZONE3_DROP_RATE` | uint16 | 1/min | Zone 3, same |
| 27 | `ZONE4_DROP_RATE` | uint16 | 1/min | Zone 4, same |
| 28 | `ZONE1_NOISE` | uint16 | fF | Zone 1, noise of the measurement (RMS). Helps to set the thresholds |
| 29 | `ZONE2_NOISE` | uint16 | fF | Zone 2, same |
| 30 | `ZONE3_NOISE` | uint16 | fF | Zone 3, same |
| 31 | `ZONE4_NOISE` | uint16 | fF | Zone 4, same |
| 32–33 | `ZONE1_DELTA` | int32 | fF | Zone 1, change against the dry baseline |
| 34–35 | `ZONE2_DELTA` | int32 | fF | Zone 2, same |
| 36–37 | `ZONE3_DELTA` | int32 | fF | Zone 3, same |
| 38–39 | `ZONE4_DELTA` | int32 | fF | Zone 4, same |
| 40–41 | `ZONE1_CAPACITANCE` | uint32 | fF | Zone 1, measured capacitance |
| 42–43 | `ZONE2_CAPACITANCE` | uint32 | fF | Zone 2, same |
| 44–45 | `ZONE3_CAPACITANCE` | uint32 | fF | Zone 3, same |
| 46–47 | `ZONE4_CAPACITANCE` | uint32 | fF | Zone 4, same |
| 48 | `ZONE1_STATE` | uint16 |  | State of zone 1, see [Clean range](#how-the-clean-range-works) |
| 49 | `ZONE2_STATE` | uint16 |  | Zone 2, same |
| 50 | `ZONE3_STATE` | uint16 |  | Zone 3, same |
| 51 | `ZONE4_STATE` | uint16 |  | Zone 4, same |

</div>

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

### Output

<div class="table-container" markdown="1">

|Address|Name|Range|Default|Unit|Description|
|---|---|---|---|---|---|
| 8 | `OUTPUT_MODE` | 0–3 | 0 |  | See [Output logic](#output-logic) |
| 9 | `OUTPUT_MANUAL` | 0–1 | 0 |  | 0: open, 1: closed. Used only in mode 3. Not saved |
| 10 | `RAIN_HOLD` | 10–3600 | 300 | s | RAIN stays set for this time after the last drop and after the surface is no longer wet |
| 11 | `OUTPUT_DELAY` | 0–7200 | 900 | s | Extra time without rain before the state changes from unsafe to safe |

</div>

### Rain detection

<div class="table-container" markdown="1">

|Address|Name|Range|Default|Unit|Description|
|---|---|---|---|---|---|
| 12 | `RAIN_DROPS` | 1–100 | 2 |  | Number of drops in the window that sets RAIN. 1 is the fastest |
| 13 | `RAIN_WINDOW` | 1–600 | 60 | s | Length of the window |
| 14 | `RAIN_ZONES` | 1–4 | 1 |  | Smallest number of zones with a drop |
| 15 | `ZONE_MASK` | 1–15 | 15 | bits | Bits 0 to 3 enable zone 1 to 4. At least RAIN_ZONES zones |
| 16 | `THRESHOLD_FINE` | 1–65535 | Factory calibrated | fF | Drop threshold of the fine zones |
| 17 | `THRESHOLD_COARSE` | 1–65535 | Factory calibrated | fF | Drop threshold of the coarse zones |

</div>

### Heater

<div class="table-container" markdown="1">

|Address|Name|Range|Default|Unit|Description|
|---|---|---|---|---|---|
| 24 | `HEATER_MODE` | 0–1 | 1 |  | 0: off, 1: hold the set temperature |
| 25 | `HEATER_SETPOINT` | 500–4000 | 2000 | 0.01 °C | Set temperature of the surface |
| 26 | `HEATER_MAX_DUTY` | 0–900 | 900 | 0.1 % | Limit of the heater power |
| 27 | `DRYING_ENABLE` | 0–1 | 1 |  | 1: dry the surface after rain |
| 28 | `DRYING_TEMPERATURE` | 3000–4500 | 4000 | 0.01 °C | Surface temperature while drying |
| 29 | `DRYING_TIME` | 60–3600 | 600 | s | Longest drying time |
| 30 | `HEATER_AIR_MARGIN` | 0–1000 | 300 | 0.01 °C | Smallest difference above ENV_TEMPERATURE, against dew. 0: fixed set temperature only |

</div>

### Status LED

<div class="table-container" markdown="1">

|Address|Name|Range|Default|Unit|Description|
|---|---|---|---|---|---|
| 32 | `LED_MODE` | 0–2 | 1 |  | 0: off, 1: status, 2: faults only. For the orange status LED only |

</div>

### Commands

Write a command to register 64 `COMMAND`, then read register 65 `COMMAND_RESULT`: 0 is done, 1 is running, 2 is failed.

<div class="table-container" markdown="1">

|Value|Command|
|---|---|
| 0x5A01 | Save all settings |
| 0x5A02 | Apply registers 0 to 2, after the reply is sent |
| 0x5A03 | Restart |
| 0x5A04 | Load factory settings. Registers 0 to 2 change after command 0x5A02 |
| 0x5A05 | Set the zero point of the ZONEn_DELTA values. The surface must be clean and dry |
| 0x5A06 | Self-test |
| 0x5A07 | Set the clean range of all zones to the present capacitance ± CLEAN_MARGIN. Fails if the surface is wet or its temperature is not stable |

</div>

## Advanced Settings

The factory sets these registers. Change them only for tuning or service.

### Heater controller (PID)

<div class="table-container" markdown="1">

|Address|Name|Range|Default|Unit|Description|
|---|---|---|---|---|---|
| 33 | `HEATER_KP` | 0–65535 | Factory calibrated | 0.01 %/°C | Proportional gain |
| 34 | `HEATER_KI` | 0–65535 | Factory calibrated | 0.001 %/(°C·s) | Integral gain |
| 35 | `HEATER_KD` | 0–65535 | Factory calibrated | 0.01 %·s/°C | Derivative gain |

</div>

### Environmental sensor

<div class="table-container" markdown="1">

|Address|Name|Range|Default|Unit|Description|
|---|---|---|---|---|---|
| 36 | `ENV_TEMPERATURE_OFFSET` | -2000–2000 | 0 | 0.01 °C | int16, added to ENV_TEMPERATURE |
| 37 | `ENV_HUMIDITY_OFFSET` | -2000–2000 | 0 | 0.01 % | int16, added to ENV_HUMIDITY |

</div>

### Clean range of the zones

<div class="table-container" markdown="1">

|Address|Name|Range|Default|Unit|Description|
|---|---|---|---|---|---|
| 40 | `ZONE1_CLEAN_MIN` | 0–65535 | Factory calibrated | 0.01 pF | Zone 1, lowest capacitance of a clean, dry surface |
| 41 | `ZONE1_CLEAN_MAX` | 0–65535 | Factory calibrated | 0.01 pF | Zone 1, highest capacitance of a clean, dry surface |
| 42 | `ZONE2_CLEAN_MIN` | 0–65535 | Factory calibrated | 0.01 pF | Zone 2, lowest capacitance of a clean, dry surface |
| 43 | `ZONE2_CLEAN_MAX` | 0–65535 | Factory calibrated | 0.01 pF | Zone 2, highest capacitance of a clean, dry surface |
| 44 | `ZONE3_CLEAN_MIN` | 0–65535 | Factory calibrated | 0.01 pF | Zone 3, lowest capacitance of a clean, dry surface |
| 45 | `ZONE3_CLEAN_MAX` | 0–65535 | Factory calibrated | 0.01 pF | Zone 3, highest capacitance of a clean, dry surface |
| 46 | `ZONE4_CLEAN_MIN` | 0–65535 | Factory calibrated | 0.01 pF | Zone 4, lowest capacitance of a clean, dry surface |
| 47 | `ZONE4_CLEAN_MAX` | 0–65535 | Factory calibrated | 0.01 pF | Zone 4, highest capacitance of a clean, dry surface |
| 48 | `CLEAN_TIME` | 60–43200 | 1800 | s | Time out of the clean range without rain after which a zone is dirty |
| 49 | `CLEAN_MARGIN` | 1–10000 | Factory calibrated | 0.01 pF | Used by command 0x5A07 |
| 50 | `MIN_CLEAN_ZONES` | 1–4 | 2 |  | Smallest number of usable zones. With fewer zones the sensor reports a fault |

</div>

The integral part of the controller is limited, and `HEATER_MAX_DUTY` limits the output. The hardware over-temperature cut-off works independently of these settings.

### How the clean range works

Every zone has its own range, because the four zones do not have the same capacitance. The sensor compares `ZONEn_CAPACITANCE` with `ZONEn_CLEAN_MIN` and `ZONEn_CLEAN_MAX` and shows the result in `ZONEn_STATE`. The capacitance registers are in fF, 1 pF = 1000 fF.

<div class="table-container" markdown="1">

|ZONEn_STATE|Meaning|
|---|---|
| 0 | Not evaluated yet |
| 1 | Clean |
| 2 | Wet |
| 3 | Dirty: above the clean range on a dry surface |
| 4 | Below the clean range: electrode or connection fault |
| 5 | Not used, see ZONE_MASK |

</div>

 * The range is checked only when there is no rain and the surface is at its set temperature. Rain is therefore not reported as dirt.
 * A zone that stays out of the range for `CLEAN_TIME` is dirty or faulty. It is not used for rain detection, and the other zones keep working. This is a warning, the output does not change.
 * With fewer usable zones than `MIN_CLEAN_ZONES` or `RAIN_ZONES`, the sensor reports a fault and the state is unsafe.
 * A zone that returns to the range is used again.
 * The zero point of `ZONEn_DELTA` follows slow changes, but never leaves the clean range. Slowly growing dirt is therefore not learned as clean.

The minimum must be lower than the maximum. Write both registers of a zone in one message with function code 0x10. After cleaning or service, command 0x5A07 sets all ranges at once.

## Output Logic

The sensor has two output states:

 * **Safe:** no rain, the sensor is ready and there is no fault.
 * **Unsafe:** rain, starting up or a fault.

`OUTPUT_MODE` sets how the open-drain output shows them. Closed means that OUT is connected to GND.

<div class="table-container" markdown="1">

|Mode|Safe|Unsafe|No power|
|---|---|---|---|
| 0: closed when safe (default) | Closed | Open | Open |
| 1: closed when unsafe | Open | Closed | Open |
| 2: always open | Open | Open | Open |
| 3: manual | `OUTPUT_MANUAL` | `OUTPUT_MANUAL` | Open |

</div>

The state changes to unsafe as soon as RAIN is set. It returns to safe after `RAIN_HOLD` and `OUTPUT_DELAY`. After a start without rain or a fault, it is safe as soon as the sensor is ready.

<div class="notification is-warning is-light">
  <strong>Warning:</strong> Only mode 0 is fail-safe. A broken wire or a loss of power looks the same as unsafe, so the roof can close. In mode 1 a broken wire or a loss of power looks the same as safe. Mode 3 ignores rain and is only for testing the wiring.
</div>

## Safe Use

A roof controller that uses Modbus must treat the state as unsafe when:

 * the `SAFE` bit is 0,
 * the sensor does not reply several times in a row,
 * `HEARTBEAT` does not change for several seconds.

## Examples

All values are hexadecimal and the last two bytes are the CRC.

### Read the status

Read input registers 0 to 9 from address 1:

```
Request:  01 04 00 00 00 0A 70 0D
Reply:    01 04 14 01 14 00 00 04 D2 00 F0 FF FF 00 00 07 D3 07 D0 01 3B 01 1C FA E8
```

In this reply `STATUS` is 0x0114: HEATER_ON, OUTPUT_CLOSED and SAFE. No drop was detected since start, the surface has 20.03 °C and the heater works at 31.5 % (2.84 W). `ZONES` is 0x00F0: all four zones are clean.

The same with the `mbpoll` program on Linux:

```bash
mbpoll -m rtu -a 1 -b 19200 -P even -t 3 -0 -r 0 -c 10 -1 /dev/ttyUSB0
```

### Close the output when unsafe

This mode is not fail-safe. Set `OUTPUT_MODE` to 1 and save:

```
01 06 00 08 00 01 C9 C8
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
