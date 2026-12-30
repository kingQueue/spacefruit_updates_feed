---
layout: post
title: Two custom circuit boards for Spacefruit
date: 2026-12-30
category: Engineering
summary: We routed the first custom circuit boards for the rover and detachable Seedling tool to make the robot easier to wire, service and expand.
image: /assets/spacefruit-base-pcb-r1.png
image_alt: KiCad rendering of the Spacefruit base controller PCB with the labeled motor and sensor connections.
image_in_body: true
---

As the mechanical prototype comes together, we’re turning our attention to the electronics that will make it move. A modular robot can quickly accumulate motor controllers, cables and connectors. The goal is to consolidate those functions into two circuit boards, one for the rover and one for the detachable Seedling tool.

## The base controller

<figure class="article-image">
  <img src="{{ '/assets/spacefruit-base-pcb-r1.png' | absolute_url }}" alt="Routed base PCB with the RP2040 and seven motor-driver positions" style="max-width:100%;height:auto">
  <figcaption>The proposed 100 × 90 mm base controller, with individual connections for wheel motors, arm actuators and sensors.</figcaption>
</figure>

The Raspberry Pi 5 will handle perception, task planning and navigation. An RP2040 on the new base board will handle the timing of the motors and read the feedback signals. Seven motor-driver channels are planned for the four wheels, shoulder, elbow and wrist, with additional connections for encoders, travel limits and auxiliary servos. A single USB connection links the board to the Pi.

## Electronics that travel with the tool

<figure class="article-image">
  <img src="{{ '/assets/spacefruit-seedling-pcb-r1.png' | absolute_url }}" alt="Routed Seedling tool PCB with the two servo connections, N20 motor connection and wrist interface" style="max-width:100%;height:auto">
  <figcaption>The compact 27 × 22 mm Seedling controller sits on the detachable tool's existing electronics tray.</figcaption>
</figure>

The Seedling attachment has its own microcontroller, two servo connections and a reversible motor driver for the N20 worm drive. The proposed wrist interface uses four concentric electrical contacts for power, return and two RS-485 data lines. Each tool can receive commands and return its status through that shared connection.

## From a layout to a prototype

Both four-layer boards now have routed copper and labeled hookups. KiCad reports zero unconnected connections and zero geometric design-rule violations. The next step is an electrical review of the power supply, current limits, thermal behavior and communication interfaces, including the actual current required by the servos and motors and the capacity of the wrist contacts.

The Gerber and assembly files are prepared for review. We’ll complete the electrical checks before ordering the boards and testing them on the physical robot.
