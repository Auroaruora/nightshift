<div align="center">

# Night Shift

**A small scene about working late, rendered in a custom C++ / OpenGL engine.**

[Demo video](https://www.youtube.com/watch?v=zPgt44rmHqQ&t=2007s) · [Download](https://github.com/Auroaruora/nightshift/releases/latest) · [How a frame is drawn](docs/architecture.md)

</div>

<p align="center"><img src=".github/night_shift.webp" alt="Night Shift" width="100%"></p>

You're at your desk after midnight with a cup of coffee, making a hillside village on your computer. Step into the village and walk through it. When you come back out, it's morning. Go in again, and you come out to another night.

## Features

### Into the monitor

<img src="docs/media/transition.webp" alt="Walking from the desk into the village on the monitor" width="100%">

A reversible camera tour from the desk, through the monitor, onto the hill and back. Seated, path and debug camera controllers hand over to each other with Bezier transitions.

### A day on the hill

<img src="docs/media/day.webp" alt="The village from first light to blue hour" width="100%">

A day from first light to blue hour. The engine blends between lighting states (sky, ambient, toon shade, and the sun's color and direction), so shadows sweep across the hill as the sun moves.

### Color grading

<img src="docs/media/lut.webp" alt="Switching color grades on the hill: Meadow, Faded Memory, Dread" width="100%">

3D LUTs loaded from `.cube` files and switched at runtime, with custom grades for each scene: *Interior* for the room, *Meadow* for the hill.

### Painterly style

<img src="docs/media/kuwahara.webp" alt="Tuning the Kuwahara filter live from the debug panel" width="100%">

Toon shading plus a Kuwahara filter, which flattens color regions while keeping edges sharp. Radius and sharpness are tuned live from the debug panel.

Every post-processing pass and lighting state can be tuned live from ImGui debug panels. Engine structure, with call-by-call diagrams: [docs/architecture.md](docs/architecture.md).

## Build

Requires CMake 3.16+, a C++20 compiler and Blender 4.5 (to export the models).

```bash
git clone --recursive https://github.com/Auroaruora/nightshift
cd nightshift

# Export the models from Blender (macOS path shown; use your Blender executable elsewhere)
/Applications/Blender.app/Contents/MacOS/Blender -b --python blender/tools/export_assets.py

# Build and run
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-release
./build-release/nightshift
```

What each step does, the Debug build with its tools, and prebuilt packages: [docs/setup.md](docs/setup.md).

### Dependencies

Bundled in `external/` (git submodules or single headers), so there is nothing else to install.

| Library | Used for |
|---|---|
| [GLFW](https://www.glfw.org/) 3.4 | Window, input, OpenGL context |
| [GLEW](https://glew.sourceforge.net/) 2.2.0 | OpenGL function loading |
| [GLM](https://github.com/g-truc/glm) 1.0.1 | Math |
| [Dear ImGui](https://github.com/ocornut/imgui) 1.92.5 (docking) | Debug panels |
| [stb](https://github.com/nothings/stb) | Image loading and screenshots |
| [miniaudio](https://miniaud.io/) 0.11.21 | Spatial audio |
| [nlohmann/json](https://github.com/nlohmann/json) 3.12.0 | Scene and asset files |

## Built by

[Aurora Weng](https://github.com/Auroaruora): engine, camera and transitions, post-processing (LUT grading, Kuwahara, toon), soft shadows, audio, Blender pipeline.<br>
[yiyuanli939](https://github.com/yiyuanli939): shadow mapping, normal mapping, depth fog.

Final project for Brown CS 1230 (Computer Graphics), Fall 2026.
