# VaneX baffle generator

Computes the vanes of a stray light baffle for hobby telescopes and exports them as one connected, 3D-printable STEP file.

**Use it:** download `VaneX_baffle_generator.html` and open it in a browser. It runs offline and nothing is uploaded.

- Mirror baffle (round tube) and sensor baffle (rectangular sensor at prime focus)
- 3D view of the printed part, plots of the vane layout and a light check
- Inputs for optics, margins, wall thickness, edge taper and the connection between the vanes

`Straylight_Baffle_vane_calculator_v1_3.mlx` is the original MATLAB live script. The HTML program works in mm instead of cm and corrects two errors in the script: the sensor vanes were half as tall as needed, and a `margin2` of 0.3 cm or more could give negative vane positions.

The performance has been ray traced, not yet measured on a printed part.

## License

© 2025 Frederik Hasselmann, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This replaces the older license note (BY 3.0 NC-ND) inside the MATLAB script. Based on the lecture "Adding vanes to baffles" by Mary G. Turner. The HTML file includes [Open CASCADE Technology](https://dev.opencascade.org) (LGPL 2.1 with exception, via [replicad-opencascadejs](https://www.npmjs.com/package/replicad-opencascadejs)) and [three.js](https://threejs.org) (MIT).
