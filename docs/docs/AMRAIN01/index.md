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

The surface has four zones, each with its own measurement channel:

| Zone | Position | Electrode pattern | Responds to |
|---|---|---|---|
| 1 | Upper left | Fine | Very small drops |
| 2 | Lower left | Coarse | Mainly larger drops |
| 3 | Lower right | Fine | Very small drops |
| 4 | Upper right | Coarse | Mainly larger drops |

Dirt on one zone affects mainly that zone. The other zones keep their sensitivity.

Each zone has its own clean range, which is the capacitance of the clean, dry surface. If a zone stays out of this range without rain, the sensor marks it as dirty, recommends cleaning and continues with the other zones. See [How the clean range works](/docs/AMRAIN01/modbus/#how-the-clean-range-works).

<div style="display: flex; flex-wrap: wrap; gap: 1rem; justify-content: center; margin-bottom: 1.5rem;">
  <img src="/images/products/AMRAIN01/AMRAIN01_zones_layout.svg" alt="AMRAIN01 zone layout: fine zones 1 and 3, coarse zones 2 and 4, water drains to the lower edge" style="width: 360px; max-width: 100%; height: auto;">
  <img src="/images/products/AMRAIN01/AMRAIN01_zones_dirt.svg" alt="Dirt covers zone 2, while zones 1, 3 and 4 still react to rain drops" style="width: 360px; max-width: 100%; height: auto;">
</div>

### Heated surface

A heater inside the sensor board holds the surface at a set temperature. This minimises temperature drift of the measurement. It also keeps dew and frost off, melts snow, and dries the surface after rain. The heater cannot cool the surface below the ambient temperature.

If the board gets too hot, the temperature sensor on the board can switch the heater off in hardware, without the firmware.

## Placement

 * Choose a place with an open view of the sky. Roof edges, trees and masts can keep rain away from the sensor or drip on it after rain.
 * Keep the tube vertical. The sensing surface is already tilted by 30°, so water drains towards the lower edge.
 * Keep the sensor away from sources of warm air and from water spray.
 * Choose a place where you can reach the sensor for cleaning.

## Connections

The connectors are at the bottom of the tube: one USB-C connector and one five-pin terminal block.

{% include amrain01-connections.html rs485='Modbus RTU' %}

### Terminal block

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
 * **Unsafe:** rain, starting up, a fault or no power. OUT is open and the pull-up sets the level.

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

## Status LEDs

Two LEDs are at the bottom of the sensor.

| LED | Shows |
|---|---|
| Red, ALERT | State of the output, directly in hardware. On: OUT is open. Off: OUT is closed or there is no power |
| Orange, status | State of the sensor, controlled by the firmware |

With the default output logic, the red LED is on when the state is unsafe and off when it is safe. If the output is set to "closed when unsafe", the red LED has the opposite meaning.

| Orange LED | Meaning |
|---|---|
| Steady on | Starting up |
| One short flash every 5 s | Running, no rain |
| Two short flashes every 5 s | Rain |
| Fast blinking | Fault |

The orange LED can be switched off for dark sites with the `LED_MODE` parameter. With the default output logic, the red LED is also off in safe weather.

## Maintenance

 * Check the surface regularly and remove leaves, insects and bird droppings.
 * Clean the surface with water and a soft cloth. Do not use sharp tools or abrasive cleaners, because they can damage the protective layer.
 * The surface is heated and can be warm.
 * Expect a rain signal while you clean the surface with water. Stop automatic roof control first.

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
