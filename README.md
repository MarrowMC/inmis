# Inmis (Unofficial Marrow Port)

> **Unofficial port notice:** This is an unofficial, clean-room [Marrow](https://marrowmc.com) port of [Draylar/inmis](https://github.com/Draylar/inmis) (`2.8.1`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Draylar, the upstream Inmis contributors, or Mojang/Microsoft.

![Inmis Explorer Pack on standalone Minecraft 26.4.1](docs/cover.webp)

Tiered, server-authoritative backpacks and an Ender Pouch for standalone vanilla Minecraft `26.4.1`. Zero Forge, NeoForge, Fabric, Quilt, or Mixin required.

## Status

**Shipped: `v0.0.1` (100% functional parity with `Draylar/inmis` `2.8.1`).** Requires Marrow `v0.3.8+` (post-`v0.3.7` `main` `aa2a399d+`, `SDK_SCHEMA_HASH = 0xB19BF5A8C4EF8AD2`). See [`PARITY.md`](PARITY.md) for the full feature-by-feature manifest and verification receipts.

## Features

- **8 backpack tiers + Ender Pouch:** From the `3x1` Baby Backpack up to the `15x6` Endless Backpack, plus the `inmis:ender_pouch` backed by your real vanilla `PlayerEnderChestContainer` (synced live with every Ender Chest block, with `block.ender_chest.open` and `Stats.OPEN_ENDERCHEST`).
- **Native `minecraft:container` storage:** Single source of truth stored in vanilla `minecraft:container` plus a 16-byte `inmis:id` UUID, preserving enchantments, custom names, durability, potions, bundles, and dye across dyeing, upgrades, drops, and save/quit/reload. Capped at `112,000` bytes with atomic rollback to prevent book-bans (includes one-way migration for legacy `INMB` v1 blobs).
- **Content-preserving upgrade crafting:** All 6 shaped upgrade recipes (`plated`, `gilded`, `bejeweled`, `blazing`, `withered`, `endless`) use `marrow:custom_crafting` and appear in the vanilla recipe book. Upgrading a filled backpack keeps its items, custom name, dye, and UUID, and rejects upgrades that would overflow a shrunk target tier.
- **Dyeable Frayed Backpack:** Dye `inmis:frayed_backpack` with `minecraft:crafting_dye` and wash it clean in a water cauldron (`minecraft:cauldron_can_remove_dye`).
- **3D worn rendering:** Backpacks equipped in the chestplate slot or the optional `Accessories` `back` slot render on the player's back, follow sneaking, preserve dye tint, and offset cleanly over chest armor.
- **Native Minecraft UI:** Classic `#C6C6C6` 9-slice `BackpackScreen` with dynamic sizing, automatic scrollbar for oversized custom tiers, locked active-backpack slot (gold frame and pixel padlock), JEI exclusion rects, and `Mouse Tweaks` / `ClientSort` slot flags.
- **Tooltips & `Shulker Box Tooltip` interop:** Standalone hover tooltips show slot usage, item lines, and an inline `Shift` icon-grid preview (suppressing duplicate vanilla container lines). When `Shulker Box Tooltip` is installed, Inmis defers item lines and the `Shift` preview grid to it, including in the crafting table output slot.
- **Optional `Accessories` integration:** Pure runtime `accessories.api.v1` support plus `data/accessories/tags/item/back.json` (no hard dependency). Right-click still opens the backpack instead of equipping it, `B` opens the `back`-slot bag, `trinketRendering` toggles its 3D model, and contents persist across reload and spill on death when enabled.
- **Server-authoritative anti-dupe & death spill:** Open-slot lock (LMB, RMB, shift-click, `1..9`, `F`, `Q`, `Ctrl+Q`, clone, drag), UUID verification on every click and tick, no backpack-in-backpack, `ITEM_NO_CONTAINER_NEST` (blocked from shulker boxes and bundles), `disableShulkers`, `unstackablesOnly`, `blacklist` (fixing upstream's `BlockItem` bypass), safe carried-stack refunds, and optional death spill for worn, `Accessories`, and main-inventory backpacks.
- **In-game config & Brigadier commands:** Native `/inmis config` screen (`General` and `Tiers` tabs, also exposed via `has_config_screen: true`), live `allowBackpacksInChestplate` and per-tier `isFireImmune` toggles, 18 advancements, and 10 upstream locales. *(Arbitrary new item IDs added from `.bcfg` are outside Marrow's static `MCNT` registry.)*

## Backpack Tiers

| Item ID | Default Size | Slots | Fireproof | Dyeable | Default Open Sound |
| --- | --- | --- | --- | --- | --- |
| `inmis:baby_backpack` | `3x1` | 3 | No | No | `minecraft:item.armor.equip_leather` |
| `inmis:frayed_backpack` | `9x1` | 9 | No | Yes | `minecraft:item.armor.equip_leather` |
| `inmis:plated_backpack` | `9x2` | 18 | No | No | `minecraft:item.armor.equip_iron` |
| `inmis:gilded_backpack` | `9x3` | 27 | No | No | `minecraft:item.armor.equip_gold` |
| `inmis:bejeweled_backpack` | `9x5` | 45 | No | No | `minecraft:item.armor.equip_diamond` |
| `inmis:blazing_backpack` | `9x6` | 54 | Yes | No | `minecraft:item.armor.equip_leather` |
| `inmis:withered_backpack` | `11x6` | 66 | No | No | `minecraft:item.armor.equip_leather` |
| `inmis:endless_backpack` | `15x6` | 90 | No | No | `minecraft:item.armor.equip_leather` |
| `inmis:ender_pouch` | `9x3` (Ender Chest) | 27 | No | No | `minecraft:block.ender_chest.open` |

## Keybind

- **Open Backpack:** `B` (`key.inmis.open_backpack`, category `Inmis`). Rebindable in `Options -> Controls -> Key Binds`. Does not conflict with default vanilla Minecraft `26.4.1` bindings; rebind it if another mod in your pack uses `B`.
- **Search priority** (matches upstream `ServerNetworking.java`): `Accessories` equipped slot (when enabled), then offhand -> main inventory/hotbar -> armor (or armor only when `requireArmorTrinketToOpen` is `true`), then `inmis:ender_pouch`.

## Commands

- `/inmis help` - show available subcommands
- `/inmis config` - open the native in-game config screen
- `/inmis get` - print active config values
- `/inmis set <key> <value>` - change a config option (op level 2+)
- `/inmis tier <name> <cols> <rows> [openSound]` - resize a tier, `1..=18` x `1..=14`, max 256 slots (op level 2+)
- `/inmis fireproof <name> <true|false>` - toggle per-tier fire immunity live (op level 2+)
- `/inmis blacklist <add|remove|list|clear> [item_id]` - manage blacklisted items (writes require op level 2+)
- `/inmis reload` / `/inmis reset` - reload from `config/inmis.bcfg` or restore defaults (op level 2+)

## License and Credits

Licensed under the [MIT License](LICENSE). Original Inmis design, item sprites, icon, and translations are `Copyright (c) 2021 Draylar` (with contributions from shedaniel, OmegaJak, Globox1997, and upstream translators); see [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
