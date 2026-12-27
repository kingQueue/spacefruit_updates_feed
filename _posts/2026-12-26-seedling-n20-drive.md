---
layout: post
title: Why we switched the Seedling worm drive to an N20 motor
date: 2026-12-26
category: Engineering
summary: The Seedling tool needs 25 mm of plunger travel. A small geared motor lets us drive the worm directly and leave the servo horn out of the assembly.
image: /assets/seedling-n20-drive.png
image_alt: CAD view of the teal worm drive and cradle, orange N20 motor and gray retaining cap, with the gearbox case hidden.
image_in_body: true
---

Our Seedling tool has two jobs that call for very different kinds of motion. A swivel servo points the syringe where we want it. A second drive moves the plunger in and out. We’re keeping the swivel servo and changing what drives the plunger.

## A half turn only gets us 5 mm

The plunger needs to travel 25 mm. In our gearbox, the worm turns a pinion, and the pinion moves a straight toothed rack attached to the plunger. It takes about **2.39 turns of the worm** to move the rack the full distance. The 180° servo we had on the bench could only move it about 5.2 mm.

A continuous-rotation servo could make those turns. The tricky part was connecting it to the worm. The mounting holes on the cross-shaped servo horn sit away from the center. A screw in one of those holes travels in a circle, so we’d still need a coupling to keep the worm centered.

<figure class="article-image">
  <img src="{{ page.image | absolute_url }}" alt="{{ page.image_alt | escape }}" style="max-width:100%;height:auto">
  <figcaption>The orange motor drives the teal worm through the short hub between them. We’ve hidden the gearbox case so you can see the connection.</figcaption>
</figure>

## A shaft that fits directly into the worm

We chose a Greartisan 6 V, 39 RPM N20 geared DC motor. Its shaft has one flat side. We gave the worm a matching D-shaped socket so the shaft can slide straight in and the flat can transmit the turning force.

That changed three printed parts. **Part 35** is the worm with the socket built in. **Part 41** holds the motor in line with the worm. **Part 42** is a removable cap held by two recessed M3 screws. We kept the existing gearbox case and cover.

## What we still need to test

We checked the mechanism in FreeCAD at 1 mm intervals through the 25 mm stroke. We found no solid overlaps at those positions. The next step is to check the fit of the actual shaft, measure how much play there is when the drive reverses, and see whether the motor can move a loaded syringe through the full stroke. We also need to set travel limits so the motor stops before the plunger reaches either end.
