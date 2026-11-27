<div align="center">

# 🧱 cub3D

**A first-person 3D maze explorer built with raycasting in C, inspired by Wolfenstein 3D.**

![Language](https://img.shields.io/badge/language-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Graphics](https://img.shields.io/badge/graphics-MiniLibX-ff69b4?style=for-the-badge)
![School](https://img.shields.io/badge/school-1337%20%7C%2042-000000?style=for-the-badge&logo=42&logoColor=white)
![Status](https://img.shields.io/badge/status-work%20in%20progress-yellow?style=for-the-badge)

</div>

---

> 🚧 **Work in progress.** I'm currently in the learning phase: studying how raycasting works before building the full project. This README describes the goal and the roadmap and will be updated as the project grows.

## 📖 About

**cub3D** is a 42 graphics project. The goal is to render a **3D view of a maze from a 2D map** using **raycasting**, the technique behind *Wolfenstein 3D* (1992). The player moves through the maze in first person, with textured walls and a coloured floor and ceiling.

The project is a hands-on introduction to:
- 📐 **Math for graphics**: trigonometry, vectors, field of view
- 🎯 **Raycasting algorithms**: DDA (Digital Differential Analysis)
- 🖼️ **Rendering**: drawing pixels, textures and frames with MiniLibX
- 🗺️ **Parsing**: reading and validating a `.cub` scene file

## 🔦 How raycasting works

```
          top view (2D map)                      what the player sees (3D)
   ┌───┬───┬───┬───┬───┐
   │ █ │ █ │ █ │ █ │ █ │                    ┌──────────────────────────┐
   ├───┼───┼───┼───┼───┤                    │        ceiling           │
   │ █ │   │   ╲   │ █ │   rays ──►         │ ▌ ▐█▌ ▐███▌  ▐█▌  ▌       │
   ├───┼───┼───┼─╲─┼───┤                    │ ▌ ▐█▌ ▐███▌  ▐█▌  ▌       │
   │ █ │   │ P ──── │ █ │                    │         floor            │
   └───┴───┴───┴───┴───┘                    └──────────────────────────┘
```

1. For each vertical column of the screen, cast a **ray** from the player across the field of view.
2. Step the ray through the grid (**DDA**) until it hits a wall.
3. Measure the **distance** to the wall, corrected to avoid the "fish-eye" effect.
4. Draw a vertical wall slice whose **height is inversely proportional** to that distance: closer walls look taller.
5. Pick the **texture** based on the wall's side (North / South / East / West).

## 🎯 Planned features (mandatory part)

- [ ] Parse a `.cub` scene file:
  - Wall textures: `NO`, `SO`, `WE`, `EA`
  - Floor and ceiling colours: `F 220,100,0` and `C 225,30,0`
  - A map made of `1` (wall), `0` (floor) and `N` / `S` / `E` / `W` (player start and direction)
- [ ] Validate the map: closed by walls, exactly one player, no invalid characters
- [ ] Raycasting engine with DDA
- [ ] Textured walls depending on the side that was hit
- [ ] Movement: `W` `A` `S` `D` to move, `←` `→` to look around
- [ ] Clean exit with `ESC` or the window's ❌ button
- [ ] Clear `Error` messages for invalid scene files

### ⭐ Bonus ideas

- [ ] Wall collisions
- [ ] Minimap
- [ ] Doors that open and close
- [ ] Animated sprites
- [ ] Rotate the view with the mouse

## 🗺️ Example `.cub` file

```
NO ./textures/north.xpm
SO ./textures/south.xpm
WE ./textures/west.xpm
EA ./textures/east.xpm

F 220,100,0
C 225,30,0

1111111111111
1000000000001
1011100001101
1000000N00001
1111111111111
```

## 📚 Learning resources

- 📁 [`learning_cub3d/exemple.c`](./learning_cub3d/exemple.c): a reference raycaster (OpenGL / GLUT) from the [3DSage YouTube tutorial](https://www.youtube.com/watch?v=gYRrGTC7GtA), which I'm studying to understand the algorithm. It's not part of the final project.
- [Lode's Computer Graphics Tutorial: Raycasting](https://lodev.org/cgtutor/raycasting.html), the classic reference for the DDA approach
- [MiniLibX documentation](https://harm-smits.github.io/42docs/libs/minilibx)

## 🛠️ Build & run *(coming soon)*

```bash
git clone https://github.com/mgarouj/cub3d.git
cd cub3d
make
./cub3D maps/map.cub
```

---

<div align="center">Made with ☕ by <a href="https://github.com/mgarouj">mgarouj</a> at 1337 / 42 Network</div>
