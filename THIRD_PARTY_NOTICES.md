# Third-Party Notices and Attribution

This repository (`MarrowMC/particlerain`) is an **unofficial Marrow port** of
**Particle Rain** in Blood for standalone vanilla Minecraft `26.4.1`. It is not
made by, endorsed by, or affiliated with PigCart or the upstream contributors.

## Upstream Project

- **Name:** Particle Rain
- **Repository:** https://github.com/PigCart/particle-rain
- **Homepage:** https://modrinth.com/mod/particle-rain
- **Author:** PigCart (and upstream contributors, including translators and PR authors noted in upstream `CHANGELOG.md`: Sasaki-Akari, megatocha, good7777865, mpustovoi, Jaguarundi17, HigorFr, LilleboHaugen, CH4ACKO3, plunderpixels, theendercore)
- **Pinned Tag / Branch:** `v4.0.5` (`main`)
- **Pinned Commit SHA:** `d0fc2ff207593b6675ce757510f8e2dec5aed4ed` (2026-12-14)
- **License:** MIT (verbatim copy preserved in `LICENSE-UPSTREAM`, blob SHA `e2d72feb6f49412b64d11653a9610990c39c6d5a`)

## Imported Upstream Assets

Copied from `src/main/resources/assets/particlerain/` at commit `d0fc2ff207593b6675ce757510f8e2dec5aed4ed` (35 files total, all under the upstream MIT license):

- `assets/particlerain/icon.png` (512x512)
- `assets/particlerain/particles.json` (16 default weather particle definitions)
- `assets/particlerain/particles/streak.json`
- `assets/particlerain/sounds.json` (4 sound events)
- `assets/particlerain/sounds/weather/sandstorm-01.ogg` .. `sandstorm-06.ogg` (6 files)
- `assets/particlerain/sounds/weather/sandstormabove-01.ogg` .. `sandstormabove-06.ogg` (6 files)
- `assets/particlerain/sounds/weather/snow-01.ogg` .. `snow-06.ogg` (6 files; embedded Vorbis tags credit `Blackatom Productions`, 2021, `Mix 1`, "Mixed 4 unique sounds to produce as accurate a recording as possible", matching `blackatomproductions` `SandstormMix.mp3` on Freesound #565015, verified `CC0-1.0` public domain at https://freesound.org/people/blackatomproductions/sounds/565015/)
- `assets/particlerain/textures/particle/{fog_dithered,fog_translucent,horizontal_fog,new_custom_particle,streak}.png` (5 files)
- `assets/particlerain/lang/{en_us,es_mx,ko_kr,pl_pl,ru_ru,uk_ua,zh_cn,zh_tw}.json` (8 files; one U+2014 dash in `pl_pl.json` `particlerain.opacity.description` was normalized to ASCII `-` to satisfy repository style rules)

## Exclusions and Clean-Room Notes

- No upstream Java code, Gradle wrapper/scripts, or loader metadata (`fabric.mod.json`, `mods.toml`, `neoforge.mods.toml`, mixins, access wideners) were copied or executed. All `.blood` files are clean-room implementations targeting standalone Marrow.
- Zero Mojang/Minecraft textures are bundled. Vanilla `rain.png`, `snow.png`, `big_smoke_0.png`, `splash_0..3.png`, and `generic_0..2.png` are read at runtime from the active client `ResourceManager` via `marrow.Data.read_data_resource`, and 3D `BLOCK_MODEL` particles (such as `minecraft:dead_bush`) are rendered directly through Minecraft's `BlockState` model pipeline (`WORLD_ITEM_FLAG_BLOCK_STATE`).
- `data/c/tags/` provides additive (`"replace": false`) conventional `c:*` tag definitions for the tags referenced by upstream `particles.json` (`c:in_overworld`, `c:is_wet`, `c:is_spooky`, `c:climate_wet`, `c:is_windswept`, `c:sandstone_blocks`) on standalone Minecraft `26.4.1`, ensuring `marrow fuse` auto-seeds conventional `c:*` tags even without `--include-c-tags`.
