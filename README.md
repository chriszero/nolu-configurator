# Nolu Bars configurator

Plan a pattern of Shelly Nolu Bars by drag and drop and read off the drill holes, rail directions and drill jig steps for the matching 3D-printed wall rail.

- Set the number of bars, one Shelly set has 9. You can plan up to 256, the limit in the Shelly app, but the rated power only covers about 9.
- One file, `index.html`. No server, no tracking, no external scripts.
- Click any free end to make it the start. All holes are measured from hole 1.
- The pattern is stored in the page address, so you can bookmark or share it.

## Print files

- [`3mf/nolu_plate_4_sets.3mf`](3mf/nolu_plate_4_sets.3mf): four wall rails and four washers on one plate (222 x 178 mm)
- [`3mf/nolu_drill_jig.3mf`](3mf/nolu_drill_jig.3mf): drill jig with A and B holes (234 mm long)

PETG, 4 walls, no supports. Print one rail first and test it on your bar.

## Change the parts

[`cad`](cad) has the parametric sources with a table of what to change, [`step`](step) the rail and washer for other CAD programs.

## Before you drill

The configurator starts with bars of 300 x 45 mm and the rail's main hole 132 mm from the end marked IN. You can change these under "Bar and rail sizes". Check the hole spacing on two real bars before you drill.

Unofficial, not made or endorsed by Shelly. Made with the help of AI (Claude).

## License

The configurator (`index.html`) is under the [MIT License](LICENSE). It does not cover the printed parts in `3mf`, `step` and `cad`.
