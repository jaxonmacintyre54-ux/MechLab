# MECH LAB

A browser-based 3D mechanical sandbox. Build mechanisms from gears, levers, pistons, hinges, belts, chains, springs, wheels, shafts, sliders, cranks, pulleys, bearings, motors, racks, and platforms.

## Run locally
Open `index.html` in a modern browser with an internet connection. Three.js and Rapier 3D physics are loaded from jsDelivr.

## GitHub Pages
1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then Save.
4. Open the Pages URL GitHub displays.

## Controls
- Drag a part from the library, or tap a part card to add it.
- Drag empty workshop space to orbit; scroll or pinch to zoom.
- Drag parts to move them. Grid and part snapping can be toggled.
- Select a gear to change its tooth count (6–32).
- Enable **Powered axle** on a supported part, set its torque, then press **PLAY**.
- Gear teeth collide in the Rapier rigid-body simulation; connected motion comes from solver contacts, not proximity detection.
- **SAVE** stores the project in browser storage and downloads a JSON backup. **LOAD** imports a JSON project.
- **Ctrl/⌘+Z** undo, **Ctrl/⌘+Shift+Z** redo, **Ctrl/⌘+S** save, **Delete** removes the selected part, **R** rotates it, **Space** toggles Play/Build.

## Physics scope
The scene uses Rapier 3D rigid bodies, gravity, friction, collision shapes, and revolute axle joints. Gear teeth are represented by collision shapes, so contact can transfer torque. This is an evolving sandbox, not a full CAD-grade simulator: belt tension, chain links, spring elasticity, and every piston/slider linkage are not yet modeled as full mechanical constraints.
