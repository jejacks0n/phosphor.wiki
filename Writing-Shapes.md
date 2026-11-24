# Writing shapes

A shape is one more kind in the Shape tool's row on VECTOR, after Rectangle, Ellipse and Polygon. A drag draws it live,
and letting go makes it a path, which Vector select and the Node tool change like any other and which draws without the
plugin. While a drawn one is selected, its options show, and a change draws it again.

## The smallest shape

`phosphor-plugin.json`:

```json
{
  "phosphor": 1,
  "id": "jane.star",
  "name": "Star",
  "version": "1.0.0",
  "author": "Jane",
  "script": "star.js"
}
```

`star.js`: a star with Points points, its inner corners at Depth of the way in.

```js
function outline({ points, depth }) {
  const corners = [];
  for (let i = 0; i < points * 2; i++) {
    const turn = -Math.PI / 2 + (Math.PI * i) / points; // from the top, clockwise
    const r = i % 2 ? 0.5 * (1 - depth / 100) : 0.5;
    corners.push([0.5 + r * Math.cos(turn), 0.5 + r * Math.sin(turn)]);
  }
  return [{ closed: true, points: corners }];
}

export default {
  shapes: [{
    id: 'star',
    name: 'Star',
    icon: '<svg viewBox="0 0 16 16"><path d="M8 1.5L9.8 6 14.5 6.2 10.8 9.2 12 13.8 8 11.2 4 13.8 5.2 9.2 1.5 6.2 6.2 6z" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linejoin="round"/></svg>',
    options: [
      { id: 'points', kind: 'slider', name: 'Points', min: 3, max: 12, step: 1, default: 5 },
      { id: 'depth', kind: 'slider', name: 'Depth', min: 0, max: 90, step: 1, default: 50 },
    ],
    outline,
  }],
};
```

- `outline(options)` gets the shape's values by id and gives back a list of outlines, each `{ closed, points }`, in a
  box of its own: 0 to 1 across and 0 to 1 down. Phosphor stretches that box over the one you drag, so a shape that
  fills its box fills the drag.
- A point is `[x, y]`, a corner, or `[x, y, inX, inY, outX, outY]`, a point with handles, each handle given as the way
  from its point.
- `icon` is as a brush's ([Writing brushes](Writing-Brushes)).

The full rules: [docs/plugins.md, Writing a shape](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#writing-a-shape).
The official [Superformula](https://github.com/jejacks0n/phosphor/tree/main/plugins/superformula) draws stars, flowers
and soft polygons.

## Limits

- **The same values, the same outlines.** `outline` is called at a drag's first move, and again whenever an option
  changes on a selected shape (at every step of a slider's drag), so it should depend on its values alone.
- **It doesn't know its box.** It gets only its values and is stretched over the drag, so it can't keep, say, a corner's
  radius the same at every size.
- **Placed about the middle.** A shape that should stay put as its values change is best placed about the box's middle,
  as the star is, not fitted to its own bounds, which move with the values.
- **1 to 200 outlines and 500 points in all**, each outline at least 2 points, `closed` true or false (a boolean, not
  just truthy), every number finite. Anything else, or an `outline` that throws, draws nothing for that drag: a toast
  says "Star couldn't draw: …".
- **Once its points are edited by hand**, it's a plain path: its options no longer draw it again.
- **Not in rooms.** A room's Shape tool has no plugin shapes; one drawn before is a plain path there.
- Shapes have no keys. The values for the next drag are kept in the browser.
