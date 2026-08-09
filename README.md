# Magik Dreadblade

A **Marvel Rivals** skin mod that replaces Magik's **Punkchild** skin (hero `1029`, skin `1029300`).

Reference art by **@yeagaraegar**.

---

## Install

There are **two versions**. They differ only in how she holds the sword, and both
replace the same skin — so install **one or the other, never both**.

| version | files | sword |
|---|---|---|
| **Default** | `MagikDreadblade_9999999_P.*` | as she holds it in the art |
| **Hilt grip** | `MagikDreadblade_HiltGrip_9999999_P.*` | rotated so she grips the hilt |

1. Pick one version and download all **three** of its files from
   [Releases](../../releases) — `.pak`, `.ucas` and `.utoc` are one mod and must
   stay together.
2. Drop them into:
   ```
   ...\steamapps\common\MarvelRivals\MarvelGame\Marvel\Content\Paks\~mods\
   ```
   Create the `~mods` folder if it does not exist.
3. Launch the game and pick Magik's **Punkchild** skin.

**Uninstall:** delete the three files.

**Switching versions:** delete the three files of the one you have, then drop in the other three.

---

## What it changes

| Part | Source |
|---|---|
| Head, hair, eyes | Netherworld Noble (`1029503`), grafted onto the Punkchild skeleton |
| Outfit + sword | Custom model, fitted to her rig |
| Belt + buckle | Studded belt with an ornate brooch buckle, at the waist |
| Choker | Beaded choker with orb pendant, sitting on the head/body seam |
| Boots, gauntlets, corset | Her own vanilla Punkchild pieces, kept |
| Lips | Recoloured black |

Base form only. The Darkchild ult form is untouched and stays vanilla.

## Notes

- Nothing outside Magik's own skin is modified. Shared textures — eyes
  (`T_1029001_10290_Eyes_D`, used by her other skins) and teeth
  (`T_Common_Tooth_*`, used by every character) — are deliberately left alone.
- The outfit is skinned to **pelvis/spine only, with no leg bones**, so the skirt
  moves with her hips instead of swinging with each step. The belt and buckle use
  the same bone set, and the choker is bound to the neck bones only — not the jaw,
  so it does not move when she speaks.
- Three material slots carry doubled-width atlases so the added pieces get their
  own texture space without costing the vanilla art a single pixel: `Equip_01`
  (gauntlets + belt | buckle), `Equip_02` (corset + skirt | choker) and `Equip_03`
  (outfit | vanilla boots).

## Compatibility

Conflicts with any other mod that replaces Magik skin `1029300`. Safe alongside
mods for other characters or her other skins.

## Known issue

The rear of the outfit is an open shell backed by an inset duplicate layer. Under
a deep spine bend that backing can cross through the outer surface. It is cosmetic
and only visible from directly behind.
