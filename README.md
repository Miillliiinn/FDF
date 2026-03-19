# FdF - Fil de Fer
*This project has been created as part of the 42 curriculum by tmilin.*

## Description

**FdF** (Fil de Fer - "wireframe" in French) is a 42 project that consists of rendering a 3D wireframe map from a file containing a grid of altitude values. Each value represents the height of a point in space, and the program connects all adjacent points with lines to form a mesh.

The result is a graphical window displaying the map projected in **isometric view**.

### Rendering

The program reads a `.fdf` map file where each integer represents the altitude (`z`) of a point at position `(x, y)` in the grid. Every point is connected to its right and bottom neighbors by a line, forming the wireframe.

### Bresenham's Line Algorithm

To draw lines between two points on screen, this project uses **Bresenham's line algorithm**. This algorithm determines which pixels to color in order to approximate a straight line between two points using only integer arithmetic — no floating point, making it fast and precise.

The principle is to step along the dominant axis (whichever has the greater delta) and calculate, at each step, whether the pixel on the secondary axis should be incremented. This is controlled by an accumulating error term.

```
dx = |x1 - x0|     dy = |y1 - y0|
err = dx - dy

at each step:
  color pixel (x, y)
  e2 = 2 * err
  if e2 > -dy → err -= dy, x += step_x
  if e2 <  dx → err += dx, y += step_y
```

### Isometric Projection

To give the map a 3D appearance, the 3D coordinates `(x, y, z)` are converted to 2D screen coordinates using an **isometric projection**:

```C
iso_x = (x - y) * cos(30°)
iso_y = (x + y) * sin(30°) - z
```

In practice, using the fixed angle approximation:

```c
*x = (LARGEUR / 2.5) + (tmp_x - tmp_y) * cos(ANGLE) / 2.81;
*y = (HAUTEUR / 2.81) + (((tmp_x + tmp_y) * sin(ANGLE)) - z) / 3;
```

This gives equal visual weight to all three axes, creating the characteristic isometric look without perspective distortion.

---

## Instructions

### Compilation

```bash
make        # Compile the project
make clean  # Remove object files
make fclean # Remove object files and binary
make re     # fclean + compile
```

### Usage

```bash
./fdf maps/42.fdf
```

Pass any valid `.fdf` map file as argument. Several test maps are usually provided with the subject.

### Controls

| Key / Action | Effect |
|---|---|
| `ESC` or close window | Exit the program |

### Requirements

- **MiniLibX** (provided by 42 or compiled from sources)
- Linux or macOS
- `gcc` with `-Wall -Wextra -Werror`

---

## Resources

### Bresenham's Line Algorithm

- [Wikipedia - Bresenham's line algorithm](https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm)
- [Lode's Computer Graphics Tutorial](https://lodev.org/cgtutor/raycasting.html) — general graphics fundamentals

### Isometric Projection

- [Wikipedia - Isometric projection](https://en.wikipedia.org/wiki/Isometric_projection)
- [2D isometric games basics](https://gamedevelopment.tutsplus.com/tutorials/creating-isometric-worlds-primer-for-game-developers--gamedev-6511)

### MiniLibX

- [MiniLibX documentation (harm-smits)](https://harm-smits.github.io/42docs/libs/minilibx)
- [MiniLibX Linux sources](https://github.com/42Paris/minilibx-linux)

### AI usage

- **Concept clarification** - understanding the mathematics behind isometric projection and how to apply it to a grid of 3D points.
- **Bresenham debugging** - tracing edge cases in the line drawing algorithm (steep lines, negative deltas, single-pixel lines).