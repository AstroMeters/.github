---
layout: page
title: Your new AMASC01 camera
subtitle: 'First steps with revision AMASC01E'
description: 'First steps with the AMASC01E all-sky camera: test on a desk, connection, web interface, focus check, choice of place and mounting.'
permalink: /start/AMASC01E/
show_sidebar: false
toc: false
hero_image: '/images/products/AMASC01/amasc01_hero.webp'
image: '/images/products/AMASC01/amasc01_product_main.webp'
# Reached only by a direct link: not in menus, sitemap or search engines.
# Keep it outside /docs/, llms.txt lists every page there. Never put passwords here.
sitemap: false
noindex: true
---

<div markdown="1" style="max-width: 820px; margin: 0 auto;">

Thank you for buying an AMASC01 camera. This page will help you to get it running quickly and easily. It is for revision **AMASC01E**.

<div class="buttons my-5">
  <a href="/docs/AMASC01/installation/" class="button is-primary">Installation guide</a>
  <a href="/docs/AMASC01/" class="button is-light">Camera documentation</a>
  <a href="https://caelum.astrometers.eu/manual" class="button is-light">Caelum user manual</a>
  <a href="mailto:info@astrometers.eu?subject=AMASC01E" class="button is-light">info@astrometers.eu</a>
</div>

## 1. Test the camera on a desk first

Connect the camera and go through steps 2 to 5 before you mount it. This is important mainly if the camera will be on a roof or in another place that is difficult to reach.

## 2. Connect the camera

The camera gets data and power from one Ethernet cable. It needs **PoE+ (IEEE 802.3at)**. Standard PoE (802.3af) is not sufficient.

<figure style="margin: 1.5rem 0; text-align: center;">
  <img src="/images/docs/AMASC01/amasc01-first-connection.svg" alt="Wiring: the computer and the LAN port of the PoE+ injector are connected to the same router or switch, the PoE port of the injector is connected to the camera, the injector is plugged into mains power" style="width: 640px; max-width: 100%; height: auto;">
  <figcaption>Connection with a PoE+ injector.</figcaption>
</figure>

1. Connect the **LAN** (data) port of the injector to your router or switch. Your computer must be in the same network.
2. Connect the **PoE** output of the injector to the camera.
3. Plug the **power cable of the injector into a mains socket**. The camera has no other power supply, so it does not start without this step.

The names of the ports can be different on your injector. If your switch has PoE+, connect the camera directly to the switch. You do not need an injector.

The **Power** LED on the bottom of the camera lights up within about 5 seconds. With a PoE switch, this can depend on whether the PoE output of the port is turned on. If the LED stays off, check this in the settings of the switch.

The camera starts in 1 to 2 minutes. Within about a minute, the **Storage** LED starts to blink. The **Network** LED blinks too when the camera is connected to the network. The LEDs are dimmed at night, so weak LEDs are normal.

## 3. Find the IP address

The camera gets its IP address from the DHCP server in your network.

- **Home and small networks:** open the administration of your router and look at the list of connected devices or DHCP leases. The name of the camera usually starts with `astrometers-allsky`.
- **Company and university networks:** you may have to register the MAC address of the camera first. It is not printed on the camera. [Write to us](mailto:info@astrometers.eu?subject=AMASC01E%20MAC%20address) and we will send it to you.

## 4. Open the web interface

The camera runs [Caelum](https://caelum.astrometers.eu), our software for all-sky cameras. Enter the IP address of the camera in a web browser:

```
https://<camera IP address>/
```

The browser can show a warning about the certificate, because the camera uses its own one. Accept it for this address. If the page does not open, try `http://<camera IP address>:8000/`.

- **User name:** `admin`
- **Password:** it is unique for each camera and is provided when the camera is delivered. If you did not receive it, [write to us](mailto:info@astrometers.eu?subject=AMASC01E%20password).

Change the password after the first login, on the **Accounts** page.

<figure style="margin: 1.5rem 0; text-align: center;">
  <img src="/images/docs/AMASC01/caelum/dashboard-sky.webp" alt="Caelum dashboard with the latest picture from the camera" loading="lazy" style="max-width: 100%; height: auto;">
  <figcaption>The Caelum dashboard shows the latest picture.</figcaption>
</figure>

## 5. Check the pictures and the focus

**New pictures.** Stay on the **Dashboard** and check that the picture changes. With the default settings, a new picture comes every 70 seconds. All cameras take pictures at the same moments, so you can compare pictures from different places.

**Location.** Check the latitude, longitude and time zone in **Settings**. The camera sets the exposure from the position of the Sun and the Moon.

**Focus.** Check the focus on a distant object, 100 m away or more. Put the camera at a window, so that it can see far outside. Things in the room are too close, and they can be blurred even when the focus is correct.

If distant objects are not sharp, open **Focus** in the menu. It shows a live zoomed view and a number for the sharpness. Follow [Focusing the lens](https://caelum.astrometers.eu/manual#focusing-the-lens). Pictures are not recorded while the Focus page is running.

## 6. Choose the place

When the camera works on the desk, choose the place where it will stay:

- **Open sky:** trees and buildings should not block the view.
- **No direct light from lamps:** no street lamp or other light should shine directly on the camera.

{% include amasc01-places.html %}

Direct sunlight does not harm the camera.

## 7. Mount the camera

Point the camera **straight up**, as exactly as you can, with the best possible view of the sky.

- **Vertical pole (recommended),** for example an antenna bracket. Use two 80 mm clamps with rubber inserts on the camera, and two clamps that fit your pole.
- **Wooden beam:** fix the same 80 mm clamps with screws that have a wood thread on one end and a metric thread on the other.

{% include amasc01-mounting.html %}

- **Dome on top:** the dome should be higher than the end of the pole or beam, so that they do not block the view.
- **Space below:** leave space under the camera for the cable and for ventilation.
- **Cable:** the cable must be **fixed very well** to the pole or beam, close to the camera and along its whole length, **without large loops**. Ice and wind easily tear off a loose cable, and this can damage the camera.

<figure style="margin: 1.5rem 0; text-align: center;">
  <img src="/images/docs/AMASC01/vertical-pole-mount.webp" alt="AMASC01 mounted with two pairs of clamps on a vertical pole" loading="lazy" style="width: 560px; max-width: 100%; height: auto;">
  <figcaption>AMASC01 on a vertical pole.</figcaption>
</figure>

Clamp sizes and other ways of mounting are in the [installation guide](/docs/AMASC01/installation/#physical-mounting).

## Do you need help?

Write to [info@astrometers.eu](mailto:info@astrometers.eu?subject=AMASC01E). Tell us which step you are at and what you see.

## Enjoy your camera!

Congratulations, your camera is installed. We recommend that you go through the [Caelum documentation](https://caelum.astrometers.eu), so that you know all the functions of the software that runs your camera. The [user manual](https://caelum.astrometers.eu/manual) is a good place to start.

</div>
