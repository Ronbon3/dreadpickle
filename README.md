# Magik Dreadblade

A **Marvel Rivals** skin mod that replaces Magik's **Punkchild** skin (hero `1029`, skin `1029300`).

Reference art by **@yeagaraegar**.

---

## Install

1. Download all **three** files from [Releases](../../releases) — they are one mod and must stay together:
   - `MagikDreadblade_9999999_P.pak`
   - `MagikDreadblade_9999999_P.ucas`
   - `MagikDreadblade_9999999_P.utoc`
2. Drop them into:
   ```
   ...\steamapps\common\MarvelRivals\MarvelGame\Marvel\Content\Paks\~mods\
   ```
   Create the `~mods` folder if it does not exist.
3. Launch the game and pick Magik's **Punkchild** skin.

**Uninstall:** delete the three files.

---

## What it changes

| Part | Source |
|---|---|
| Head, hair, eyes | Netherworld Noble (`1029503`), grafted onto the Punkchild skeleton |
| Outfit + sword | Custom model, fitted to her rig |
| Boots, gauntlets, corset | Her own vanilla Punkchild pieces, kept |

Base form only. The Darkchild ult form is untouched and stays vanilla.

## Notes

- Nothing outside Magik's own skin is modified. Shared textures — eyes
  (`T_1029001_10290_Eyes_D`, used by her other skins) and teeth
  (`T_Common_Tooth_*`, used by every character) — are deliberately left alone.
- The outfit is skinned to **pelvis/spine only, with no leg bones**, so the skirt
  moves with her hips instead of swinging with each step.
- Deformation was verified against the shipping asset before release: under walk
  and crouch poses **0 edges stretch beyond 3x**, matching vanilla's own numbers.

## Compatibility

Conflicts with any other mod that replaces Magik skin `1029300`. Safe alongside
mods for other characters or her other skins.
