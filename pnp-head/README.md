# MPCNC pick and place head + LensNode camera + LED lighting

Bolts onto `universal_tool-mount_plate_for_mpcnc_v2.stl`.

![Preview](apercu.png)

## Parts to print (1 of each)

| File (`stl/`) | Purpose |
| --- | --- |
| `support_tete_nema8` | Bracket for a hollow-shaft NEMA 8 motor (`support_tete_nema11` variant available) |
| `support_camera` | Holds the LensNode board, ±5 mm height adjustment |
| `porte_capteur` | Holds the sensor module and the LED board, ±5 mm adjustment |
| `bride_capteur` | Clamps the sensor in its pocket |

PETG, 4 perimeters, 40% infill. The STL files are already oriented and need no supports.
`porte_capteur` prints standing up: add a brim.

## Hardware

- Plate: 8 x M4x20 socket head screws + nuts
- Motor: 4 x M2x6 (NEMA 8)
- Camera bracket: 4 x M3x16 + nuts
- LensNode board: 4 x M3x10, screwed directly into the plastic
- Sensor holder: 2 x M3x8 + nuts (no longer: the LED board sits right underneath)
- Sensor clamp: 2 x M2x6, screwed directly into the plastic (no longer)
- LED board: 2 x M3x8, screwed directly into the plastic

## Assembly

1. Bolt the motor bracket to the 4 lower rows of the plate, before fitting the motor.
2. Fit the motor in the bracket, shaft down, with the screws coming from below.
3. Screw on the LensNode board: USB at the top, FPC connector at the bottom.
4. Slide the camera bracket over both sides of the motor bracket and bolt it in place.
5. Place the sensor lens down, with a little foam under the clamp.
   The flex exits from the top, towards the back, up to the LensNode FPC connector.
6. Bolt the sensor holder to the base of the camera bracket.
7. Screw the LED board under the sensor holder, LEDs facing down, using its two front
   holes. J5 ends up at the rear left; the third hole stays unused.
8. Connect J5 on the LED board to J5 on the LensNode with a straight (1 to 1) 6-pin
   JST-SH cable.

Nominal nozzle to camera offset: X = 0, Y = +42 mm (37 to 47 mm). Calibrate it in
OpenPnP. The sensor holder can no longer be reversed: the LED board would hit the bracket.

## LED board

- `leds/` board, 46 x 46 mm, mounted flush against the sensor holder so that its 8 mm
  hole does not crop the image.
- Its slot is not used in this assembly: the flex runs above the board.
- Lowest point: 9.6 mm below the motor bracket (J5 and screw heads), 5 mm more or less
  depending on the camera bracket height. The nozzle tip must reach lower than that, with
  a margin greater than the height of the components already placed.

## OV5640 sensor

- 9 x 9 mm pocket, for an 8.5 x 8.5 mm module.
- Leave JP1 open on the LensNode (CAM_DVDD ≈ 1.5 V).
- Check close-range focus before final assembly.

## Making changes

Edit the STEP files in `step/` with any CAD tool (Fusion, FreeCAD, etc.), then export new STL files.

## License

Printed parts: [CERN-OHL-S-2.0](../LICENSE). Documentation: [CC-BY-4.0](../LICENSES/CC-BY-4.0.txt).
