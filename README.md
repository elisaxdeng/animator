# Animator 🌸

**Live app:** https://elisaxdeng.github.io/animator/
**Demo video:** [Watch on Google Drive](https://drive.google.com/file/d/1kulqPzWd9NnoMTKqA7zR0nFvJ2_bNso-/view?usp=sharing)

Animator is a web app for program-generated drawings. You write a small `draw` function in a Gleam-like language, and the app animates the lines it returns on a canvas, live as you type. A shape slider passes a number into your function, and a speed slider controls the playback.

I built it for the Animator project in CS 61A (UC Berkeley, Fall 2026). My extension adds a **theme system**.

## Themes

Pick a theme from the **Theme** menu to restyle any drawing without changing its code. The app remembers your choice.

| Theme | Look |
| --- | --- |
| **Classic** | The original look: gold lines on a dark background |
| **Y2K** | Holographic pink, purple and cyan lines with a glow on iridescent chrome. A sparkle rides the tip of each line as it draws, and finished lines leave twinkling stars |
| **Vaporwave** | Neon pink, cyan and mint lines over a purple sunset with a grid |
| **Terminal** | Glowing phosphor-green lines on a black screen with scanlines, drawn behind a blinking cursor |
| **Blueprint** | Thin white dashed lines on blue drafting paper, drawn under a moving crosshair |
| **Risograph** | Bright inks on speckled paper. Overlapping inks blend like real ink, and each ink is slightly out of line, like a misregistered print |

Each theme sets the background, the menus and sliders, a color palette, and how lines are drawn: glow, dashes, thickness, a decoration on the pen tip, stars, misregistration and overprinting. Switching themes doesn't restart the animation.

## New shapes for draw functions

| Shape | What it draws |
| --- | --- |
| `Color(r, g, b)` | A color, with each amount from 0 to 255 |
| `ColorLine(start, end, color)` | A line in exactly that color, in every theme |
| `InkLine(start, end, ink)` | A line in the theme's color number `ink`, so its color changes with the theme |

Plain `Line`s still work. In the colorful themes, they cycle through the theme's palette.

```gleam
fn draw(shape_slider: Int) -> List(Path) {
  let green = Color(70, 170, 90)
  [
    // Always green, whatever the theme.
    Path(ColorLine(Point(0, 400), Point(0, 0), green), 0, 10, 4),
    // Changes color with the theme.
    Path(InkLine(Point(0, 0), Point(150, -150), 0), 10, 20, 3),
    Path(InkLine(Point(0, 0), Point(-150, -150), 1), 10, 20, 3),
  ]
}
```

## Try it

1. Open the [live app](https://elisaxdeng.github.io/animator/).
2. Choose **+ New drawing…** in the Drawing menu and write a `draw` function, or start from one of the examples.
3. Switch themes, and use the sliders to change the shape and the speed.

The **Built-ins** panel under the editor lists every shape and function you can use.

## Built with

[Gleam](https://gleam.run) compiled to JavaScript, the [Lustre](https://hexdocs.pm/lustre/) web framework, and an HTML canvas for the animation. The course provided the starter code. I completed the project and designed the theme extension.
