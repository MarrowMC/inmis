# Inmis Parity Manifest (`PARITY.md`)

- **Port:** `inmis` (`https://github.com/MarrowMC/inmis`, unofficial Marrow port)
- **Upstream:** `https://github.com/Draylar/inmis` (branch `1.21`, version `2.8.1`, commit `41ba9e4c1d8936106141e0bc83481c50020d4086`, MIT, license blob `e6d7676c47f3d177bae98e149e9c6129f83e9820`)
- **Target:** Standalone vanilla Minecraft `26.4.1` (JDK 25 FFM, zero other mod loaders)
- **Verified snapshot:** `snap-259ac118` (`marrow 0.3.7`, `SDK_SCHEMA_HASH = 0xC445AA1F434E8AB4`, 440 opcodes, 54 hooks)
- **Status:** `BLOCKED_ON_CORE` (no `v0.0.1` tag yet; 0 `todo`, 0 stubs, 0 fake workarounds)

Note: While this run stayed pinned to `snap-259ac118`, `MarrowMC/marrow` `origin/main` (`5035dbf23`, `snap-47465913`) merged `#591` (`Core.service_call`), `#608` (`has_config_screen`), `#612` (death-drop drain fix), `#614` (`MCMD` Brigadier commands), and `#623` (`marrow:custom_crafting` / `.CraftEval`). Rows waiting only on resuming against `snap-47465913`+ are tagged `blocked:snap-47465913` (or with their remaining gap ID).

## Summary by Surface

| # | Surface | Upstream Count | Done | Blocked | Notes |
| --- | --- | --- | --- | --- | --- |
| 1 | Blocks | 0 | 0 | 0 | Upstream adds no blocks |
| 2 | Items | 9 (8 backpacks + `ender_pouch`) | 8 | 1 | `ender_pouch` registered; opening blocked on `GAP-INMIS-01` |
| 3 | Creative tabs | 1 (`inmis:backpack`) | 1 | 0 | Icon `inmis:frayed_backpack`, all 9 items |
| 4 | Recipes | 9 shaped + dyeing | 4 | 6 | 3 base + `frayed_backpack_dyed` done; 6 upgrade recipes need `.CraftEval` (`#623`) + `GAP-INMIS-05` for recipe-book/JEI display |
| 5 | Data & worldgen | 18 advancements, 1 dye tag, 2 trinket files | 21 | 0 | Migrated to `26.4.1` + `inmis:backpacks` + `accessories:back` + `cauldron_can_remove_dye` |
| 6 | Entities, effects, fluids, particles | 0 | 0 | 0 | Upstream adds none |
| 7 | GUIs, HUDs, tooltips | 1 screen + tooltips + config screen | 3 | 0 | Native `kit_vanilla` 9-slice, locked padlock slot, `HOOK_ITEM_TOOLTIP` + Shift icon grid, `/inmis config` |
| 8 | Keybinds | 1 (`key.inmis.open_backpack`, `B`) | 1 | 0 | `TBL_KEYBIND` + `Input.keybind_just_pressed` |
| 9 | Commands | 0 upstream (1 added: `/inmis`) | 1 | 0 | `config`, `get`, `set`, `tier`, `blacklist`, `reload`, `reset` (`perm_level >= 2` on writes) |
| 10 | Config | 11 `InmisClothConfig` options | 9 | 2 | `allowBackpacksInChestplate=false` prototype veto & custom-added tier IDs / `isFireImmune` override in `GAP-INMIS-04` |
| 11 | Networking | 1 C2S + 1 S2C (expanded for `MarrowScreen`) | 2 | 0 | Versioned, bounded, rate-limited `inmis:c2s` and `inmis:s2c` |
| 12 | Visuals & rendering | 9 item models/textures + 2 worn renderers | 9 | 2 | 3D worn backpack `RenderLayer` (chestplate + `accessories`) blocked on `GAP-INMIS-02` |
| 13 | Audio | 0 custom `.ogg` (5 vanilla sound events) | 4 | 1 | 4 equip sounds done (`volumedetect` verified); `block.ender_chest.open` paired with `GAP-INMIS-01` |
| 14 | Localization | 10 locales | 10 | 0 | All 10 upstream locales + `key.category.inmis.keybindings` (`mloc2=265`) |
| 15 | Cross-mod interop | Trinkets (`accessories`), ShulkerBoxTooltip | 1 | 2 | `accessories` tag + IPC codec done (live wire needs `#591` + `accessories` `on_service_call`); native `minecraft:container` for `ShulkerBoxTooltip` in `GAP-INMIS-03` |
| 16 | Security & conservation | Anti-dupe, nesting, death spill, persistence | 9 | 1 | Death spill wired & `SimHost`-tested; live re-entrant `/kill` drain fixed in `#612` (`snap-47465913`) |

## Detailed Rows

### 1. Blocks
None in upstream `Draylar/inmis` `2.8.1`.

### 2. Items (9)

| ID | Item | Upstream Spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `ITM-01` | `inmis:baby_backpack` | `maxCount=1`, `3x1` (3), chest-equippable, `equip_leather` | `done` | `ARMOR_CHEST`, `MITX_FLAG_EQUIP_UNSWAPPABLE`, `ITEM_NO_CONTAINER_NEST` |
| `ITM-02` | `inmis:frayed_backpack` | `maxCount=1`, `9x1` (9), dyeable (default `-6265536`), chest-equippable, `equip_leather` | `done` | `assets/inmis/items/frayed_backpack.json` `minecraft:dye` tint; live-verified |
| `ITM-03` | `inmis:plated_backpack` | `maxCount=1`, `9x2` (18), chest-equippable, `equip_iron` | `done` | Live-verified (incl. offhand open) |
| `ITM-04` | `inmis:gilded_backpack` | `maxCount=1`, `9x3` (27), chest-equippable, `equip_gold` | `done` | Live-verified (incl. chestplate + `B` keybind) |
| `ITM-05` | `inmis:bejeweled_backpack` | `maxCount=1`, `9x5` (45), chest-equippable, `equip_diamond` | `done` | Registered & verified |
| `ITM-06` | `inmis:blazing_backpack` | `maxCount=1`, `9x6` (54), `isFireImmune=true`, chest-equippable, `equip_leather` | `done` | `ITEM_FIREPROOF`; live-verified surviving lava while `minecraft:stick` burned |
| `ITM-07` | `inmis:withered_backpack` | `maxCount=1`, `11x6` (66), chest-equippable, `equip_leather` | `done` | Registered & verified |
| `ITM-08` | `inmis:endless_backpack` | `maxCount=1`, `15x6` (90), chest-equippable, `equip_leather` | `done` | Live-verified at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`) |
| `ITM-09` | `inmis:ender_pouch` | `maxCount=1`, opens real `PlayerEnderChestContainer` (9x3, `container.enderchest`), `block.ender_chest.open`, `Stats.OPEN_ENDERCHEST` | `blocked:GAP-INMIS-01` | Item, recipe, advancement, tag, and tooltip registered; fails closed cleanly without a fake inventory until `WorldWrite.open_player_ender_chest` lands |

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
| `RCP-04` | `inmis:frayed_backpack_dyed` | Dye `frayed_backpack` (upstream `#minecraft:dyeable`) | `done` | `minecraft:crafting_dye` (replaces removed `26.4.1` `dyeable` tag); live-verified preserving `MCP1` contents |
| `RCP-05` | `inmis:plated_backpack` | 8 iron_ingot + `frayed_backpack` (center), preserve contents | `blocked:snap-47465913,GAP-INMIS-05` | JSON + `assemble_upgrade_bag_mcp1` ready; wire `.CraftEval` (`#623`) + recipe-book/JEI display (`GAP-INMIS-05`) |
| `RCP-06` | `inmis:gilded_backpack` | 8 gold_ingot + `plated_backpack` (center), preserve contents | `blocked:snap-47465913,GAP-INMIS-05` | Same as `RCP-05` |
| `RCP-07` | `inmis:bejeweled_backpack` | 4 diamond + 4 emerald + `gilded_backpack` (center), preserve contents | `blocked:snap-47465913,GAP-INMIS-05` | Same as `RCP-05` |
| `RCP-08` | `inmis:blazing_backpack` | 4 netherite_ingot + 4 magma_block + `bejeweled_backpack` (center), preserve contents | `blocked:snap-47465913,GAP-INMIS-05` | Same as `RCP-05` (branches from `bejeweled` per upstream) |
| `RCP-09` | `inmis:withered_backpack` | 1 nether_star + 7 soul_sand + `bejeweled_backpack` (center), preserve contents | `blocked:snap-47465913,GAP-INMIS-05` | Same as `RCP-05` (branches from `bejeweled` per upstream) |
| `RCP-10` | `inmis:endless_backpack` | 1 dragon_head + 7 end_stone + `withered_backpack` (center), preserve contents | `blocked:snap-47465913,GAP-INMIS-05` | Same as `RCP-05` |

### 5. Data & Worldgen (21 files)

| ID | Asset | Status | Notes |
| --- | --- | --- | --- |
| `DAT-01` | 9 progression advancements (`data/inmis/advancement/*.json`) | `done` | Root `frayed_backpack` uses `minecraft:gui/advancements/backgrounds/stone`; all toasts live-verified |
| `DAT-02` | 9 recipe-unlock advancements (`data/inmis/advancement/recipes/*.json`) | `done` | Migrated `recipe_unlocked` `recipe` -> `recipes` for `26.4.1`; `0` unloaded server data |
| `DAT-03` | `data/inmis/tags/item/backpacks.json` | `done` | All 8 backpack tiers |
| `DAT-04` | `data/accessories/tags/item/back.json` | `done` | Replaces `data/trinkets/**`; all 8 backpacks + `inmis:ender_pouch` (matches `TrinketCompat`) |
| `DAT-05` | `data/minecraft/tags/item/cauldron_can_remove_dye.json` | `done` | `inmis:frayed_backpack` (`replace: false`) for washing dye in a water cauldron |

### 6. Entities, Effects, Fluids, Particles
None in upstream `Draylar/inmis` `2.8.1`.

### 7. GUIs, HUDs, and Tooltips

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `GUI-01` | `BackpackScreen` (`0x494D`) | `done` | Exact upstream dimensions (`16 + max(w,9)*18` x `44 + (r+4)*18`), classic `#C6C6C6` `kit_vanilla` 9-slice, flat `guiTitleColor` labels, custom-name title, automatic vertical scrollbar for oversized custom tiers, JEI exclusion rect (`Ui.r#region`), `Ui.set_screen_menu_meta`, `SLOT_FLAG_PLAYER_INV`, `SLOT_FLAG_IGNORED \| SLOT_FLAG_READ_ONLY` + gold frame & 5x6 pixel padlock on open bag slot, invalid-slot darkening, `mc_item_tooltip_sdk` |
| `GUI-02` | Hover tooltip (`HOOK_ITEM_TOOLTIP`) | `done` | Slot-count summary, up to 5 shulker-style item lines + `and N more...`, `Fireproof` on `blazing`, `Ender Pouch` hint, and crisp inline `TooltipCmdBuilder` slot-grid preview while holding `Shift`; honors `TOOLTIP_FLAG_HIDE_TOOLTIP` |
| `GUI-03` | Config screen (`0x494E`, `/inmis config`) | `done` | Fused `General` / `Tiers` tabs, single recessed list well, chunky scrollbar, square beveled toggles, `guiTitleColor` input + swatch, `blacklist` input, per-tier `-`/`+` steppers, `Reset`/`Cancel`/`Done`, two-step `Escape` (wire `has_config_screen` from `#608` on resume) |

### 8. Keybinds (1)

| ID | Binding | Status | Notes |
| --- | --- | --- | --- |
| `KEY-01` | `key.inmis.open_backpack` (default `B`, `GLFW_KEY_B = 66`, category `inmis:keybindings`) | `done` | Registered via `TBL_KEYBIND`, polled via `Input.keybind_just_pressed`. Exact upstream `ServerNetworking.java` priority: `accessories` -> (`offhand` -> `main` -> `armor` when `!requireArmorTrinketToOpen`, else `armor`) -> `ender_pouch` fallback. Live-verified. (Note: `B` does not conflict with vanilla `26.4.1` bindings; rebindable in Controls if another mod binds `B`.) |

### 9. Commands

| ID | Command | Status | Notes |
| --- | --- | --- | --- |
| `CMD-01` | `/inmis` (`config`, `get`, `set`, `tier`, `blacklist`, `reload`, `reset`, `help`) | `done` | `perm_level >= 2` enforced on all server writes (wire `MCMD` v1 Brigadier registration from `#614` on resume) |

### 10. Config (`InmisClothConfig` 2.8.1, 11 options)

| ID | Option | Default | Status | Notes |
| --- | --- | --- | --- | --- |
| `CFG-01` | `backpacks` (`rowWidth`, `numberOfRows`, `openSound`) | 8 upstream tiers | `done` | Configurable at runtime (`1..=18` x `1..=14`, `<= 256` slots); shrinking preserves overflow slots as extract-only |
| `CFG-02` | `backpacks` (custom new tier IDs, `isFireImmune` override) | 8 upstream tiers | `blocked:GAP-INMIS-04` | `MCNT` is static at `marrow fuse` time |
| `CFG-03` | `unstackablesOnly` | `false` | `done` | Applied to backpack slots only (does not lock player's own inventory) |
| `CFG-04` | `disableShulkers` | `true` | `done` | Checks `#minecraft:shulker_boxes` + all 17 vanilla hashes |
| `CFG-05` | `blacklist` | `[]` | `done` | Up to 256 normalized IDs; fixes upstream `BlockItem` early-return bypass bug |
| `CFG-06` | `playSound` | `true` | `done` | Client-local `Ui.play_client_sound` (`SOUND_SOURCE_PLAYERS`, 1.0/1.0) |
| `CFG-07` | `requireArmorTrinketToOpen` | `false` | `done` | Disables right-click open and restricts `B` keybind to armor/accessory slots; live-verified |
| `CFG-08` | `allowBackpacksInChestplate` | `true` | `blocked:GAP-INMIS-04` | Enforced in keybind open; blocking vanilla `ArmorSlot` placement when `false` requires runtime default-component override (`FD-GAP-03` item 3) or `ArmorSlot.mayPlace` veto |
| `CFG-09` | `enableTrinketCompatibility` | `true` | `done` | Gates `accessories` lookup in `select_keybind_target` and `RegisterSpec` |
| `CFG-10` | `spillArmorBackpacksOnDeath` / `spillMainBackpacksOnDeath` | `false` / `false` | `done` | Wired in `on_player_death` (fixes upstream NPE on never-opened empty backpacks) |
| `CFG-11` | `trinketRendering` / `guiTitleColor` | `true` / `"0x404040"` | `done` | `guiTitleColor` accepts `0xRRGGBB`, `#RRGGBB`, or decimal; `trinketRendering` gates `GAP-INMIS-02` |

*(Note: `requireEmptyForUnequip` appears only inside the fully commented-out legacy `InmisConfig.java` in upstream `2.8.1`, not in active `InmisClothConfig.java`.)*

### 11. Networking

| ID | Channel | Status | Notes |
| --- | --- | --- | --- |
| `NET-01` | `inmis:c2s` (`OpenKeybind`, `SlotClick`, `ScreenClose`, `RequestConfig`) | `done` | Max `1024` B, strict bounds/trailing-byte checks, zero client-supplied stacks, per-player `RateLimiter` (`64/tick`, `256/20t`) |
| `NET-02` | `inmis:s2c` (`ConfigSync`, `OpenSession`, `SyncSlots`, `SyncSlotMeta`, `CloseSession`) | `done` | Chunked `SyncSlots` (`<= 128` entries/pkt), redacted `component_export` in `SyncSlotMeta` for `Ui.component_intern_client` |

### 12. Visuals & Rendering

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `VIS-01` | 9 item textures, models, `26.4.1` `assets/inmis/items/*.json`, `icon.png` | `done` | Original MIT art; `frayed_backpack` grayscale + `minecraft:dye` tint `-6265536`; zero Mojang-derived GUI PNGs |
| `VIS-02` | `BackpackFeature` (3D worn backpack in chestplate slot) | `blocked:GAP-INMIS-02` | Needs bone-attached `AvatarRenderer` `RenderLayer` (Pillar H PR 2 / `GAP-ACC-03`) |
| `VIS-03` | `TrinketBackpackRenderer` (3D worn backpack in `accessories` `back` slot) | `blocked:GAP-INMIS-02` | Same `RenderLayer`, gated by `trinketRendering` |

*(Minor polish: upstream `BackpackItem.allowComponentsUpdateAnimation() == false` is noted under `GAP-INMIS-04` as optional `MITX_FLAG_NO_REEQUIP_ANIM`.)*

### 13. Audio
- Zero custom `.ogg` files in upstream.
- `AUD-01` (`done`): `minecraft:item.armor.equip_{leather,iron,gold,diamond}` via `Ui.play_client_sound` (`SOUND_SOURCE_PLAYERS`, `1.0`, `1.0`, `relative=true`). Silent WAV `volumedetect` verified: `mean_volume: -31.0 dB`, `max_volume: -4.3 dB`.
- `AUD-02` (`blocked:GAP-INMIS-01`): `minecraft:block.ender_chest.open` on `ender_pouch` open.

### 14. Localization (10 locales)
- `LOC-01` (`done`): `en_us`, `es_ar`, `es_es`, `es_mx`, `ja_jp`, `pl_pl`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn` (`mloc2=265`), with `key.category.inmis.keybindings` alias for `26.4.1` `KeyMapping.Category`.

### 15. Cross-Mod Interop

| ID | Integration | Status | Notes |
| --- | --- | --- | --- |
| `INT-01` | `data/accessories/tags/item/back.json` + `accessories.api.v1` codec | `done` | Exact byte-compatible codec in `accessories_compat.blood` |
| `INT-02` | Live `accessories` `back`-slot open, write-back, lock check, death spill | `blocked:snap-47465913` | `Core.service_call` merged in `#591`; also requires `MarrowMC/accessories` to wire `on_service_call` + `MCP1` reload persistence |
| `INT-03` | `ShulkerBoxTooltip` (`InmisPreviewProvider` + `EnderChestPreviewProvider`) | `blocked:GAP-INMIS-03` | Built-in `HOOK_ITEM_TOOLTIP` + Shift grid works standalone; native `minecraft:container` interop needs `WorldWrite.component_set_container` (plus `ender_pouch` provider tag/API in `shulkerboxtooltip`) |

### 16. Security & Conservation Invariants

| ID | Invariant | Status | Notes |
| --- | --- | --- | --- |
| `SEC-01` | No self-nesting or backpack-in-backpack | `done` | Server-enforced on every click/swap/shift/drag; live-verified |
| `SEC-02` | No backpack inside shulker box / bundle / hopper-into-shulker | `done` | `ITEM_NO_CONTAINER_NEST` + `MITX_FLAG_NO_CONTAINER_NEST`; live-verified |
| `SEC-03` | Open-backpack slot lock (LMB, RMB, shift, `1..9`, `F`, `Q`, `Ctrl+Q`, clone, drag, `Mouse Tweaks`/`ClientSort`) | `done` | Server-authoritative + `SLOT_FLAG_IGNORED \| SLOT_FLAG_READ_ONLY`; live-verified |
| `SEC-04` | Exact `BagUuid` verification on every `NetC2s` click and `on_server_tick` | `done` | Auto-closes & refunds carried without writing stale contents on `/clear` or UUID swap; live-verified |
| `SEC-05` | Lossless `MCP1` persistence (`INMB` v1) + sibling preservation | `done` | Survives dyeing, save -> quit -> relaunch (enchantments, custom name, damage, potion, bundle); live-verified |
| `SEC-06` | Independent backpack instances + fresh UUID on Creative clone | `done` | Two backpacks never share state; live-verified |
| `SEC-07` | Safe `Escape` / leave / death carried-stack refund | `done` | Merges/places into `0..35` (skipping locked slot), drops overflow via `drop_item_ex`; live-verified (`16` diamonds, `10` emeralds) |
| `SEC-08` | Book-ban cap (`MAX_BAG_BLOB_BYTES = 112_000`) & atomic rollback | `done` | Pre-encodes and pre-interns before writing any slot; rolls back on failure |
| `SEC-09` | 10,000-step randomized conservation fuzz + spoofed `NetC2s` | `done` | `marrow test` `14/14` passing, including `@budget(max_heap_allocs: 0)` |
| `SEC-10` | Re-entrant death-spill drain (when killed inside `CMD_EXEC` / `CMD_APPLY_DAMAGE`) | `blocked:snap-47465913` | Fixed in `MarrowMC/marrow` `#612` (`3733794b7`); verify live on resume |
