---
layout: post
title: "How to turn off all Raspberry Pi 4 LEDs in an all-sky camera"
description: "The power, activity and Ethernet LEDs of a Raspberry Pi 4 reflect inside the dome of an all-sky camera. Here is how to switch them off – with one-off commands and a systemd service that turns them all off 5 minutes after boot."
keywords: "Raspberry Pi 4, LED, turn off LED, disable LED, PWR LED, ACT LED, Ethernet LED, eth_led0, eth_led1, SIOCSMIIREG, BCM54213PE, systemd service, all-sky camera, dome reflections, AMASC01, AstroMeters"
date: 2026-12-29
author: Roman Dvořák
lang: en
subtitle: "Stop the status LEDs from shining into the dome of your all-sky camera"
image: /images/products/AMASC01/amasc01_product_main.webp
hero_image: /images/products/AMASC01/amasc01_hero.webp
hero_darken: true
hero_height: is-medium
tags:
  - Raspberry-Pi
  - all-sky-camera
  - AMASC01
  - how-to
---

# How to turn off all Raspberry Pi 4 LEDs in an all-sky camera

Many all-sky cameras – including our [AMASC01](/products/AMASC01/) – are built around a **Raspberry Pi 4**. It is a great computer for the job, but it has several status LEDs. On a desk nobody notices them. Inside an all-sky camera, where the computer sits a few centimetres below the dome, those LEDs are a real problem.

> **TL;DR:** The PWR and ACT LEDs are switched off through `/sys/class/leds/`, the Ethernet LEDs by writing to the PHY register. A single systemd service (`led-off.service`, [see below](#a-simple-service-for-any-raspberry-pi-4)) does both automatically 5 minutes after every boot – so you can still see the camera starting up, but nothing shines into the dome at night.

## Why the LEDs matter

The dome acts as a curved mirror. Any light source inside the housing is reflected back into the lens and shows up in the image:

- a **red or green glow** or a sharp spot in the frame, often right where you want to see faint stars or meteors,
- a **blinking** activity LED that makes every frame slightly different – bad for stacking, timelapses and for automatic detection algorithms,
- **raised background** in long exposures, which reduces the limiting magnitude of the whole camera.

<div style="display: flex; flex-wrap: wrap; gap: 1rem; margin: 1.5rem 0;">
  <figure style="flex: 1 1 300px; margin: 0;">
    <img src="/images/blog/raspberry-pi-4-leds/leds-on-2026-11-07.webp" alt="All-sky frame from the AMASC01 with a visible reflection of a Raspberry Pi LED in the dome" style="width: 100%; height: auto; border-radius: 6px;" loading="lazy" />
    <figcaption style="text-align: center; font-size: 0.9em;">LEDs on – green LED reflection in the lower right</figcaption>
  </figure>
  <figure style="flex: 1 1 300px; margin: 0;">
    <img src="/images/blog/raspberry-pi-4-leds/leds-off-2026-12-28.webp" alt="All-sky frame from the AMASC01 without any LED reflection" style="width: 100%; height: auto; border-radius: 6px;" loading="lazy" />
    <figcaption style="text-align: center; font-size: 0.9em;">LEDs off – clean frame</figcaption>
  </figure>
</div>

Black tape over the LEDs works for a while, but it peels off with heat and humidity. It also hides the LEDs at the one moment you need them: when you are standing next to the camera and want to know whether it has booted. The cleaner solution is to switch the LEDs off in software.

## Which LEDs a Raspberry Pi 4 has

| LED | Colour | Location | Default behaviour |
|---|---|---|---|
| **PWR** | red | board edge | always on while powered |
| **ACT** | green | board edge | blinks on SD card / system activity |
| **Ethernet** (2×) | green + amber | inside the RJ45 connector | link and traffic activity |

The PWR and ACT LEDs are standard Linux LEDs and can be controlled at any time through `/sys/class/leds/`. The Ethernet LEDs are driven directly by the Ethernet PHY chip (Broadcom BCM54213PE), so they do not appear in `/sys/class/leds/` and have to be switched off by writing to a PHY register.

## One-off commands: PWR and ACT

On current Raspberry Pi OS (Bookworm and newer) the LEDs are called `ACT` and `PWR`. On older images they are `led0` (ACT) and `led1` (PWR). Check what you have:

```bash
ls /sys/class/leds/
```

Each LED has a **trigger** (what controls it – SD card activity, heartbeat, …) and a **brightness**. To switch an LED off, set the trigger to `none` and the brightness to `0`:

```bash
# green activity LED
echo none | sudo tee /sys/class/leds/ACT/trigger
echo 0    | sudo tee /sys/class/leds/ACT/brightness

# red power LED
echo none | sudo tee /sys/class/leds/PWR/trigger
echo 0    | sudo tee /sys/class/leds/PWR/brightness
```

The change takes effect immediately and lasts until the next reboot. To get the original behaviour back without rebooting:

```bash
echo mmc0       | sudo tee /sys/class/leds/ACT/trigger

echo default-on | sudo tee /sys/class/leds/PWR/trigger
```

Setting the trigger is enough – there is no need to write to `brightness`. The trigger controls the LED from then on: `mmc0` blinks it on every SD card access and `default-on` switches it on at full brightness.

## One-off command: Ethernet LEDs

The Ethernet LEDs can be switched off on a running system by writing to the LED selector register of the PHY. Linux exposes this through the standard `SIOCSMIIREG` ioctl, and a Python one-liner can call it using only the standard library:

```bash
sudo python3 -c "import socket,fcntl,struct; fcntl.ioctl(socket.socket(socket.AF_INET,socket.SOCK_DGRAM),0x8949,struct.pack('16sHHHH',b'eth0',1,0x1c,0xb4ee,0))"
```

What the numbers mean:

- `0x8949` – the `SIOCSMIIREG` ioctl ("write a PHY register"),
- `eth0` – the network interface, `1` – the PHY address of the Raspberry Pi 4,
- `0x1c` – the Broadcom shadow register, `0xb4ee` – write to the *LED selector* shadow register and set both LEDs to "off".

Both LEDs go dark immediately and the network keeps working normally. The setting lasts until the next reboot, which also brings the LEDs back.

### Alternative: config.txt

If you want the Ethernet LEDs dark from the very first second of the boot, the firmware can do it via device-tree parameters in `/boot/firmware/config.txt` (`/boot/config.txt` on older images). Value `4` means "off":

```ini
# Turn off Ethernet port LEDs
dtparam=eth_led0=4
dtparam=eth_led1=4
```

In both cases you can still check the link with `ip link` or simply by connecting to the camera over the network.

## Turn the LEDs off automatically 5 minutes after boot

The one-off commands are lost after every reboot. You could switch the LEDs off permanently in `config.txt`, but doing that from the very first second has a drawback: when you power the camera on, you have no idea whether the Raspberry Pi has actually started.

A better compromise is to **let the LEDs work normally for the first 5 minutes** and then switch them off automatically. When you are at the camera, you see the red LED light up and the green one blinking while the system boots – a clear sign everything is fine. By the time the sky is dark and the camera is capturing, the LEDs are off and nothing shines into the dome.

### A simple service for any Raspberry Pi 4

All of this fits into a single **systemd service**. Open a new service file in a text editor:

```bash
sudo nano /etc/systemd/system/led-off.service
```

Paste the following content into the file, then save it with `Ctrl+O`, confirm with `Enter` and exit with `Ctrl+X`:

```ini
[Unit]
Description=Turn off ACT, PWR and Ethernet LEDs after boot

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStartPre=/bin/sleep 300
ExecStart=/bin/sh -c 'for l in ACT PWR; do echo none > /sys/class/leds/$$l/trigger; echo 0 > /sys/class/leds/$$l/brightness; done'
ExecStart=-/usr/bin/python3 -c "import socket,fcntl,struct; fcntl.ioctl(socket.socket(socket.AF_INET,socket.SOCK_DGRAM),0x8949,struct.pack('16sHHHH',b'eth0',1,0x1c,0xb4ee,0))"

[Install]
WantedBy=multi-user.target
```

- `ExecStartPre=/bin/sleep 300` waits 5 minutes after the service starts during boot,
- the first `ExecStart` switches off ACT and PWR (`$$` is how systemd writes a literal `$`),
- the second `ExecStart` switches off both Ethernet LEDs; the leading `-` means a failure here does not mark the service as failed.

Enable it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable led-off.service
```

After the next reboot the LEDs behave normally for 5 minutes and then go dark. To use a different delay, change the `sleep` value. To turn the feature off again:

```bash
sudo systemctl disable led-off.service
```

### How we do it in the [AMASC01](/products/AMASC01/)

In the [AMASC01](/products/AMASC01/) all-sky camera the solution is a bit more elaborate – it contains a systemd timer and a separate bash script – but in principle it works the same way as the service above. All indicator LEDs of the camera are brought out of the camera body, so you can see the state of the camera without any LED shining inside the dome. The internal LEDs mounted directly on the Raspberry Pi are switched off.

The external LEDs are also dimmable: at night they dim automatically, because a bright light could disturb other instruments around the camera. You choose in the configuration whether the LEDs only dim or switch off completely.

If you would rather have a camera where all of this is already solved, have a look at the [AMASC01 all-sky camera](/products/AMASC01/).
