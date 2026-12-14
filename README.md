# Voxel & Layer Line Analyzer – resin voxel line and layer line preview

**See voxel lines (pixel stair stepping) and layer lines on your STL before you resin print – and orient the model so they end up where they don't matter.**

👉 **Open the tool:** https://aymuozgu-jpg.github.io/resin-voxel-line-preview/

![Voxel & Layer Line Analyzer – green/yellow/red visibility map of voxel lines and layer lines on a 3D model](og-image.png)

A free, browser-based tool for **MSLA, LCD and DLP resin 3D printers**. No installation, no account – your STL files stay on your computer.

## What's new in v2.0.21 (test build)

- Honeycomb and rectangular reliefs can use the original STL triangulation for their cell surfaces in planar or UV projection.
- The cell floor is clipped at the pattern outline. Its side walls reuse the same boundary vertices.
- This test build extends the triangle search slightly at the outline and reports specific trimming and boundary failures.

### Deutsch

- Waben- und Rechteckreliefs können für ihre Zellflächen die Dreiecksaufteilung der Ausgangs-STL übernehmen. Die Option unterstützt Planar- und UV-Projektion.
- Die Zellflächen werden an der Musterkontur zugeschnitten. Die Seitenwände verwenden dieselben Randpunkte.
- Die Testversion erweitert die Suche nach betroffenen Dreiecken geringfügig und meldet konkrete Fehler beim Zuschnitt und am Rand.

## What's new in v2.0.18 (test build)

- The view cube follows the 3D camera. Drag the cube to rotate the model, or double-click a face to snap to a standard view.
- Toolbars can be moved inside the preview and dock vertically at either side.
- The eraser and clear actions apply to the active marking scope. Texture markings have their own visibility switch.
- Apply procedural 3D relief to marked faces, including honeycomb, perforations, tread plate and non-skid patterns. Choose raised or recessed geometry.
- The brush radius goes down to 0.02 mm, the texture memory budget defaults to 8 GiB, and the in-app help covers the new controls.

### Deutsch

- Der Ansichtenwürfel folgt der 3D-Kamera. Ziehen dreht das Modell. Ein Doppelklick auf eine Würfelfläche richtet die Kamera exakt aus.
- Werkzeugleisten lassen sich frei verschieben und am linken oder rechten Vorschau­rand senkrecht andocken.
- Radieren und Löschen wirken auf die aktive Markierung. Texturflächen lassen sich separat ein- und ausblenden.
- Auf markierten Flächen lassen sich erhabene oder vertiefte 3D-Reliefs erzeugen, etwa Waben, Lochmuster, Riffelblech und Antirutschbeläge.
- Der Pinselradius beginnt bei 0,02 mm. Das Textur-Speicherbudget startet mit 8 GiB. Die Bedienhilfe erklärt die neuen Steuerelemente.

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
