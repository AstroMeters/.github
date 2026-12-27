---
title: AMASC01
subtitle: AstroMeters AllSky Camera
description: 'AMASC01 is a weather-resistant all-sky camera with a Sony IMX477 sensor, 180° fisheye lens, heated dome and PoE+ for continuous sky monitoring.'
product_code: AMASC01
keywords: 'AMASC01, allsky camera, Sony IMX477, allsky imaging, meteor detection, bolide detection, lightning detection, PoE camera, PoE+, astronomy camera, heated dome, environmental sensors'
layout: product
seo:
  type: WebPage
image: '/images/products/AMASC01/amasc01_product_main.webp'
hero_image: '/images/products/AMASC01/amasc01_hero.webp'
price: 632 EUR
revision: AMASC01E
merchant:
  google_product_category: Electronics > Cameras & Optics > Cameras
  product_type: AllSky cameras
  mpn: AMASC01
  # gtin: ''
  # availability: in_stock
  # shipping_price: 0.00 EUR
  # link: https://lectronz.com/products/amasc01
  additional_images:
    - /images/products/AMASC01/amasc01_portrait.webp
    - /images/products/AMASC01/frame.webp
features:
    - label: Sony 12.3MP sensor with excellent low-light performance
      icon: fa-camera
    - label: 180° fisheye lens with accessible focusing
      icon: fa-eye
    - label: Heated dome & active ventilation system
      icon: fa-wind
    - label: Integrated temperature, humidity & pressure sensors
      icon: fa-thermometer-half
    - label: Power over Ethernet (PoE+, IEEE 802.3at) single-cable installation
      icon: fa-ethernet
    - label: Pre-configured software ready to operate
      icon: fa-cog
buttons:
  - url: /docs/AMASC01/
    text: Docs
    icon_class: fas fa-book
  - url: mailto:info@astrometers.eu?subject=AMASC01%20offer%20request
    text: Get offer
    icon_class: fas fa-envelope
  - url: https://lectronz.com/products/amasc01
    icon: https://lectronz-images.b-cdn.net/static/badges/buy-it-on-lectronz-medium.png
---

## AMASC01 – AstroMeters AllSky Camera

<div class="notification is-light">
  <strong>Current revision: AMASC01E.</strong> Cameras ordered today are shipped in revision E.
</div>

The **AMASC01** is an all-sky camera that records the whole sky day and night, outdoors and all year round. It combines the 12.3 MP [Sony IMX477](https://www.sony-semicon.com/files/62/pdf/p-13_IMX477-AACK_Flyer.pdf) image sensor with a 180° fisheye lens in a weather-resistant housing with a heated dome. The high sensitivity of the camera makes it suitable for night-sky imaging and long-term observation. One Ethernet cable (PoE+) carries both power and data, and the software is already installed.

<p align="center">
  <img alt="Three AMASC01 all-sky cameras with heated dome and product label" src="/images/products/AMASC01/amasc01_batch.webp" width="70%">
  <br>
  <em>AMASC01 AllSky cameras, revision D.</em>
</p>

## Applications

- **Astronomy and astrophotography** – watch the sky above your observatory, make timelapses of the whole night and photograph the Milky Way.
- **Meteor and bolide detection** – frames have an accurate timestamp, so you can analyse a recorded fireball or share it with a meteor network.
- **Cloud cover and observing conditions** – check at a glance whether to open the roof, or use the data in observatory automation together with [AMSKY02](/products/AMSKY02/).
- **Nowcasting** – predict cloud cover and sky conditions for the next minutes to hours from a sequence of frames, for observatory scheduling and weather services.
- **PV production forecasting** – estimate cloud movement and when clouds cover the Sun, as an input for short-term power prediction for solar plants and grid operators.
- **Remote and robotic observatories** – the camera runs unattended on a single PoE+ cable and keeps accurate time at sites without a reliable internet connection.
- **Atmospheric phenomena** – record aurora, airglow, noctilucent clouds, halo phenomena and lightning, together with the sensor data.
- **Education and outreach** – show a live view of the sky in schools, public observatories and planetariums.
- **Environmental and research monitoring** – collect long-term records of sky brightness and weather, with raw FITS/DNG files for scientific processing.

<p align="center">
  <img alt="Example image captured by the AMASC01 all-sky camera" src="/images/products/AMASC01/frame.webp" width="60%">
  <br>
  <em>Example image captured by the AMASC01 all-sky camera.</em>
</p>

## Technical Specifications

| Parameter | Value |
|---|---|
| Image sensor | Sony IMX477, 12.3 MP, 1.55 μm pixel size |
| Lens | Fisheye, 180° |
| Dome | Heated, with active ventilation |
| Network | 1000BASE-T Ethernet |
| Power | PoE+ (IEEE 802.3at) |
| Built-in sensors | Temperature, humidity, pressure |
| Timekeeping | Real-time clock (RTC) |
| Software | Caelum, pre-installed |
| Raw image formats | FITS, DNG |

## Built to Stay Outdoors

The weather-resistant housing is made for year-round operation in the open.

- **Clear dome** – the heated dome and active ventilation prevent fogging and keep the conditions inside the camera stable, which helps it last longer.
- **Direct sunlight** – the camera faces the open sky around the clock. Sunlight on the dome during the day is part of normal operation.
- **Easy focusing** – the precision focusing mechanism is accessible, so you can adjust the focus during installation.

<p align="center">
  <img alt="AMASC01 all-sky camera outdoor installation portrait view" src="/images/products/AMASC01/amasc01_portrait.webp" width="38%">
  <br>
  <em>AMASC01 installed in an outdoor observatory environment.</em>
</p>

## Electronics and Connection

- **One cable** – 1000BASE-T Ethernet with **Power over Ethernet (PoE+, IEEE 802.3at)** carries data and power. This makes installation easier, mainly in remote places and places with difficult access.
- **Environmental sensors** – temperature, humidity and pressure.
- **Real-time clock (RTC)** – keeps accurate time for the timestamps, also without an internet connection.
- **Our own control electronics** – control the heating, the ventilation and other parts of the camera.

## Software

The camera is shipped with the software **installed and configured**. Connect it to PoE+, open the web interface and start recording.

<div class="notification is-info is-light">
  <strong>Default software since October 2026.</strong> AMASC01 cameras sold from October 2026 onwards are shipped with <a href="https://caelum.astrometers.eu">Caelum</a> as the default software.
</div>

[**Caelum**](https://caelum.astrometers.eu) is an open-source capture engine for all-sky cameras, developed by AstroMeters:

- **Automatic exposure** follows the positions of the Sun and Moon, with separate settings for day, twilight and night.
- **Raw output** in FITS and DNG, with calibration. Frames are processed in memory first.
- **Keograms and meteor detection** are built in, and plugins can add more functions.
- **Storage** has a retention policy, and recordings can be uploaded automatically to a remote archive.
- **Web interface** with a live view, recordings by night and updates from the browser.

<p align="center">
  <img alt="Caelum Viewer web interface showing a night-sky frame from AMASC01 with metadata, timeline and export options" src="/images/products/AMASC01/caelum_viewer.webp" width="80%">
  <br>
  <em>Caelum web interface: live view, night playback, per-frame metadata (exposure, Sun/Moon position, focus score) and RAW/DNG download.</em>
</p>

More details are in the [Caelum documentation](/docs/AMASC01/caelum/) and on [caelum.astrometers.eu](https://caelum.astrometers.eu).

<p align="center">
  <img alt="Keogram of one night recorded by the AMASC01 all-sky camera" src="/images/products/AMASC01/keogram.webp" width="60%">
  <br>
  <em>Keogram from AMASC01 AllSky camera</em>
</p>

### Other Software Options

AMASC01 is also compatible with [AllskyTeam/allsky](https://github.com/AllskyTeam/allsky) (the default software for cameras sold before October 2026) and [indi-allsky](/docs/AMASC01/indi-allsky/).

### Software in Development

We are developing optional extensions of [Caelum](https://caelum.astrometers.eu) for specialized observations:

- High-precision **meteor and bolide detection**
- Data processing for the analysis of specific events
- Export of scientific data and integration with research workflows

Do you need a different output? [Contact us](/about/#custom-development-and-contact) with your requirements.

## Frequently Asked Questions

### What do I need to install the AMASC01?

You need a PoE+ switch or a PoE+ injector (IEEE 802.3at), an Ethernet cable, and a stable mounting place with a clear view of the sky. Mounting hardware is not included. Installation kits and PoE+ injectors are available on request. The steps are in the [installation guide](/docs/AMASC01/installation/).

### Does the camera work with standard PoE (802.3af)?

No. The camera needs PoE+ (IEEE 802.3at), standard PoE (802.3af) is not sufficient. If you cannot use PoE, a separate power input is possible on request.

### Can the camera stay in direct sunlight?

Yes. AMASC01 is designed to face the open sky around the clock. Direct sunlight on the dome is part of normal operation and does not harm the camera, so there is no need to shade it.

### Does the camera work without an internet connection?

Yes. The camera works without a permanent internet connection. The real-time clock keeps accurate time for the image timestamps.

### Which software does the camera use?

Cameras sold from October 2026 are shipped with [Caelum](/docs/AMASC01/caelum/), which has a web interface. AMASC01 is also compatible with AllskyTeam/allsky and indi-allsky.

## Customization

Do you need a modified version of AMASC01? We can change the **software or firmware**, the **hardware** or the **camera parameters**, for example the lens and field of view, sensor, interface, power or mounting. We design, develop and manufacture the camera in-house, so such changes can be made quickly.

[Contact us](/about/#custom-development-and-contact) with your requirements.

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
        "{{ site.url }}/images/products/AMASC01/amasc01_portrait.webp",
        "{{ site.url }}/images/products/AMASC01/amasc01_batch.webp"
      ],
      "sku": {{ page.product_code | jsonify }},
      "mpn": {{ page.product_code | jsonify }},
      "category": "All-sky camera",
      "brand": { "@type": "Brand", "name": "AstroMeters" },
      "manufacturer": { "@type": "Organization", "name": "AstroMeters", "url": "{{ site.url }}" },
      "additionalProperty": [
        { "@type": "PropertyValue", "name": "Revision", "value": {{ page.revision | jsonify }} },
        { "@type": "PropertyValue", "name": "Image sensor", "value": "Sony IMX477, 12.3 MP, 1.55 μm pixel size" },
        { "@type": "PropertyValue", "name": "Lens", "value": "Fisheye, 180°" },
        { "@type": "PropertyValue", "name": "Dome", "value": "Heated, with active ventilation" },
        { "@type": "PropertyValue", "name": "Network", "value": "1000BASE-T Ethernet" },
        { "@type": "PropertyValue", "name": "Power", "value": "PoE+ (IEEE 802.3at)" },
        { "@type": "PropertyValue", "name": "Built-in sensors", "value": "Temperature, humidity, pressure" }
      ],
      "offers": {
        "@type": "Offer",
        "price": "{{ page.price | remove: 'EUR' | strip }}",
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
