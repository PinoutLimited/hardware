# Altruist-2 Pro — enclosure v0.1 (DRAFT)

> **Draft, not tested as a whole.** This is a work-in-progress snapshot of the outdoor
> Altruist-2 Pro enclosure. It has not been printed and assembled as a complete device,
> the sensor carrier boards do not exist yet, and dimensions will change.
> Do not print it expecting a working device.

Outdoor station for a wall or a pole. Two bays behind removable front panels:
dust sensors on the left, gas sensors in slide-in cartridges on the right, the main
board in a closed bay behind the cartridge shelf. Air enters through louvres
(Stevenson-screen style) and is pulled past the sensors by a 40 mm fan.

![Inside, front panels removed](preview-inside.jpg)

![Outside, left panel off](preview-outside.jpg)

The outside render is from the previous iteration (same housing, frame and panels;
in v0.1 the M16 cable gland sits under the main board bay).

## What is supposed to go inside

| Where | What |
|-------|------|
| Left bay | SDS011 (PM2.5/PM10), SPS30 (second dust sensor), heater 90×22 mm in a duct that warms incoming air |
| Left bay floor | MEMS microphone, port facing down, IP67 acoustic membrane outside |
| Right bay, cartridge shelf | O3 and SO2 (SPEC 3SP), CO/NO2 (SGX MiCS-4514), climate cartridge (BME280: T/RH/P) |
| Right bay | 40×10 mm fan, DIY expansion cell with a bottom lid |
| Main board bay (19 mm) | Heltec LoRa32 v4, RJ45, SMA antenna, power jack |

The cartridge shelf has slots every 12 mm; the free space below the three gas
cartridges is reserved for more sensors.

## Parts

| File | Qty | Notes |
|------|-----|-------|
| STL/Housing.stl | 1 | 272 mm wide with the louvres: needs a 350 mm bed (H2D) |
| STL/Front_frame.stl | 1 | screws to the housing, M3 countersunk |
| STL/Panel_L.stl, STL/Panel_R.stl | 1 each | clip on ("put on and lower"), released with a Ø1.5 pin from below |
| STL/Wall_plate.stl | 1 | 45° rails, 4 wall screws, slots for pole clamps |
| STL/Gas_rack.stl | 1 | cartridge shelf and main board bay wall |
| STL/Cart_*.stl, STL/Cart_*_lid.stl | 4 + 4 | sensor cartridges: O3, SO2, COx, Climate |
| STL/Chassis_L.stl | 1 | left bay plate for the dust sensors |
| STL/Heater_tray.stl, STL/Heater_lid.stl | 1 each | heater duct |
| STL/DIY_lid.stl | 1 | bottom lid of the DIY cell |
| Altruist-2_Pro_v0.1.f3d | — | Fusion source |
| Altruist-2_Pro_v0.1.step | — | STEP of the assembly |

Bought: M3 and M2 screws, M3 heat-set inserts, M16 cable gland, IP67 acoustic membrane.
No magnets and no gaskets by design: rain protection comes from the panel skirts and
the drip edge on the frame.

## Status and open questions

- Printed so far: panels of an earlier iteration (ABS, H2D) and a clip test coupon.
  The clip fit and force are not confirmed yet.
- Microphone position is not final (left bay floor, front frame, or under the housing).
- The heater duct outlet for the SPS30 inlet waits for the sensor orientation.
- Carrier boards for the cartridges are placeholders (no PCB files yet).
- Assembly paths were checked for collisions in CAD only.
