<p align="center">
  <img src="docs/images/valley.png" alt="A lake valley with forested hills, drawn by moonBASIC" width="100%">
</p>

<h1 align="center">moonBASIC</h1>

<p align="center">
  <em>BASIC for making 3D and 2D games. Write a short program, press F5, and it runs.</em>
</p>

<p align="center">
  <a href="https://github.com/CharmingBlaze/moonbasic/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/CharmingBlaze/moonbasic?style=flat-square&label=latest&color=c48a2a"></a>
  <img alt="Windows, Linux, macOS" src="https://img.shields.io/badge/runs%20on-Windows%20·%20Linux%20·%20macOS-2b6cb0?style=flat-square">
  <img alt="OpenGL 3.3" src="https://img.shields.io/badge/OpenGL-3.3-5a8a3a?style=flat-square">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-1a1f2e?style=flat-square"></a>
</p>

<p align="center">
  <a href="#download"><strong>Download</strong></a>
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

## The editor

<p align="center">
  <img src="docs/images/ide.png" alt="The moonBASIC editor with the Greenwood game's source open" width="100%">
</p>

Code completion and hover help for every command, **F5** to run with the output beside your code, a debugger with breakpoints, stepping and watches, a searchable command browser, project templates, and **F7** to package a game for players. It's the same on Windows, Linux, and macOS.

## Download

Each download has the editor, the compiler, the manual, 120+ examples, and two complete games with their source. You don't need Go, a C compiler, or anything else.

| Your computer | Download | Then |
| --- | --- | --- |
| **Windows** 10 or 11 | [**moonBASIC-2.1.0-windows-amd64.zip**](https://github.com/CharmingBlaze/moonbasic/releases/latest/download/moonBASIC-2.1.0-windows-amd64.zip) | Unzip, open **moonBASIC.exe** |
| **Linux** (x86_64) | [**moonBASIC-2.1.0-x86_64.AppImage**](https://github.com/CharmingBlaze/moonbasic/releases/latest/download/moonBASIC-2.1.0-x86_64.AppImage) | `chmod +x` it, then run it |
| | [moonBASIC-2.1.0-linux-amd64.tar.gz](https://github.com/CharmingBlaze/moonbasic/releases/latest/download/moonBASIC-2.1.0-linux-amd64.tar.gz) | Unpack, run `./moonbasic` |
| | [moonBASIC-2.1.0.flatpak](https://github.com/CharmingBlaze/moonbasic/releases/latest/download/moonBASIC-2.1.0.flatpak) | `flatpak install moonBASIC-2.1.0.flatpak` |
| **macOS**, Apple silicon | [**moonBASIC-2.1.0-darwin-arm64.tar.gz**](https://github.com/CharmingBlaze/moonbasic/releases/latest/download/moonBASIC-2.1.0-darwin-arm64.tar.gz) | Unpack, open **moonBASIC.app** |
| **macOS**, Intel | [moonBASIC-2.1.0-darwin-amd64.tar.gz](https://github.com/CharmingBlaze/moonbasic/releases/latest/download/moonBASIC-2.1.0-darwin-amd64.tar.gz) | Unpack, open **moonBASIC.app** |

### Or download this repository

This repository is the SDK too. Click **Code → Download ZIP** (or `git clone` it), unpack it, and open the editor for your OS:

| | Open |
| --- | --- |
| Windows | **moonBASIC.exe** |
| Linux | **moonBASIC-linux** (`./moonBASIC-linux` in a terminal) |
| macOS, Apple silicon | **moonBASIC.app** |

The compiler for each OS is in `bin/` (`moon.exe` on Windows, `moon` on Linux): `bin/moon examples/valley.mb` runs a program from the command line. Intel Macs: use the download above.

**Just want to play?** *Greenwood* and *The Black Veil* are also on the [releases page](https://github.com/CharmingBlaze/moonbasic/releases/latest) on their own for each OS. Unzip and play.

**You need** graphics with OpenGL 3.3, which almost any computer made since 2012 has.

<details>
<summary><strong>First run on each OS</strong></summary>

- **Windows** may say *"Windows protected your PC"* because the programs aren't signed yet. Click **More info**, then **Run anyway**.
- **Linux:** the editor's window uses WebKitGTK (`libwebkit2gtk-4.1`), already on most desktops. On Ubuntu: `sudo apt install libwebkit2gtk-4.1-0`. The Flatpak brings its own. Games need X11 or XWayland.
- **macOS:** the app isn't notarized yet. The first time, right-click **moonBASIC.app**, choose **Open**, then **Open** again. If macOS says it is damaged, run `xattr -dr com.apple.quarantine moonBASIC.app` in Terminal. On Intel Macs, 3D physics uses moonBASIC's built-in engine instead of Jolt: everything runs, but vehicles, cloth, and joints are simpler.

There's no installer. To uninstall, delete the folder (or the AppImage).

</details>

## Made with moonBASIC

<table>
  <tr>
    <td width="50%"><img src="docs/images/greenwood.png" alt="Greenwood title screen over a pine forest"><br><strong>Greenwood</strong>: a hunting game on a generated forest island. Source in <a href="games/hunter">games/hunter</a>.</td>
    <td width="50%"><img src="docs/images/black_veil.png" alt="The Black Veil title screen in front of a windmill at dusk"><br><strong>The Black Veil</strong>: an action-adventure night in the village of Black Hollow. Source in <a href="games/black_veil">games/black_veil</a>.</td>
  </tr>
</table>

### 3D

<table>
  <tr>
    <td width="50%"><img src="docs/images/valley.png" alt="Lake valley with reflections and forests"><br>Terrain, forests, clouds, and water reflections. <a href="examples/valley.mb">valley.mb</a></td>
    <td width="50%"><img src="docs/images/city.png" alt="A city of 8,776 buildings"><br>8,776 buildings merged into 676 draws. <a href="examples/city.mb">city.mb</a></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/editor.png" alt="The scene editor with a hierarchy, gizmo and inspector"><br>The scene editor: place, move, and save objects. <a href="docs/SCENES.md">Scenes</a></td>
    <td width="50%"><img src="docs/images/retro.png" alt="One scene in eight retro looks"><br>One line of code for a retro look: PS1, N64, Game Boy, PICO-8, DOS. <a href="docs/RETRO.md">Retro</a></td>
  </tr>
</table>

### 2D

<table>
  <tr>
    <td width="50%"><img src="docs/images/tilemap2d.png" alt="A Tiled map with paths, flowers and crates"><br>Tiled maps with layers you can paint while it runs. <a href="examples/tilemap2d.mb">tilemap2d.mb</a></td>
    <td width="50%"><img src="docs/images/lighting2d.png" alt="2D lights casting shadows from walls"><br>2D lights and shadows: a flashlight, a lantern, day and night. <a href="examples/lighting2d.mb">lighting2d.mb</a></td>
  </tr>
</table>

Every picture here is a real screenshot of a program in this repository.

## What the engine does

- **3D:** meshes, glTF and FBX models, skinned animation, PBR materials, shadows, post-processing, custom shaders, terrain, water, weather, particles, retro looks.
- **2D:** sprites, Tiled maps, cameras, 2D lighting and particles.
- **Physics:** Jolt in 3D (bodies, joints, characters, cars, tanks, boats, cloth) and Chipmunk in 2D.
- **And:** audio (wav, ogg, mp3, flac), UI, scenes and a scene editor, an ECS, pathfinding and crowds, and LAN multiplayer.
- **Ship it:** `moon build` packages a game for the OS you build on: a folder on Windows and Linux, a `.app` on macOS. Players need nothing installed.

[docs/STATUS.md](docs/STATUS.md) lists what is complete and what is partial.

## The manual

Start with **[Getting started](docs/GETTING_STARTED.md)**, then **[the guide](docs/GUIDE.md)**: values, loops, functions, the frame loop, a 3D scene, a 2D scene, physics, walking and saving, each as a short program you can run. The same pages are in the download as **Start Here.html** and `docs/`.

| Reference | Topic guides | |
| --- | --- | --- |
| [Language](docs/LANGUAGE.md) | [Graphics](docs/GRAPHICS.md) · [Lighting](docs/LIGHTING.md) · [Shadows](docs/SHADOWS.md) | [Physics](docs/PHYSICS.md) · [Vehicles](docs/VEHICLES.md) |
| [Every command](docs/COMMANDS.md) | [Meshes](docs/MESHES.md) · [Animation](docs/ANIMATION.md) · [PBR](docs/PBR.md) | [Audio](docs/AUDIO.md) · [UI](docs/UI.md) · [Scenes](docs/SCENES.md) |
| [Packaging a game](docs/RELEASE.md) | [Terrain](docs/TERRAIN.md) · [Water](docs/WATER.md) · [Weather](docs/WEATHER.md) | [Networking](docs/NETWORK.md) · [Navigation](docs/NAV.md) |
| [The editor and projects](docs/STUDIO.md) | [Particles](docs/PARTICLES.md) · [Post FX](docs/POSTFX.md) · [Shaders](docs/SHADERS.md) | [ECS](docs/ECS.md) · [Debugging](docs/DEBUG.md) |

The full list is in [docs/](docs/).

## Examples and games

Every program in the download is also here to read: [examples/](examples/) has the single-idea demos, and [games/](games/) has the source of *Greenwood* (`games/hunter`) and *The Black Veil* (`games/black_veil`). Prefer VS Code? [editors/vscode](editors/vscode) adds moonBASIC highlighting, completion, and hover help.

## License

[MIT](LICENSE).
