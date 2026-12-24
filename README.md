# Adjustable Bicycle Pedal Hook Stand

A height-adjustable stand for bikes without a kickstand. It supports the bike by the pedal arm and is ideal for garage storage.

![Stand holding up a bike by its pedal arm](Photos/IMG_2738.jpeg)

## The problem

Many bikes have no kickstand, and a fixed-height stand only fits some of them. This one screws up or down to suit the bike.

## How to use it

1. Turn the pedal to slightly behind its bottom position.
2. Screw the cradle up or down to match the height of the pedal arm.
3. Lean the pedal arm into the cradle.

## Sizes

| Version | Base diameter | Stem height | Good for |
|---|---|---|---|
| Small | 175 mm | 70 mm | Smaller print beds |
| Standard | 200 mm | 70 mm | Most bikes |
| Large | 220 mm | 80 mm | Large or heavy bikes |

I use the Large version for a 60 lb e-bike.

## Files

- `STL/`: every size, as separate base and cradle files or both together. Unzip the `.stl.gz` files before slicing.
- `SCAD/bikeStand.scad`: the customizable source
- `SCAD/bikeStand.json`: presets for the three sizes

## Customize it

Open `SCAD/bikeStand.scad` in [OpenSCAD](https://openscad.org/) and pick a preset in the Customizer panel. The settings you are most likely to change:

- `BASE_DIA`: base diameter
- `STEM_HEIGHT`: stem height, which also sets the thread length
- `CRADLE_X`, `CRADLE_Y`, `CRADLE_Z`: cradle size, for thicker pedal arms
- `CRADLE_SLOT_WIDTH`: width of the slot in the cradle

## Print settings

| Setting | Value |
|---|---|
| Material | PLA |
| Layer height | 0.2 mm |
| Walls | 6 |
| Top/bottom layers | 5 |
| Infill | 15% grid |
| Supports | None |

If you add the optional nut below the cradle (`CRADLE_NUT_THICK` above 0), it will need supports. All three presets leave it off.

## Credits

Threads use Ryan A. Colyer's [public domain (CC0) screw library](https://www.thingiverse.com/thing:1686322).

## License

[CC BY-NC-SA 4.0](LICENSE)
