# resin-voxel-line-preview
Preview voxel lines, pixel lines and layer lines on your STL before resin printing, and find the best print orientation. Runs in your browser.
Title
Resin Voxel Line & Layer Line Preview – Print Orientation Optimizer for MSLA / LCD Resin 3D Printing

Short description (for teaser or subtitle fields)
See voxel lines, pixel lines and layer lines on your STL before printing, then orient your model for a smoother resin print surface. Free, runs in your browser.

Description

Tired of voxel lines, pixel lines and layer lines showing up on your resin prints after hours of printing? This tool lets you see them before you print.

Resin Orientation is a browser-based tool for MSLA, LCD, DLP and SLA resin 3D printers. Load your STL and it calculates where visible stair stepping will appear on the surface. It shows both pixel steps (XY voxel lines) from the LCD pixel grid and layer steps (Z layer lines) from the layer height, drawn as the actual lines on your model. Then you can rotate and position the model so these artifacts end up where they don't matter.

Main purpose: detect voxel lines and layer lines before printing

Pixel stair stepping (XY voxel lines) and layer stair stepping (Z layer lines) are drawn as real lines on the 3D model, based on your printer's pixel size (X/Y) and layer height.
Lines are rated by their real spacing on the surface: the closer the lines, the less visible they are. Set your own visibility limit and everything finer is hidden.
A traffic-light heatmap colours the surface green, yellow or red by how visible the steps will be, with surface percentages so you can compare orientations.
A measure tool shows the line spacing at any spot. Compare it with a real print and calibrate the limit to your printer and resin.
You can paint visible surfaces (the faces that must look good) and preferred support areas (where supports and marks are acceptable).

Secondary: automatic orientation suggestions with weighted criteria

You set your own weighting of print height and time, number of supports, peel force (largest cross-section), layer lines, pixel lines and supports on visible faces.
The tool searches hundreds of orientations, including rotation around the vertical axis to line up walls with the pixel grid, and suggests the top 5 print orientations.
Presets: balanced, fine surface, fast, safe print.
The rotated model is exported as an STL ready for any resin slicer (CHITUBOX, Lychee, PrusaSlicer, Voxeldance, …).

Also included

Robust STL import (binary and ASCII), with automatic repair of broken files: flipped normals, degenerate and duplicate triangles, junk data.
Handles large models with millions of triangles.
Parallel (orthographic) view with slicer-like mouse controls.
Interface in English, German and Turkish, with built-in help.
Runs completely in your browser. No installation, no account, and your models stay on your computer.

Ideal for miniatures, tabletop figures, scale models (aircraft, helicopters, vehicles), cosplay props, jewellery, dental and engineering parts: anywhere a smooth resin surface matters.

Current limitations: antialiasing, greyscale and image blur are not simulated yet; this is planned. Visibility limits depend on your printer, resin and settings, so calibrate them once with the measure tool on a test print.

Feedback, test prints and measured limits from other printers are very welcome!
<img width="1374" height="1046" alt="image" src="https://github.com/user-attachments/assets/fdc484cc-f8d6-4694-bb0d-700f96b7c873" />
<img width="2144" height="1338" alt="image" src="https://github.com/user-attachments/assets/2f215ad0-2c97-452a-83cb-7c6c6eb0d229" />

