# Migros Kangaroo for Codex

A green kangaroo companion for the Codex desktop app. The package contains the original animated sprite sheet, including idle, activity, and directional poses.

![Migros Kangaroo preview](assets/kangaroo-strip.png)

*Preview: four frames from the included sprite sheet.*

## Install

You need the Codex desktop app with support for custom v2 pets and Git.

1. Clone this repository:

   ```sh
   git clone https://github.com/ooodogodogodogo/migros-kangaroo-codex-pet.git
   cd migros-kangaroo-codex-pet
   ```

2. Copy the pet manifest and sprite sheet into your Codex pets directory:

   ```sh
   mkdir -p "${CODEX_HOME:-$HOME/.codex}/pets/migros-kangaroo"
   cp pet.json spritesheet.webp "${CODEX_HOME:-$HOME/.codex}/pets/migros-kangaroo/"
   ```

3. Open or restart the Codex desktop app and select **Migros Kangaroo** in its pet selector. The app version must support custom v2 pets.

The copy command replaces files with the same names in that pet directory. If you have customized an existing `migros-kangaroo` pet, back it up first.

## Files

- `pet.json` — pet identity and v2 sprite configuration.
- `spritesheet.webp` — transparent 1536 × 2288 animation atlas.
- `assets/kangaroo-strip.png` — four preview frames extracted from the atlas.

## Uninstall

Remove the `migros-kangaroo` directory from `${CODEX_HOME:-$HOME/.codex}/pets/`, then restart Codex if needed.
