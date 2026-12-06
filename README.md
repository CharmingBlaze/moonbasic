<p align="center">
  <strong>moonBASIC</strong><br/>
  <em>BASIC for making 3D and 2D games. Write a short program, press F5, and it runs.</em>
</p>

<p align="center">
  <a href="https://github.com/CharmingBlaze/moonbasic/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/CharmingBlaze/moonbasic?style=flat-square&label=latest&color=c48a2a"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-1a1f2e?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://github.com/CharmingBlaze/moonbasic/releases/latest"><strong>Download</strong></a>
  ·
  <a href="docs/GETTING_STARTED.md"><strong>Getting started</strong></a>
  ·
  <a href="docs/GUIDE.md"><strong>The guide</strong></a>
  ·
  <a href="docs/COMMANDS.md"><strong>Every command</strong></a>
  ·
  <a href="examples/"><strong>Examples</strong></a>
</p>

---

```basic
Graphics3D(960, 600, 0, 2)
camera = CreateCamera()
light = CreateLight()
cube = CreateCube()
PositionEntity(cube, 0, 0, 5)

While Not KeyDown(1)        ; key 1 is Esc
    TurnEntity(cube, 0.4, 0.7, 0)
    RenderWorld
    Flip
Wend
```

That's a whole program: a cube that spins until you press Esc. When your game is ready, press **F7** and moonBASIC turns it into a folder anyone can unzip and play, with nothing to install.

## Download

| File | What it is |
| --- | --- |
| [**moonBASIC-2.0.0-windows-amd64.zip**](https://github.com/CharmingBlaze/moonbasic/releases/latest/download/moonBASIC-2.0.0-windows-amd64.zip) | **The SDK.** The IDE, compiler, manual, 120+ examples, and two complete games with source. |
| [moonBASIC-2.0.0-ide-windows-amd64.zip](https://github.com/CharmingBlaze/moonbasic/releases/latest/download/moonBASIC-2.0.0-ide-windows-amd64.zip) | **IDE only.** The editor with the compiler it runs, without the manual, examples and games. |
| [moonBASIC-2.0.0-compiler-windows-amd64.zip](https://github.com/CharmingBlaze/moonbasic/releases/latest/download/moonBASIC-2.0.0-compiler-windows-amd64.zip) | **Compiler and player only.** `moon.exe` compiles and runs `.mb` programs from the command line and packages games; `moonsls.exe` is the language server for other editors. Already inside the SDK. |
| [Greenwood-2.0.0-windows.zip](https://github.com/CharmingBlaze/moonbasic/releases/latest/download/Greenwood-2.0.0-windows.zip) | *Greenwood*, a hunting game on a generated forest island, built with moonBASIC. Unzip and play. |
| [TheBlackVeil-2.0.0-windows.zip](https://github.com/CharmingBlaze/moonbasic/releases/latest/download/TheBlackVeil-2.0.0-windows.zip) | *The Black Veil*, built with moonBASIC. Unzip and play. |

All files are on the [releases page](https://github.com/CharmingBlaze/moonbasic/releases/latest).

**You need:** Windows 10 or 11 (64-bit) and a graphics card or chip with OpenGL 3.3, which almost any PC made since 2012 has. You don't need Go, a C compiler, or anything else installed.

## Install

1. Unzip `moonBASIC-2.0.0-windows-amd64.zip` somewhere you keep programs, such as `Documents\moonBASIC`.
2. Double-click **moonBASIC.exe**.
3. Click **New project**, pick **Empty 3D**, and press **F5**.

There is no installer. To uninstall, delete the folder.

The first time, Windows may say *"Windows protected your PC"* because the programs aren't signed yet. Click **More info**, then **Run anyway**.

**Start Here.html** in the folder walks you from there to a game you can share. It's the same page as [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md).

## What's in the SDK

| | |
| --- | --- |
| **moonBASIC.exe** | The IDE: code completion, hover help, F5 to run, a debugger with breakpoints and watches, a command browser, and F7 to package a game. |
| **Start Here.html** | The getting-started page. |
| `docs\` | The manual: the language, every command, and a guide to each engine area. |
| `examples\` | Small programs, one idea each. Open one and press F5. |
| `games\` | *Greenwood* and *The Black Veil*, with full source. |
| `extras\vscode\` | A VS Code extension, if you'd rather use VS Code. |
| `bin\` | The `moon` compiler and `moonsls` language server. |

## What the engine does

- **3D:** meshes, glTF/FBX models, skinned animation, PBR materials, shadows, post-processing, shaders, terrain, water, weather, particles.
- **2D:** sprites, tilemaps (Tiled), 2D lighting and particles.
- **Physics:** Jolt in 3D (bodies, joints, characters, cars, tanks, boats, cloth) and Chipmunk in 2D.
- **And:** audio (wav, ogg, mp3, flac), UI, scenes, an ECS, pathfinding and crowds, and LAN multiplayer.

[docs/STATUS.md](docs/STATUS.md) lists what is complete and what is partial.

## The manual

Start with **[Getting started](docs/GETTING_STARTED.md)**, then **[the guide](docs/GUIDE.md)**: values, loops, functions, the frame loop, a 3D scene, a 2D scene, physics, walking and saving, each as a short program you can run.

| Reference | Topic guides | |
| --- | --- | --- |
| [Language](docs/LANGUAGE.md) | [Graphics](docs/GRAPHICS.md) · [Lighting](docs/LIGHTING.md) · [Shadows](docs/SHADOWS.md) | [Physics](docs/PHYSICS.md) · [Vehicles](docs/VEHICLES.md) |
| [Every command](docs/COMMANDS.md) | [Meshes](docs/MESHES.md) · [Animation](docs/ANIMATION.md) · [PBR](docs/PBR.md) | [Audio](docs/AUDIO.md) · [UI](docs/UI.md) · [Scenes](docs/SCENES.md) |
| [Packaging a game](docs/RELEASE.md) | [Terrain](docs/TERRAIN.md) · [Water](docs/WATER.md) · [Weather](docs/WEATHER.md) | [Networking](docs/NETWORK.md) · [Navigation](docs/NAV.md) |
| [The IDE and projects](docs/STUDIO.md) | [Particles](docs/PARTICLES.md) · [Post FX](docs/POSTFX.md) · [Shaders](docs/SHADERS.md) | [ECS](docs/ECS.md) · [Debugging](docs/DEBUG.md) |

The full list is in [docs/](docs/).

## Examples and games

Every program in the SDK is also here to read: [examples/](examples/) has the single-idea demos, and [games/](games/) has the source of *Greenwood* (`games/hunter`) and *The Black Veil* (`games/black_veil`).

## License

[MIT](LICENSE).
