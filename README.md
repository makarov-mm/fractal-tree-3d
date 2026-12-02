# Tree3D

[![license MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![C#](https://img.shields.io/badge/C%23-239120)
![.NET 11](https://img.shields.io/badge/.NET-11-512BD4?logo=dotnet&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-5586A4?logo=opengl&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6)

[![GitHub Sponsors](https://img.shields.io/github/sponsors/makarov-mm?style=flat&logo=github)](https://github.com/sponsors/makarov-mm)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/makarov-mm/)
[![Threads](https://img.shields.io/badge/Threads-000000?logo=threads&logoColor=white)](https://www.threads.net/@m.m.makarov)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/m.m.makarov/)

A real-time 3D fractal tree demo written in C#/.NET using raw Win32, WGL, and OpenGL 3.3 core profile.

The program generates a volumetric branching tree in 3D, renders every branch segment as a tapered tube through a geometry shader, and adds glowing canopy particles at the branch tips. It is a compact low-dependency graphics demo: no game engine, no OpenGL wrapper, no NuGet packages, and no external assets.

Window creation, input handling, WGL/OpenGL context setup, OpenGL function loading, shader compilation, procedural tree generation, camera control, and rendering are implemented directly in the project, one concern per file.

## Screenshot

![Screenshot](screenshot.jpg)

## Features

- Procedural 3D fractal tree generation.
- Recursive branching with configurable depth, child count, length ratio, and tilt angle.
- Golden-angle style rolling of branches around the parent direction for a more organic 3D structure.
- Branches rendered as camera-facing tapered tubes using an OpenGL geometry shader.
- Radius interpolation from thick trunk to thin twigs.
- Dynamic vertex displacement that gives branches a subtle wind/sway animation.
- Glowing additive canopy sprites rendered at branch tips.
- Growth animation: the tree grows from a seed over several seconds. Every vertex stores its normalized path length from the root; the geometry shader clips unreached segments, extends the currently growing ones, and thickens young wood as it matures.
- Seven color palettes (Sakura, Autumn, Bioluminescent, Ember, Frost, Emerald, Aurora), switchable at runtime. The Aurora palette drifts around the hue wheel over time.
- Random tree species: branching factor (2-4), tilt, shrink ratio, and recursion depth are re-rolled on demand, so every regrown tree looks different.
- Falling petals once the canopy is complete: pure GPU particles whose looping fall trajectory is derived from time alone in the vertex shader, with zero per-frame CPU work.
- Wind with slow gusts (amplitude-modulated sway).
- Depth-tested rendering so near branches occlude far branches correctly.
- Background radial gradient rendered as a fullscreen quad, tinted per palette.
- Orbit camera with mouse control, mouse-wheel zoom, and idle auto-rotation (time-based, the same speed at any refresh rate).
- 4× multisampling (requested through `WGL_ARB_pixel_format`; falls back to a plain pixel format when the driver has none) and per-monitor DPI awareness, so the window renders at real pixels on high-DPI screens.
- Raw Win32/WGL/OpenGL implementation through source-generated P/Invoke (`LibraryImport`) and unmanaged function pointers; no delegates on the render path.

## Controls

| Input | Action |
| --- | --- |
| Left mouse button + drag | Rotate/orbit the camera |
| Mouse wheel | Zoom in/out |
| Space | Grow a brand-new random tree |
| R | Replay the growth of the current tree |
| C | Cycle color palettes |
| 1-7 | Select a palette directly |
| Esc | Exit the program |

When the mouse is not being dragged, the camera slowly rotates automatically.

## Requirements

- Windows 10 or newer.
- .NET 11 SDK.
- A GPU and driver supporting OpenGL 3.3 or newer.
- Geometry shader support.
- Visual Studio, Rider, or the `dotnet` CLI.

The project is Windows-specific because it uses direct Win32, GDI, and WGL calls through P/Invoke.

## Build and run

From the project directory:

```bash
dotnet run --project Tree3D.csproj -c Release
```

Or open the project/solution in a recent IDE that supports the project format and run the `Tree3D` project in Release mode.

## Project structure

```text
Tree3D.csproj   .NET project file
Tree3D.slnx     Solution file
Program.cs      Main loop: growth / palette state, camera, the four draw passes
Window.cs       Win32 window, multisampled pixel format, OpenGL 3.3 core context, message pump, input
Win32.cs        The Win32 / GDI / WGL declarations (source-generated P/Invoke)
GL.cs           OpenGL entry points as unmanaged function pointers, shader and buffer helpers
Mesh.cs         VAO + VBO for one vertex struct
Tree.cs         Species parameters and the recursive tree generator (vertex structs for the GPU)
Palettes.cs     The seven color palettes, including the drifting Aurora
Shaders.cs      GLSL sources
LICENSE         MIT license
README.md       Project description and usage notes
```

## How it works

The tree is generated recursively. Starting from a vertical trunk, each branch creates several child branches. The child directions are produced by tilting away from the parent branch and then rolling around the parent axis. A small deterministic random offset is applied to avoid a perfectly mechanical shape.

Each branch is stored as a line segment with additional per-vertex data: normalized depth (0 at the trunk base, 1 at the twig ends) and sway factor. The depth controls the visual transition from trunk to twig, while the sway factor makes thin branches move more than thick branches.

At render time, the line segments are sent to the GPU. A geometry shader expands each line into a four-vertex triangle strip, producing a camera-facing tube-like branch. The fragment shader shades the tube with a simple cylindrical lighting approximation and blends colors from brown trunk tones to brighter pink/purple twig tones.

Branch tips are rendered separately as OpenGL points. The point shader changes their size based on camera distance and time, producing a soft glowing canopy effect. Additive blending is used for these sprites while depth testing remains enabled, so the glow still respects the tree volume.

## Important parameters

The main tree parameters are defined near the top of `Program.cs` and `Tree.cs`:

```csharp
const float TrunkRadius  = 0.030f;
const float TipRadius    = 0.0035f;
const float GrowSeconds  = 8.0f;
const int   Multisamples = 4;
const int   MaxPetals    = 1400;   // Tree.cs
```

Per-species parameters (branch count, depth, shrink ratio, tilt) are randomized in `Species.Roll` and can be pinned to fixed values there. Useful tuning directions:

- Adjust the ranges in `Species.Roll` to bias tree shapes (denser, taller, more spread out).
- Adjust `GrowSeconds` to speed up or slow down the growth animation.
- Adjust `TrunkRadius` and `TipRadius` to change branch thickness.
- Add or edit entries in `Palettes.All` to create new color schemes.
- Change the sway/gust expressions in `Shaders.TubeVertex` to alter wind movement.
- Change the fall trajectory in `Shaders.PetalVertex` to alter how petals drift.

## Implementation notes

This project deliberately avoids helper frameworks. The code manually:

- registers a Win32 window class;
- creates a native window;
- selects a multisampled pixel format through a throwaway window (`wglChoosePixelFormatARB` needs a current context);
- creates a WGL/OpenGL 3.3 core context;
- loads OpenGL function pointers with `wglGetProcAddress` into `delegate* unmanaged` fields;
- compiles GLSL vertex, geometry, and fragment shaders at runtime;
- creates VAO/VBO objects;
- processes Win32 mouse and window messages;
- implements basic matrix math for perspective and camera view transforms.

This makes the program useful as a compact reference for direct C# interop with Win32 and OpenGL without using OpenTK, Silk.NET, SDL, GLFW, or a game engine.

## Current limitations

- The program is Windows-only.
- Rendering depends on geometry shaders, which may be slower or less portable than explicit mesh generation.
- Tree parameters are changed via keyboard shortcuts; there is no on-screen UI.
- There are no textures, shadows, post-processing, or physically based materials.
- Error handling is demo-oriented: a failure (no OpenGL 3.3, a shader that does not compile) shows a message box and exits.

## Possible improvements

- Generate real branch meshes on the CPU instead of relying on geometry shaders.
- Add leaf shapes or textured billboards instead of simple glowing points.
- Add shadow mapping.
- Add screenshot or video capture support.
- Add FPS/frame-time display.
- Add export to OBJ/GLTF for the generated tree geometry.

## License

This project is licensed under the MIT License. See `LICENSE` for details.

## Support

If you found this project interesting or useful, you can [support my work on GitHub Sponsors](https://github.com/sponsors/makarov-mm).