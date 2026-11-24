# Writing solvers

A solver is a way to choose each cell's character. It's added to the **Choose characters** list, after the built-ins,
and it's a kind of **By shape**: Phosphor hands it each cell as By shape sees it, 32 samples of the picture (4 across, 8
down) with the layer's palette, style and set of characters, and it gives back a character and two colors.

## The smallest solver

`phosphor-plugin.json`:

```json
{
  "phosphor": 1,
  "id": "jane.shades",
  "name": "Shades",
  "version": "1.0.0",
  "author": "Jane",
  "script": "shades.js"
}
```

`shades.js`: each cell is a shade block, `░` to `█` by how bright the cell is, in the cell's mean color on black.

```js
const SHADES = '░▒▓█';
const BLACK = { r: 0, g: 0, b: 0 };

function solve(cell, look) {
  let r = 0, g = 0, b = 0;
  for (let i = 0; i < 32; i++) {
    const [sr, sg, sb] = cell.sample(0, 0, i); // one array, overwritten by the next call
    r += sr; g += sg; b += sb;
  }
  const mean = { r: r / 32, g: g / 32, b: b / 32 };
  const light = look.gray(mean) * (1 + look.options.boost / 100);
  return { char: SHADES[Math.min(3, Math.floor(light / 64))], fg: mean, bg: BLACK };
}

export default {
  solvers: [{
    id: 'shades',
    name: 'Shades',
    styles: ['ansi', 'colorAscii', 'ascii'],
    reach: 0,
    chars: SHADES,
    options: [
      { id: 'boost', kind: 'slider', name: 'Boost', min: 0, max: 100, step: 1, default: 0 },
    ],
    solve,
  }],
};
```

- `styles` (required) are the art styles it works in. In any other, the layer shows By shape.
- `reach` (required, 0 to 4) is how many cells away it reads. `cell.sample(dx, dy, i)` gives sample `i` of the cell
  `dx` across and `dy` down, as `[r, g, b]`, 0 to 255; past `reach` it throws.
- `chars` are characters of its own, added to the layer's set for it, so it can draw `░` where the set has none.
- `solve(cell, look)` returns `{ char, fg, bg }`, a color being `{ r, g, b }` or `[r, g, b]` (0 to 255) or a palette
  index. `look`
  holds the layer's settings (`look.options`, `look.palette`, `look.style`, `look.glyphs`) and By shape's helpers:
  `look.gray`, `look.mix`, `look.nearest`, and `look.byShape()`, By shape's own pick for the cell, to leave a cell to it.

The full list of what `cell` and `look` hold:
[docs/plugins.md, Writing a solver](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#writing-a-solver).
The official [Outlines](https://github.com/jejacks0n/phosphor/tree/main/plugins/outlines) reads its neighbors
(reach 1), has a second pass, `refine`, that reads the characters the first chose around it, and has a shader.

## Limits

- **The result is held to the layer.** A color gets the palette's nearest. A character the layer's set and your `chars`
  don't hold is the set's first, and the plugin's row in the Plugins dialog says so. Color ASCII's background is black,
  and Monochrome ASCII is white on black, whatever you return. A channel under 0 or over 255 is held to the range. A
  channel that isn't a finite number (`NaN`, say), or an index the palette doesn't have, is black, so the mistake shows.
- **Objects are reused.** `cell.sample`'s array, `look.byShape()`'s answer and `cell` itself are each one object for
  every call. Copy what you keep.
- **Reach costs.** When part of the drawing changes, the changed area grown by `reach` is worked out again (and by twice
  that with `refine`). Choose the smallest reach that does the job.
- **Reach stops at paint.** Where paint is drawn over the picture, and on a layer above the base's group, a solver sees
  its own cell only, with no second pass, so a drawing stays the same when its layers are merged.
- **`chars`**: 32 at most, no control characters, combining marks or two-column characters.
- **A pass that throws** stands the layer in with By shape, and the plugin's row says why.
- **The shader is optional.** A solver can give each pass in GLSL ES 3.00 too, so the graphics card does a large
  drawing. The JavaScript is the reference: Phosphor checks the shader against it before using it, and uses it only
  where By shape uses its own:
  [docs/plugins.md, The shader](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#the-shader). Use only
  the names listed there (`sampleAt`, `put`, `cell` and the rest). Phosphor's own begin `ph_` and can change in any
  release, so don't use or declare a name that begins `ph_` (as of the first release). Functions and constants the
  passes share go in the shader's `helpers`, put before each pass's function: a pass is one function's body.
- **Not in rooms.** A room doesn't offer plugin solvers, and a drawing with a layer on one can't be hosted.
- **A drawing without the plugin** keeps the choice and its options, and shows By shape until the plugin is back. It
  keeps the solver's and the plugin's names too, so its note says which plugin to install ("Shades isn't installed.").
