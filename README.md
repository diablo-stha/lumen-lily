# Lumen Lily

A bouquet of lilies that blooms in real time: more than 400,000 glowing points, drawn by hand-written WebGL 2 shaders in one HTML file with no libraries.

**[▶ Live demo](https://diablo-stha.github.io/lumen-lily/)**

<p align="center">
  <img src="assets/preview.jpg" alt="Three pink Stargazer lilies, a closed bud and a faded drooping lily, made of glowing particles on a dark misty background" width="420">
</p>

## Features

- **Real-time bloom.** Three lilies open one after another. Their petals unfurl and curl back, and the stamens spread and release drifting pollen. A closed bud and a faded, drooping lily complete the bouquet.
- **Built from particles.** Every petal, stamen, stem and leaf is made of points. The petal edges carry a silky, glowing fringe.
- **Live lighting.** Petals are lit as the camera moves, with light showing through when they're backlit and a soft rim glow on edges facing away from you.
- **Four cultivars.** Stargazer, Casa Blanca, Tiger and Moonlight. Switching between them blends smoothly, and the background follows.
- **An atmospheric background.** Drifting mist, a soft light beam, blurred light orbs and a glow (bloom) effect, all procedural.
- **Wind.** Each flower sways on its own, and a slider controls how strong the wind is.
- **Works with any input.** Mouse, touch and keyboard all work, and the page respects your system's reduced-motion setting.

## Controls

| Action | Mouse / touch | Keyboard |
| --- | --- | --- |
| Orbit the bouquet | Drag | |
| Zoom | Scroll / pinch | |
| Bloom or close | Bloom button | `B` |
| Switch cultivar | Colour swatches | `1` – `4` |
| Toggle pollen | Pollen button | `P` |
| Pause | Pause button | `Space` |
| Hide the controls | Corner button | `H` (double-click or `Esc` to restore) |
| Capture a still | Camera button | |

## How it works

All of the geometry is computed on the GPU every frame. The CPU only uploads, once at startup, the parameters of each point (where it sits on its petal and a few random values).

1. **Parametric petals.** Each petal is a curved surface. Its centre line follows a cubic curl, and on top of that come a central groove, wavy edges, a twist and a backward bend. The vertex shader evaluates that surface for every point, using the current bloom amount. That's why the flowers can open smoothly with no pre-baked animation.
2. **Lighting per point.** Surface normals come from finite differences of the same petal function. With them the shader computes wrapped diffuse light, a specular highlight, rim light and light passing through the petal.
3. **Two render passes.** Solid points are drawn with depth testing as round discs. Glow points (petal fringe, pollen, floating dust) are then added on top, with a depth-of-field blur that grows with distance from the focal plane.
4. **Post-processing.** The scene is rendered to a half-float framebuffer (16 bits per colour channel). A bright pass and separable Gaussian blurs at ½ and ¼ resolution produce the glow. A final pass composites the procedural background, applies soft highlight compression, a vignette and film grain.

## Run it locally

There's no build step. Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

Needs a browser with **WebGL 2**: current Chrome, Edge, Firefox or Safari.

## Project structure

```
index.html          the whole app: markup, styles, shaders and scripts
assets/preview.jpg  screenshot used in this README
```

## See also

[Lumen Lotus](https://github.com/diablo-stha/lumen-lotus), a lotus pond with live reflections, built in the same style.

## License

[MIT](LICENSE)
