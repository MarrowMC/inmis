# Inmis Parity Manifest (`PARITY.md`)

- **Port:** `inmis` (`https://github.com/MarrowMC/inmis`, unofficial Marrow port)
- **Upstream:** `https://github.com/Draylar/inmis` (branch `1.21`, version `2.8.1`, commit `41ba9e4c1d8936106141e0bc83481c50020d4086`, MIT, license blob `e6d7676c47f3d177bae98e149e9c6129f83e9820`)
- **Target:** Standalone vanilla Minecraft `26.4.1` (JDK 25 FFM, zero other mod loaders)
- **Verified snapshot:** `snap-aa2a399d` (`marrow 0.3.7`, `SDK_SCHEMA_HASH = 0xB19BF5A8C4EF8AD2`, `ABI_SCHEMA_HASH = 0x85489C13272F9C82`)
- **Status:** `SHIPPED` (`v0.0.1`, 100% functional parity; 0 remaining, 0 blocked, 0 stubs)

All five core gaps (`GAP-INMIS-01..05`) and platform integrations (`MarrowMC/marrow` `#591`, `#608`, `#612`, `#614`, `#623`, `#656`) are wired and verified live on standalone vanilla Minecraft `26.4.1`.

## Summary by Surface

| # | Surface | Upstream Count | Done | Remaining | Blocked | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Blocks | 0 | 0 | 0 | 0 | Upstream adds no blocks |
| 2 | Items | 9 (8 backpacks + `ender_pouch`) | 9 | 0 | 0 | All 8 tiers + live `PlayerEnderChestContainer` `ender_pouch` |
| 3 | Creative tabs | 1 (`inmis:backpack`) | 1 | 0 | 0 | Icon `inmis:frayed_backpack`, all 9 items |
| 4 | Recipes | 9 shaped + dyeing (10) | 10 | 0 | 0 | 3 base + `frayed_backpack_dyed` + 6 `marrow:custom_crafting` upgrades with recipe-book display |
| 5 | Data & worldgen | 18 advancements, 1 dye tag, 2 trinket files | 21 | 0 | 0 | Migrated to `26.4.1` + `inmis:backpacks` + `accessories:back` + `cauldron_can_remove_dye` |
| 6 | Entities, effects, fluids, particles | 0 | 0 | 0 | 0 | Upstream adds none |
| 7 | GUIs, HUDs, tooltips | 1 screen + tooltips + config screen | 3 | 0 | 0 | Native `kit_vanilla` 9-slice, locked padlock slot, `HOOK_ITEM_TOOLTIP` + Shift grid, `/inmis config` (`has_config_screen: true`) |
| 8 | Keybinds | 1 (`key.inmis.open_backpack`, `B`) | 1 | 0 | 0 | `TBL_KEYBIND` + `Input.keybind_just_pressed` |
| 9 | Commands | 0 upstream (1 added: `/inmis`) | 1 | 0 | 0 | Declarative `MCMD` Brigadier tree: `help`, `config`, `get`, `set`, `tier`, `fireproof`, `blacklist`, `reload`, `reset` |
| 10 | Config | 11 `InmisClothConfig` options | 11 | 0 | 0 | Live `allowBackpacksInChestplate` and per-tier `isFireImmune` via `WorldWrite.item_set_default_components` (see `CFG-02` note on static `MCNT`) |
| 11 | Networking | 1 C2S + 1 S2C (expanded for `MarrowScreen`) | 2 | 0 | 0 | Versioned, bounded, rate-limited `inmis:c2s` and `inmis:s2c` |
| 12 | Visuals & rendering | 9 item models/textures + 2 worn renderers | 11 | 0 | 0 | 3D worn backpack via `Gpu.entity_attachments_set` (chestplate + `accessories` `back` slot) + `MITX_FLAG_NO_REEQUIP_ANIM` |
| 13 | Audio | 0 custom `.ogg` (5 vanilla sound events) | 5 | 0 | 0 | 4 armor-equip sounds + `block.ender_chest.open` (`volumedetect` verified) |
| 14 | Localization | 10 locales | 10 | 0 | 0 | All 10 upstream locales + `key.category.inmis.keybindings` (`mloc2=264`) |
| 15 | Cross-mod interop | Trinkets (`accessories`), ShulkerBoxTooltip | 3 | 0 | 0 | Live `accessories.api.v1` IPC + reload persistence; native `minecraft:container` + `Shulker Box Tooltip` co-load |
| 16 | Security & conservation | Anti-dupe, nesting, death spill, persistence | 10 | 0 | 0 | Native `minecraft:container` single source of truth, `17/17` `marrow test` (10,000-step fuzz), live death spill verified |

## Detailed Rows

### 1. Blocks
None in upstream `Draylar/inmis` `2.8.1`.

### 2. Items (9)

| ID | Item | Upstream Spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `ITM-01` | `inmis:baby_backpack` | `maxCount=1`, `3x1` (3), chest-equippable, `equip_leather` | `done` | `ARMOR_CHEST`, `MITX_FLAG_EQUIP_UNSWAPPABLE`, `MITX_FLAG_NO_REEQUIP_ANIM`, `ITEM_NO_CONTAINER_NEST` |
| `ITM-02` | `inmis:frayed_backpack` | `maxCount=1`, `9x1` (9), dyeable (default `-6265536`), chest-equippable, `equip_leather` | `done` | `assets/inmis/items/frayed_backpack.json` `minecraft:dye` tint; live-verified (item, dyeing, and 3D worn) |
| `ITM-03` | `inmis:plated_backpack` | `maxCount=1`, `9x2` (18), chest-equippable, `equip_iron` | `done` | Live-verified (incl. upgrade crafting from filled `frayed_backpack` and reload) |
| `ITM-04` | `inmis:gilded_backpack` | `maxCount=1`, `9x3` (27), chest-equippable, `equip_gold` | `done` | Live-verified (incl. chestplate + `B` keybind) |
| `ITM-05` | `inmis:bejeweled_backpack` | `maxCount=1`, `9x5` (45), chest-equippable, `equip_diamond` | `done` | Live-verified (incl. `accessories` `back/0` 3D worn, `B` open, and fresh-JVM reload) |
| `ITM-06` | `inmis:blazing_backpack` | `maxCount=1`, `9x6` (54), `isFireImmune=true`, chest-equippable, `equip_leather` | `done` | `ITEM_FIREPROOF`; live-verified surviving lava while `minecraft:stick` burned, plus 3D worn standing/sneaking |
| `ITM-07` | `inmis:withered_backpack` | `maxCount=1`, `11x6` (66), chest-equippable, `equip_leather` | `done` | Registered, upgrade-tested, and verified in recipe book and hotbar |
| `ITM-08` | `inmis:endless_backpack` | `maxCount=1`, `15x6` (90), chest-equippable, `equip_leather` | `done` | Live-verified at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`) |
| `ITM-09` | `inmis:ender_pouch` | `maxCount=1`, opens real `PlayerEnderChestContainer` (9x3, `container.enderchest`), `block.ender_chest.open`, `Stats.OPEN_ENDERCHEST` | `done` | Live-verified bidirectional sync with a vanilla Ender Chest block (including far away and across fresh-JVM reload) |

### 3. Creative Tabs (1)

| ID | Tab | Upstream Spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `TAB-01` | `inmis:backpack` | Title `itemGroup.inmis.backpack`, icon `inmis:frayed_backpack`, 8 backpacks + `ender_pouch` | `done` | Linked by `id_hash` via `add_creative_tab_with_icon` and `add_item_in_tab` |

### 4. Recipes (10 in `26.4.1`)

| ID | Recipe | Upstream Spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `RCP-01` | `inmis:baby_backpack` | 4 leather + chest (shaped) | `done` | Migrated to `26.4.1` string-key syntax |
| `RCP-02` | `inmis:frayed_backpack` | 8 leather + chest (shaped) | `done` | Migrated to `26.4.1` string-key syntax |
| `RCP-03` | `inmis:ender_pouch` | 8 leather + ender_chest (shaped) | `done` | Migrated to `26.4.1` string-key syntax |
| `RCP-04` | `inmis:frayed_backpack_dyed` | Dye `frayed_backpack` (upstream `#minecraft:dyeable`) | `done` | `minecraft:crafting_dye` (replaces removed `26.4.1` `dyeable` tag); live-verified preserving native `minecraft:container` contents |
| `RCP-05` | `inmis:plated_backpack` | 8 iron_ingot + `frayed_backpack` (center), preserve contents | `done` | `marrow:custom_crafting` (`category: "equipment"`, `pattern`, `key`, `result`) + `on_craft_eval` (`craft.blood:match_upgrade_recipe`); preserves `src_meta_id` verbatim (contents, custom name, dye, UUID) and rejects shrunk-tier overflow; live-verified |
| `RCP-06` | `inmis:gilded_backpack` | 8 gold_ingot + `plated_backpack` (center), preserve contents | `done` | `marrow:custom_crafting` + `on_craft_eval`; recipe-book display live-verified, matcher unit-tested |
| `RCP-07` | `inmis:bejeweled_backpack` | 4 diamond + 4 emerald + `gilded_backpack` (center), preserve contents | `done` | `marrow:custom_crafting` + `on_craft_eval`; recipe-book display live-verified, matcher unit-tested |
| `RCP-08` | `inmis:blazing_backpack` | 4 netherite_ingot + 4 magma_block + `bejeweled_backpack` (center), preserve contents | `done` | `marrow:custom_crafting` + `on_craft_eval` (branches from `bejeweled` per upstream) |
| `RCP-09` | `inmis:withered_backpack` | 1 nether_star + 7 soul_sand + `bejeweled_backpack` (center), preserve contents | `done` | `marrow:custom_crafting` + `on_craft_eval` (branches from `bejeweled` per upstream) |
| `RCP-10` | `inmis:endless_backpack` | 1 dragon_head + 7 end_stone + `withered_backpack` (center), preserve contents | `done` | `marrow:custom_crafting` + `on_craft_eval` |

### 5. Data & Worldgen (21 files)

| ID | Asset | Status | Notes |
| --- | --- | --- | --- |
| `DAT-01` | 9 progression advancements (`data/inmis/advancement/*.json`) | `done` | Root `frayed_backpack` uses `minecraft:gui/advancements/backgrounds/stone`; toasts live-verified |
| `DAT-02` | 9 recipe-unlock advancements (`data/inmis/advancement/recipes/*.json`) | `done` | Migrated `recipe_unlocked` `recipe` -> `recipes` for `26.4.1`; `0` unloaded server data |
| `DAT-03` | `data/inmis/tags/item/backpacks.json` | `done` | All 8 backpack tiers |
| `DAT-04` | `data/accessories/tags/item/back.json` | `done` | Replaces `data/trinkets/**`; all 8 backpacks + `inmis:ender_pouch` (matches `TrinketCompat`) |
| `DAT-05` | `data/minecraft/tags/item/cauldron_can_remove_dye.json` | `done` | `inmis:frayed_backpack` (`replace: false`) for washing dye in a water cauldron |

### 6. Entities, Effects, Fluids, Particles
None in upstream `Draylar/inmis` `2.8.1`.

### 7. GUIs, HUDs, and Tooltips

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `GUI-01` | `BackpackScreen` (`0x494D`) | `done` | Exact upstream dimensions (`16 + max(w,9)*18` x `44 + (r+4)*18`), classic `#C6C6C6` `kit_vanilla` 9-slice, flat `guiTitleColor` labels, custom-name title, automatic vertical scrollbar for oversized custom tiers, JEI exclusion rect, `Ui.set_screen_menu_meta`, `SLOT_FLAG_PLAYER_INV`, `SLOT_FLAG_IGNORED \| SLOT_FLAG_READ_ONLY` + gold frame and 5x6 pixel padlock on open bag slot, invalid-slot darkening, `mc_item_tooltip_sdk` |
| `GUI-02` | Hover tooltip (`HOOK_ITEM_TOOLTIP`) | `done` | Standalone calls `Ui.tooltip_suppress(TOOLTIP_SUPPRESS_CONTAINER)` and renders slot-count summary, up to 5 shulker-style item lines + `and N more...`, `Fireproof`, `Ender Pouch` hint, and crisp inline `TooltipCmdBuilder` slot-grid preview while holding `Shift`; honors `TOOLTIP_FLAG_HIDE_TOOLTIP`. When `shulkerboxtooltip` is co-loaded, emits only `Fireproof` and `X/Y slots used` and defers item lines and `Shift` grid to `Shulker Box Tooltip` |
| `GUI-03` | Config screen (`0x494E`, `/inmis config`) | `done` | `has_config_screen: true` (`MCAT`) + `on_screen_lifecycle` (`OPEN_CONFIG`); fused `General` / `Tiers` tabs, single recessed list well, chunky scrollbar, square beveled toggles, `guiTitleColor` input + swatch, `blacklist` input, per-tier `-`/`+` steppers, `Reset`/`Cancel`/`Done`, two-step `Escape` |

### 8. Keybinds (1)

| ID | Binding | Status | Notes |
| --- | --- | --- | --- |
| `KEY-01` | `key.inmis.open_backpack` (default `B`, `GLFW_KEY_B = 66`, category `inmis:keybindings`) | `done` | Registered via `TBL_KEYBIND`, polled via `Input.keybind_just_pressed`. Exact upstream `ServerNetworking.java` priority: `accessories` -> (`offhand` -> `main` -> `armor` when `!requireArmorTrinketToOpen`, else `armor`) -> `ender_pouch` fallback. Live-verified. Does not conflict with default vanilla `26.4.1` bindings; rebindable in Controls |

### 9. Commands

| ID | Command | Status | Notes |
| --- | --- | --- | --- |
| `CMD-01` | `/inmis` (`help`, `config`, `get`, `set`, `tier`, `fireproof`, `blacklist`, `reload`, `reset`) | `done` | Registered as a declarative `MCMD` Brigadier tree in `marrow.blood` with tab-completion suggestions; `perm_level >= 2` enforced on all server writes |

### 10. Config (`InmisClothConfig` 2.8.1, 11 options)

| ID | Option | Default | Status | Notes |
| --- | --- | --- | --- | --- |
| `CFG-01` | `backpacks` (`rowWidth`, `numberOfRows`, `openSound`) | 8 upstream tiers | `done` | Configurable at runtime (`1..=18` x `1..=14`, `<= 256` slots); shrinking preserves overflow slots as extract-only |
| `CFG-02` | `backpacks` (`isFireImmune` override) | `blazing` only | `done` | Wired live via `WorldWrite.item_set_default_components` and `/inmis fireproof <name> <bool>`. Note: arbitrary user-added `BuiltInRegistries.ITEM` IDs from `.bcfg` are intentionally out of scope of Marrow's static deterministic `MCNT` registry (`MarrowMC/marrow` `#656`) |
| `CFG-03` | `unstackablesOnly` | `false` | `done` | Applied to backpack slots only (does not lock player's own inventory) |
| `CFG-04` | `disableShulkers` | `true` | `done` | Checks `#minecraft:shulker_boxes` + all 17 vanilla hashes |
| `CFG-05` | `blacklist` | `[]` | `done` | Up to 256 normalized IDs; fixes upstream `BlockItem` early-return bypass bug |
| `CFG-06` | `playSound` | `true` | `done` | Client-local `Ui.play_client_sound` (`SOUND_SOURCE_PLAYERS`, 1.0/1.0) |
| `CFG-07` | `requireArmorTrinketToOpen` | `false` | `done` | Disables right-click open and restricts `B` keybind to armor/accessory slots; live-verified |
| `CFG-08` | `allowBackpacksInChestplate` | `true` | `done` | Wired live via `WorldWrite.item_set_default_components` and keybind lookup; live-verified disabling and re-enabling chestplate equipping |
| `CFG-09` | `enableTrinketCompatibility` | `true` | `done` | Gates `accessories` lookup in `select_keybind_target` and `RegisterSpec` |
| `CFG-10` | `spillArmorBackpacksOnDeath` / `spillMainBackpacksOnDeath` | `false` / `false` | `done` | Wired in `on_player_death` (including `accessories` `back` slot and carried-stack drop; fixes upstream NPE on never-opened empty backpacks); live-verified |
| `CFG-11` | `trinketRendering` / `guiTitleColor` | `true` / `"0x404040"` | `done` | `guiTitleColor` accepts `0xRRGGBB`, `#RRGGBB`, or decimal (via `prim.hex_nibble`); `trinketRendering` gates `accessories` 3D worn rendering (live-verified) |

*(Note: `requireEmptyForUnequip` appears only inside the fully commented-out legacy `InmisConfig.java` in upstream `2.8.1`, not in active `InmisClothConfig.java`.)*

### 11. Networking

| ID | Channel | Status | Notes |
| --- | --- | --- | --- |
| `NET-01` | `inmis:c2s` (`OpenKeybind`, `SlotClick`, `ScreenClose`, `RequestConfig`) | `done` | Max `1024` B, strict bounds/trailing-byte checks, zero client-supplied stacks, per-player `RateLimiter` (`64/tick`, `256/20t`) |
| `NET-02` | `inmis:s2c` (`ConfigSync`, `OpenSession`, `SyncSlots`, `SyncSlotMeta`, `CloseSession`) | `done` | Chunked `SyncSlots` (`<= 128` entries/pkt), redacted `component_export` in `SyncSlotMeta` for `Ui.component_intern_client` |

### 12. Visuals & Rendering

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `VIS-01` | 9 item textures, models, `26.4.1` `assets/inmis/items/*.json`, `icon.png` | `done` | Original MIT art; `frayed_backpack` grayscale + `minecraft:dye` tint `-6265536`; zero Mojang-derived GUI PNGs; `MITX_FLAG_NO_REEQUIP_ANIM` |
| `VIS-02` | `BackpackFeature` (3D worn backpack in chestplate slot) | `done` | `render.blood` via `Gpu.entity_attachments_set` (`ATTACH_BONE_BODY`, `ATTACH_KIND_ITEM`, `DISPLAY_CTX_FIXED`, `ty=0.36`, `tz=0.17`, `rx=180.0`, `scale=0.85`); follows sneaking and dye tint; live-verified at `720p` and `1440p` |
| `VIS-03` | `TrinketBackpackRenderer` (3D worn backpack in `accessories` `back` slot) | `done` | Same retained attachment path with armor/stack Z offsets (`+0.05` / `+0.06`), `hide_default_render=true` on `AccessorySpec` (no double-render), cosmetic/visibility support, gated by `trinketRendering`; live-verified over an iron chestplate and hidden when `false` |

### 13. Audio
- Zero custom `.ogg` files in upstream.
- `AUD-01` (`done`): `minecraft:item.armor.equip_{leather,iron,gold,diamond}` via `Ui.play_client_sound` (`SOUND_SOURCE_PLAYERS`, `1.0`, `1.0`, `relative=true`).
- `AUD-02` (`done`): `minecraft:block.ender_chest.open` on `inmis:ender_pouch` open. Silent OpenAL WAV `volumedetect` verified on `01_full_parity_720p` (`mean_volume: -31.6 dB`, `max_volume: -4.5 dB`) and `inmis-demo.webm` (`mean_volume: -39.1 dB`, `max_volume: -8.6 dB`).

### 14. Localization (10 locales)
- `LOC-01` (`done`): `en_us`, `es_ar`, `es_es`, `es_mx`, `ja_jp`, `pl_pl`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn` (`mloc2=264`), with `key.category.inmis.keybindings` alias for `26.4.1` `KeyMapping.Category`.

### 15. Cross-Mod Interop

| ID | Integration | Status | Notes |
| --- | --- | --- | --- |
| `INT-01` | `data/accessories/tags/item/back.json` + `accessories.api.v1` codec | `done` | Optional runtime detection via `Core.service_exists`/`service_call` in `accessories_compat.blood` (no hard dependency) |
| `INT-02` | Live `accessories` `back`-slot open, write-back, lock check, death spill, reload | `done` | Registers `AccessorySpec` (`can_equip_from_use=false`, `hide_default_render=true` for backpacks, `false` for `ender_pouch`); live-verified storing emeralds + enchanted named `Deepminer` pickaxe and surviving fresh-JVM reload |
| `INT-03` | `Shulker Box Tooltip` co-load preview | `done` | Native `minecraft:container` storage lets `shulkerboxtooltip` render hover and `Shift` preview grids directly (including in the crafting table upgrade output slot); `inmis` detects `shulkerboxtooltip` at runtime and suppresses duplicate item lines and its own `Shift` grid |

### 16. Security & Conservation Invariants

| ID | Invariant | Status | Notes |
| --- | --- | --- | --- |
| `SEC-01` | No self-nesting or backpack-in-backpack | `done` | Server-enforced on every click/swap/shift/drag; live-verified |
| `SEC-02` | No backpack inside shulker box / bundle / hopper-into-shulker | `done` | `ITEM_NO_CONTAINER_NEST` + `MITX_FLAG_NO_CONTAINER_NEST`; live-verified |
| `SEC-03` | Open-backpack slot lock (LMB, RMB, shift, `1..9`, `F`, `Q`, `Ctrl+Q`, clone, drag, `Mouse Tweaks`/`ClientSort`) | `done` | Server-authoritative + `SLOT_FLAG_IGNORED \| SLOT_FLAG_READ_ONLY`; live-verified |
| `SEC-04` | Exact `BagUuid` verification on every `NetC2s` click and `on_server_tick` | `done` | Auto-closes and refunds carried stack without writing stale contents on `/clear` or UUID swap; live-verified |
| `SEC-05` | Native `minecraft:container` single source of truth + `inmis:id` UUID | `done` | Written via `WorldWrite.component_set_container` (one-way migration kept for legacy `INMB` v1 `inmis:backpack` blobs); preserves enchantments, custom name, damage, potion, bundle, and dye across dyeing, upgrade crafting, and save/quit/relaunch; live-verified |
| `SEC-06` | Independent backpack instances + fresh UUID on Creative clone | `done` | Two backpacks never share state; live-verified |
| `SEC-07` | Safe `Escape` / leave / death carried-stack refund | `done` | Merges/places into `0..35` (skipping locked slot), drops overflow via `drop_item_ex`; live-verified (exact `16` diamonds refunded) |
| `SEC-08` | Book-ban cap (`MAX_BAG_BLOB_BYTES = 112_000`) & atomic rollback | `done` | Pre-encodes and pre-interns before writing any slot; rolls back on failure |
| `SEC-09` | 10,000-step randomized conservation fuzz + spoofed `NetC2s` | `done` | `marrow test` `17/17` passing, including `@budget(max_heap_allocs: 0)` |
| `SEC-10` | Re-entrant death-spill drain (incl. `accessories` and carried stack) | `done` | Live-verified on `snap-aa2a399d` (`death_spill_exact_1_bag`, `death_spill_bag_wiped`, `death_spill_gold_5`, `death_spill_carried_3`) |

## Verification Receipts (`snap-aa2a399d`)

- `marrow check --strict-wiring`: `0` violations
- `marrow test`: `17/17` passed
- `tests/e2e/01_full_parity_720p.json`: `568/568` passed (`22` `INMIS_OK` assertions, `1280x720`, `guiScale: 2`, `0` traps, `0` quarantined)
- `tests/e2e/02_reload_and_1440p.json`: `71/71` passed (fresh JVM reload, `3440x1440`, `guiScale: 3`, `3` `INMIS_OK` assertions)
- `tests/e2e/03_coload_acc_sbt_720p.json`: `152/152` passed (`inmis` + `accessories` + `shulkerboxtooltip`, `1280x720`, `guiScale: 2`, `3` `INMIS_OK` assertions)
- `tests/e2e/04_coload_reload_720p.json`: `29/29` passed (fresh JVM reload of `accessories` `back/0` backpack, `INMIS_OK:acc_reload_deepminer_intact`)
- Gameplay demo capture (`inmis` + `accessories` + `shulkerboxtooltip`): `510/510` passed (`288` frames + silent OpenAL WAV)
