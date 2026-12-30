---
title: AMRAIN01
subtitle: Heated Capacitive Rain Sensor
description: 'Heated capacitive rain sensor for observatory roof and dome safety. Four sensing zones, USB-C, RS485 (Modbus RTU), open-drain output. Planned for Q1 2027.'
product_code: AMRAIN01
price: 225 EUR
merchant:
  exclude: true   # in development, not on sale yet; remove when sales start
keywords: 'AMRAIN01, AMRAIN, rain sensor, capacitive rain sensor, heated rain sensor, observatory rain detector, dome safety sensor, roll-off roof automation, drizzle detection, RS485 rain sensor, Modbus RTU rain sensor, USB-C sensor, observatory automation'
layout: product
seo:
  type: WebPage
hero_image: '/images/products/AMRAIN01/AMRAIN01_hero.webp'
image: '/images/products/AMRAIN01/AMRAIN01_main.webp'
features:
    - label: Detects water drops of different sizes, from fine drizzle to large drops
      icon: fa-cloud-rain
    - label: Four separate sensing zones, dirt on one does not blind the others
      icon: fa-th-large
    - label: Capacitive sensing, no exposed electrodes
      icon: fa-tint
    - label: Actively heated surface held at a set temperature, against drift, dew, frost and snow
      icon: fa-fire
    - label: Surface tilted by 30° for water run-off
      icon: fa-tint-slash
    - label: USB-C, RS485 (Modbus RTU planned) and open-drain output
      icon: fa-plug
    - label: In development, availability planned for Q1 2027
      icon: fa-flask
buttons:
  - url: /docs/AMRAIN01/
    text: Docs
    icon_class: fas fa-book
  - url: mailto:info@astrometers.eu?subject=AMRAIN01%20offer
    text: Get offer
    icon_class: fas fa-envelope
---

{% include amrain01-hero.html %}

AMRAIN01 is a heated capacitive rain sensor for observatories. It is designed to detect the first drops of rain, so that the roof or dome can close before the telescope gets wet.

It is the first model in the **AMRAIN** series and complements the [AMSKY02](/products/AMSKY02/) cloud sensor. AMSKY02 watches the clouds, and AMRAIN01 detects the first drops.

<div class="notification is-info is-light">
  <strong>Note:</strong> AMRAIN01 is in development. Availability is planned for Q1 2027. Parameters may change before release.
</div>

## Key Features

**Detects Drops of Different Sizes**
The sensing surface has four zones of equal area with two electrode patterns. The fine pattern responds to very small drops, such as drizzle. The coarse pattern responds mainly to larger drops.

**Capacitive Sensing**
A water drop on the surface changes the capacitance of the electrodes underneath. A protective layer covers the electrodes and keeps water away from the metal.

**Actively Heated, Temperature-Controlled Surface**
A heating element inside the sensor board warms the sensing surface. A digital temperature sensor on the same board measures its temperature, and the heater is controlled to hold a set temperature. This minimises temperature drift, so changes in ambient temperature have little effect on the capacitance reading. The heater is also designed to keep dew and frost off, melt snow, and dry the surface after rain. If the board gets too hot, the temperature sensor can switch the heater off in hardware, even if the firmware stops responding.

**Tilted Sensing Surface**
The surface is tilted by 30° and the electrodes run along the slope, so water drains towards the lower edge.

<figure style="text-align: center;">
  <img src="/images/products/AMRAIN01/AMRAIN01_sensing_surface.webp" alt="AMRAIN01 rain sensor surface with four capacitive sensing zones" title="AMRAIN01 sensing surface" loading="lazy">
  <figcaption>Sensing surface with two fine and two coarse zones. Render of the prototype design.</figcaption>
</figure>

## Why Four Zones

Each pattern is used twice, once in the upper half and once in the lower half of the surface. Every zone has its own measurement channel.

 * **Drops of different sizes.** Comparing the fine and coarse zones is intended to show whether the drops are small or large.
 * **Dirt on one zone does not blind the sensor.** Dirt, a bird dropping or a leaf affects mainly the zone that it covers. The others keep their sensitivity.
 * **Slow changes look different from rain.** Dew and any remaining temperature drift develop slowly and in a similar way on all zones. A drop causes a sudden change.
 * **Fewer false alarms.** Rain wets several zones, while an insect or a leaf usually covers only one. The zones can be checked against each other before the roof closes.
 * **Both patterns at the top and at the bottom.** Water that collects at the lower edge does not affect only one pattern. The upper and lower zones can also be compared while the surface dries.
 * **Service hint.** A zone that stays different from the others for a long time can indicate dirt or a fault.

Evaluation across the zones is planned for the release firmware and is still in development.

<figure style="text-align: center; margin-left: 0; margin-right: 0;">
  <div style="display: flex; flex-wrap: wrap; gap: 1rem; justify-content: center;">
    <img src="/images/products/AMRAIN01/AMRAIN01_zones_layout.svg" alt="AMRAIN01 zone layout: fine zones 1 (upper left) and 3 (lower right), coarse zones 2 (lower left) and 4 (upper right), water drains to the lower edge" style="width: 420px; max-width: 100%; height: auto;" loading="lazy">
    <img src="/images/products/AMRAIN01/AMRAIN01_zones_dirt.svg" alt="Dirt covers AMRAIN01 zone 2, while zones 1, 3 and 4 still react to rain drops" style="width: 420px; max-width: 100%; height: auto;" loading="lazy">
  </div>
  <figcaption>Zone layout and an example with one dirty zone. Schematic, electrode pitch not to scale.</figcaption>
</figure>

## Connections

The sensor has a USB-C connector and a five-pin terminal block for power, RS485 and the open-drain output. USB-C and RS485 connect it to a computer or controller. The planned protocol on RS485 is Modbus RTU. The open-drain output can be wired directly to a roof or dome controller.

The sensor will be configured over USB-C, in a web app or in a text interface over the serial port. The settings include Modbus parameters, such as the device address.

Wiring details are in the [AMRAIN01 documentation](/docs/AMRAIN01/).

{% include amrain01-connections.html %}

## Typical Applications

 * **Roll-off roofs and domes** – rain signal for automatic closing
 * **Remote and autonomous observatories** – protection of equipment during unattended operation
 * **All-sky camera and weather stations** – detection of when precipitation starts and stops

## Preliminary Specifications

 * **Principle:** capacitive, 4 channels
 * **Electrode patterns:** 2 fine zones, 2 coarse zones
 * **Sensing area:** approx. 20 cm², tilted by 30°
 * **Heater power:** approx. 9 W peak, approx. 3 W average
 * **Supply:** 7–14 V DC
 * **Interfaces:** USB-C, RS485 (Modbus RTU planned), open-drain output
 * **Open-drain output:** 5 to 24 V DC, max. 100 mA, configurable logic
 * **Configuration:** over USB-C, web app or serial interface (planned)
 * **Housing:** aluminium tube, 50 mm diameter, with a nylon (PA12) head

## Frequently Asked Questions

### How does AMRAIN01 work together with a cloud sensor?

The two sensors complement each other. [AMSKY02](/products/AMSKY02/) watches a large part of the sky and shows clouds approaching, so the observatory can react before the rain arrives. AMRAIN01 responds at the moment the first drops land on its surface. Together they give an early warning and a direct confirmation of rain.

### How does a capacitive rain sensor differ from a resistive one?

A resistive sensor detects water that connects two exposed metal electrodes. The lifetime of these electrodes is often a problem. Water and the minerals dissolved in it gradually corrode them, and the sensor degrades over time.

A capacitive sensor detects the change in capacitance caused by water on a covered surface. Its electrodes do not touch the water, so they are protected from this type of wear.

### Why is the rain sensor heated?

Dew, frost and snow can also cover the sensing surface. Heating is intended to keep the surface clear and to dry it after rain, so that the sensor is ready to detect new drops. The heater also holds the surface at a set temperature, which minimises temperature drift of the measurement.

### Can AMRAIN01 tell dew from rain?

It is designed to help with this in two ways. The heater is intended to keep dew off the surface, and the fine and coarse zones respond differently to small and large drops. AMRAIN01 is still in development, so this function may change before release.

### What happens if part of the sensor gets dirty?

Dirt on one zone affects mainly that zone, because the four zones are measured separately. The other three can still detect drops. Clean the surface when it is dirty.

### How does AMRAIN01 connect to a roof or dome controller?

AMRAIN01 has an open-drain output for direct wiring to a controller. USB-C and RS485 are available for a computer or another control system. Modbus RTU is planned as the RS485 protocol. The sensor is supplied with 7–14 V DC.

### How can I order AMRAIN01?

Send your order by e-mail to [info@astrometers.eu](mailto:info@astrometers.eu?subject=AMRAIN01%20order). Please include the quantity and the delivery address.

## Availability

AMRAIN01 is planned to be available in Q1 2027. The preferred way to order is by e-mail. If you have specific requirements for your observatory, write to the same address: [info@astrometers.eu](mailto:info@astrometers.eu?subject=AMRAIN01%20order).

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Product",
      "@id": "{{ site.url }}{{ page.url }}#product",
      "name": "AstroMeters {{ page.product_code }}",
      "alternateName": {{ page.subtitle | jsonify }},
      "description": {{ page.description | jsonify }},
      "url": "{{ site.url }}{{ page.url }}",
      "image": [
        "{{ site.url }}{{ page.image }}",
        "{{ site.url }}/images/products/AMRAIN01/AMRAIN01_sensing_surface.webp"
      ],
      "sku": {{ page.product_code | jsonify }},
      "mpn": {{ page.product_code | jsonify }},
      "category": "Rain sensor",
      "brand": { "@type": "Brand", "name": "AstroMeters" },
      "manufacturer": { "@type": "Organization", "name": "AstroMeters", "url": "{{ site.url }}" },
      "additionalProperty": [
        { "@type": "PropertyValue", "name": "Principle", "value": "Capacitive, 4 channels" },
        { "@type": "PropertyValue", "name": "Electrode patterns", "value": "2 fine zones, 2 coarse zones" },
        { "@type": "PropertyValue", "name": "Sensing area", "value": "Approx. 20 cm², tilted by 30°" },
        { "@type": "PropertyValue", "name": "Peak heater power", "value": "Approx. 9 W" },
        { "@type": "PropertyValue", "name": "Average heater power", "value": "Approx. 3 W" },
        { "@type": "PropertyValue", "name": "Supply", "value": "7–14 V DC" },
        { "@type": "PropertyValue", "name": "Interfaces", "value": "USB-C, RS485 (Modbus RTU planned), open-drain output" },
        { "@type": "PropertyValue", "name": "Configuration", "value": "Over USB-C, web app or serial interface (planned)" },
        { "@type": "PropertyValue", "name": "Housing", "value": "Aluminium tube, 50 mm diameter, with a nylon (PA12) head" },
        { "@type": "PropertyValue", "name": "Status", "value": "In development" },
        { "@type": "PropertyValue", "name": "Planned availability", "value": "Q1 2027" }
      ],
      "offers": {
        "@type": "Offer",
        "price": "225",
        "priceCurrency": "EUR",
        "url": "{{ site.url }}{{ page.url }}"
      }
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Home", "item": "{{ site.url }}/" },
        { "@type": "ListItem", "position": 2, "name": "Products", "item": "{{ site.url }}/products/" },
        { "@type": "ListItem", "position": 3, "name": {{ page.title | jsonify }}, "item": "{{ site.url }}{{ page.url }}" }
      ]
    }
  ]
}
</script>
