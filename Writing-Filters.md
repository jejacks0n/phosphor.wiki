# Writing filters

A filter is an effect on the picture, written for the graphics card in GLSL. Each filter is a group in the settings
column after **Image filters**, with its options, a fold and a Reset, shown where Image filters are: with the base picked
and a picture open.

## The smallest filter

`phosphor-plugin.json`:

```json
{
  "phosphor": 1,
  "id": "jane.negative",
  "name": "Negative",
  "version": "1.0.0",
  "author": "Jane",
  "script": "negative.js"
}
```

`negative.js`: the picture turned toward its negative by Amount.

```js
const PASS = `
  vec3 c = pixel(vec2(0.0));
  return mix(c, vec3(1.0) - c, opt_amount / 100.0);`;

export default {
  filters: [{
    id: 'negative',
    name: 'Negative',
    options: [
      { id: 'amount', kind: 'slider', name: 'Amount', min: 0, max: 100, step: 1, default: 0 },
    ],
    passes: [PASS],
  }],
};
```

- A pass is the body of a function that returns the pixel's new color as a `vec3`, 0 to 1 a channel. Phosphor puts it
  after a prelude that gives `pixel(vec2 d)`, the color `d` pixels away as the pass before left it, `uv` and
  `uResolution`, `luma(vec3 c)`, and `opt_<id>` for each option: a `float` for a slider, a `bool` for a checkbox, an
  `int` for a choice, a `vec3` (0 to 1) for a color.
- `passes` holds 1 to 4 passes, run in order, each reading what the one before left. A pass is one function's body, so
  functions and constants the passes share go in `helpers`, a string Phosphor puts before each pass's function.

The full prelude: [docs/plugins.md, Writing a filter](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#writing-a-filter).
The official [Aberration](https://github.com/jejacks0n/phosphor/tree/main/plugins/aberration) splits the colors
sideways.

## Limits

- **It runs only while an option is off its default.** So installing a filter changes no drawing, and Reset puts it
  back. Make each default the setting that changes nothing, as Amount 0 is here. A filter needs at least one option (as of the first release).
- **GLSL ES 3.00** (as of the first release), the language a solver's shader is in: loops can run as far as an option
  says, and there are whole numbers. It keeps some words for itself, so a variable named `sample`, `filter`, `input`,
  `output`, `common` or `active` doesn't build. A browser without WebGL 2 builds no filter. Use only the names the
  prelude lists: Phosphor's own begin `ph_` and can change in any release, so don't use or declare one.
- **No JavaScript twin.** The picture is made only on the graphics card. A pass that doesn't build is skipped, with the
  rest of its filter, and its group shows the compiler's log.
- **Where it runs.** After Blur, Simplify and Edges, before the color sliders, Sharpen and the palette, everywhere the
  picture's effects run: the canvas, exports and Bake. It changes the picture only, never paint or characters. Two
  filters run in the order their groups show, by plugin id and then filter id (as of the first release).
- **Its values are the drawing's**, saved with it, and each change is an undo step.
- **Not in rooms.** A room shows no plugin filter groups, and a drawing holding a filter's values can't be hosted until
  it's Reset.
- **A drawing without the plugin** keeps the values, shows the picture without the filter, and says which is missing.
