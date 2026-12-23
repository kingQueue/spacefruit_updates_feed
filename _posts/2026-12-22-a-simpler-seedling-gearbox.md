---
layout: post
title: A simpler gearbox for the Seedling tool
date: 2026-12-22
category: Engineering
summary: Combining two printed parts into one, closing the gearbox seam, and improving clearance for the seed dispenser.
image: /assets/seedling-gearbox-cover.png
image_alt: CAD render of the integrated gearbox cover and barrel bridge fitted to the gearbox case.
---

The Seedling attachment is designed to pick up and dispense individual seeds with a syringe. Its compact worm drive turns a pinion that moves a rack and presses or retracts the syringe plunger.

During the latest CAD revision, we combined the gearbox cover and the syringe barrel bridge into a single printable component. The new cover, part 40, incorporates the former part 43. It closes the perimeter gap where the cover meets the gearbox case and retains the existing gear, rack and syringe mounting interfaces.

## What changed

- One integrated cover and barrel support replaces two separate printed pieces.
- The cover's seating surfaces align with the existing gearbox case.
- The internal worm pocket has more clearance, while measured structural walls retain at least 3 mm of material.
- The current assembly booklet and parts map reflect the consolidated part.

## CAD verification

The revised cover was checked against every millimeter of the modeled 24 mm rack travel, with zero solid intersections in the sampled positions.

| Moving component | Minimum measured cover clearance |
| --- | ---: |
| Worm drive | 0.313 mm |
| Pinion | 0.298 mm |
| Rack | 0.391 mm |

The 90-degree tool swivel was also checked in CAD. The next step is to print the revised cover and test the assembled mechanism by hand before applying motor power. Physical fit, torque, wear and reliability are still to be validated.
