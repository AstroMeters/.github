---
layout: post
title: "A free ceilometer for Prague and a New Year's Eve celebration"
description: "Since December 2026 a laser on the Žižkov TV tower shines into the sky over Prague. I used its beam and an AMASC01 camera to measure the height of the clouds on New Year's Eve."
keywords: "ceilometer, cloud base height, Žižkov tower laser, light pollution, Prague, timelapse, all-sky camera, star calibration, AMASC01, Caelum, AstroMeters"
date: 2027-01-01
author: Roman Dvořák
lang: en
subtitle: "Measuring the cloud base with the Žižkov tower laser and an AMASC01 camera"
image: /images/blog/2026-12-31-prague-ceilometer/two-cloud-layers.webp
hero_image: /images/blog/2026-12-31-prague-ceilometer/hero.webp
hero_darken: true
hero_height: is-medium
tags:
  - AMASC01
  - all-sky-camera
  - clouds
  - ceilometer
  - light-pollution
  - timelapse
  - Prague
---

# A free ceilometer for Prague and a New Year's Eve celebration

What else to do on New Year's Eve than an experiment? A few years ago I measured the [optical spectra of fireworks](/blog/fireworks-optical-spectra/). This time I came up with a giant Prague ceilometer.

Since the beginning of December, a laser has been shining into the sky from the Žižkov TV tower. It runs every night until midnight, and the operator plans to keep it on all year round. The installation is called [Paprsek míru](https://ct24.ceskatelevize.cz/clanek/regiony/hlavni-mesto-praha/misto-modre-zelena-kritizovany-laser-na-prazske-zizkovske-vezi-opet-zacal-svitit-380812) (Beam of Peace) and consists of [twelve lasers](https://prazska.drbna.cz/spolecnost/909641-zelena-barva-laseru-na-zizkovske-vezi-je-pry-nezavadna-naprosty-nesmysl-rikaji-odbornici.html).

I enjoy astronomy and I care about what happens around it. Prague has enough light in its sky already, without anyone sending more of it up there on purpose.

<figure>
  <img
    src="/images/blog/2026-12-31-prague-ceilometer/two-cloud-layers.webp"
    alt="Night view of Prague with the green laser beam hitting two cloud layers, at 690 m and 5500 m"
    style="width: 100%; height: auto; border-radius: 6px;"
  />
  <figcaption class="has-text-grey is-size-7 mt-2">
    The beam lights up two cloud layers at once: low clouds at about 690 m and high clouds at about 5.5 km.
  </figcaption>
</figure>

I am not alone. More than 6,700 people have signed a [petition to end the operation](https://www.petice.com/petice_za_ukoneni_provozu_laseru_na_zikovske_vezi), and the Czech Astronomical Society supports it. Ornithologists warn that strong light attracts migrating birds, which then crash into buildings. The mayors of Prague and of the Prague 3 district have both [asked for the laser to be switched off](https://www.seznamzpravy.cz/clanek/domaci-zivot-v-cesku-paprsek-nad-zizkovem-dal-budi-kritiku-politici-vyzyvaji-k-jeho-vypnuti-323969).

The [statement of the Institute of Light Hygiene and Light Ecology](https://svetelneznecisteni.cz/wp-content/uploads/2026/12/ISHSE_zizkov12__2026.pdf) (ISHSE, in Czech) from 22 December covers this in detail. The institute strongly disagrees with daily operation and wants it suspended until someone independent assesses the impact. It also mentions a similar installation in New York, where the light beams changed the behaviour of migrating birds up to an altitude of four kilometres.

The operator switched the laser off over Christmas and turned it back on on 28 December. It is now green instead of blue. For light pollution, that changes nothing important.

I will be very glad if you join the petition. And until this is resolved, I tried to get at least something useful out of the beam.

{% include youtube.html video="vNjvfjmZwRI" %}

## Prague got a ceilometer

A ceilometer is an instrument that measures the height of the cloud base. It is used mainly by meteorologists, airports and similar organisations. Today's ceilometers send short laser pulses upwards and measure how long the light takes to come back.

The older method was even simpler. A searchlight pointed straight up, and an observer some distance away measured the angle at which they saw the spot on the cloud. The height followed from the distance and the angle.

The Žižkov tower now does exactly the first half of that. Anyone who can see it can do the second half.

## What I measured on New Year's Eve

My camera was south-east of the tower, about 5 km away. From 21:00 CET to 3:14 in the morning it saved one RAW image every 30 seconds.

<figure>
  <img
    src="/images/blog/2026-12-31-prague-ceilometer/time-height-plot.webp"
    alt="Time-height plot of the laser beam: high clouds between 5 and 6 km, low clouds around 1.3 km"
    style="width: 100%; height: auto;"
    loading="lazy"
  />
  <figcaption class="has-text-grey is-size-7 mt-2">
    Time-height plot of the laser beam. The brighter the colour, the stronger the green light at that height. White dots mark the detected cloud base.
  </figcaption>
</figure>

## How to get the cloud height from a photo

You need two things: the distance to the tower, and the angle at which you see the point where the beam enters the cloud. The height is then simple trigonometry.

The angle is the tricky part with a wide-angle lens, because the lens distorts the image. So I calibrated it on the stars. In cloudless images from the same night I found 1,498 star positions and compared them with where the stars should be. The typical deviation was 0.7 pixels, which is a good result.

I calculated the path of the beam only from the coordinates of the camera and the tower. In the image it matched the real beam to about one pixel, which is a nice check that the calibration is right.

<figure>
  <img
    src="/images/blog/2026-12-31-prague-ceilometer/star-calibration.webp"
    alt="Calibration image with matched stars circled, an azimuth and elevation grid, and the calculated path of the laser beam"
    style="width: 100%; height: auto;"
    loading="lazy"
  />
  <figcaption class="has-text-grey is-size-7 mt-2">
    Calibration check on a cloudless image. Green circles are stars found where they should be, red ones were not found. The green line is the calculated path of the beam.
  </figcaption>
</figure>

## Update: the next evening, up to 9 km

On New Year's Eve the beam left the picture at about 6 km. So on 1 January I swapped the lens for a 1.9 mm fisheye lens and repeated the measurement. This time I could follow the beam up to 9 km, from 17:00 until the laser went off at 23:56 CET.

<figure>
  <img
    src="/images/blog/2026-12-31-prague-ceilometer/two-layers-fisheye-2027-01-01.webp"
    alt="Fisheye view of Prague at night with the laser beam and two cloud layers, at 3140 m and 6000 m"
    style="width: 100%; height: auto; border-radius: 6px;"
    loading="lazy"
  />
  <figcaption class="has-text-grey is-size-7 mt-2">
    18:45 CET. The beam passes through a thin cloud at about 3.1 km and lights up a second layer at 6 km.
  </figcaption>
</figure>

It was a good evening for it. The clouds started at around 6 km, dropped to 3.5 km, rose again, and then a low layer came in. By 22:30 its base was below 500 m. Around 23:30 the low cloud opened for a few minutes and the beam reached 6 km again.

<figure>
  <img
    src="/images/blog/2026-12-31-prague-ceilometer/time-height-plot-2027-01-01.webp"
    alt="Time-height plot of the laser beam on 1 January 2027, with the cloud base falling from above 6 km to below 500 m"
    style="width: 100%; height: auto;"
    loading="lazy"
  />
  <figcaption class="has-text-grey is-size-7 mt-2">
    Time-height plot for 1 January 2027. White dots mark the cloud base, pink dots a second layer. Short gaps are interpolated.
  </figcaption>
</figure>

A new lens needs a new calibration, and the sky was cloudy for most of the evening. Luckily, a few gaps stayed open at dusk. Sixteen stars, including Vega, Deneb and Altair, were enough. The typical deviation was 0.6 pixels.

<figure>
  <img
    src="/images/blog/2026-12-31-prague-ceilometer/star-calibration-fisheye-2027-01-01.webp"
    alt="Fisheye calibration image at dusk with circled stars, an azimuth and elevation grid, and the calculated path of the laser beam"
    style="width: 100%; height: auto;"
    loading="lazy"
  />
  <figcaption class="has-text-grey is-size-7 mt-2">
    Calibration of the fisheye lens at dusk. The bright spot of the laser on the cloud lies exactly on the calculated path of the beam.
  </figcaption>
</figure>

## I would rather not have it

The measurement worked out nicely and I had fun with it. But the height of the clouds can also be measured by an instrument that does not light up the sky over the whole city. For a darker sky over Prague, I would gladly give this free ceilometer back.

The images were taken by an [AstroMeters AMASC01](/products/AMASC01/) camera running the [Caelum](https://caelum.astrometers.eu/) software.
