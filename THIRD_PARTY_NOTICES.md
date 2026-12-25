# Third-Party Notices and Provenance

This repository (`MarrowMC/inmis`) is an **unofficial Marrow port** of **Inmis** written in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Draylar, the upstream Inmis contributors, or Mojang/Microsoft.

## Upstream: Inmis

- **Repository:** https://github.com/Draylar/inmis
- **Branch / Version:** `1.21` (`2.8.1`, targeting Minecraft `1.21.1`)
- **Pinned commit SHA:** `41ba9e4c1d8936106141e0bc83481c50020d4086` (2024-09-09)
- **License:** MIT (`LICENSE-UPSTREAM`, verbatim copy of upstream `LICENSE`)
- **License blob SHA:** `e6d7676c47f3d177bae98e149e9c6129f83e9820`
- **Copyright:** `Copyright (c) 2021 Draylar`
- **Upstream authors and contributors:** Draylar (author), shedaniel, OmegaJak, Globox1997 (1.21.1 `2.8.1` update), and upstream localization contributors.
- **Nested license audit:** Scanned the full repository tree at `41ba9e4c1d8936106141e0bc83481c50020d4086`. Only root `LICENSE` (MIT) and `README.md` exist. No separate asset license, sound credits, or bundled fonts exist; upstream ships zero custom `.ogg` audio files and uses vanilla Minecraft sound events.

### Included Upstream Assets and Data

- `assets/inmis/icon.png` (600x600 original MIT mod icon)
- `assets/inmis/textures/item/{baby,frayed,plated,gilded,bejeweled,blazing,withered,endless}_backpack.png` and `ender_pouch.png` (9 original 16x16 MIT item sprites)
- `assets/inmis/lang/{en_us,es_ar,es_es,es_mx,ja_jp,pl_pl,pt_br,ru_ru,uk_ua,zh_cn}.json` (10 upstream translations, plus `key.category.inmis.keybindings` alias and new `en_us` tooltip/config keys)
- `assets/inmis/models/item/*.json` (migrated to `minecraft:item/generated`)
- `data/inmis/recipe/*.json` (9 upstream shaped recipes migrated to Minecraft `26.4.1` string-key syntax, plus `frayed_backpack_dyed.json` using `minecraft:crafting_dye`)
- `data/inmis/advancement/*.json` and `data/inmis/advancement/recipes/*.json` (18 upstream advancements migrated to Minecraft `26.4.1` `display.background` sprite ID and `recipe_unlocked` `recipes` field)

### Excluded Upstream Files

- `src/main/resources/assets/inmis/textures/gui/backpack_container.png` and `backpack_slot.png` (excluded; GUI panels and slots are drawn cleanly with Marrow's native `kit_vanilla` 9-slice bevels so zero Mojang-derived container art is bundled)
- `resources/Inmis Dark Mode.zip` (excluded; contains alternate GUI container/slot PNGs only)
- `src/main/resources/assets/inmis/theme/backpack.theme.json5` (excluded; legacy unused Spinnery theme)
- `assets/ui/*` and `assets/upscaled_items/*` (excluded; upstream README marketing banners and `.clip` source files)
- `src/main/java/**`, `fabric.mod.json`, `inmis*.mixins.json`, `data/trinkets/**`, `gradle*`, `build.gradle`, `settings.gradle`, `jitpack.yml`, `minepkg.toml` (excluded; all mod logic is a clean-room Blood implementation targeting standalone Marrow, and `data/trinkets/**` is replaced by `data/accessories/tags/item/back.json`)
