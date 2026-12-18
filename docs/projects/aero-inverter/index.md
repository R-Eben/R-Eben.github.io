---
layout: default
type: project
title: AERO Motor & Inverter
date: 2025-11-01
course: AERO Formula SAE Electric · Inverter project lead
summary: >-
  Setup and configuration of a Cascadia Motion PM100 inverter and Emrax 228 motor for UVM's
  Formula SAE Electric car: firmware, wiring harnesses, motor calibration,
  telemetry, and CAN control. Now leading setup of the team's new DTI HV-550 inverter.
thumbnail: /projects/aero-inverter/thumbnail.png 
permalink: /projects/aero-inverter/
---

AERO (the Alternative Energy Racing Organization) is UVM's Formula SAE Electric team. I joined at the end of the fall 2025 semester and went straight to work on the drivetrain: getting a Cascadia Motion PM100 inverter to drive an Emrax 228 medium voltage motor. In 2026 the team got the car's wheels spinning for competition for the first time since before the pandemic. For the 2026–27 season I am leading the inverter project, and am in the process of setting up and configuring the team's new inverter, a DTI HV-550, with our existing motor. I will also be helping with the construction of the new battery pack for this year, as well as a new active precharge circuit.

<figure>
  <video controls preload="metadata" playsinline>
    <source src="first_motor_spin.mp4" type="video/mp4">
  </video>
  <figcaption>The motor's first spin on the PM100. The reactions show how much of a milestone this was for the team!</figcaption>
</figure>

## What I worked on

My first job was getting the PM100 to work at all, which was especially difficult as no one on the team knew how to set up or use the inverter. Everyone who had worked with it had left, without leaving much documentation behind. The PM100 ships with firmware builds for different groups of motors, and ours needed a different build than the one installed. That first successful connection to the inverter was actually one of the biggest breakthroughs for me last season, made harder by not having a proper RS-232 to USB adapter cable to connect to it. Until we did, the inverter was basically a black box, neither receiving nor transmitting any signals we could use for troubleshooting. Alongside that, I helped build the wiring harnesses that connect the inverter to the rest of the car.

Once the inverter was running, the motor needed to be calibrated. Before a permanent-magnet motor can be driven well, the inverter needs to know exactly where the rotor's magnets are relative to the resolver, the sensor that reports shaft angle. On the PM100 this is done manually, by spinning the motor up to a high speed and measuring the back-EMF it produces as it coasts back down. The inverter calculates the angle between the back-EMF and the resolver reading, and calibration means adjusting its Gamma Adjust parameter until that angle reads 90°. For most of our testing the inverter was plugged into my laptop, and while the motor ran I monitored its live telemetry, including input voltage, phase voltages, VSM states, relay pin outputs, and fault codes, to make sure everything was running safely and as expected.

Early tests ran the inverter in analog mode, where a simple voltage sets the torque request. To integrate it with the rest of the car, we switched to CAN mode, where torque commands and status information travel as messages on the car's CAN bus. I helped configure the messages going to and from the inverter, which was harder than expected because of an issue with oversaturation of the CAN line. Additionally, I made sure to write improved documentation for the inverter setup and motor calibration, to make the process much easier for future members.

<figure>
  <video controls preload="metadata" playsinline>
    <source src="wheels_spinning.mp4" type="video/mp4">
  </video>
  <figcaption>The car's wheels spinning under power at the 2026 competition.</figcaption>
</figure>

The DTI HV-550 arrived in early December 2026, and setting it up has been much smoother and easier than the PM100, partly as a result of our experience, but also due to a much better CAN software tool provided by DTI. Connection was made immediately, and firmware was quickly updated. By the end of the day it arrived, we were able to get it talking over CAN to an ESP32, matching how it will actually function in the car.
