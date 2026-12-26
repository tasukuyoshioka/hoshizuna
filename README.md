# Hoshizuna: Model Viewer for Dome

![hoshizuna](docs/hero.png)

A lightweight, browser-based 3D visualization tool designed for planetariums and dome theaters. From 3D models and molecular structures to planetary surfaces and the distant universe, Hoshizuna makes interactive scientific visualization and dome presentations accessible to anyone, directly in a web browser.

[Live Demo](https://tasukuyoshioka.github.io/hoshizuna/) | [Detailed Guide (Notion)](https://atlantic-net-15f.notion.site/How-to-Use-Hoshizuna-372ecdd4ea4c80ddb18df8ad78f62e18)

---

## Features

- **Format Support**: Load STL, OBJ, SVG, JPEG/PNG, GLB/glTF, G3DB/G3DJ, and 3D Gaussian Splatting (.ply/.splat) files, as well as volumetric data in DICOM, TIFF, and headerless RAW formats.
- **Astronomical Visualization**: Explore the solar system, stars, the Milky Way, star clusters, nebulae, galaxies, quasars, and the Cosmic Microwave Background using online and local datasets.
- **Planetarium Sky Mode**: Visualize the sky from a specified observing location and time, with constellation lines, boundaries, names, coordinate grids, and simplified atmospheric effects.
- **Sky Canvas**: Draw vector and raster annotations and place images on a celestial sphere for interactive dome presentations.
- **Online Earth Visualization**: Explore Earth using geographic, topographic, meteorological, oceanographic, and biodiversity data.
- **Molecular Visualization**: Import 3D molecular structures directly from PubChem and RCSB PDB.
- **Dome View**: Open a separate child window supporting dome master and other projection formats for full-dome presentations.
- **Control Modes**: Navigate freely using Orbit and Fly modes, or explore celestial bodies using Globe Mode.
- **Model Editing**: Adjust model positions, rotations, scales, colors, and opacity, and organize models into hierarchical groups.
- **Environment Editing**: Customize background colors and images, lighting, and output resolution.
- **Terminal**: Automate presentations using sequential or parallel command queues for camera movements, model transformations, and other animations.
- **Video Recording**: Record and export automated presentations as .webm videos directly from the browser.

## How to Use

1. **Open the App:** Access the live link in a WebGL-compatible browser (Hardware/GPU acceleration is highly recommended).
2. **Add a Model:** Click the **"Add Model"**  button and select your 3D file.
3. **Adjust Environment:** Click **"Env Edit"** to set up background stars (equirectangular images) or lighting conditions.
4. **Open Dome View:** Click **"Dome View"** to open the dome master window. Move this window to your planetarium's external video input and make it full screen.
5. **Animate:** Open the **"Terminal"**, paste your script queues, and hit the play button to start the presentation.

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
