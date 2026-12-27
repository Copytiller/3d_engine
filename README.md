[README_3d_engine.md](https://github.com/user-attachments/files/36882920/README_3d_engine.md)
# 3D Engine
A rudimentary first-person 3D engine written in C++ with raylib, for moving around a scene and drawing with lines and shapes in 3D.

The source is `Rude_3D.c`, packed with a Windows build inside `Rudimentary 3D Engine (C++) (v2).rar`.

### Feature List
- First-person camera with mouse look and sprinting.
- Placing the two end points of a line in 3D space, at an adjustable distance.
- Saving and restoring a camera position.
- Randomly generated pillars, a floor grid, a sky sphere and other scenery.
- On-screen position, target and FPS readout.

### Controls
| Input | Action |
|---|---|
| WASD / arrow keys | Move |
| Mouse | Look |
| Left Shift | Sprint |
| Mouse wheel | Change placement distance |
| Hold 1 / 2 | Move a line end point |
| 4 / 5 | Save / restore position |
| Hold 7 | Show position readout |
| Hold 9 | Move down |
| Right click or 3 | Toggle cursor |

## Quick Start
1. Extract the `.rar` file
2. Download [raylib](https://www.raylib.com/) (not included)
3. Compile `Rude_3D.c` with a C++ compiler, linked against raylib
4. Run the program

> [!IMPORTANT]
> The code uses C++ syntax despite the `.c` extension, so compile it as C++. It also loads `resources/skybox.png`, which is not in the archive.
