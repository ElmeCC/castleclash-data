# castleclash-data

Public game data for [Album Trader](https://github.com/ElmeCC/album_trader) — no code, no
secrets, just album/card names, star ratings, ATK Speed buff tables, and the icon images they
use. This repo exists so the community can keep the data current (e.g. each new seasonal
album swap) without needing access to the main app's codebase.

The main app pulls this repo in as a git submodule and reads these files directly — a merged
PR here doesn't go live until the app is redeployed with the updated submodule pointer.

## How to contribute

1. Fork this repo, make your change, open a PR.
2. Keep JSON valid (a linter/CI check may reject malformed files).
3. Explain *why* in the PR description — e.g. "Season X update, verified in-game" or a
   screenshot for star-level corrections.

## Structure

```
album/
  album_data_season_3.json  — CURRENT season (winter): names (FR + EN), emoji and stars in one file
  structure.json            — previous season (autumn): emoji + star rating, no names
  en.json / fr.json         — previous season (autumn): album/card names
  album_data_season_1.json  — first season's old-format data, kept for reference
atkspeed/
  buffs.json                — every ATK Speed talent/insignia/pet/etc. level→% table
  images/                   — buff & pet icons referenced by buffs.json / the app
tutorials/
  index.json                — ordered list of tutorials shown on the Tutorials tab
  <tutorial-id>/            — one folder per tutorial: data.json + its own images
```

### `album/album_data_season_3.json` (current season)

One file for the whole season. Albums are keyed `ALBUM_1` … `ALBUM_15` in in-game collection
order, and each has 9 pictures, `CARD_1` … `CARD_9`, in the order the game shows them:

```json
{
  "ALBUM_1": {
    "emoji": "🎆",
    "name_fr": "En route pour la nouvelle année",
    "name_en": "Embark on a New Year",
    "cards": {
      "CARD_1": { "fr": "Cloche matinale de la ville royale", "en": "Royal City Morning Bell", "star": 1 }
    }
  }
}
```

- `fr` / `en` — the picture name exactly as shown in that language version of the game.
- `star` — rarity, 1 to 5.
- Keys are positions, not names: don't reorder them, players' collections are stored by position.

The other files in `album/` are previous seasons, kept for reference. The app no longer reads them.

### `atkspeed/buffs.json`

Each talent/insignia/pet entry is a **level → percentage** array, in order (index 0 = level
1). If the game rebalances a talent's percentages, update the array here. `icon` paths are
relative to `atkspeed/`.

### `atkspeed/images/`

PNG/JPEG icons, referenced by `buffs.json` (`icon` field) or directly by the app. Keep
filenames stable when possible — renaming means also updating `buffs.json` and the app.

### `tutorials/`

Community-written guides for the app's Tutorials tab — one folder per tutorial, each with a
`data.json` (title + content blocks) and its own images. See
[`tutorials/README.md`](tutorials/README.md) for the full format and how to add a new one.

## What does NOT belong here

No API keys, no user data, no Firebase config, no account info. If in doubt, ask before
opening a PR — this repo is public.
