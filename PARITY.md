# Parity Manifest: `particlerain`

- **Upstream:** `https://github.com/PigCart/particle-rain`
- **Version / Branch / Tag:** `4.0.5` / `main` / `v4.0.5`
- **Pinned Commit SHA:** `d0fc2ff207593b6675ce757510f8e2dec5aed4ed` (2026-12-14)
- **License:** MIT (blob `e2d72feb6f49412b64d11653a9610990c39c6d5a`; `snow-01..06.ogg` Vorbis metadata matches `blackatomproductions` Freesound #565015, verified `CC0-1.0`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow (`side: .Client`, zero `CAP_WORLD_WRITE`)
- **Audited Snapshot:** `snap-0da5f683` (`marrow 0.3.8`, post-`v0.3.8` `main` `0da5f683`, `SDK_SCHEMA_HASH = 0x2CEA475E2679A569`)
- **Overall Status:** `SHIPPED` (**58 / 58** rows `done`, **0** `blocked`, **0** `todo`, **0** stubs)

## Non-Applicable Surfaces

- **0 in upstream:** Blocks, items, creative tabs, recipes, loot tables, advancements, worldgen features, entities, mob effects, fluids, registered `ParticleType`s (upstream `v4.0.5` registers 0), keybinds, and C2S/S2C networking.
- **Loader-specific / optional third-party mod hooks (N/A on standalone Marrow):**
  - `compat.syncRegistries` / `RegistrySyncManagerMixin`: upstream gates this strictly on `fabric && >1.20.1` for Fabric API's `RegistrySyncManager`.
  - `IrisCompat`: no Iris dependency; `compat.dontTintWithShaders` reads Marrow's native `Gpu.atmosphere_info().flags & ATMO_FLAG_BSZP_ZIP`.
  - `RainShieldCompat` and `WindLinkCompat`: optional reflective hooks for external Fabric/NeoForge mods not present on standalone Marrow (can be wired cleanly over `Core.service_call` if ported later).

## 1. Default `assets/particlerain/particles.json` Effects (16 rows: 16 `done`)

| # | Particle ID | Style / Spawn | Key Behavior | Status |
| --- | --- | --- | --- | --- |
| 1 | `rain` | `CUSTOM` / `SKY` | `rain_0..15`, `gravity=0.9`, `wind=0.4/0.8`, `size=0.75`, `WATER` tint, `RELATIVE_VELOCITY` | `done` |
| 2 | `heavy_rain` | `CUSTOM` / `SKY` | `heavy_rain_0..3`, `ONLY_DURING_STORMY_WEATHER` (`thunder>0 && rain>0.9`), `gravity=1.0` | `done` |
| 3 | `snow` | `CUSTOM` / `SKY` | `snow_0..15`, `SNOW`, `density=0.5`, `gravity=0.05`, `wind=0.01/0.1`, `rot=0.4` | `done` |
| 4 | `heavy_snow` | `CUSTOM` / `SKY` | `heavy_snow_0..3`, `SNOW`, `ONLY_DURING_STORMY_WEATHER`, `density=0.4`, `gravity=0.1` | `done` |
| 5 | `dust` | `CUSTOM` / `SKY` | `generic_0..2`, `NONE`, sand/terracotta/sandstone, `#c:in_overworld`, exact `MapColor` tint via `MapColorCache` | `done` |
| 6 | `skittering_dust` | `CUSTOM` / `BLOCK_TOP` | `generic_0..2`, `bounciness=0.15`, `lifetime=60`, `OPAQUE`, exact `MapColor` tint | `done` |
| 7 | `splatter` | `REGISTERED` / `BLOCK_TOP` | `minecraft:rain`, blacklist `minecraft:lava`, `wind=0.1/0.2`, desaturated biome-tinted `WaterDrop` when `waterTint` is on (else `Gpu.spawn_client_particle` + `PARTICLE_FLAG_WIND_COUPLED`) | `done` |
| 8 | `ripple` | `CUSTOM` / `BLOCK_TOP` | `ripple_0..7`, `water`/`puddleflood:puddle`, `animateSprites`, `HORIZONTAL`, `OUT`, `lifetime=7`, `WATER` tint | `done` |
| 9 | `smoke` | `REGISTERED` / `BLOCK_TOP` | `minecraft:smoke`, `#minecraft:strider_warm_blocks` / `#minecraft:infiniburn_overworld`, spawned via `Gpu.spawn_client_particle` with `PARTICLE_FLAG_WIND_COUPLED` | `done` |
| 10 | `streak` | `CUSTOM` (`StreakParticle`) / `BLOCK_SIDES` | Wall-sliding `streak`, `hasPhysics`, 10-tick random gravity, `0.06` backward clip, fade-out, plus edge `minecraft:dripping_water` via `Gpu.spawn_client_particle` | `done` |
| 11 | `shrub` | `BLOCK_MODEL` / `WORLD_SURFACE` | Arbitrary `BlockState` 3D model rendering (`minecraft:dead_bush` default and custom IDs) via `WorldItemInstance` with `WORLD_ITEM_FLAG_BLOCK_STATE \| WORLD_ITEM_FLAG_AUTO_LIGHT` | `done` |
| 12 | `fog_after_rain` | `CUSTOM` / `WORLD_SURFACE` | `fog_translucent`, `AFTER_WEATHER`, `HORIZONTAL`, `BLENDED`, `size=2`, `distScale=0.1`, `IN_AND_OUT`, `lifetime=250`, `FOG` tint | `done` |
| 13 | `vertical_fog_after_rain` | `CUSTOM` / `WORLD_SURFACE` | `horizontal_fog`, `AFTER_WEATHER`, `VERTICAL`, `BLENDED`, `FOG` tint | `done` |
| 14 | `fog` | `CUSTOM` / `WORLD_SURFACE` | `fog_translucent`, `ALWAYS`, `#c:is_wet`/`#c:is_spooky`/`#c:climate_wet`, `HORIZONTAL`, `BLENDED`, `FOG` tint | `done` |
| 15 | `vertical_fog` | `CUSTOM` / `WORLD_SURFACE` | `horizontal_fog`, `ALWAYS`, `#c:is_wet`/`#c:is_spooky`/`#c:climate_wet`, `VERTICAL`, `BLENDED`, `FOG` tint | `done` |
| 16 | `dust_haze` | `CUSTOM` / `WORLD_SURFACE` | 512x512 `fog_dithered`, `distanceScaling=1.0` (FOV lock), `opacity=0.4`, `bounciness=0.15`, exact `MapColor` tint | `done` |

## 2. Particle Engine, Physics, Atlas & Resource Loading (14 rows: 14 `done`)

| # | Upstream Surface | Details | Status |
| --- | --- | --- | --- |
| 17 | `ParticleLoader.loadPackParticles` | Stacked `DATA_DOMAIN_CLIENT` `particlerain:particles.json` merged bottom-to-top | `done` |
| 18 | `ParticleLoader` merge & diff save | Partial-field merge, `{}` empty-object skip, `isolateCustomizedValues` diff-only JSON in `.bcfg` | `done` |
| 19 | Live `F3+T` resource-pack reload | `appearance_epoch` + invalidated client `ResourceManager` reloads `particles.json` and rebuilds the atlas live (verified `reloads=1 -> 2` on `F3+T`) | `done` |
| 20 | `TextureUtil.boostAlpha` & `desaturate` | Integer `255 / highestAlpha` boost and `max(R, G, B)` grayscale conversion | `done` |
| 21 | `rain_0..15` & `snow_0..15` split | Runtime read of vanilla `textures/environment/{rain,snow}.png`, 2-col, XY-flipped, short-sheet safe | `done` |
| 22 | `heavy_rain_0..3` & `heavy_snow_0..3` | 4-tile highest-alpha merge (fixes upstream typo reading `source` instead of `target`) | `done` |
| 23 | `ripple_0..7` Bresenham generator | Matches `big_smoke_0` width (`<= 256`) when `rippleUsePackRes`, else `rippleRes` (`4..=256`) | `done` |
| 24 | `splash_0..3` desaturated sprites | Runtime read and desaturation of vanilla `textures/particle/splash_0..3.png` when `waterTint` is enabled | `done` |
| 25 | Custom `spriteLocations` loading | Two-zone `1024x1024` RGBA8 shelf atlas (`60` sprites loaded live on `26.4.1`, 1 px pad, `NEAREST`) | `done` |
| 26 | `ParticleData` enums & `BLENDED` layer | `Weather` (6), `SpawnPos` (5), `FadeType` (3), `RotationType` (5), `RenderType` (3; `GPU_MAT_VFX_ALPHA` is depth-tested, depth-write-off, back-to-front sorted) | `done` |
| 27 | `CustomParticle` physics & collision | Vanilla `0.04` gravity / `0.98` friction, `raycast_shapes` (`COLLISION \| HIT_FLUIDS`), bounce (`maxEdgeBounces=3`), pitch-angle fade, FOV-locked `distanceScaling=1`, `FOG` re-tint | `done` |
| 28 | `getWind` & `WindManager` (own pool) | `oneWindPlease` (cloud-aligned negative sign), `yLevelWindMultiplier` (`50..90`), `applySpawnWind` (`*10`), cumulative `applyWind` | `done` |
| 29 | `WindManager.track` (`REGISTERED`) & `clearParticles` | `PARTICLE_FLAG_WIND_COUPLED` + per-tick `Gpu.set_client_particle_wind`, plus `CLEAR_ALL` when `particleAmount` changes | `done` |
| 30 | `ParticleSpawner` loops | `tickSkyFX`, `tickSurfaceFX` (triangular), `tickBlockFX` (`667` at r=16 + `667` at r=32, exact `VoxelShape.max/min`), idle counters, `onWeatherChange` (`0..6000`) | `done` |

## 3. World Queries, Climate, Tags & Pause Gating (6 rows: 6 `done`)

| # | Upstream Surface | Details | Status |
| --- | --- | --- | --- |
| 31 | `Heightmap.Types.MOTION_BLOCKING` | 80-tick `HeightCache` backed by `WorldRead.heightmap_y` plus `weatherIgnoreBlocks` step-down (with `MapColor.NONE` fallback to the non-ignored surface block) | `done` |
| 32 | `Biome.getPrecipitationAt` / `baseTemp` / `seaLevel` | `WorldRead.biome_climate_at` (covers vanilla and modded/datapack biomes, `frozen` modifier, `TEMPERATURE_NOISE` snow-line, `sea_level`, `useHeightmapTemp`, and `crossBiomeBorder`) | `done` |
| 33 | Blended `BiomeColors.getAverageWaterColor` | Biome-blended water RGB from `WorldRead.biome_climate_at` + `0xB9D3FB` `tintMix` + `dontTintWithShaders` | `done` |
| 34 | `EnvironmentAttributes.CLOUD_HEIGHT` | Read live from `Gpu.atmosphere_info().cloud_height` (verified `192` in Overworld) | `done` |
| 35 | `Minecraft.isPaused()` & `Options.particles()` | Exact `CAMERA_FLAG_PAUSED` / `HUD_BAR_FLAG_PAUSED` and `CLIENT_OPT_PARTICLES` (`ALL`, `DECREASED`, `MINIMAL`) | `done` |
| 36 | Conventional `#c:*` biome/block tags | Core `c_tags` (`320` tags seeded into `MTAG` and VFS) plus 6 additive (`"replace": false`) `data/c/tags/` files so `marrow fuse` auto-seeds even without `--include-c-tags` | `done` |

## 4. Vanilla Weather Suppression, Tinting & Sounds (8 rows: 8 `done`)

| # | Upstream Surface | Details | Status |
| --- | --- | --- | --- |
| 37 | Suppress vanilla rain columns | `Gpu.set_weather_suppress` (`renderDefaultRain = false` by default; toggleable live in `Compat`) | `done` |
| 38 | Suppress vanilla snow columns | `Gpu.set_weather_suppress` (`renderDefaultSnow = false` by default; toggleable live in `Compat`) | `done` |
| 39 | Suppress vanilla splash particles | `Gpu.set_weather_suppress` (`doDefaultSplashing = false` by default; toggleable live in `Compat`) | `done` |
| 40 | Suppress/scale vanilla rain sound & `weatherRadius` | `WEATHER_SUPPRESS_RAIN_SOUND` + `tick_weather_sounds(..., emit_rain_sound = true)` honoring `sound.rainVolume` (`0 = OFF`, verified `-91.0 dB` silence), `doSpawnHeightLimit`, `weatherIgnoreBlocks`, and `CLIENT_OPT_WEATHER_RADIUS` (`3..=10`) | `done` |
| 41 | `weather.snow` & `weather.snow.above` | `TBL_SOUND` + 6 `.ogg`, `SoundSource.WEATHER`, `snowVolume`, pitch `0.5`/`1.0` (verified live in silent WAV) | `done` |
| 42 | `weather.sandstorm` & `weather.sandstorm.above` | `TBL_SOUND` + 12 `.ogg`, `SoundSource.WEATHER`, `windVolume`, overworld & `temp > 0.25`, pitch `0.5`/`1.0` (verified live in silent WAV) | `done` |
| 43 | `WaterDropParticleMixin` | Intercepts `minecraft:rain` and `minecraft:splash` (`PARTICLE_FILTER_INTERCEPT`, `SCOPE_ALL`) when `waterTint` is enabled and renders them with runtime-desaturated `splash_0..3`, `copyRainTint`, and exact `26.4.1` `WaterDropParticle`/`SplashParticle` physics (separate `512`-slot pool, excluded from `tracked_count`), plus `Gpu.set_particle_tint_rule` | `done` |
| 44 | `DripParticleMixin` | `Gpu.set_particle_tint_rule` on all 4 vanilla water drip particle types (`dripping_water`, `falling_water`, `dripping_dripstone_water`, `falling_dripstone_water`) using `rgb = 0x00B9D3FB` and `mix = 1.0 - tintMix` to match `lerp(tintMix, waterColor, 0xB9D3FB)` | `done` |

## 5. Config, GUI, Commands, F3 Debug, Metadata & Assets (14 rows: 14 `done`)

| # | Upstream Surface | Details | Status |
| --- | --- | --- | --- |
| 45 | `ConfigData` v8 & `ConfigManager` | `perf` (4), `sound` (3), `wind` (4), `compat` (13), `configVersion < 8` reset, persisted in `config/particlerain.bcfg` via `marrow.Save` | `done` |
| 46 | `MainConfigScreen` | 5-tab `kit_vanilla` screen (`Particles`, `Perf`, `Sound`, `Wind`, `Compat`), toggle/edit/remove/add, `Reset`/`Cancel`/`Done` | `done` |
| 47 | `ParticleEditScreen` | All 26 fields, all `@OnlyVisibleIf` rules, `precipitation` multi-toggle, `#RRGGBB` input + live swatch, per-row `R` reset | `done` |
| 48 | `Whitelist` editor | `Whitelist`/`Blacklist` mode, add/remove, live block/biome ID + `#tag` suggestions, `View common tags online` (`Ui.confirm_open_url`) | `done` |
| 49 | `spriteLocations` editor | Add/remove sprite IDs with validation; triggers atlas rebuild on save | `done` |
| 50 | `SupplyParticleTypes` / particle ID validation | Live `minecraft:particle_type` registry lookup (`128` types on `26.4.1`) for `REGISTERED` particle validation and suggestions | `done` |
| 51 | `/particlerain` | Declarative Brigadier client command opening the config screen | `done` |
| 52 | `/particlerain debug` | Prints all 16 upstream telemetry lines via `Ui.add_client_message` | `done` |
| 53 | `/particlerain biometags` | Prints biome ID + all `#tag` lines via `Data.entry_tags(TAG_KIND_BIOME)` | `done` |
| 54 | F3 `particlerain:debug` | Registered via `Ui.debug_register_entry` (all 16 facts) | `done` |
| 55 | F3 `particlerain:biome_tags` | Registered via `Ui.debug_register_entry` (note: core `DEBUG_ENTRY_MAX_FACTS = 16`) | `done` |
| 56 | Mod Menu / `MCAT` metadata | `has_config_screen: true`, `SCREEN_EVENT_OPEN_CONFIG`, icon, credits, links | `done` |
| 57 | Bundled textures, sounds & metadata | `icon.png`, 5 particle PNGs, `particles.json`, `particles/streak.json`, `sounds.json`, 18 `.ogg`s | `done` |
| 58 | Translations (8 locales) | `en_us`, `es_mx`, `ko_kr`, `pl_pl`, `ru_ru`, `uk_ua`, `zh_cn`, `zh_tw` | `done` |

## Intentional Safety / Upstream-Bug Fixes

1. `TextureUtil.copyRectHighestAlpha` (upstream line 154) read `source` instead of `target` when comparing alpha; `merge_sheet_sprites_highest_alpha` compares against `target` so all 4 tiles merge by highest alpha.
2. `ParticleRain.getWind` (upstream line 180) returned `0` when `yLevelAdjustment == false`; `get_wind` uses `1.0` so disabling Y-level adjustment keeps uniform wind (set `strength = 0` to disable wind).
3. `CustomParticle.tick` `animateSprites` and `tickFading` guard `sprite_slots.len() <= 1` and `lifetime <= 1` against division by zero.
4. `extract_sheet_sprite` wraps tile indices safely when a resource pack provides a weather sheet shorter than `1:4`.
5. `BlockStateCache.get` treats an empty `weatherIgnoreBlocks` list as ignoring zero blocks (matching `ParticleSpawner.getHeight` instead of `Whitelist.contains`'s empty-matches-all rule).
6. Config and diff-only `particles.json` overrides persist via least-privilege `marrow.Save` (`config/particlerain.bcfg`) rather than requesting arbitrary filesystem access.
