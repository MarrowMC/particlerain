# Particle Rain (Unofficial Marrow Port)

An **unofficial Marrow port** of [PigCart/particle-rain](https://github.com/PigCart/particle-rain) (`v4.0.5`, commit `d0fc2ff207593b6675ce757510f8e2dec5aed4ed`, MIT) written in clean-room Blood for standalone vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with PigCart or the upstream contributors.

## Status

**Working slice (untagged, `BLOCKED_ON_CORE` on `snap-58fc9a0b`).** See [`PARITY.md`](PARITY.md) for the full 58-row audit (`38 done`, `20 blocked`, `0 todo`, `0 stubs`). `v0.0.1` will be tagged once the remaining Marrow core primitives land (`GAP-PR-01..05` plus `GAP-VIS-01/02/05/06` and `GAP-FL-03`).

### Working Today on Minecraft `26.4.1`

- **Dynamic `1024x1024` sprite atlas (61 sprites, zero bundled Mojang art):** Reads `rain.png`, `snow.png`, `big_smoke_0.png`, `splash_0..3.png`, `generic_0..2.png`, and `dead_bush.png` live from the client `ResourceManager`, applies `boostAlpha` and `desaturate`, splits `rain_0..15` / `snow_0..15`, merges `heavy_rain_0..3` / `heavy_snow_0..3`, and generates procedural Bresenham `ripple_0..7` frames.
- **Weather particles & physics:** Wind-blown angled `rain` and `heavy_rain`, rotating `snow` and `heavy_snow`, desert `dust`, `skittering_dust`, 512x512 dithered `dust_haze` (with FOV-locked `distanceScaling`), tumbling 3D crossed-quad `dead_bush` `shrub`, expanding water `ripple`s, wall-sliding `streak`s, and depth-write-off `BLENDED` `fog` / `vertical_fog` / `fog_after_rain` / `vertical_fog_after_rain`.
- **Weather audio:** All 4 `TBL_SOUND` events (`particlerain:weather.snow`, `weather.snow.above`, `weather.sandstorm`, `weather.sandstorm.above`) and 18 `.ogg` files played locally on `SoundSource.WEATHER`.
- **Stacked `particles.json` & config persistence:** Reads stacked `assets/particlerain/particles.json` layers, supports partial-field merges and diff-only saving into `config/particlerain.bcfg` (`configVersion = 8`).
- **Native Minecraft config UI & commands:** 5-tab `kit_vanilla` screen (`Particles`, `Perf`, `Sound`, `Wind`, `Compat`), full `ParticleEditScreen`, `Whitelist` editor with live block/biome ID and `#tag` suggestions, `spriteLocations` editor, Mod Menu `OPEN_CONFIG` support, F3 `DEBUG_SCREEN_ENTRY` (`particlerain:debug`, `particlerain:biome_tags`), and Brigadier `/particlerain [debug|biometags]`.
- **Translations:** All 8 upstream locales (`en_us`, `es_mx`, `ko_kr`, `pl_pl`, `ru_ru`, `uk_ua`, `zh_cn`, `zh_tw`).

### Pending Marrow Core Primitives

- `GAP-PR-01`: Suppress vanilla `WeatherEffectRenderer` rain/snow columns and `ClientLevel.tickWeatherEffects` splashes/rain sound (plus `Options.weatherRadius()`).
- `GAP-PR-02`: Tint vanilla `WaterDropParticle` (`rain`/`splash`) and `DripParticle` water providers, plus per-tick wind on `REGISTERED` particles.
- `GAP-PR-03`: Arbitrary `BlockState` model rendering (`BlockModelResolver`) for custom `ParticleStyle.BLOCK_MODEL` IDs.
- `GAP-PR-04`: `Block.defaultMapColor()` for exact `TintType.MAP` dust coloring.
- `GAP-PR-05`: Standard conventional `c:*` biome/block tags in Marrow's `c_tags.blood`.
- Shared Pillar J gaps: `GAP-VIS-01` (`isPaused`, `Options.particles`), `GAP-VIS-02` (`Gpu.spawn_client_particle`, `minecraft:particle_type` registry IDs), `GAP-VIS-05` (client particle filter), `GAP-VIS-06` (`heightmap_y`, `biome_climate_at`, blended water tint), and `GAP-FL-03` (`Mc264DataResources.invalidateClient()`).

## License & Attribution

Licensed under the MIT License ([`LICENSE`](LICENSE)). Upstream license and asset attribution are preserved in [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
