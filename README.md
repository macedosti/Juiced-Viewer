# Juiced 2 Viewer

A web-based 3D viewer for inspecting, customizing, and exporting vehicles from the game **Juiced 2: Hot Import Nights** (`.jfs` / `.jfshdr` files). The server runs locally using Python and launches an interactive interface built with Three.js directly in your web browser.

---

## Features

* **Integrated File Browser:** Explore folders and drives directly through the web interface; the tool automatically identifies car files (`.jfs`) and flags track-related folders.
* **Node Tree Inspection (`.boh`):** View and toggle the visibility of individual sub-meshes and hierarchies—including `STOCK` configurations and an X-ray-style `TUNE` mode that reveals the engine, brakes, and suspension.
* **Tuning Parts and Shared Catalog (`shared.jfs`):**
* Toggle car-specific part families (bumpers, side skirts, spoilers, exhausts, etc.). 
* Swap out seats (`BUCKET_SEAT_*`), steering wheels (`STWHEEL_*`), and wheel rims—organized by brand—sourced from the `shared.jfs` package[cite: 1].
* **Real-time Mechanical and Aesthetic Adjustments:**
* **Paint and Finish:** A color picker for paint materials, featuring presets for different finishes (*glossy*, *metallic*, and *matte*)[cite: 1]. 
* **Procedural Carbon Fiber:** Click on any part within the 3D scene to inspect its mesh, material, and textures. You can also apply or remove a procedural 2x2 twill carbon fiber texture with a clear-coat finish (including control over the weave density)[cite: 1]. 
* **Custom License Plates:** A dynamic texture generator for front and rear license plates (`NO_PLATE`). Choose between a *California* style (with embedded fonts and graphics) or a *Plain* style (with fully editable colors)[cite: 1]. * **Brakes:** Automatic separation of brake discs and calipers for each wheel (adjusting in sync with the camber), with independent color settings[cite: 1]. 
* **Animations and Stance:** Sliders to open doors, the hood, and the trunk; lower the vehicle body; adjust tire radius/width, rim size, and front/rear camber angles[cite: 1].
* **`.glb` Export:** Exports the vehicle exactly as it appears on screen—including swapped parts, carbon fiber elements, license plates, and current stance—for use in Blender or other 3D software[cite: 1].

---

## Prerequisites

* **Python 3.8+**
* **NumPy** (`pip install numpy`)
* A compatible reader module located in the same folder as the script (e.g., `juiced2_importer_carros.py` or the latest version of `juiced2_importer_NN.py`)[cite: 1].
* An active internet connection (required only to load `three.js` via the jsDelivr CDN)[cite: 1].

---

## How to Use

1. Place `juiced2_viewer.py` in the same folder as your importer script (`juiced2_importer_carros.py` or `juiced2_importer_NN.py`)[cite: 1].
2. Run the viewer from your terminal:
```bash
python juiced2_viewer.py
