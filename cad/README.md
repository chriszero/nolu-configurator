# CAD sources

The parts are written in Partdown, the text format of 3D Builds in Claude. Give a file to Claude, ask it to open the part as a 3D Build, and change the values there. FreeCAD, Fusion and others cannot read it, use the files in [`../step`](../step) for those.

Every size you may want to change is a `param` line at the top of the file, with its allowed range:

```text
param beam = 2.1 mm in 1.2..2.3 mm "Holding force: spring thickness"
```

| I want to ... | File | Parameter |
|---|---|---|
| hold harder or softer | `rail` | `beam`, then `grip` |
| fit other openings on the back | `rail` | `rim_gap`, `win`, `hook_w`, `guide_w`, `reach` |
| move the screw hole | `rail` and `drill_jig` | `screw_y`, same value in both |
| use another screw | `rail` and `washer` | `screw_d`, and `hole_d`, `head_d` |
| get more or less adjustment | `rail` | `travel` |
| change the distance to the wall | `rail` | `base` |
| match other bar sizes | `drill_jig` | `bar_length`, `bar_width`, `rail_middle` |
| use a thicker nail or pencil | `drill_jig` | `tip` |

The drill jig works out its hole spacing and the A and B offset from the bar size and `screw_y`. After such a change, open "Bar and rail sizes" in the configurator and enter the same sizes. The screw hole there is `rail_middle - screw_y`, 132 mm by default.

With the default bar, `screw_y` above about 22.5 mm puts holes A and B too close together. Then mark the holes with the values from the configurator.

Every parameter was built at both ends of its range. Only the default sizes have been printed, so print one rail and test it before you make a full set.
