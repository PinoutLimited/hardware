# Altruist Insight — wall enclosure without screen (in progress)

Wall-mounted version of the Insight enclosure for a board without the e-ink screen.
The device hangs upside down in a wall frame: USB-C at the bottom, CO2 sensor facing the room.
The frame fits over a standard wall junction box or sticks to a flat wall.

![Device in the wall frame](preview.png)

![Wall frame](preview-wall-frame.png)

## What changed from Enclosure_v1

- **Front_Part**: the screen window and the glass pocket are closed. This side faces the wall.
- **Middle_Frame**: the bumper and the clear LED ring are one part. Four 10 × 3.6 mm windows
  over the board LEDs (bottom left when mounted) let the light out.
- **Back_Part**: no button windows (no buttons without a screen), no desktop leg bosses.
  Embossed "sensors.social" and "Altruist" lettering. The Ø3 mm reboot hole stays.
- **CO2_Cap**: separate square cap over the SCD41, 8 side slots. Snaps into the Back_Part
  with 4 split pins.
- **Wall_Frame**: new. Screw holes Ø4.2 mm, countersunk to Ø8.5: one on the centre line and two
  at ±30.15 mm, which fits both 60 mm (EU) and 60.3 mm (UK) junction box screws. On the wall side,
  two 20 mm wide, 0.4 mm deep pads for 3M Command strips (19 mm), so the strip stands proud of
  the frame. The device slides in from the top.
- Button caps, the leg and its screws from v1 are not used.

## Parts

| File | Qty | Notes |
|------|-----|-------|
| Front_Part.stl | 1 | |
| Middle_Frame.stl | 1 | tree supports from the build plate only, under the screw corners and the loops |
| Back_Part.stl | 1 | outer side down |
| CO2_Cap.stl | 1 | top down, no supports |
| Wall_Frame.stl | 1 | |
| ../Enclosure_v1/STL/Clear_USB_Port_Cover.stl | 1 | clear USB-C insert, from v1 |
| Altruist_Insight_wall.f3d | — | Fusion source: device |
| Altruist_Insight_wall_frame.f3d | — | Fusion source: wall frame |

Bought: 4 × M2 pan-head self-tapping screws, about 6 mm, at the corners (as in v1).
Wall: 2–3 countersunk screws into the junction box, or 2 × 3M Command strips.

## Assembly

1. Board into the Front_Part pocket, components up. The board is wider than the Middle_Frame
   opening, so it goes in first.
2. Middle_Frame on top; 4 × M2 screws through the corners and the board.
3. Snap the Back_Part into the Middle_Frame, then press the CO2_Cap into the Back_Part.
4. Screw or stick the Wall_Frame to the wall, slide the device in from the top, USB-C down.

## Status

Printed and assembled on 4–7.12.2026 (PLA Basic, Bambu H2D and X1C): all parts fit, the
Middle_Frame prints clean with supports, the 3M strips fit the Wall_Frame pads.
The clear USB-C insert from v1 fits.
