---
layout: post
title: Making the Seedling tool easier to assemble
date: 2026-12-25
category: Engineering
summary: Bench assembly feedback led to a reinforced servo mount, an open cable path and more room to secure the gearbox axle.
image: /assets/seedling-open-servo-cradle.png
image_alt: CAD render showing the revised open-sided servo cradle and its retaining screw.
---

Putting the first Seedling tool together revealed two areas where the printed design needed improvement. The swivel servo did not seat properly, and the screw holding the pinion axle was too short to comfortably secure its nut.

Both issues are important for a modular gardening robot whose tools need to be easy to assemble, repair and replace.

## Part 30 — a stronger, easier-to-fit servo cradle

The swivel servo rotates the syringe gearbox into position for planting. Its supporting arm was only 5 mm thick along the long bridge, and the original cradle did not fully accommodate the raised housing on our physical SG90 servo.

We measured the actual servo with calipers and redesigned the carrier around its mounting wings and housing.

- Increased the bridge thickness from 5 to 14 mm, retaining its 18 mm width.
- Added 3.6 mm guide grooves for the servo's 3 mm mounting wings.
- Opened the front around the raised gearbox housing.
- Left the cable-exit side open so the servo and its lead can slide into the cradle together.
- Replaced the two wing screws with one recessed M3 × 30 retaining screw.

## Part 33 — more room for the gearbox axle nut

![CAD render of the gearbox case with the circular axle nut recess]({{ '/assets/seedling-axle-nut-pocket.png' | relative_url }})

The pinion in the worm gearbox runs on an M4 axle screw. Our nominal 30 mm screw measured 29.8 mm below its head. The original case left only 2.58 mm of screw beyond the nut seat, making it difficult to engage the nut during assembly.

We deepened the 11 mm diameter nut recess from 3.2 to 5.7 mm and reinforced the surrounding material. The revised case provides **2.5 mm of additional screw reach**, for approximately 5.08 mm beyond the nut seat. It retains the existing rack path, axle alignment and cover interface.

## Checking the revised designs

| CAD check | Result |
| --- | --- |
| Gearbox rack travel | 25 positions across 24 mm, zero interference |
| Minimum rack-to-case clearance | 0.350 mm |
| Minimum pinion-to-case clearance | 0.298 mm |
| Servo cradle and gearbox swivel | 342 checks across 19 angular positions, zero interference |
| Minimum swivel clearance | 0.30 mm |

Both revised parts are included in the current print files and illustrated assembly instructions. The next prototype tests will establish whether the printed parts seat correctly, the axle nut grips securely and the servo cable stays clear throughout motion. In particular, the new keeper has only 2.15 mm of nominal thread engagement, which needs a physical retention check before loading the tool.

These are small changes prompted by working with the actual hardware. Each round of printing and assembly helps us improve the fit and serviceability of Spacefruit's interchangeable gardening tools.
