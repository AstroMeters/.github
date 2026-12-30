---
layout: page
title: AMRAIN01 Rain Sensor Documentation
subtitle: 'Wiring, configuration and maintenance'
description: 'AMRAIN01 rain sensor documentation: how it works, placement, wiring of 7–14 V DC, USB-C, RS485 and open-drain output, and maintenance. Preliminary.'
keywords: 'AMRAIN01, AMRAIN, rain sensor documentation, capacitive rain sensor, heated rain sensor, observatory rain sensor wiring, RS485 rain sensor, Modbus RTU, open-drain output, roof controller'
menubar: docs_menu
show_sidebar: false
toc: false
nav_order: 4
hero_image: '/images/products/AMRAIN01/AMRAIN01_hero.webp'
---

{% include amrain01-hero.html %}

# AMRAIN01 – Heated Capacitive Rain Sensor

AMRAIN01 detects water drops on its surface. It gives an observatory controller a rain signal, so that the roof or dome can close. It complements the [AMSKY02](/docs/AMSKY/) cloud sensor, which shows clouds approaching before the rain arrives. The price and ordering are on the [AMRAIN01 product page](/products/AMRAIN01/).

<div class="notification is-info is-light">
  <strong>Preliminary documentation.</strong> AMRAIN01 is in development and availability is planned for Q1 2027. This page describes the release version. Parameters, wiring and functions may change before release.
</div>

<p align="center"><img width="500" alt="Render of the AMRAIN01 rain sensor" src="/images/products/AMRAIN01/AMRAIN01_main.webp" /></p>

## How It Works

### Capacitive sensing

The electrodes are covered by a protective layer. A water drop on the surface changes the capacitance of the electrodes underneath, and the sensor measures this change. The electrodes do not touch the water.

### Four zones

The sensing surface has four zones, each with its own measurement channel. The positions are seen from above:

| Zone | Position | Electrode pattern | Responds to |
|---|---|---|---|
| 1 | Upper left | Fine | Smaller and larger drops |
| 2 | Lower left | Coarse | Mainly larger drops |
| 3 | Lower right | Fine | Smaller and larger drops |
| 4 | Upper right | Coarse | Mainly larger drops |

Dirt on one zone affects mainly that zone. The other zones keep their sensitivity.

<div style="display: flex; flex-wrap: wrap; gap: 1rem; justify-content: center; margin-bottom: 1.5rem;">
  <img src="/images/products/AMRAIN01/AMRAIN01_zones_layout.svg" alt="AMRAIN01 zone layout: fine zones 1 and 3, coarse zones 2 and 4, water drains to the lower edge" style="width: 360px; max-width: 100%; height: auto;">
  <img src="/images/products/AMRAIN01/AMRAIN01_zones_dirt.svg" alt="Dirt covers zone 2, while zones 1, 3 and 4 still react to rain drops" style="width: 360px; max-width: 100%; height: auto;">
</div>

### Rain detection

A drop makes a sudden step in the capacitance of a zone, and the step stays. The sensor counts it as a drop when it is larger than the threshold of the zone, `THRESHOLD_FINE` or `THRESHOLD_COARSE` (100 fF). When the measurement is noisy, the sensor raises the threshold by itself. Steps in several zones within 300 ms count as one drop. Slow changes, such as temperature drift, are not counted as drops.

A sign of rain is any of these:

 * **Drops:** 2 drops (`RAIN_DROPS`) within 60 s (`RAIN_WINDOW`), on all zones together.
 * **Wet surface:** a zone stays above its light rain limit for 60 s (`RAIN_WINDOW`), even without separate drops.
 * **Heavy rain:** a zone stays above its heavy rain limit for 2 s.

The sensor reports rain only when at least two zones (`RAIN_ZONES`) show it, each by a drop in the last 60 s or by staying above a limit. One drop alone does not cause a rain signal at once, even if it is large and touches two zones. If its water stays on both zones above a limit, the sensor reports rain as a wet surface.

When only one zone shows rain, the output does not change, even if more drops fall on that zone. The sensor sets a warning instead (`WARNINGS` bit 5), because the cause can be dirt, an insect or a faulty zone. The warning ends when the zone is dry again. If the zone stays above its clean range for 30 minutes (`CLEAN_TIME`) without drops, it is marked as dirty and left out.

When only two zones are usable, for example because the others are dirty, rain on one zone is enough.

Rain ends when 5 minutes (`RAIN_HOLD`) pass with water or drops on fewer than two zones. The state changes back to safe after 15 more minutes (`OUTPUT_DELAY`). A wet surface therefore keeps the rain signal on, also after the rain has stopped.

The sensor does not know where the water comes from. Dew, melting snow or water from cleaning also cause a rain signal when they wet at least two zones for long enough.

The state is never safe:

 * in the first 10 s after power-on or after a fault of the capacitance measurement,
 * during rain and the delay after it,
 * during a fault,
 * when fewer than two zones (`MIN_CLEAN_ZONES`) have a clean range set.

After power-on with a dry surface, the state is safe as soon as the first 10 s are over. If at least two zones are above their clean range at that moment, the sensor reports rain and the full delay applies.

To wait longer after power-on, set the `startwait` parameter in the serial interface, from 0 to 7200 s. The state is then not safe until this time is over. The factory setting is 0, so only the 10 s apply. For example, `set startwait 600` and `save` give a wait of 10 minutes.

The values above are the factory settings. All of them except the 10 s, 2 s and 300 ms times can be changed, see the [Modbus register map](/docs/AMRAIN01/modbus/#holding-registers).

#### Faster reaction

With the factory settings, the sensor waits until the rain reaches a second zone. For the fastest reaction, set `RAIN_ZONES` to 1. Two drops on the same zone are then enough. With `RAIN_DROPS` also set to 1, every detected drop causes a rain signal. The sensor then also reacts to an insect, dirt or a single splash of water, so expect more false alarms. A single wet zone then also keeps the rain signal on.

If you set `MIN_CLEAN_ZONES` to 1, set `RAIN_ZONES` to 1 as well. Otherwise the sensor reports a fault when only one zone is usable.

In the serial interface, use `set RAIN_ZONES 1` and `save`. Over Modbus, write 1 to holding register 14 and save with command 0x5A01.

#### Resetting the rain state

After cleaning or a test with water, you can end the rain signal without waiting. Dry the sensing surface, then use the `reset` command in the serial interface, or write command 0x5A08 to register 64 over Modbus.

The reset clears the rain state, the delay after rain, the recent drops and the dirty zones. The sensor then checks the surface as after power-on. It is not ready for 10 s, and then it is safe on a dry surface. If at least two zones (`RAIN_ZONES`) are above their clean range, it reports rain again. The total number of drops, the settings and the heater do not change. A `startwait` time that is still running is not shortened.

<div class="notification is-warning is-light">
  <strong>Warning:</strong> The reset skips the 15-minute delay before the state is safe, so the roof can open soon after it. Use it only when you are certain that it is not raining.
</div>

### Limits of the zones

The four zones do not have the same capacitance, so each zone has its own limits:

| Limit | Registers | Meaning |
|---|---|---|
| Clean range | `ZONEn_CLEAN_MIN`, `ZONEn_CLEAN_MAX` | Capacitance of the clean, dry surface |
| Light rain | `ZONEn_LIGHT_RAIN` | Above this limit the surface is wet from light rain. If it is not set, the upper end of the clean range is used |
| Heavy rain | `ZONEn_HEAVY_RAIN` | Above this limit it is heavy rain. If it is not set, heavy rain is not reported |

The sensor recommends cleaning of a dirty zone and continues with the others. See [How the clean range works](/docs/AMRAIN01/modbus/#how-the-clean-range-works).

The steps to set the limits are in [Setting the zone limits](#setting-the-zone-limits).

### Heated surface

A heater inside the sensor board holds the sensing surface at a set temperature. This minimises temperature drift of the measurement. A surface that is warmer than the air also helps against dew and frost, and dries faster. The heater cannot cool the surface below the ambient temperature.

With the factory settings the heater is off after power-on. Switch it on with the `HEATER_MODE` parameter and set the temperature with `HEATER_SETPOINT` (20 °C). When these settings are saved, the heater starts by itself after each power-on.

Above 60 °C the firmware switches the heater off and reports a fault.

As a second protection, the temperature sensor on the board switches the heater off at 70 °C, independently of the processor. It allows heating again when the surface is 5 °C below this limit. The limit is the `hwmax` parameter in the serial interface, from 30 to 90 °C. The firmware writes it to the temperature sensor at each start, so this protection works after the firmware has started. It cannot stop the heater if the switch of the heater itself fails and stays on.

## Placement

 * Choose a place with an open view of the sky. Roof edges, trees and masts can keep rain away from the sensor or drip on it after rain.
 * Keep the tube vertical. The sensing surface is already tilted by 30°, so water drains towards the lower edge.
 * Keep the sensor away from sources of warm air and from water spray.
 * Choose a place where you can reach the sensor for cleaning.

## Connections

The connectors are at the bottom of the tube: one USB-C connector and one five-pin terminal block.

{% include amrain01-connections.html rs485='Modbus RTU' %}

### Connector pinout

<figure style="text-align: center; margin-left: 0; margin-right: 0;">
  <a href="/images/docs/AMRAIN01/AMRAIN01_pinout.webp"><img src="/images/docs/AMRAIN01/AMRAIN01_pinout.webp" alt="AMRAIN01 seen from the bottom: USB-C on the left, TEMP window in the middle, and terminals from left to right OUT, GND, PWR, B and A" width="2000" height="1130" style="width: 100%; height: auto;" loading="lazy"></a>
  <figcaption>AMRAIN01, bottom view. The revision and serial number in the picture are examples. Select the picture to open it in full size.</figcaption>
</figure>

Terminals from left to right in the bottom view:

| Terminal | Function |
|---|---|
| OUT | Open-drain output, switches to GND |
| GND | Ground, common for power, RS485 and the output |
| PWR | Power supply, 7–14 V DC |
| B | RS485 line B |
| A | RS485 line A |

<div class="notification is-warning is-light">
  <strong>Warning:</strong> Switch the power off before you change the wiring. Check the polarity of the supply before you switch it on.
</div>

### Power supply

The sensor is supplied with 7–14 V DC. At 12 V the heater takes approx. 9 W at peak, which is approx. 0.75 A, and approx. 3 W on average. The peak power depends on the supply voltage: approx. 3 W at 7 V and approx. 12 W at 14 V. A power supply for at least 1 A is recommended, to leave a margin above the peak current.

### USB-C

USB-C connects the sensor to a computer. It is used for [configuration](#configuration). The heater is supplied only from PWR, so USB alone is not enough for normal operation.

### RS485

RS485 connects the sensor to a controller or computer over a longer cable. It uses the Modbus RTU protocol.

 * Use a twisted pair for lines A and B, and connect GND as well.
 * Connect A to A and B to B. Some manufacturers mark the lines the other way round. If there is no communication, swap the two wires.
 * Connect the devices one after another in a line, not in a star. Keep the branch to each device short.
 * Use a 120 Ω termination only at the two ends of the bus.

<figure style="text-align: center; margin-left: 0; margin-right: 0;">
  <img src="/images/docs/AMRAIN01/AMRAIN01_wiring_rs485.svg" alt="RS485 bus with a controller, AMRAIN01 and another sensor connected to lines A, B and GND, with 120 ohm termination at both ends" style="width: 560px; max-width: 100%; height: auto;" loading="lazy">
  <figcaption>AMRAIN01 on an RS485 bus.</figcaption>
</figure>

The factory settings are address 1, 19200 Bd and 8E1. All registers are in the [Modbus register map](/docs/AMRAIN01/modbus/). The device address and other Modbus parameters can be set in the [Configuration](#configuration).

### Open-drain output

The output is a switch to GND. It does not supply any voltage of its own. The input of the roof or dome controller therefore needs a pull-up resistor. If the input already has a pull-up inside, no external resistor is needed. GND is common to the power supply and the output.

<figure style="text-align: center; margin-left: 0; margin-right: 0;">
  <img src="/images/docs/AMRAIN01/AMRAIN01_wiring_output.svg" alt="Wiring of AMRAIN01: OUT to the controller input with a pull-up resistor to 5 to 24 V, common GND, and PWR to a 7–14 V DC supply for at least 1 A" style="width: 560px; max-width: 100%; height: auto;" loading="lazy">
  <figcaption>Wiring of the power supply and the open-drain output.</figcaption>
</figure>

The output shows one of two states:

 * **Safe:** no rain, the sensor is ready and there is no fault. OUT is closed (connected to GND).
 * **Unsafe:** rain, the delay after rain, starting up, a fault, no clean range set or no power. OUT is open and the pull-up sets the level.

This is the default setting. A broken wire looks the same as unsafe. The logic can be changed with the `OUTPUT_MODE` parameter, see [Output logic](/docs/AMRAIN01/modbus/#output-logic). The other modes are not fail-safe.

| Limit of OUT | Value |
|---|---|
| Voltage | 5 to 24 V DC, max. 27 V |
| Current | Max. 100 mA |
| Load | Resistive, or a coil with a flyback diode |

The output has no protection against short circuit. Connect the flyback diode directly across the relay coil. Do not connect mains voltage.

## Configuration

The sensor is configured over USB-C in one of two ways:

 * **Web app:** settings in a web browser.
 * **Serial interface:** a text user interface in a serial terminal, without any special software.

Most settings can also be changed over RS485. The [Modbus register map](/docs/AMRAIN01/modbus/) lists all settings and measured values, such as the surface temperature, the heater power, the heater controller (PID) parameters, and the temperature and humidity in the housing.

The settings include the Modbus parameters, for example the Modbus address. Each device on one RS485 bus must have its own address, so set the address before you connect the sensor to a shared bus.

### Setting the zone limits

Without a clean range the sensor never reports safe. Set the limits after installation, after service, and after loading the factory settings:

 1. Clean and dry the sensing surface. The sensor cannot check that it is clean and dry.
 2. If you use the heater, switch it on and wait until the temperature is steady.
 3. Wait at least one minute without touching the surface.
 4. Set the clean range with the `clean` command in the serial interface, or with command 0x5A07 over Modbus. The range of each zone is then its present capacitance ± `CLEAN_MARGIN` (1 pF). The command fails if a drop was detected in the last 60 s or the capacitance was not steady for 20 s.
 5. Set `ZONEn_LIGHT_RAIN` and `ZONEn_HEAVY_RAIN` if you need them. The unit is 0.01 pF, and 65535 means not set. The `clean` command does not change them.
 6. Save the settings with the `save` command, or with command 0x5A01 over Modbus. Settings that are not saved are lost after a restart.

## Status LEDs

Two LEDs are at the bottom of the sensor.

| LED | Shows |
|---|---|
| Red, ALERT | State of the output, directly in hardware. On: OUT is open. Off: OUT is closed or there is no power |
| Orange, status | State of the sensor, controlled by the firmware |

With the default output logic, the red LED is on when the state is unsafe and off when it is safe. If the output is set to "closed when unsafe", the red LED has the opposite meaning.

| Orange LED | Meaning |
|---|---|
| Steady on | Not ready: starting up, or no clean range set |
| One short flash every 5 s | Running, no rain. Also during the delay after rain |
| Two short flashes every 5 s | Rain |
| Fast blinking | Fault |

The orange LED can be switched off for dark sites with the `LED_MODE` parameter. With the default output logic, the red LED is also off in safe weather.

## Maintenance

 * Check the surface regularly and remove leaves, insects and bird droppings.
 * Clean the surface with water and a soft cloth. Do not use sharp tools or abrasive cleaners, because they can damage the protective layer.
 * The surface is heated and can be warm.
 * Expect a rain signal while you clean the surface with water. The state is safe again approx. 20 minutes after the surface is dry. If you wet only one zone, the sensor shows only the warning. Stop automatic roof control first.

## Safety

AMRAIN01 helps to protect the observatory, but it should not be the only protection. Use it together with other sensors, such as a cloud sensor, and test the closing of the roof regularly. Set up the roof controller so that it treats a missing or lost signal as unsafe.

## Preliminary Specifications

| Parameter | Value |
|---|---|
| Principle | Capacitive, 4 channels |
| Zones | 2 fine, 2 coarse |
| Sensing area | Approx. 20 cm², tilted by 30° |
| Heater power | Approx. 9 W peak, approx. 3 W average |
| Supply | 7–14 V DC |
| Interfaces | USB-C, RS485 (Modbus RTU), open-drain output |
| Measured values | Rain, surface temperature, heater power, temperature and humidity in the housing (SHT41) |
| Open-drain output | 5 to 24 V DC, max. 100 mA, configurable logic |
| Configuration | Over USB-C: web app or serial interface |
| Housing | Aluminium tube, 50 mm diameter, with a nylon (PA12) head |

## More Information

 * [AMRAIN01 Modbus register map](/docs/AMRAIN01/modbus/)
 * [AMRAIN01 product page](/products/AMRAIN01/)
 * Questions and custom requirements: [info@astrometers.eu](mailto:info@astrometers.eu?subject=AMRAIN01%20documentation)
