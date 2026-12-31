# Solaria Asset Migration Inventory

## Scope

This inventory compares the legacy `VentysGrimm/Project-Pokemon` repository's `main` tree against the official pokeemerald-expansion `expansion/1.16.2` baseline. It identifies Solaria-specific assets and scaffolding that should be considered for migration to the clean 1.18.1 foundation.

The clean destination is `VentysGrimm/Project-Solaria`, branch `solaria/dev`.

## Findings

- The legacy repository contains 11,349 image files overall, but the overwhelming majority are engine assets, documentation examples, or upstream game assets.
- The tree comparison found 87 differing files under `graphics/`, `data/`, and `sound/`: 41 additions and 46 modified existing files.
- The Solaria-named additions are scaffolding, not finished game art: README placeholders for Pokémon, overworld, trainer, and tileset assets; placeholder story scripts; and placeholder dialogue.
- The six Solaria event/story script includes currently contain only `NotImplemented` message stubs. They are not complete gameplay systems and should not be copied into the new engine as finished features.
- The added Pokémon front sprites found in the comparison correspond to upstream species/engine content absent from the 1.16.2 baseline, not Solaria-created Pokémon artwork.
- The modified sprite/palette files likewise appear to be upstream engine/content differences, not Solaria concept art.
- No finished Solaria-specific Pokémon sprites, overworld sprites, trainer sprites, or tileset sheets were identified in the legacy repository tree.

## Migration Decision

1. Keep the 1.18.1 engine graphics and data assets as the clean baseline.
2. Do not bulk-copy the legacy `graphics/`, `data/`, or `sound/` trees.
3. Recreate Solaria asset folder conventions in the destination only when each asset category is ready for implementation.
4. Treat the legacy placeholder scripts and dialogue as references only. Reimplement them against the 1.18.1 engine after the story and event designs are finalized.
5. Preserve source concept art from earlier design conversations separately; it was not present as committed image files in the legacy repository and therefore could not be migrated from Git.
6. For each future custom Pokémon, create and review front/back sprites, normal/shiny palettes, and animation requirements before adding engine data. Apply the same review-first process to trainers, overworld characters, and tilesets.

## Recommended Asset Work Order

1. Pokémon sprite production: starter lines, regional forms, Eeveelutions, and legendary lines.
2. Trainer and overworld character sprites: player/rival, Gym Leaders, Elite Four, Team Lockout, and key NPCs.
3. Regional tilesets: desert, jungle, volcanic wasteland, monsoon wetlands, ruins, settlements, and hideouts.
4. Map-specific graphics and event effects.
5. Integrate assets into the 1.18.1 data tables only after the art is approved and technical dimensions/palettes are validated.

## Verification Notes

This is a repository-tree and blob comparison, not a visual review of every image. No image assets were copied during this inventory step. The 1.18.1 branch remains the clean engine baseline.
