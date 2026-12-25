# Inmis (Unofficial Marrow Port)

> **Unofficial port notice:** This is an unofficial, clean-room [Marrow](https://marrowmc.com) port of [Draylar/inmis](https://github.com/Draylar/inmis) (`2.8.1`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Draylar, the upstream Inmis contributors, or Mojang/Microsoft.

![Inmis Explorer Pack on standalone Minecraft 26.4.1](docs/cover.webp)

Tiered, server-authoritative backpacks for standalone vanilla Minecraft `26.4.1`. Zero Forge, NeoForge, Fabric, Quilt, or Mixin required.

## Status

**Work in progress (blocked on Marrow core primitives; no `v0.0.1` release yet).** See [`PARITY.md`](PARITY.md) for the full feature-by-feature status.

Working and verified on `snap-259ac118` (`marrow 0.3.7`, 14/14 `marrow test` including a 10,000-step randomized conservation fuzz, and live headless Minecraft `26.4.1` E2E at `1280x720` and `3440x1440` with save/quit/reload):
- All 8 backpack tiers, `inmis:backpack` creative tab, 18 advancements, 10 locales, and `frayed_backpack` dyeing (`minecraft:crafting_dye`) and cauldron washing.
- Right-click opening (main hand and offhand), chestplate equipping (`Equippable`, unswappable on right-click), and `B` keybind (`key.inmis.open_backpack`).
- Native `#C6C6C6` 9-slice `BackpackScreen` with dynamic sizing, automatic scrollbar for oversized custom tiers, visually locked active-backpack slot (gold frame and pixel padlock), JEI exclusion rects, and `Mouse Tweaks` / `ClientSort` slot flags.
- Lossless per-item `MCP1` storage (`inmis:backpack` + `inmis:id` UUID) preserving enchantments, custom names, durability, potions, bundles, dye, and sibling components across save/quit/reload, with a `112,000`-byte anti-book-ban cap.
- Server-authoritative anti-dupe rules: open-slot lock (LMB, RMB, shift-click, `1..9`, `F`, `Q`, `Ctrl+Q`, clone, drag), UUID check on every click and tick (auto-closes and refunds carried stack on `/clear` or swap), no backpack-in-backpack, `ITEM_NO_CONTAINER_NEST` (blocked from shulker boxes and bundles), `disableShulkers`, `unstackablesOnly`, and `blacklist`.
- `HOOK_ITEM_TOOLTIP` contents summary and inline `Shift` icon-grid preview.
- Native `/inmis config` screen (`General` and `Tiers` tabs) and `/inmis` commands.

Pending Marrow core / snapshot updates before `v0.0.1`:
- `inmis:ender_pouch` opening the real `PlayerEnderChestContainer` (currently fails closed without a fake inventory).
- Component-preserving 3x3 shaped upgrade crafting (`.CraftEval` landed in Marrow `#623`; awaiting snapshot resume plus recipe-book/JEI display).
- 3D worn-backpack `RenderLayer` on the player's back (chestplate and `accessories` `back` slot).
- Live `accessories.api.v1` `back`-slot IPC (`Core.service_call` landed in Marrow `#591`; awaiting snapshot resume and `accessories` `on_service_call`).
- Native `minecraft:container` write helper for `ShulkerBoxTooltip` interop, and live death-spill verification against Marrow `#612`.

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
- **Search priority** (matches upstream `ServerNetworking.java`): `accessories` equipped slot (when enabled), then offhand -> main inventory/hotbar -> armor (or armor only when `requireArmorTrinketToOpen` is `true`), then `inmis:ender_pouch`.

## Commands

- `/inmis config` - open the native in-game config screen (client)
- `/inmis get` - print active config values
- `/inmis set <key> <value>` - change a config option (op level 2+)
- `/inmis tier <name> <cols> <rows> [openSound]` - resize a tier, `1..=18` x `1..=14`, max 256 slots (op level 2+)
- `/inmis blacklist <add|remove|list|clear> [item_id]` - manage blacklisted items (writes require op level 2+)
- `/inmis reload` / `/inmis reset` - reload from `config/inmis.bcfg` or restore defaults (op level 2+)

## License and Credits

Licensed under the [MIT License](LICENSE). Original Inmis design, item sprites, icon, and translations are `Copyright (c) 2021 Draylar` (with contributions from shedaniel, OmegaJak, Globox1997, and upstream translators); see [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
