---
layout: page
title: AMASC01 All-Sky Camera Documentation
subtitle: 'Internal structure, installation, operation and maintenance'
description: 'Documentation of the AMASC01 all-sky camera: internal structure with a diagram, installation, PoE+ power, software, maintenance and hardware revisions.'
keywords: 'AMASC01 documentation, all-sky camera documentation, all-sky camera installation, all-sky camera block diagram, all-sky camera maintenance, PoE all-sky camera, Raspberry Pi all-sky camera, Caelum'
menubar: docs_menu
show_sidebar: false
toc: false
nav_order: 3
hero_image: '/images/products/AMASC01/amasc01_hero.webp'
image: '/images/products/AMASC01/amasc01_batch.webp'
---

## AMASC01 – AllSky Camera

The AMASC01 is an all-sky camera for continuous monitoring of the sky in astronomical and environmental applications. This page describes what is inside the camera, how it is powered and connected, and how to look after it. Prices and ordering are on the [AMASC01 product page](/products/AMASC01/).

- [Installation guide](/docs/AMASC01/installation/) – mounting, PoE+ connection, network and focusing
- [Software](/docs/AMASC01/software/) – overview, with [Caelum](/docs/AMASC01/caelum/) as the default software
- [Thermal control](/docs/AMASC01/thermal-control/) – dome heating, fans and sensors
- [AMRPI4HAT01 carrier board](/docs/components/AMRPI4HAT01/) – connectors, LEDs and board revision

<img width="600" alt="Three AMASC01 all-sky cameras with heated dome and product label" src="/images/products/AMASC01/amasc01_batch.webp" />

## Overview

AMASC01 integrates the **Sony IMX477** image sensor (12.3 MP, 1.55 μm pixel size) with a **180° fisheye lens**, for high sensitivity in night-sky imaging. The weather-resistant enclosure has a heated dome and active ventilation, so the camera works outdoors all year round.

## Internal Structure

The diagram shows the parts inside the camera and how they are connected, in the order from the dome to the bottom of the housing.

<figure style="text-align: center; margin-left: 0; margin-right: 0;">
  <a href="/images/docs/AMASC01/amasc01-inside.svg"><img src="/images/docs/AMASC01/amasc01-inside.svg" alt="Block diagram of AMASC01: heating ring in the dome, camera, Raspberry Pi 4, HAT board with power supply, clock and sensors, and LED panel with the Ethernet connector, status LEDs, sensor and fan" style="width: 600px; max-width: 100%; height: auto;" loading="lazy"></a>
  <figcaption>Internal structure of AMASC01E. Click the diagram to open it in full size.</figcaption>
</figure>

| Part | What it does |
|---|---|
| **Heating ring** | Heats the dome with 12 V, so that it stays clear. Its sensor measures the temperature and humidity at the dome and is connected over the I²C bus of the camera |
| **Camera** | Image sensor with a 180° fisheye lens, connected to the Raspberry Pi with the camera cable |
| **Raspberry Pi 4** | Runs the software, stores the images and provides the web interface |
| [**HAT board**](/docs/components/AMRPI4HAT01/) | Makes 12 V and 5 V from PoE, switches the heater and the fans, and keeps the time with a battery-backed clock. It carries the CPU fan, the EEPROM and a sensor for the temperature, humidity and pressure inside the camera |
| [**LED panel**](/docs/components/AMRPI4HAT01/#amhatled01-led-and-sensor-board) | At the bottom of the camera. It has the Ethernet connector, the status LEDs (power, network, storage), the second fan, which cools the camera body, and a sensor for the temperature and humidity of the intake air |

The software controls the heating and the fans, see [Thermal control](/docs/AMASC01/thermal-control/).

## Key Features

* **Sony IMX477 sensor** – 12.3 MP with high sensitivity in low light
* **180° fisheye lens** – complete sky coverage with accessible precision focusing
* **Heated dome & active ventilation** – prevents fogging and condensation
* **Integrated environmental sensors** – temperature, humidity, and pressure monitoring
* **Real-Time Clock (RTC)** – accurate timestamping without internet dependency
* **Power over Ethernet (PoE+)** – single-cable installation via 1000BASE-T Ethernet
* **Pre-configured software** – ships ready to operate with web-based interface
* Designed for **continuous outdoor use** in observatory conditions

### Power & Connectivity
- **Interface**: 1000BASE-T Ethernet (Gigabit)
- **Power**: Power over Ethernet (PoE+) IEEE 802.3at
- **Single Cable**: Combined data and power delivery

> **Separate Power Input**: If you cannot use PoE, a separate power input is possible on request. Please [contact us](/about/#custom-development-and-contact).

### Timing
- **RTC**: Real-Time Clock for accurate timestamping
- **Offline Operation**: Functions without continuous internet connection

## Software

The AMASC01 camera is shipped **fully pre-installed and pre-configured**. It works immediately after installation.

<div class="notification is-info is-light">
  <strong>Default software since October 2026.</strong> AMASC01 cameras sold from October 2026 onwards are shipped with <a href="https://caelum.astrometers.eu">Caelum</a> as the default software.
</div>

The software has its own pages:

- [AMASC01 Software](/docs/AMASC01/software/) - software overview
- [Caelum](/docs/AMASC01/caelum/) - primary capture software developed by AstroMeters ([caelum.astrometers.eu](https://caelum.astrometers.eu))
- [AllskyTeam/allsky stack](/docs/AMASC01/base-software-stack/) - default software for cameras sold before October 2026
- [Circle Buffer Capture](/docs/AMASC01/circle-buffer-capture/) - recording of events with a buffer of frames from before the trigger

### Operation

1. **Connect** the camera to a PoE+ switch or injector
2. **Open** the web interface with the IP address or hostname of the camera
3. **Adjust** the imaging parameters if needed
4. **Let it run**, the camera captures images day and night


### Optional and Future Software Solutions

AstroMeters is developing optional extensions of [Caelum](https://caelum.astrometers.eu) for specialized observations:

- **High-precision meteor and bolide detection** – specialized algorithms for transient event detection
- **Enhanced data processing pipelines** – event-specific analysis and classification
- **Scientific data export tools** – integration with research workflows and databases
- **Lightning detection** – specialized detection for atmospheric electrical activity
- **Custom outputs based on customer requests** – feel free to contact us with your requirements


## Installation

The [AMASC01 Installation Guide](/docs/AMASC01/installation/) describes the mounting, power connection, focusing and first configuration step by step. You need a PoE+ (IEEE 802.3at) switch or injector, an Ethernet cable and a stable place with a clear view of the sky.


## Applications

### Astronomical Observations
- All-sky meteor and bolide monitoring
- Aurora detection and imaging
- Light pollution assessment
- Sky quality monitoring
- Satellite tracking

### Environmental Monitoring
- Weather condition documentation
- Cloud coverage analysis
- Lightning detection
- Long-term climate observation

### Research & Education
- Time-lapse sky imaging
- Atmospheric phenomena research
- Public outreach and education
- Observatory automation integration, for example together with the [AMSKY02](/docs/AMSKY/) sky quality and cloud sensor

## Maintenance

### Regular Checks
- Inspect dome for dirt, debris, or condensation buildup
- Verify heating and ventilation systems are functioning
- Check cable connections for weather damage
- Review image quality periodically

### Cleaning
- Clean optical dome with appropriate lens cleaning solution
- Use soft, lint-free cloth to avoid scratches
- The camera can stay on during cleaning

### Dome Replacement
- The expected service life of the acrylic dome is about 3 years outdoors. Replace it when it is yellow or damaged
- The dome is replaced together with its holder, which screws on the camera. No tools are needed
- Replacement parts: [Acrylic Dome for AMASC01](/accessories/acrylic-dome-amasc01/) and [Glass Dome for AMASC01](/accessories/glass-dome-amasc01/)

### Software Updates
- Check for updates periodically
- With [Caelum](/docs/AMASC01/caelum/), install updates in the web interface. You can also return to the previous version there
- Back up the configuration before updates

## Additional Resources

- [Caelum documentation](https://caelum.astrometers.eu) – primary AMASC01 software
- [AllskyTeam/allsky GitHub](https://github.com/AllskyTeam/allsky) – software of cameras sold before October 2026
- [AMASC01 Product Page](/products/AMASC01/) – specifications and purchase information
- [Sony IMX477 Datasheet](https://www.sony-semicon.com/files/62/pdf/p-13_IMX477-AACK_Flyer.pdf) – sensor specifications

## Hardware Revisions

### AMASC01E

- New revision of the PoE HAT ([AMRPI4HAT01E](/docs/components/AMRPI4HAT01/)).
- The status LEDs on the bottom of the camera can be dimmed or switched off, to limit light sources at night. The new software dims the LEDs automatically according to the time of day.
- Extended housing and improved vents in the dome.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "TechArticle",
      "@id": "{{ site.url }}{{ page.url }}#article",
      "headline": {{ page.title | jsonify }},
      "description": {{ page.description | jsonify }},
      "url": "{{ site.url }}{{ page.url }}",
      "image": ["{{ site.url }}{{ page.image }}", "{{ site.url }}/images/docs/AMASC01/amasc01-inside.svg"],
      "inLanguage": "en",
      "author": { "@type": "Organization", "name": "AstroMeters", "url": "{{ site.url }}" },
      "about": { "@id": "{{ site.url }}/products/AMASC01/#product" }
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Home", "item": "{{ site.url }}/" },
        { "@type": "ListItem", "position": 2, "name": "Documentation", "item": "{{ site.url }}/docs/" },
        { "@type": "ListItem", "position": 3, "name": "AMASC01", "item": "{{ site.url }}{{ page.url }}" }
      ]
    }
  ]
}
</script>
