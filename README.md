# Hexacopter: ZD960 Carbon Frame, Pixhawk 6C PRO

Freelance contract build for a client. A heavy-lift hexacopter built on a 960 mm full-carbon frame with a Pixhawk 6C PRO flight controller running **ArduPilot (ArduCopter)**. I built it solo:
- assembled and wired it,
- flashed and configured the firmware in Mission Planner,
- tuned it for altitude-hold, GPS-hold, Loiter and waypoint flight,
- wrote an operator manual for it.

<p align="center">
  <img src="docs/images/takeoff_and_hover.gif" width="240">
  <img src="docs/images/hexacopter_ground.jpg" width="330">
</p>

Full flight clip: [`docs/video/hexacopter_flight.mp4`](docs/video/hexacopter_flight.mp4)

## My work (solo build, delivered to the client)

- **Assembly:** built the ZD960 carbon fibre frame (arms, centre plates, landing gear) and mounted the electronics.
- **Wiring:** soldered every power and signal connection: ESCs to the power distribution, the PM02 power module, and the motor leads.
- **Firmware:** flashed ArduPilot (ArduCopter) onto the Pixhawk 6C PRO, which ships with PX4.
- **Motor setup:** configured the motor outputs and checked each motor's position and spin direction against the hexacopter motor layout, swapping leads where needed.
- **Compass calibration:** done in Mission Planner.
- **Flight modes:** set up and flight-tested **AltHold** (barometer altitude hold), **Loiter** and GPS position hold.
- **Waypoint debugging:** found and fixed the copter descending too fast during waypoint missions by tuning the descent behaviour in the autopilot parameters.

## Components

All parts come from the Rctosky **ZD960 6C PRO M10** kit, in the **915 MHz / 500 mW** telemetry configuration:

| Component | Qty | Details |
|---|---|---|
| **ZD960 frame** | 1 | Full carbon fibre hexa-rotor frame, 960 mm wheelbase, with landing gear |
| **Pixhawk 6C PRO** flight controller | 1 | FMUv6C standard. STM32H743 (Cortex-M7, 480 MHz, 2 MB flash, 1 MB RAM) main processor plus STM32F103 I/O processor. Sensors: ICM-42688-P and BMI055 IMUs (temperature-controlled, vibration-isolated), IST8310 magnetometer, MS5611 barometer. Built-in buzzer and RGB LED, plastic case |
| **D4114 400KV** brushless motors | 6 | |
| **BLHeli 40A** brushless ESCs | 6 | Multicopter firmware, up to 621 Hz throttle signal, twisted signal leads |
| **1755 carbon fibre propellers** | 3 pairs | 17 × 5.5 in, 3K Toray carbon, three-hole mount, CW/CCW pairs |
| **M10 GPS** | 1 | u-blox M10, concurrent GPS / Galileo / GLONASS / BeiDou, built-in IST8310 compass, 25 × 25 mm patch antenna, backup battery |
| **GPS holder** | 1 | Folding mast mount |
| **PM02 power module** | 1 | Voltage/current sensing and FC power, supports up to 12S |
| **Radio Telemetry V6** | 1 pair | 915 MHz, 500 mW, air + ground link to Mission Planner |
| **PWM module** | 2 | |
| **I2C expansion board** | 1 | |
| **RGB LED module** | 1 | |
| **Safety button** | 1 | |
| **4 GB TF card** | 1 | Flight logs |
| **Shock absorber** | 1 | Anti-vibration mount for the flight controller |

Radio: **RadioLink AT9S Pro** transmitter with its paired receiver (not part of the kit).

## System overview

```
Battery ──► PM02 power module ──► Pixhawk 6C PRO (power + V/I sensing)
   └──► power distribution ──► 6 × BLHeli 40A ESC ──► 6 × D4114 400KV + 17" props

Pixhawk 6C PRO
  ├─ PWM outputs ──► 6 × ESC signal (hexa layout)
  ├─ GPS port ──► M10 GPS + IST8310 compass (on mast)
  ├─ TELEM port ──► Radio Telemetry V6 (915 MHz) ◄──► Mission Planner (ground station)
  ├─ RC input ──► RC receiver
  ├─ I2C ──► expansion board ──► RGB LED module
  └─ Safety button, TF card (logging)
```

## Transmitter setup (RadioLink AT9S Pro)

| Control | Function |
|---|---|
| Switch (left) | Safety arming. UP = disarmed (motors locked), DOWN = armed |
| 3-position switch (right) | Flight mode. UP = **AltHold**, MIDDLE = **GPS position hold**, DOWN = **Loiter** |
| Left stick | Throttle (vertical), yaw (horizontal) |
| Right stick | Pitch (vertical), roll (horizontal) |

Ground station link: the 915 MHz telemetry radio connects to Mission Planner at 57600 baud for live GPS fix, battery, attitude and flight-mode monitoring.

## Operator manual

I wrote [`docs/manual/Hexacopter_Operator_Manual.pdf`](docs/manual/Hexacopter_Operator_Manual.pdf) for anyone flying the aircraft. It covers:

- **Safety rules.**
- **Transmitter control reference.**
- **Pre-flight and takeoff procedure:** arm unfolding, battery connection, 3D GPS fix check, safety switch, throttle-down arming, mode selection.
- **Mission Planner telemetry setup.**
- **GPS troubleshooting table:** obstruction, loose cable, cold start, `GPS_TYPE`, EMI from ESCs and power wiring, GPS firmware.

## Flight testing

<p align="center">
  <img src="docs/images/flight_hover.jpg" width="32%">
  <img src="docs/images/flight_low_pass.jpg" width="32%">
  <img src="docs/images/flight_overhead.jpg" width="32%">
</p>

The flight video shows the hexacopter taking off from the test area, holding a steady hover, and making passes overhead.

## Repository layout

```
docs/manual/   operator manual (PDF)
docs/images/   photos, flight stills, takeoff GIF
docs/video/    flight clip
```
