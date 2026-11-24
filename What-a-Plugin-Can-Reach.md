# What a plugin can reach

A plugin with only themes is a manifest. It runs no code, and Phosphor reads its colors and nothing else.

A plugin with a script runs code in Phosphor, and that's why Phosphor asks before installing one ("⚠ This plugin runs
code in Phosphor. Install it only if you trust where it came from."). This page says what that means, plainly.

## The script runs as Phosphor does

Phosphor runs a plugin's script in the page itself, with nothing around it. Phosphor checks the shape of what a script
exports and hands its calls only what they need, but the code can reach anything the page can:

- **Your drawings.** Every drawing open in the page, and the ones kept in the browser by autosave and Versions, can be
  read and changed.
- **What the browser keeps for Phosphor**: your settings and your other plugins.
- **SOCIAL.** The pass you're signed in or a guest with, and the key this browser proves itself with. That key can't
  be copied out of the browser, but the code can use it while the page is open: it can act as you in SOCIAL, and send
  and read what you could. On the desktop app, a second window's own key is kept where a script can copy it.
- **The network**, as far as the page is allowed: on the web, Phosphor's own server, raw.githubusercontent.com and
  the few other services the page uses, so a script can fetch more code after it's installed, and nothing checks that.
  On the desktop app, any address by WebSocket.
- **On the desktop app**, the app's own door into the computer: it can start a room on this computer, and save over a
  project file the app has opened or saved, or that's in Open Recent, without a question.

Installing from the Marketplace checks that the files are the ones the list was built from. That's a check that nothing
changed between the list being built and the install, not a review: nobody reads a listed plugin's code.

## What a plugin author may rely on

The plugin API is the JavaScript language and what each call hands it: `cell` and `look` for a solver, `paint` for a
brush, a shape's values, a filter's prelude. Nothing else on the page is part of it: `window`, `document`, storage,
timers and the network may not be there for scripts in a later Phosphor. A plugin that uses them may stop working, and
a plugin that reaches into Phosphor's own state or into SOCIAL abuses the trust its Install question asked for.

## What's contained

- **Rooms don't use plugins' parts.** In a room, as the host or an artist, no plugin solver, brush, shape or filter is
  offered or called, so a plugin can't draw into a room through them. A script that's installed and on is still loaded
  in the page, though, and its own code outside those calls runs there as anywhere.
- **A frozen page.** While a plugin's script loads, and the first time in a visit each of its parts runs, Phosphor
  marks the plugin, and takes the mark off when it returns. If the page froze there, the next visit starts that plugin
  off and says so. Only that first run is watched.
- **Plugins off.** `?plugins=off` in the address (on the desktop app, **Help > Troubleshooting > Reload with Plugins
  Off**) starts Phosphor with no plugin's script loaded, so one can be switched off or removed.
- **Icons and words.** A brush's or shape's icon is read and drawn again by Phosphor, so none of its markup reaches the
  page, and every word a plugin shows is shown as text.

The rules for installing and the Marketplace are in
[docs/plugins.md](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#installing-a-plugin).
