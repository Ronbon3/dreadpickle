# Files

Two separate mods. They replace **different** skins, so both can be installed at the
same time.

## Mod 1 — replaces the first skin

Two versions of this one. They replace the same thing, so install **one or the other,
never both**.

| version | files |
|---|---|
| A — default | `MagikDreadblade_9999999_P.*` |
| B — sword hold | `MagikDreadblade_SwordHold_9999999_P.*` |

## Mod 2 — Brotherhood, replaces the second skin

| version | files |
|---|---|
| base | `BrotherhoodMagik_9999999_P.*` |

Replaces the whole character on the base form. The ultimate form is left stock.

## Install

1. Pick what you want and download all **three** of its files from [Releases](../../releases).
   The `.pak`, `.ucas` and `.utoc` are one unit and must stay together — the `.pak`
   is only a stub, the data lives in the `.ucas`.
2. Drop all three into your `~mods` folder. Create it if it does not exist.
3. Restart and select it in-game.

**Uninstall:** delete that mod's three files.

**Switching versions of Mod 1:** delete the three you have, then drop in the other three.

**Note:** the game holds these files open while it is running. Close it fully before
deleting or replacing them, or the delete will silently do nothing and you will end up
with the old build still loaded.
