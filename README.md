# Voxel & Layer Line Analyzer

**Preview voxel lines and layer lines before resin printing — and create real, editable 3D surface reliefs directly on your STL models.**

[**Open the free browser tool · VC2.1.24**](https://aymuozgu-jpg.github.io/resin-voxel-line-preview/) · [Download standalone HTML](https://raw.githubusercontent.com/aymuozgu-jpg/resin-voxel-line-preview/main/index.html)

**Offline use** — Right-click “Download standalone HTML”, choose “Save link as…” and save the file as `index.html`. Open it in a WebGL-enabled browser. Three.js is included, so even the first launch works without an internet connection.

No installation required. English · Deutsch · Türkçe.

## New: Real 3D reliefs for resin printing and scale modelling

Add fine surface detail to existing STL meshes without rebuilding the model in a CAD application. Unlike a visual texture, the generated relief is **real three-dimensional geometry** and is included in the exported STL.

![Three actual honeycomb relief meshes: raised ribs, recessed grooves and inverted raised cells](docs/images/relief-modes.webp)

- **Raised or recessed:** independently choose embossing/engraving and invert the pattern.
- **Pattern library:** honeycomb, circular and rectangular perforation-style textures, expanded metal, tread plate, non-skid coating and image-based reliefs.
- **Precise controls:** adjust pattern dimensions, depth, width and rotation in millimetres; select target surfaces and inspect the live projection before applying.
- **Editable relief history:** click an existing relief to change its parameters or delete it individually. Save frequently used parameter sets as presets.
- **Mesh validation:** the generated candidate is checked before it replaces the previous geometry. Export the resulting model as binary or ASCII STL.

![Actual mesh examples showing a plain surface, recessed circular pattern and raised tread plate](docs/images/relief-patterns.webp)

*The examples above were generated using VC2.1.21 on a generic test mesh and rendered for illustration. Gold highlights the displaced regions. They are not photographs of printed parts.*

### Keep your reliefs editable with the native `.BabaG` project format

Save and reopen a project with its model, surface markings, scale, placement and relief recipes. The new delta format keeps the original mesh once and stores references and changed coordinates for the generated mesh, together with the parameters needed to edit or delete individual reliefs after reopening.

Use **STL** for printing and interoperability; use **BabaG** to continue editing later. Standard STL export contains the resulting geometry, not the native editing history or colour markings.

## The original focus: see the lines before you print

![Voxel and layer line analysis in the 3D preview](og-image.png)

Resin prints can show two different kinds of visible stair-stepping:

- **Layer lines:** caused by the vertical layer height and inclined surfaces.
- **Voxel / pixel lines:** caused by the finite XY pixel grid of an MSLA printer, including near-vertical walls that may show prominent steps even with a fine layer height.

The analyzer estimates where these lines become visible, based on the model geometry, printer pixel dimensions, layer height and adjustable visibility thresholds. A colour-coded visibility map and surface statistics help compare print orientations.

### Other tools

- Printer presets and configurable XY pixel size / Z layer height.
- Interactive layer and pixel-step visualization, distance measurement and section views.
- Mark important visible surfaces and preferred support regions; compare orientation suggestions and manually refine the arrangement.
- Shaded, wireframe and shaded-with-edges views; maximized 3D workspace with STL / BabaG drag-and-drop.
- Adaptive memory-budget estimate for larger models, with guidance if the automatic limit is exceeded.

The goal is to **complement your slicer**, not to replace it. The visibility estimate is a geometric prediction, not a simulation of resin exposure, anti-aliasing, grey levels, curing, supports or the final printed surface. Reliefs also depend on mesh quality and their dimensions; verify the exported STL in your normal printing workflow.

## Quick start

1. Open the browser tool and drop an STL into the 3D viewport.
2. Select your printer and layer height. Inspect voxel and layer lines; adjust orientation if necessary.
3. For surface detail, open the **Texture / Relief** tools, select target surfaces and choose a pattern.
4. Set the dimensions, direction and depth, inspect the preview, and generate the relief.
5. Save a `.BabaG` project to keep it editable or export the finished STL for your slicer.

## What's new in VC2.1.24

- Use the analyzer offline with a single HTML file.
- Red diamonds mark island starts and light blue circles mark overhang supports. In section view, click either marker to inspect its exact layer.
- Orientation ranking prioritizes fewer island starts, then lower overhang support effort, then the remaining weighted criteria.
- Drag the marker on the cross-sectional area graph to locate the corresponding plane on the model, including in the maximized view.

### Earlier changes in VC2.1.21

- Native BabaG projects now preserve editable relief history using a delta representation.
- Raised/recessed and inverted pattern combinations have independent controls, improved contour handling and validated mesh generation, including clipped edge cells.
- Background mesh validation, automatic memory budgeting, GPU edge display and direct file drop in a maximized 3D view.
- Consolidated version history and codebase synchronized with the independently reviewed VCL2.1.21 development version.

The in-app changelog next to the version number provides a concise history in all three languages.

## Deutsch

Der **Voxel & Layer Line Analyzer** macht potenziell sichtbare Pixel- und Schichtstufen bereits vor dem Resindruck erkennbar. Das neue Relief-Werkzeug erzeugt echte, druckbare Geometriedetails direkt auf ausgewählten STL-Flächen – etwa Waben, Trittblech, Lochmuster oder Anti-Skid-Strukturen.

Reliefs können erhaben oder vertieft sein, unabhängig invertiert, nachträglich geändert und einzeln gelöscht werden. Mit dem nativen **BabaG-Format** bleiben Grundnetz, Markierungen und Generierungsparameter auch nach dem Speichern und erneuten Laden erhalten.

**Offline nutzen** — Den Downloadlink oben mit der rechten Maustaste anklicken, „Link speichern unter …“ wählen und die Datei als `index.html` speichern. Zum Starten genügt ein Doppelklick. Three.js ist eingebettet.

Rote Rauten markieren Inselstarts, hellblaue Kreise die Stützen für Überhänge. Im Schnitt springt ein Klick auf die Markierung zur passenden Schicht. Die Ausrichtungssuche bevorzugt zuerst weniger Inselstarts und danach geringeren Stützaufwand. Mit dem Schieber im Querschnittsdiagramm lässt sich die zugehörige Ebene am Modell anzeigen.

[**Tool starten – VC2.1.24**](https://aymuozgu-jpg.github.io/resin-voxel-line-preview/)

## Credits

Special thanks to **Hakkı Bulut** for beta testing.

## License

MIT – see [LICENSE](LICENSE).
