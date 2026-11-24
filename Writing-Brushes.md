# Writing brushes

A brush is a tool that lays paint, in PIXEL and in ANSI. Brushes show in the toolbar after the built-in tools, each
with its icon, and its options show in the options row while it's chosen. Phosphor does the rest as it does for the
Brush: Shift-click draws a line from the last stroke, Alt picks a color, a selection limits where it paints, and a
stroke is one undo step.

## The smallest brush

`phosphor-plugin.json`:

```json
{
  "phosphor": 1,
  "id": "jane.spray",
  "name": "Spray",
  "version": "1.0.0",
  "author": "Jane",
  "script": "spray.js"
}
```

`spray.js`: the foreground color, sprayed in dots over a round brush's footprint.

```js
function move(from, to, paint) {
  const density = paint.options.density / 100;
  for (const { x, y, alpha } of paint.dab(from, to, paint.options.size, 0.5)) {
    if (Math.random() < density * alpha) paint.put(x, y, paint.fg, 1);
  }
}

export default {
  brushes: [{
    id: 'spray',
    name: 'Spray',
    icon: '<svg viewBox="0 0 16 16"><circle cx="8" cy="8" r="1.5" fill="currentColor"/><circle cx="4" cy="5" r="1" fill="currentColor"/><circle cx="12" cy="4" r="1" fill="currentColor"/><circle cx="11" cy="11" r="1" fill="currentColor"/><circle cx="4" cy="12" r="1" fill="currentColor"/></svg>',
    key: 'Y',
    size: 'size',
    options: [
      { id: 'size', kind: 'slider', name: 'Size', min: 1, max: 20, step: 1, default: 8 },
      { id: 'density', kind: 'slider', name: 'Density', min: 1, max: 100, step: 1, default: 30 },
    ],
    move,
  }],
};
```

- A press calls `begin(at, paint)` (optional), then `move(from, to, paint)` for the press and each move of the pointer,
  then `end(paint)` (optional) at the release. A place is `{ x, y }` in grid pixels, fractional as the pointer gives it.
- `paint` is one object for the whole stroke. `paint.dab(from, to, size, hardness)` gives the pixels a round brush
  covers, as the Brush lays them, so a brush needn't work out its own footprint. `paint.put(x, y, color, alpha)` paints
  one pixel over what the layer had when the stroke began, a color being `{ r, g, b }` or `[r, g, b]`, 0 to 255; `paint.set` makes it exactly a color, or clears it.
  `paint.shown(x, y)` and `paint.own(x, y)` read what's there. `paint.fg`, `paint.bg` and `paint.options` are what
  they say.
- `size` names the slider that is the brush's size: it gets the Brush's circle under the pointer, and `[` and `]` step
  it.
- `key` is a letter, or Shift and a letter. A key a built-in tool has, or an earlier brush asked for, isn't given, and
  the brush is picked from the toolbar instead.
- `icon` is an SVG, drawn in `currentColor` so it takes the toolbar's colors in every theme. Phosphor reads it and
  writes it again, keeping only plain shapes:
  [docs/plugins.md, Icons](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#icons). An icon saved from a
  drawing program usually needs its `<title>`, classes, styles and transforms taken out first.

The full `paint`: [docs/plugins.md, Writing a brush](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#writing-a-brush).
The official [Smear](https://github.com/jejacks0n/phosphor/tree/main/plugins/smear) reads the colors under it and
drags them along.

## Limits

- **Paint, never characters.** A brush reads and lays paint. On the base it's the base's own pixels, opaque. In ANSI
  the cells show it as the Brush's paint shows with **Draw with: Colors only**. A letter typed on the layer stays,
  tinted by the paint over it.
- **A stroke reads the drawing as it was when the stroke began.** `shown` and `own` never give back the stroke's own
  paint, and a later write to a pixel replaces the earlier one: puts don't build up. A brush that wants them to keeps
  its own account, as Smear does.
- **Writes are whole pixels on the grid**, inside the selection when there is one; any other is ignored. The writes of
  one call are laid together when it returns.
- **A brush that throws** stops its stroke: what it laid is taken back, a toast says "Spray failed: …", and the plugin's
  row says so until a Reload.
- **Not in rooms.** A room's toolbar has no plugin brushes.
- Its options' values are kept in the browser, for each brush, not in the drawing.
