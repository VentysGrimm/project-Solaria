# Solaria Region Build Plan

## Purpose

This document is the main planning hub for building the Solaria Region romhack on top of `pokeemerald-expansion`.

Solaria should feel like the ancient bedrock of Pokemon evolution: a large biome-driven region where weather, Origin Energies, regional forms, environmental evolution, mythological legendaries, and player choice all connect.

## Core Identity

| Item | Direction |
| --- | --- |
| Region name | Solaria Region |
| Landmass model | Australia-inspired large region |
| Core biomes | Desert, Jungle, Volcanic Wastelands, Monsoon Wetlands |
| Badge structure | 8 Gym Badges |
| Story structure | Player can follow a traditional Journey route or a Team/gang route |
| Endgame | Continue to other regions or settle in a gymless city and build a Gym |
| Main theme | Ancient evolution, biome power, Origin Energies, and mythic Pokemon |

## Main Biomes

| Biome | Gameplay Role | Pokemon Role |
| --- | --- | --- |
| Desert | Sandstorms, ruins, fossil beds, dry lightning, sun puzzles | Desert variants, Fulgureon, ancient stone/electric evolution energy |
| Jungle | Dense routes, overgrown temples, hidden paths, canopy traversal | Jungle variants, Verdureon, forest guardian Pokemon |
| Volcanic Wastelands | Ash fields, lava routes, obsidian caves, sacred fire shrines | Scoriaon, Pyrotheus, Mokibi volcano encounter |
| Monsoon Wetlands | Flooded routes, mangroves, rain puzzles, storm systems | Delugeon, Poseiduel, water/rain Pokemon |

## Core Mechanics

| Mechanic | Description |
| --- | --- |
| Biome evolution | Some Pokemon evolve by leveling in specific Solaria biomes instead of using stones. |
| Origin Energies | Ancient energy sources tied to weather, terrain, evolution, and villain plans. |
| Weather regions | Large zones with persistent or special weather tied to biome identity. |
| Dual route story | Player can experience the story as a traditional trainer or from the Team side. |
| Gym ownership endgame | After clearing Solaria, the player can build and rank up their own Gym. |
| Atlas travel | Long-term goal: connect Solaria to other canon regions. |

## Story Direction

Solaria has two antagonist layers:

1. A visible gang/team causing public chaos and challenging the Gym/Elite Four system.
2. Halcyon Trust, a respected public organization secretly exploiting weather regions and Origin Energies.

Halcyon Trust should appear helpful at first through conservation, weather research, disaster response, and Pokemon rehabilitation. Their hidden agenda is to control Origin Energies and reshape regional power.

## Legendary Direction

| Role | Inspiration | Notes |
| --- | --- | --- |
| Dawn / Freedom | Sun Wukong | Evolving legendary line; staff, cloud travel, rebellion, Fighting/Psychic themes. |
| Dusk / Ambition | Rival mythic general | Humanoid counterpart who opposes Wukong-like freedom and challenges cosmic order. |
| Balance | Jadereign / Jade Emperor themes | Order, judgment, balance, authority. |

## Known Pokemon Concepts

| Pokemon | Role |
| --- | --- |
| Florawn | Deer/fawn starter base; gentle forest design. |
| Verdyral | Likely later/final forest stag form. |
| Pyrotheus | Fire/Psychic Fire-Bringer Pokemon; volcanic spirit with sacred flame. |
| Poseiduel | Water/Fighting Trident Champion Pokemon; living wave knight/duelist. |
| Wukindra | Fighting/Psychic middle form of the Sun Wukong-inspired legendary. |
| Jadereign | Balance legendary. |
| Delugeon | Primordial Water Eeveelution tied to Monsoon Wetlands. |
| Scoriaon | Primordial Fire Eeveelution tied to Volcanic Wastelands. |
| Fulgureon | Primordial Electric Eeveelution tied to Desert storms. |
| Verdureon | Primordial Grass Eeveelution tied to Jungle. |
| Wraitheon | Ghost Eeveelution using low friendship. |

## Implementation Phases

| Phase | Goal |
| --- | --- |
| 1. Planning scaffold | Organize docs, Pokemon concepts, story, mechanics, and implementation notes. |
| 2. Map prototype | Block out the Solaria region map, routes, towns, gyms, and biome transitions. |
| 3. Pokedex prototype | Add the first Solaria species, starting with the starter line and early-route Pokemon. |
| 4. Mechanics prototype | Implement biome evolution and Origin Energy flags. |
| 5. Story prototype | Script Journey route, Team route, Halcyon Trust reveal, and rival arc. |
| 6. Legendary events | Build Mokibi volcano puzzle and Dawn/Dusk/Balance legendary events. |
| 7. Art pass | Add Pokemon sprites, trainer sprites, overworld sprites, icons, and tilesets. |
| 8. Balance and QA | Tune encounters, gyms, bosses, level curve, items, and progression. |

## Immediate Next Tasks

- Finalize starter trio after keeping Florawn and replacing Coalkit/Platydew.
- Name the visible villain Team/gang.
- Define Halcyon Trust executives and public mission.
- Lock the Dusk legendary identity, type, and name.
- Define the 8 Gym themes and badge order.
- Create first implementation-ready Solaria Pokedex table.
- Prototype biome-evolution requirements for Delugeon, Scoriaon, Fulgureon, Verdureon, and Wraitheon.
