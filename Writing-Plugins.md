# Writing plugins

A plugin is a folder holding a manifest, `phosphor-plugin.json`, and, if it adds more than themes, the script the
manifest names. These pages show the smallest plugin of each kind and the limits you meet first. The full rules, every
field and every refusal, are in the repository's
[docs/plugins.md](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md), which changes with the code. That's
the copy on `main`, which next.phosphor.work runs: now and then it describes something phosphor.work gets only at the
next release.

The official plugins in the repository's
[plugins/](https://github.com/jejacks0n/phosphor/tree/main/plugins) folder are worked examples: Midnight and Rain
(themes), Outlines (a solver), Smear (a brush), Superformula (a shape) and Aberration (a filter). Copy one to start.

| Kind | What it adds | Written in | Page |
|---|---|---|---|
| Theme | Colors for Phosphor itself. | JSON, in the manifest. Runs no code. | [Writing themes](Writing-Themes) |
| Solver | A way to choose each cell's character, in **Choose characters**. | JavaScript, and GLSL if you like. | [Writing solvers](Writing-Solvers) |
| Brush | A tool that lays paint, in PIXEL and ANSI. | JavaScript. | [Writing brushes](Writing-Brushes) |
| Shape | A shape for the Shape tool on VECTOR. | JavaScript. | [Writing shapes](Writing-Shapes) |
| Filter | An effect on the picture, in the settings column. | GLSL. | [Writing filters](Writing-Filters) |

## The manifest

```json
{
  "phosphor": 1,
  "id": "jane.spray",
  "name": "Spray",
  "version": "1.0.0",
  "author": "Jane",
  "description": "A brush that sprays the foreground color.",
  "script": "spray.js"
}
```

- `phosphor` is the plugin API level the plugin needs. Everything so far is level 1.
- `id` is yours: your name, a dot, the plugin's name, in lowercase letters, digits and hyphens (`jane.spray`). Ids
  starting `phosphor.` are kept for the official plugins. The id is how Phosphor knows the plugin: the same id
  installed again replaces it, and drawings name its parts by it, so it never changes once you've shared it.
- `version` is semver without a `v` (`1.0.0`, `1.1.0-beta`). Raise it with every change you share.
- `name` and `author` are required; `description`, `homepage` (`https://` only), `license` and `preview` (three short
  lines of text for the Marketplace card) aren't.
- `themes` holds the themes ([Writing themes](Writing-Themes)), and `script` the path of the script, inside the folder.

A field Phosphor doesn't know refuses the plugin, naming it, so a misspelling is told, not ignored (as of the first
release). The fields, their limits and the levels:
[docs/plugins.md, Writing a plugin](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#writing-a-plugin).

## The script

The script is one JavaScript module that imports nothing. Its default export lists what it adds, in up to four lists,
`solvers`, `brushes`, `shapes` and `filters`, at least one with something in it and at most 8 in each. A plugin written
in several files is bundled into one first. Each part has an `id` (lowercase letters, digits and hyphens) and a `name`,
and can have up to 12 options, what the person can set: a `slider`, a `checkbox`, a `choice` or a `color`, each with a
`default`, drawn with Phosphor's own controls in your words (the examples on the other pages have sliders). An option's
`id` takes underscores, not hyphens (`clean_up`): a shader reads it as `opt_clean_up`.

Everything in the export is read once, when the script loads, and anything that isn't the shape refuses the plugin,
naming where: "The plugin's script has a problem at “brushes[0].icon”." The calls (`solve`, `move`, `outline`) are
called as plain functions, so `this` is undefined: keep what they share in the module. Write them with the JavaScript
language and what each call hands it. The page around them (`window`, `document`, storage, timers, the network) isn't
part of the plugin API, and a later Phosphor may run scripts where none of it is.

More: [docs/plugins.md, Writing a script](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#writing-a-script)
and [Options](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#options).

## Trying it as you write

Nothing needs building: install your folder in the app as it is.

- **Chrome and Edge**: in **Plugins**, **Install from a folder…**. The plugin's row gets **Reload** and **Follow file**:
  Follow file looks at the folder every second and takes each save, the manifest and the script. A save that fails its
  checks is left, and the last good version stays; the row says why.
- **Safari and Firefox**: install the folder (or a .zip of it) again after each change. It asks to replace the version
  you have.
- **The desktop app** doesn't follow files: write your plugin in Chrome or Edge.

If a plugin makes Phosphor hard to use, load it with `?plugins=off` (`https://phosphor.work/?plugins=off`) and switch the
plugin off or remove it. A plugin whose script froze the page the first time it ran in a visit is off on the next.

## Before you share it

- Once a version is out, people's drawings name your plugin's parts and options by id, and keep a choice as its number.
  Keep the ids, the defaults and the order of `choices`, or their drawings change:
  [docs/plugins.md, A new version of a plugin](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#a-new-version-of-a-plugin).
- Rooms don't run plugins' scripts: none of a script's parts is offered in a room.
- To list it in the Marketplace: [Listing a plugin](Listing-a-Plugin).
