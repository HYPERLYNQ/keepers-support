---
title: Keepers privacy policy
---

## Keepers privacy policy

Last updated: 1 December 2026

Keepers is a photo and video culling app made by Elixr Labs LLC (Krome & Co).
It runs on your PC and works on the files you open in it.

### What Keepers sends

Nothing. Keepers has no account, no sign-in, no analytics, no crash
reporting, no advertising and no update check of its own. It does not
connect to the internet or to any other computer. Updates come through the
Microsoft Store.

### What Keepers stores on your PC

Keepers keeps two kinds of data, both on your PC only.

**The catalog**, in the folder `.keepers` in your user folder
(`%USERPROFILE%\.keepers\`, or `%APPDATA%\keepers\` on a PC where Windows
reports no user folder). It is a database file, `catalog.db`, with its
working files (`catalog.db-wal`, `catalog.db-shm`), a lock file
(`keepers.lock`) and, after an update that changed the catalog, a copy of it
from before the update. For each photo or clip you open in Keepers it
records:

- where the file is, its type, its size and its dates, its dimensions and
  duration, and a fingerprint calculated from its content, which is how
  Keepers recognises the same file under another name or in another folder;
- what you decided about it: keep, strike, rank, turn, clip markers, and the
  projects you put it in;
- decisions read from a picks file someone gave you, until you apply them.

The catalog does not contain your photos or videos, or copies of them.

**Settings**: your theme, layout, window and text size, and export choices,
in `app.ron` and `export.json` under `%APPDATA%`.

### What Keepers writes elsewhere

Only what you ask it to, where you choose: exported photos and clips (with
an `.xmp` file beside a copied RAW, holding its rank), and picks files
(`.keepers`), which hold each frame's fingerprint, your decisions and the
file's name. Keepers moves struck files to the Recycle Bin, or deletes them,
only when you confirm it.

### Deleting everything

- **Settings > Data on this PC > Delete all...** deletes the catalog and the
  settings files, and then their folders if nothing else is in them. Keepers
  closes to do it. Your photos and videos are not touched.
- **Uninstalling** Keepers removes the app. It leaves the catalog in
  `%USERPROFILE%\.keepers\` so that a reinstall picks up where you were; use
  Delete all first if you want it gone. You can also delete that folder
  yourself while Keepers is closed.

### Children

Keepers collects no personal information from anyone, including children.

### Changes

If a future version of Keepers changes any of the above, this policy will be
updated before that version is released.

### Contact

info@kromeandco.com
