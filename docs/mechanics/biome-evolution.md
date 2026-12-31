# Biome Evolution

## Purpose

Biome evolution lets Solaria Pokemon evolve based on where they are trained rather than relying only on stones or levels.

## Initial Targets

| Pokemon | Condition |
| --- | --- |
| Eevee -> Delugeon | Level up in Monsoon Wetlands. |
| Eevee -> Scoriaon | Level up in Volcanic Wastelands. |
| Eevee -> Fulgureon | Level up in Desert / dry lightning zone. |
| Eevee -> Verdureon | Level up in Jungle. |
| Eevee -> Wraitheon | Low friendship, likely at night or in ruins. |

## Implementation Notes

- Define Solaria biome IDs.
- Map map sections or map groups to biome IDs.
- Add helper function for current biome.
- Hook evolution logic only after the biome list is stable.
