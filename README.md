# Print Scaler

A browser-based tool for scaling 3D models for printing. Load one or more STL or OBJ files, see the bounding box size, resize in mm, cm or inch, and export a scaled STL. It is a single HTML file with no build step and no install.

## Features

- **Multiple parts.** Load several STL or OBJ files at once. An OBJ with several objects or groups is split into separate parts.
- **Colors and outliner.** Each part gets its own color (changeable). The outliner lists every part plus a "Whole assembly" row, with Hide/Show and remove buttons. You can also click a part in the 3D view to select it.
- **Bounding box sizing.** The X, Y and Z size of the selected part (or the whole assembly) is shown in the 3D view and in editable fields.
- **Units.** Display in mm, cm or inch. Set which unit the file was made in (mm, cm, inch, m), since STL files have no units.
- **Scale control.** Type a new width, depth or height, or a scale percent. Keep proportions on, or turn it off to stretch one axis. Quick buttons: ½×, 1:1, 2×.
- **Per-part or whole-assembly scaling.** Parts scale around their own center. "Whole assembly" scales all parts together.
- **Up axis.** Choose Z up (STL, slicers) or Y up (Maya) so models stand the right way.
- **Build plate check.** Presets for Ender-3 (220×220×250), a 256 mm cube, Prusa MK4 (250×210×220), or custom dimensions. It reports which axis is too big, and "Fit assembly" scales the assembly to fit.
- **Volume.** Shown in cm³ and updated as you scale.
- **Export.** Saves binary STL in mm, with the parts positioned together on the plate. One part saves as an `.stl` file. Several parts save as a `.zip` with one STL per part. Hidden parts are skipped.

## How to use

1. Open `index.html` in a browser, or use the hosted page.
2. Click **Add STL / OBJ files**, or drag files onto the viewer. **Try a sample** loads a three-part demo model.
3. Check **Files were made in** and **Up axis** so the size and orientation are right.
4. Pick **Whole assembly** or a part in the outliner, then edit its size or scale.
5. Optionally choose a build plate to check the fit.
6. Click **Save scaled STL**.

**3D view controls:** drag to rotate, scroll to zoom, click a part to select it, **Reset view** to return to the default angle.

## Hosting on GitHub Pages

1. Put the file in a repository and name it `index.html`.
2. Open **Settings**, then **Pages**, and deploy from the main branch.
3. The page will be live at `https://<your-username>.github.io/<repo-name>/`.

You can also just double-click the file to run it locally.

## Notes and limitations

- Supports binary and ASCII STL, and OBJ. 3MF is not supported.
- Imports use triangle data only. Materials, textures and colors from the files are ignored.
- The volume figure assumes closed (watertight) meshes.
- Very large meshes may be slow to load, to click-select, or to export.
- A part's scale percent is relative to its original file size.

## Tech

- [three.js](https://threejs.org/) r128, loaded from cdnjs, for the 3D view
- Plain JavaScript, with STL/OBJ parsing and STL/zip export written in the page
- Instrument Sans and JetBrains Mono from Google Fonts

An internet connection is needed to load three.js and the fonts. Model files are processed in your browser and are not uploaded anywhere.

## License

GNU GENERAL PUBLIC LICENSE
