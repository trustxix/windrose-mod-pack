# windrose-mod-pack

Companion distribution repo for [Windrose-ModSync](https://github.com/trustxix/Windrose-Modding).

## What lives here

- `manifest.json` — list of mods in the current pack with SHA256 hashes and
  direct download URLs. Fetched at runtime by `Windrose-ModSync.exe`.
- Releases — the actual `.pak` / `.utoc` / `.ucas` / `.sig` files as
  release assets (one release per mod pack version).

## Why this is a public repo

Windrose-ModSync is a "run once, works forever" tool for the maintainer's
friend group. The sync client must be able to fetch `manifest.json` and
download mod files without any credentials — otherwise we can't ship a
single exe that auto-updates.

All contents here are freely-downloadable mods published by their authors
on [Nexus Mods](https://www.nexusmods.com/games/windrose/mods). This repo
is just a mirror for automated distribution to a known group of players.

## Maintaining the pack

Run `Windrose-ModPublisher.exe` locally after adding/removing mods from the
source vault folder. It will:

1. Extract paks from the vault
2. Hash each file
3. Diff against the previous manifest
4. Create a new GitHub release tagged `vYYYYMMDD-HHMMSS`
5. Upload changed files as release assets
6. Update `manifest.json` here on `main`

No manual upload needed.
