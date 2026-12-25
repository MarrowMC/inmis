# Changelog

## 2026-12-25 v0.0.1

### Highlights

- Initial unofficial Marrow port of [Draylar/inmis](https://github.com/Draylar/inmis) `2.8.1` (MIT) written in Blood for standalone vanilla Minecraft `26.4.1`, reaching full functional parity across all 8 backpack tiers, the Ender Pouch, upgrade crafting, 3D worn rendering, and optional `Accessories` and `Shulker Box Tooltip` integration.
- Requires Marrow `v0.3.8+` (post-`v0.3.7` `main` `aa2a399d+`, `SDK_SCHEMA_HASH = 0xB19BF5A8C4EF8AD2`).

### Gameplay and Storage

#### Improvements

- Added all 8 backpack tiers (`baby` `3x1` through `endless` `15x6`), `inmis:ender_pouch`, the `inmis:backpack` creative tab, and the `key.inmis.open_backpack` keybind (default `B`) with exact upstream search priority.
- Connected `inmis:ender_pouch` to the player's real vanilla `PlayerEnderChestContainer` with `minecraft:block.ender_chest.open` audio and `Stats.OPEN_ENDERCHEST`.
- Stored backpack contents in native vanilla `minecraft:container` alongside a 16-byte `inmis:id` UUID (with one-way migration for legacy `INMB` v1 blobs), preserving enchantments, custom names, durability, potions, bundles, and dye with a `112,000`-byte anti-book-ban cap and atomic rollback.
- Added all 6 component-preserving shaped upgrade recipes (`plated`, `gilded`, `bejeweled`, `blazing`, `withered`, `endless`) via `marrow:custom_crafting` with vanilla recipe-book display and shrunk-tier overflow protection.
- Added `minecraft:crafting_dye` and `minecraft:cauldron_can_remove_dye` support for `inmis:frayed_backpack`, plus 18 advancements, 10 upstream locales, and `data/inmis/tags/item/backpacks.json`.
- Enforced server-authoritative anti-dupe rules: open-backpack slot lock, per-click and per-tick UUID checks, no backpack nesting, `ITEM_NO_CONTAINER_NEST`, `disableShulkers`, `unstackablesOnly`, `blacklist`, safe carried-stack refunds, and configurable death spill (including `Accessories` `back`-slot bags).
- Wired live `allowBackpacksInChestplate` and per-tier `isFireImmune` overrides via `WorldWrite.item_set_default_components`, and disabled the held-item re-equip bob on component updates (`MITX_FLAG_NO_REEQUIP_ANIM`).

#### Bug fixes

- Fixed upstream's `BlockItem` early-return bypass in `blacklist` checks so blacklisted blocks such as `minecraft:tnt` are rejected consistently.
- Fixed upstream's crash on death spill for never-opened empty backpacks.

### Visuals, UI, and Interop

#### Improvements

- Added 3D worn-backpack rendering on the player's torso for both the chestplate slot and the `Accessories` `back` slot, following sneaking and dye tint, offsetting cleanly over chest armor, and honoring `trinketRendering`.
- Built the native `#C6C6C6` 9-slice `BackpackScreen` with dynamic tier sizing, overflow scrollbar, locked-slot gold frame and pixel padlock, JEI exclusion rects, and `Mouse Tweaks` / `ClientSort` slot flags.
- Added standalone hover tooltips with an inline `Shift` icon-grid preview (suppressing duplicate vanilla container lines), and automatic handoff to `Shulker Box Tooltip` when co-loaded.
- Added optional runtime `accessories.api.v1` integration (`data/accessories/tags/item/back.json`, `can_equip_from_use = false`, `hide_default_render = true` for backpacks) with persistence across reload.
- Added the native `/inmis config` screen (`General` and `Tiers` tabs, `has_config_screen: true`) and a declarative Brigadier `/inmis` command tree (`help`, `config`, `get`, `set`, `tier`, `fireproof`, `blacklist`, `reload`, `reset`).
