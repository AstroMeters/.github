---
layout: page
title: AMASC01 Installation Guide
subtitle: Step-by-step installation and setup instructions
description: 'Step-by-step AMASC01 AllSky camera installation – mounting, PoE connection, network setup, focusing, and configuration.'
keywords: 'AMASC01 installation, AllSky camera setup, camera mounting, PoE setup, focus adjustment, observatory camera installation'
menubar: docs_menu
show_sidebar: false
toc: false
hero_image: '/images/products/AMASC01/amasc01_hero.webp'
---

# AMASC01 Installation Guide

This guide provides complete step-by-step instructions for installing and setting up the AMASC01 AllSky camera.

> Due to various installation configurations and mounting options, mounting hardware and accessories are not included with the camera. Installation kits and PoE+ injectors are available upon request. Please [contact us](/about/) if you need these components.

## Pre-Installation Checklist

Before beginning installation, ensure you have:

- PoE+ capable Ethernet switch or PoE+ injector (IEEE 802.3at)
- Ethernet cable of appropriate length
- Stable mounting structure with unobstructed sky view
- Tools for mounting (depending on your specific mount)
- Computer or device for initial configuration
- Network scanner or access to DHCP server logs (for finding camera IP)

## Step 1: Mounting

### Location Selection

Choose an installation location that provides:
- **Unobstructed sky view** – 180° clear view in all directions, not blocked by trees or buildings
- **No direct light from lamps** – no street lamp or other light should shine directly on the camera
- **Stable support structure** – pole mount, roof mount, or dedicated stand
- **Accessibility** – easy access for maintenance and cleaning
- **Weather consideration** – protected from extreme wind loads if possible

{% include amasc01-places.html %}

> **Note:** AMASC01 is designed for permanent, round-the-clock exposure to the open sky. Direct sunlight on the dome is part of normal daytime operation and does not harm the camera, so there is no need to shade it or to avoid sunny locations.

### Physical Mounting

The **preferred and recommended mounting method** uses a pair of **80 mm diameter two-bolt clamps with rubber inserts** to secure the camera to a tube or pole. This mounting system provides excellent stability.

{% include amasc01-mounting.html %}

#### Option 1: Vertical Pole Mounting (Recommended)

This is the recommended mounting configuration for most installations.

1. **Attach first clamp** to camera mounting bracket
2. **Connect to support pole** using:
   - **Two threaded rods** (M8 2× 150 mm length)
   - **Second set of clamps** sized for your support pole diameter
3. **Position the camera** at desired height on vertical pole
4. **Ensure the camera is level** – use level for optimal sky coverage
5. **Tighten all bolts** firmly but avoid over-tightening
6. **Verify stability** – camera should not move in moderate wind

<p align="center">
  <img
    src="/images/docs/AMASC01/vertical-pole-mount.webp"
    alt="AMASC01 mounted on a vertical pole using clamp mounts"
    width="72%"
  />
</p>
<p align="center" style="font-size:90%">
  Example of a possible AMASC01 installation using clamps mounted to a vertical pole.
</p>

#### Option 2: Wooden Beam/Structure Mounting

For mounting to wooden beams, rafters, or timber structures:

1. **Select mounting points** on wooden beam (ensure beam is structurally sound)
2. **Use lag screws with metric thread** (combo screws):
   - Wood screw thread on one end
   - Metric thread on other end for clamp attachment
3. **Drill pilot holes** in wooden beam (appropriate diameter for wood screw)
4. **Screw lag screws** into wooden beam until metric thread protrudes
5. **Attach camera clamp** onto metric threads
6. **Ensure the camera is level** – adjust clamp position if needed
7. **Verify stability** – camera should be firmly secured

Use appropriate length lag screws to ensure adequate penetration into wood (minimum 50-60 mm into beam)

#### Option 3: Custom Mounting Solutions

For specialized installations (roof mounts, wall brackets, etc.), it is **still strongly recommended** to use the 80 mm rubber-padded tube clamps to attach the camera to your custom mounting bracket. This provides secure attachment, which is beneficial for image quality.

1. Ensure mounting surface can support camera weight plus wind loads
2. Use appropriate hardware for your specific mounting surface
3. Maintain 80 mm clamp interface for camera attachment
4. Ensure camera can be leveled and adjusted
5. Verify all connections are weather-resistant


#### Final Mounting Checks

Regardless of mounting method:

- **Allow clearance** at the bottom for cable connection and ventilation
- **Verify stability** – camera should not move in moderate wind
- **Check level** – dome should be horizontal for optimal sky coverage
- **Test adjustability** – ensure you can access focus and orientation adjustments
- **Inspect all fasteners** – confirm everything is secure

### Cable Management

1. **Route Ethernet cable** from camera to network connection point
2. **Secure cable to fixed structure** as soon as possible – cable must be firmly attached to prevent movement
3. **Protect cable** from weather exposure using conduit or cable tray
4. **Leave only a little slack** for camera adjustments and maintenance, without large loops – ice and wind easily tear them off

**Important**: Cable must be properly secured to prevent damage from weather conditions. Forming ice, snow load, or wind can put significant stress on the cable, potentially tearing it loose and damaging the camera. Careful cable securing is critical for long-term reliability.

## Step 2: Power & Network Connection

### PoE Connection

1. **Connect Ethernet cable** to camera's RJ45 port
2. **Connect other end** to a PoE+ switch or PoE+ injector
3. **Verify PoE power** – ensure switch/injector supports PoE+ (IEEE 802.3at); PoE (802.3af) alone is not sufficient
4. **Check power indicator** – the **Power** LED on the bottom side of the camera lights up within about 5 seconds after power connection. With a PoE+ switch, this can depend on whether the PoE output of the port is turned on
5. **Camera will boot automatically** when power is applied (takes ~1-2 minutes). Within about a minute, the **Storage** LED starts to blink

<p align="center">
  <img
    src="/images/docs/AMASC01/amasc01-first-connection.svg"
    alt="Wiring: the computer and the LAN port of the PoE+ injector are connected to the same router or switch, the PoE port of the injector is connected to the camera, the injector is plugged into mains power"
    width="72%"
  />
</p>
<p align="center" style="font-size:90%">
  Example wiring diagram showing AMASC01 connection through a PoE+ injector (IEEE 802.3at).
</p>

### Verify Network Connection

1. **Check link LED** on PoE switch/injector (if available)
2. **Wait for boot** – camera needs time to initialize
3. **Check camera network activity** – the middle LED (**Network**) blinks with the activity of the network port. It starts within about a minute after power-on, and only when the camera is connected to an active switch or other network device
   - **AMASC01E**: the LEDs are dimmed at night, by default from 18:00 to 07:00, starting 5 minutes after power-on. Weak LEDs at night do not mean that the camera is off
4. **Locate camera IP address**:
   - **Default hostname**: `astrometers-allsky` – in home networks, you can try to access the camera directly at `http://astrometers-allsky`
   - Check DHCP server logs
   - Use network scanner (e.g., `nmap`, `arp-scan`)
   - Check your router's connected devices list
   - **For institutional networks**: Contact your network administrator to locate the camera's assigned IP address

**Note**: The hostname-based access (`http://astrometers-allsky`, `http://astrometers-allsky.local`, `http://astrometers-allsky.lan`) typically works in home networks. In institutional or enterprise networks, hostname resolution may not be available, and you will need to use the IP address directly.

## Step 3: Initial Web Interface Access

### First Connection

1. **Open web browser** on a computer connected to same network
2. **Navigate to camera IP**: `http://[camera-ip]`
3. **Log in**:
   - **Cameras with [Caelum](/docs/AMASC01/caelum/)** (sold from October 2026): the user name is `admin`. The administrator password is unique for each camera and is provided when the camera is delivered. If you did not receive it, write to [info@astrometers.eu](mailto:info@astrometers.eu?subject=AMASC01%20password)
   - **Older cameras with the [AllskyTeam/allsky](/docs/AMASC01/base-software-stack/) software** (sold before October 2026): the default login is `admin` / `secret`, unless it was changed
4. **Verify camera is functioning** – you should see live preview

> **Important:** Change the password after the first login. This is necessary mainly on older cameras: their default login is publicly known, so anyone on your network could access and reconfigure the camera.

### Network Configuration (Optional)

If you need to set a static IP address:

1. Navigate to network settings in web interface
2. Change from DHCP to static IP
3. Configure IP address, subnet mask, gateway
4. Apply changes and reconnect using new IP

## Step 4: Focusing

The AMASC01 features an accessible precision focusing mechanism that can be adjusted without disassembling the camera.

### Focus Adjustment Procedure

1. **Access focus adjustment ring** – located on the lens assembly
2. **Loosen lock ring** if present
3. **Initial focusing** – if the camera is significantly out of focus, perform initial focusing during daytime on distant terrestrial objects
4. **Fine-tuning** – for optimal focus, adjust at night using bright stars (Sirius, Vega, etc.) as reference. Stars should appear as sharp points, not circles

**Note**: Check focus across the entire frame (edges and center). Make small adjustments – they make significant differences in image quality.

### Advanced (Precise) Focusing

For the sharpest possible focus, you can view a live, zoomed-in preview directly from the camera sensor over SSH. This shows changes immediately as you turn the focus ring, without waiting for the next exposure in the web interface.

**Requirements:**

- SSH access to the camera
- A local X server for the forwarded preview window – built in on Linux; on macOS install [XQuartz](https://www.xquartz.org/); on Windows use e.g. [MobaXterm](https://mobaxterm.mobatek.net/)

**1. Connect to the camera with X forwarding** (replace the hostname with your camera's hostname or IP address):

```bash
ssh -X astrometers-allsky
```

**2. Find out which capture software is running.** Only one program can use the camera at a time, so the capture service has to be stopped first. Depending on the camera, it runs either [Caelum](/docs/AMASC01/caelum/) (service `caelum`) or [AllskyTeam/allsky](/docs/AMASC01/base-software-stack/) (service `allsky`):

```bash
systemctl status caelum allsky
```

The one shown as `active (running)` is your capture service.

**3. Stop the capture service** (use `allsky` instead of `caelum` if that is what your camera runs):

```bash
sudo systemctl stop caelum
```

If you skip this step, the preview fails with the message `Pipeline handler in use by another process`.

**4. Start the live preview** of the central part of the image:

```bash
rpicam-hello --qt --roi 0.375,0.375,0.25,0.25 -t 0 --viewfinder-mode 2028:1520:8
```

- `--roi 0.375,0.375,0.25,0.25` crops the central 25 % of the sensor (x, y, width, height as fractions of the full frame), giving a magnified view in which small focus changes are easy to see
- `-t 0` keeps the preview running until you stop it
- `--viewfinder-mode 2028:1520:8` uses the full field of view with 8-bit raw data, which is sufficient for focusing and needs less memory than the default 12-bit mode
- If the preview is terminated with `Killed` (the camera ran out of memory), also reduce the preview resolution and frame rate by adding `--viewfinder-width 1014 --viewfinder-height 760 --framerate 5`
- To check focus elsewhere in the field (e.g. near the edge), shift the first two values, for example `--roi 0.05,0.375,0.25,0.25` for the left edge

Turn the focus ring slowly until stars (at night) or fine distant details (during the day) are as small and sharp as possible. Then tighten the lock ring and verify that the focus did not shift.

**5. Stop the preview** with `Ctrl+C` and **start the capture service again**:

```bash
sudo systemctl start caelum
```

> **Important:** Do not forget to restart the capture service – the camera does not capture any images while it is stopped.

## Step 5: Initial Configuration

### Basic Imaging Parameters

1. **Exposure settings**:
   - Start with recommended defaults
   - Adjust based on light pollution levels
   - Night images typically 10-30 seconds
   - Day images 0.001-0.01 seconds

2. **Gain settings**:
   - Lower gain for dark skies (less noise)
   - Higher gain for light-polluted areas (if needed)

3. **Image format**:
   - Choose resolution and file format
   - Configure compression if needed

### Image Masking

Configure masking to exclude unwanted areas:

1. Navigate to mask editor in web interface
2. Draw masks over:
   - Tree branches or buildings
   - Light sources at horizon
   - Other obstructions
3. Save mask configuration

### Overlays and Metadata

Configure information overlays:

1. **Select overlay elements**:
   - Timestamp
   - Camera name/location
   - Temperature, humidity, pressure
   - Exposure settings
   - Star map/constellation lines (if available)

2. **Position overlays** on image
3. **Choose font size and color**
4. **Save overlay configuration**

### Archiving and Storage

Configure image archiving:

1. **Set archive location** (local storage or network)
2. **Configure retention policy** (how long to keep images)
3. **Enable time-lapse generation** if desired
4. **Configure upload** to external services (optional)

## Step 6: Hardware Control Configuration

Hardware control settings (dome heating, ventilation, anti-dew) are pre-configured from factory with optimal default values. You can verify and adjust these settings if needed for your specific environmental conditions.


## Maintenance Schedule

### Seasonally
- Clean dome and enclosure
- Review dome condition (fogging, dirt)
- Verify heating/ventilation operation
- Inspect mounting hardware
- Verify focus (refocus if needed)
- Check firmware updates

## Troubleshooting

If you run into any problems, please contact us at [info@astrometers.eu](mailto:info@astrometers.eu) or ask in [GitHub Discussions](https://github.com/orgs/AstroMeters/discussions).
