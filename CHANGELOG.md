# Changelog

## Unreleased

### Highlights

- Initial clean-room Blood working slice of the unofficial Marrow port of `PigCart/particle-rain` `v4.0.5` (`d0fc2ff207593b6675ce757510f8e2dec5aed4ed`) for standalone Minecraft `26.4.1` (untagged pending Marrow core gaps listed in `PARITY.md`).

### Weather & Rendering

#### Improvements

- Added a dynamic `1024x1024` RGBA8 sprite atlas built at runtime from the client `ResourceManager` (`rain_0..15`, `heavy_rain_0..3`, `snow_0..15`, `heavy_snow_0..3`, procedural Bresenham `ripple_0..7`, desaturated `splash_0..3`, bundled fog/streak/custom textures, `generic_0..2`, `dead_bush`, and custom `spriteLocations`).
- Added a pre-allocated, zero-allocation-pack `WeatherParticle` pool supporting `CustomParticle`, `StreakParticle`, and `BlockDisplayParticle` (3D crossed-quad `dead_bush` plus `Gpu.world_item_draw` for `BlockItem`s), all 5 `RotationType`s, 3 `FadeType`s, 6 `Weather` modes, 5 `SpawnPos` modes, `raycast_shapes` collision/bounce, and `getWind` / `WindManager`.
- Added stacked `assets/particlerain/particles.json` loading with partial-field merging and diff-only persistence in `config/particlerain.bcfg`.

### Audio, Commands & UI

#### Improvements

- Registered all 4 `particlerain:weather.*` `SoundEvent`s (`snow`, `snow.above`, `sandstorm`, `sandstorm.above`) with all 18 upstream `.ogg` files and `SoundSource.WEATHER` playback.
- Added declarative Brigadier `/particlerain`, `/particlerain debug`, and `/particlerain biometags`, plus F3 `DEBUG_SCREEN_ENTRY` registrations for `particlerain:debug` and `particlerain:biome_tags`.
- Added a native 5-tab `kit_vanilla` config screen with `ParticleEditScreen`, `Whitelist` editor (live block/biome ID and `#tag` suggestions), `spriteLocations` editor, `MCAT` `OPEN_CONFIG` support, and all 8 upstream translation files.
