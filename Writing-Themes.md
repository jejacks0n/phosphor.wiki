# Writing themes

A theme colors Phosphor itself: the panels, buttons, words and borders around the art, never the art. It's all in the
manifest, so a theme-only plugin is one file and runs no code. Once it's installed and on, its themes are in a select
under the Dark, Light and System icons at the bottom of the settings panel.

## The smallest theme

```json
{
  "phosphor": 1,
  "id": "jane.ember",
  "name": "Ember",
  "version": "1.0.0",
  "author": "Jane",
  "themes": [
    {
      "id": "ember",
      "name": "Ember",
      "base": "dark",
      "colors": {
        "background": "#1a0f0a",
        "surface-0": "#21140d",
        "accent": "#ff8a3d",
        "text": "#f3dfcf"
      }
    }
  ]
}
```

Save it as `phosphor-plugin.json` and install it with **Install from a file…** in **Plugins**. In Chrome and Edge its
row gets **Follow file**, and each save shows at once.

- `base` is `dark` or `light`: Phosphor's own theme under yours. It gives every color you don't set, and it's the theme
  Phosphor goes back to when yours is switched off or removed.
- `colors` maps a color slot to a hex color: `#rgb`, `#rrggbb` or `#rrggbbaa`. Each slot is a role (`accent`,
  `surface-0` … `surface-4`, `text-muted`, `danger` and so on), and the list of them, with what each one colors, is in
  [docs/plugins.md, Writing a plugin](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#writing-a-plugin).
  The official [Midnight](https://github.com/jejacks0n/phosphor/blob/main/plugins/midnight/phosphor-plugin.json) (dark)
  and [Rain](https://github.com/jejacks0n/phosphor/blob/main/plugins/rain/phosphor-plugin.json) (light) set every slot:
  start from one of those for a theme that changes the whole interface.
- A plugin can hold up to 20 themes, each with an `id` of its own in the plugin.

## Limits

- A key that isn't a slot, or a value that isn't a hex color, refuses the whole plugin, naming it.
- Some things aren't any theme's: the art's own colors, the backdrops behind dialogs, what's drawn over the art to show
  on any art (the Brush's circle, a selection's dashes), the logo and the fonts.
- `shadow` is given whole (`#rrggbb`): each shadow keeps its own strength. `wand-fill` is given with its see-through
  (`#rrggbbaa`). Left out, `accent-glow` is worked out from `accent`.
- If a theme makes Phosphor hard to read, load Phosphor with `?plugins=off`: it starts in the theme's base, and the
  Plugins dialog can switch the plugin off.
- Every word is shown as you wrote it, as text, and never translated.
