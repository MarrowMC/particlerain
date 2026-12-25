# Changelog

## 2026-12-26 v0.0.2

### Highlights

- Switched to Marrow's built-in `include_c_tags: true` manifest opt-in (`MarrowMC/marrow#748`) and removed the 6 redundant `data/c/tags/` stub files, keeping all 320 conventional `c:*` tags bundled automatically during `marrow fuse`.
- Verified compatibility with Marrow `v0.3.9` (`40b25370`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`) on standalone Minecraft `26.4.1`.

### Packaging & Compatibility

#### Improvements

- Added `include_c_tags: true` to `marrow.blood` so `marrow fuse` automatically seeds conventional `c:*` biome and block tags (`c:in_overworld`, `c:is_wet`, `c:is_spooky`, `c:climate_wet`, `c:is_windswept`, `c:sandstone_blocks`, and `c:glass_panes`) without passing `--include-c-tags`.
- Removed the 6 duplicate additive `data/c/tags/` JSON files now owned directly by Marrow's built-in `c_tags` table, eliminating duplicate tag definitions and shrinking the assets layer to the 35 upstream asset files.
- Bumped `marrow.blood` `version` and `MOD_VERSION` to `0.0.2` (keeping `sdk: "^0.3.8"` and `side: .Client`).

## 2026-12-25 v0.0.1

### Highlights

- Initial `v0.0.1` pre-release of the unofficial Marrow port of `PigCart/particle-rain` `v4.0.5` (`d0fc2ff207593b6675ce757510f8e2dec5aed4ed`, MIT) at full 58/58 functional parity for standalone Minecraft `26.4.1`.
- Replaces vanilla rain columns, snow columns, splashes, and rain sound with wind-blown, biome-tinted particle weather, 3D tumbling `BlockState` shrubs, exact `MapColor` dust storms, wall streaks with edge drips, and blended fog.
- Requires Marrow `v0.3.9+` (verified on post-`v0.3.8` `main` `0da5f683`, `SDK_SCHEMA_HASH = 0x2CEA475E2679A569`).

### Weather, Physics & Rendering

#### Improvements

- Suppressed vanilla rain columns, snow columns, splashes, and rain sound via `Gpu.set_weather_suppress`, with live toggles in the `Compat` tab (`renderDefaultRain`, `renderDefaultSnow`, `doDefaultSplashing`).
- Added a dynamic `1024x1024` RGBA8 sprite atlas (60 sprites, zero bundled Mojang textures) built from the active client `ResourceManager` (`rain_0..15`, `heavy_rain_0..3`, `snow_0..15`, `heavy_snow_0..3`, procedural Bresenham `ripple_0..7`, desaturated `splash_0..3`, bundled fog/streak/custom textures, `generic_0..2`, and custom `spriteLocations`) with live `F3+T` reload.
- Added a pre-allocated `WeatherParticle` pool supporting all 16 default `particles.json` effects, 5 `RotationType`s, 3 `FadeType`s, 6 `Weather` modes, 5 `SpawnPos` modes, `raycast_shapes` collision and bounce, and `WindManager` gusts.
- Rendered `BLOCK_MODEL` particles (including tumbling `minecraft:dead_bush` shrubs and arbitrary custom `BlockState` IDs) as real 3D block models via `WORLD_ITEM_FLAG_BLOCK_STATE | WORLD_ITEM_FLAG_AUTO_LIGHT`.
- Spawned `REGISTERED` particles (`minecraft:smoke`, edge `minecraft:dripping_water`, and untinted `splatter`) through `Gpu.spawn_client_particle` with `PARTICLE_FLAG_WIND_COUPLED`, per-tick `Gpu.set_client_particle_wind`, and `CLEAR_ALL` on `particleAmount` changes.
- Tinted all 4 vanilla water drip particle types via `Gpu.set_particle_tint_rule`, and intercepted `minecraft:rain` and `minecraft:splash` when `waterTint` is enabled to draw runtime-desaturated `splash_0..3` drops with biome-blended water colors and `26.4.1` drop physics.
- Switched dust, `skittering_dust`, and `dust_haze` coloring to exact `MapColor` values, and switched heightmap and climate queries to `WorldRead.heightmap_y` and `WorldRead.biome_climate_at` (including `useHeightmapTemp`, `crossBiomeBorder`, and blended water tint).
- Wired singleplayer pause detection (`CAMERA_FLAG_PAUSED` / `HUD_BAR_FLAG_PAUSED`), `CLIENT_OPT_PARTICLES` (`ALL` / `DECREASED` / `MINIMAL`), and `CLIENT_OPT_WEATHER_RADIUS` (`3..=10`).

#### Bug fixes

- Fixed upstream's `copyRectHighestAlpha` comparison to read `target` instead of `source` so all 4 tiles merge by highest alpha.
- Fixed upstream's `yLevelAdjustment = false` wind multiplier to use `1.0` instead of `0.0` so disabling Y-level scaling keeps uniform wind.
- Guarded `animateSprites`, `tickFading`, short resource-pack weather sheets, empty `weatherIgnoreBlocks` lists, and `MapColor.NONE` ignored blocks (such as barriers) above tinted surfaces.

### Audio, Config, Commands & UI

#### Improvements

- Routed rain audio through `tick_weather_sounds` with `WEATHER_SUPPRESS_RAIN_SOUND` so `sound.rainVolume` (`0% = OFF` verified at `-91.0 dB`), `doSpawnHeightLimit`, `weatherIgnoreBlocks`, and `weatherRadius` apply without doubling vanilla audio.
- Registered all 4 `particlerain:weather.*` sound events (`snow`, `snow.above`, `sandstorm`, `sandstorm.above`) with all 18 upstream `.ogg` files on `SoundSource.WEATHER`.
- Added stacked `assets/particlerain/particles.json` loading with partial-field merging, diff-only persistence in `config/particlerain.bcfg` (`configVersion = 8`) via `marrow.Save`, and additive `data/c/tags/` entries for automatic conventional tag seeding.
- Added a native 5-tab `kit_vanilla` config screen with `ParticleEditScreen` (including live `minecraft:particle_type` validation and suggestions across all 128 registered types), `Whitelist` editor, `spriteLocations` editor, `MCAT` `OPEN_CONFIG` support, and all 8 upstream locales (`en_us`, `es_mx`, `ko_kr`, `pl_pl`, `ru_ru`, `uk_ua`, `zh_cn`, `zh_tw`).
- Added declarative Brigadier `/particlerain`, `/particlerain debug`, and `/particlerain biometags`, plus F3 `DEBUG_SCREEN_ENTRY` registrations for `particlerain:debug` and `particlerain:biome_tags`.

### Credits

- Thanks to PigCart and all upstream `PigCart/particle-rain` contributors for the original MIT-licensed mod, and to `blackatomproductions` (Freesound #565015, `CC0-1.0`) for the `snow-01..06.ogg` source recording.
