# Particle Rain (Unofficial Marrow Port)

![Particle Rain on standalone Minecraft 26.4.1](docs/cover.webp)

An **unofficial Marrow port** of [PigCart/particle-rain](https://github.com/PigCart/particle-rain) (`v4.0.5`, commit `d0fc2ff207593b6675ce757510f8e2dec5aed4ed`, MIT) written in clean-room Blood for standalone vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with PigCart or the upstream contributors.

## Status

**`v0.0.1` (pre-release, 100% functional parity).** All **58 / 58** rows in [`PARITY.md`](PARITY.md) are `done` (`0` blocked, `0` todo, `0` stubs). Client-only (`side: .Client`, no `WorldWrite`).

Requires Marrow `v0.3.9+` (built and verified on post-`v0.3.8` `main` `0da5f683`, `SDK_SCHEMA_HASH = 0x2CEA475E2679A569`) on standalone Minecraft `26.4.1`.

## Features

- **Full vanilla weather replacement:** Suppresses vanilla rain columns, snow columns, splashes, and rain sound by default (each toggleable live under `Compat`), and honors `Options.particles()` (`ALL` / `DECREASED` / `MINIMAL`), `Options.weatherRadius()` (`3..=10`), and singleplayer pause state.
- **All 16 default weather effects:** Wind-blown angled `rain` and `heavy_rain`, rotating `snow` and `heavy_snow`, exact `MapColor`-tinted `dust`, `skittering_dust`, and 512x512 dithered `dust_haze` (with FOV-locked `distanceScaling`), tumbling 3D `BlockState` `shrub`s, expanding water `ripple`s, wall-sliding `streak`s with edge `minecraft:dripping_water`, wind-coupled `minecraft:smoke` over hot blocks, `splatter`, and depth-write-off `BLENDED` `fog` / `vertical_fog` / `fog_after_rain` / `vertical_fog_after_rain`.
- **Biome-tinted splashes and drips:** Uses biome-blended water colors and `tintMix` (respecting `dontTintWithShaders` when a Marrow shaderpack is active) to tint rain, ripples, all 4 vanilla water drip particle types, and runtime-desaturated `splash_0..3` water drops.
- **Dynamic `1024x1024` sprite atlas (zero bundled Mojang art):** Reads `rain.png`, `snow.png`, `big_smoke_0.png`, `splash_0..3.png`, and `generic_0..2.png` live from the client `ResourceManager`, applies `boostAlpha` and `desaturate`, splits `rain_0..15` / `snow_0..15`, merges `heavy_rain_0..3` / `heavy_snow_0..3`, generates procedural Bresenham `ripple_0..7` frames, and rebuilds live on `F3+T`.
- **Exact climate, heightmaps, and `c:*` tags:** Queries `WorldRead.heightmap_y` (`MOTION_BLOCKING` with `weatherIgnoreBlocks` step-down) and `WorldRead.biome_climate_at` (including snow-line noise, `sea_level`, `useHeightmapTemp`, and `crossBiomeBorder`), paired with Marrow's conventional `c:*` tags.
- **Weather audio:** Controls rain volume cleanly (`0% = OFF` is completely silent, no doubled vanilla audio) and registers all 4 `particlerain:weather.*` sound events (`snow`, `snow.above`, `sandstorm`, `sandstorm.above`) with all 18 upstream `.ogg` files on `SoundSource.WEATHER`.
- **Stacked `particles.json` & config persistence:** Merges stacked `assets/particlerain/particles.json` resource-pack layers bottom-to-top and saves diff-only edits to `config/particlerain.bcfg` (`configVersion = 8`) via `marrow.Save`.
- **Native Minecraft config UI, commands & F3:** 5-tab `kit_vanilla` screen (`Particles`, `Perf`, `Sound`, `Wind`, `Compat`), full 26-field `ParticleEditScreen` with live `minecraft:particle_type` validation and suggestions, `Whitelist` editor with live block/biome ID and `#tag` suggestions, `spriteLocations` editor, Mod Menu `OPEN_CONFIG` support, F3 `DEBUG_SCREEN_ENTRY` (`particlerain:debug`, `particlerain:biome_tags`), and Brigadier `/particlerain [debug|biometags]`.
- **Translations:** All 8 upstream locales (`en_us`, `es_mx`, `ko_kr`, `pl_pl`, `ru_ru`, `uk_ua`, `zh_cn`, `zh_tw`).

## Commands

- `/particlerain` opens the in-game config screen.
- `/particlerain debug` prints all 16 live weather, wind, and particle telemetry lines.
- `/particlerain biometags` prints the current biome ID and all matching `#tag` entries.

## Capabilities

Declares only client-side, least-privilege capabilities in `marrow.blood`: `Render`, `WorldRead`, `Input`, `Hud`, `Assets`, and `Save`. No `WorldWrite`, no `InputWrite`, no `Net`, and no direct PC/filesystem access.

## License & Attribution

Licensed under the MIT License ([`LICENSE`](LICENSE)). Upstream license and asset attribution are preserved in [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
