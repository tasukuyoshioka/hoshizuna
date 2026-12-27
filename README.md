# Hoshizuna: Model Viewer for Dome

![hoshizuna](docs/hero.png)

A lightweight, browser-based 3D visualization tool designed for planetariums and dome theaters. From 3D models and molecular structures to planetary surfaces and the distant universe, Hoshizuna makes interactive scientific visualization and dome presentations accessible to anyone, directly in a web browser.

[Live Demo](https://tasukuyoshioka.github.io/Hoshizuna/) | [Detailed Guide (Notion)](https://atlantic-net-15f.notion.site/How-to-Use-Hoshizuna-372ecdd4ea4c80ddb18df8ad78f62e18)

---

## Features

- **Dome View** — Control the scene on one screen while a separate window displays the dome master. Other output options include perspective, equirectangular, and cube map views.
- **3D models and images** — Load STL, OBJ, GLB/glTF, G3DB/G3DJ, and PLY models, PLY point clouds, 3D Gaussian splats (PLY or SPLAT), and SVG, PNG, or JPEG images.
- **Volume rendering** — View cross sections or render a 3D volume from a stack of uncompressed DICOM, grayscale TIFF, or headerless RAW slices.
- **Astronomy** — Explore the Solar System, fly through the Milky Way, and view distant galaxies, quasars, and the cosmic microwave background.
- **Planetarium Sky Mode and Sky Canvas** — Set the observing location and time, display constellations and coordinate grids, and draw or place images on the sky.
- **Earth and planetary terrain** — Display weather, ocean, and biodiversity data on Earth. Add surface images, digital elevation models (DEMs), or map tiles to planetary bodies. Plot an elevation profile between two points.
- **Molecules and crystals** — Load molecular structures from PubChem or RCSB PDB and build crystal structures from CIF files.
- **Human figures** — Use Google GNM Body v4.0 to adjust a figure’s body shape, pose, and facial expression.
- **Model and environment editing** — Create meshes and 3D text, group and transform models, and adjust lighting and backgrounds. Use contours and color to reveal height differences on a scanned surface, such as a fossil footprint.
- **Mathematics and physics** — Construct points, lines, curves, and surfaces in 3D. Change variables to explore a graph, or simulate rigid bodies with gravity, collisions, and initial linear and angular velocities.
- **Worlds and projects** — Prepare multiple scenes as separate worlds, switch between them during a show, and save a single world or the entire project.
- **Live and scripted presentations** — Recall saved viewpoints during a live talk. Use the **Terminal** to run camera moves and model animations in sequence or in parallel. Record scripted presentations as WebM videos.
- **Extensions** — Load plug-ins to add custom models, controls, and visual effects.

## How to Use

1. **Open Hoshizuna.** Launch the [live demo](https://tasukuyoshioka.github.io/Hoshizuna/) in a WebGL-capable browser. Enable hardware acceleration for smoother playback.
2. **Add a model.** To start without a file, choose **Add → Mesh → Cuboid** and click **Add**. To load your own model, choose **Add → 3D model / image** or drag the file onto the main view.
3. **Explore the scene.** Drag in **Orbit** mode to look around the model. Switch to **Fly** to move freely through the scene. For a planet or moon, use **Globe Mode** to explore its surface.
4. **Adjust the scene.** Open **Model Edit** and select a model to change its position, size, or appearance. Open **Env Edit** to change the background and lighting.
5. **Set up dome output.** Choose the projection and resolution under **Env Edit → Dome**. Click **Dome View**, allow pop-ups if prompted, and move the new window to the display connected to your projection system. Switch that window to full screen. Before a show, run **Menu → Projection check**.
6. **Present live or run a script.** Use **Menu → Presentation views** to save and recall viewpoints. To automate a sequence, open the **Terminal**, enter a script, and click **Play**. If you try the example below, replace `MyFossilModel` with the name of your model.
7. **Save your work.** Open **Menu → Save / load project**. Choose **Save current world** (`.hworld`) for the active scene or **Save project** (`.hproject`) for all worlds.

**Tip** — Press **Ctrl+K** (**⌘K** on Mac) to search for features and settings in English or Japanese.

## Command Scripting (Terminal)

The built-in Terminal interprets instructions line by line. Blank lines and lines starting with `//` or `#` are ignored.

### Example Script:
```
// Move camera and adjust tilt instantly
pos: 0.00, 0.00, 50.00; rot: 0.0, 0.0, 0.0; tilt: 0.0, 0.0;

// Smooth camera transition over 5 seconds with ease-in-out curve
pos: 10.00, 20.00, 30.00; rot: 15.0, 45.0, 0.0; dur: 5; ease-in-out;

// Pause execution for 2 seconds
pause: 2;

// Transform a specific loaded model smoothly
obj(MyFossilModel) {pos: 0.0, 10.0, 0.0; rot: 0, 90, 0; size: 2.0; dur: 3; ease-out;}
```

## Update History
- **v1.80 (Dec. 2026)** — Added multi-world projects, saved viewpoints, plug-ins, mesh editing, 3D mathematics, rigid-body simulation, crystal structures, and poseable human figures. Added custom planetary imagery and elevation data, terrain profiles, and contour mapping for 3D models. Improved 3D Gaussian splat rendering in Dome View and added pre-show projection checks. Added a smartphone-based presenter pointer for Dome View with touch and motion controls.
- **v1.79 (Nov. 2026)**: Added astronomical visualization from the solar system to the distant universe, Planetarium Sky Mode, Sky Canvas for interactive dome annotations, and expanded support for celestial, molecular, and volumetric data.
- **v1.78 (Nov. 2026)**: Added support for solar system celestial bodies, including orbital visualization and time-based positioning.
- **v1.76 (Nov. 2026)**: Added support for DICOM and headerless RAW volume data.
- **v1.75 (Nov. 2026)**: Added an outer-edge mask and new projection modes for Dome View, along with support for GLB/glTF (.glb/.gltf) and 3D Gaussian Splatting (.ply/.splat) files.
- **v1.71 (June 2026)**: Added tilt adjustment with gamepads.
- **v1.68 (June 2026)**: Added background animations, color and opacity settings in the terminal, and gamepad support.
- **v1.67 (June 2026)**: Added the ability to save and load command scripts (`.txt`) locally, and English language supported. Hosted on GitHub.
- **v1.00 (May 2025)**: Initial release (hosted on [tsm.toyama.toyama.jp](https://www.tsm.toyama.toyama.jp/_ex/curators/yoshioka/ModelViewer4Dome/))


## Related Presentations & Publications

- Yoshioka et al. (2025) *Proc. Symp. Soc. Sci. Form Jpn.*, 10(1). [[proc](https://katachi-jp.com/proc)]
- Yoshioka & Takahei (2025) *Annu. Conf. Soc. Jpn. Sci. Teach.*, (25). [[proc](https://www.sjst.jp/events/proceedings)]
- [Yoshioka (2026) *IPS 2026 Fukuoka*, PO2-10](https://pub.confit.atlas.jp/en/event/ips2026/presentation/PO2-10). [[proc](https://www.ips-planetarium.org/page/proceedings)]
- [Yoshioka (2026) *Virtual Conference 2026*, C-3-2](https://www.vconf.org/2026/poster-list/?filter_mvfbduq9_mo2ftf=C&filter_mw5ncj6q_4mpog8=3#presentation-70). [[doi](https://doi.org/10.57460/vconf.2026.0_79)]
