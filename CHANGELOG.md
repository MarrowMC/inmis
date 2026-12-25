# Changelog

## Unreleased

### Highlights

- Initial clean-room Blood implementation of the unofficial Marrow port of Inmis (`Draylar/inmis` `2.8.1`, MIT) for standalone vanilla Minecraft `26.4.1`. Release `v0.0.1` is held until the remaining Marrow core gaps tracked in `PARITY.md` are resolved.

### Gameplay and Storage

#### Improvements

- Registered all 8 backpack tiers (`baby` through `endless`), `inmis:ender_pouch`, the `inmis:backpack` creative tab, and the `key.inmis.open_backpack` keybind (default `B`).
- Added lossless `INMB` v1 per-item `MCP1` storage (`inmis:backpack` and `inmis:id` UUID) preserving sibling components and nested item metadata across dyeing, drops, and save/quit/reload, capped at `112,000` bytes.
- Added server-authoritative anti-dupe enforcement: open-backpack slot lock, per-click and per-tick UUID verification, no backpack nesting, `ITEM_NO_CONTAINER_NEST`, `disableShulkers`, `unstackablesOnly`, `blacklist` (fixing upstream's `BlockItem` bypass), and safe carried-stack refunds.
- Added `minecraft:crafting_dye` recipe and `minecraft:cauldron_can_remove_dye` tag for `inmis:frayed_backpack`, plus `data/inmis/tags/item/backpacks.json` and `data/accessories/tags/item/back.json`.
- Migrated all 9 shaped recipes, 18 advancements, and 10 upstream translations to Minecraft `26.4.1`.

### UI and Tooltips

#### Improvements

- Built native `#C6C6C6` 9-slice `BackpackScreen` with dynamic tier sizing, overflow scrollbar, locked-slot gold frame and pixel padlock, JEI exclusion rects, and `Ui.slot_ex` interop flags.
- Added `HOOK_ITEM_TOOLTIP` contents summary and inline `Shift` item-icon grid preview.
- Added native `/inmis config` screen (`General` and `Tiers` tabs) and `/inmis` commands with `perm_level >= 2` checks on writes.
