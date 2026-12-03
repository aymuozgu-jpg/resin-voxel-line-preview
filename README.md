# Voxel & Layer Line Analyzer – resin voxel line and layer line preview

**See voxel lines (pixel stair stepping) and layer lines on your STL before you resin print – and orient the model so they end up where they don't matter.**

👉 **Open the tool:** https://aymuozgu-jpg.github.io/resin-voxel-line-preview/

![Voxel & Layer Line Analyzer – green/yellow/red visibility map of voxel lines and layer lines on a 3D model](og-image.png)

A free, browser-based tool for **MSLA, LCD and DLP resin 3D printers**. No installation, no account – your STL files stay on your computer.

## Main purpose: detect voxel lines and layer lines before printing
- **Pixel steps (XY voxel lines)** from the LCD pixel grid and **layer steps (Z layer lines)** from the layer height are drawn as the actual lines on your model.
- Built-in **printer database** with pixel sizes for Elegoo, Anycubic, Phrozen, Creality, UniFormation and more – or enter your own values.
- Lines are rated by their **real spacing on the surface**: the closer the lines, the less visible. Set your visibility limit; finer lines are hidden.
- **Traffic-light map** colours the surface green / yellow / red by how visible the steps will be, with surface percentages to compare orientations.
- **Measure tool** shows the line spacing at any spot – compare with a real print to calibrate the limit for your printer and resin.
- Paint **visible faces** and **preferred support areas**.
- **Manual orientation** with X/Y/Z angles and **“lay face on build plate”**.

## Secondary: automatic print orientation suggestions
- Weight the criteria yourself: print height/time, supports, peel force, layer lines, pixel lines, supports on visible faces.
- Searches hundreds of orientations, including rotation about the vertical axis to line walls up with the pixel grid, and suggests the **top 5 print orientations**.
- Exports the **rotated STL** for any resin slicer (CHITUBOX, Lychee, PrusaSlicer, …).

## More
- Robust STL import (binary and ASCII) with automatic repair of flipped normals, empty and duplicate triangles; handles millions of triangles.
- Orthographic view with slicer-like controls; English, German and Turkish.
- Works offline if `three.min.js` (three.js r147) is saved next to `index.html`.

**Limitations:** antialiasing / greyscale / image blur are not simulated yet. Visibility limits depend on printer, resin and settings – calibrate once with the measure tool on a test print. The display is a geometric prediction, not a guarantee.

Feedback, test prints and measured limits from other printers are welcome – please open an issue or a discussion.

*Keywords: resin 3D printing, voxel lines, pixel lines, layer lines, stair stepping, staircase effect, print orientation, auto orientation, MSLA, LCD, DLP, SLA, STL, surface quality, miniatures, scale models.*
