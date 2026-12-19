# Compatibility & testing report

Mod version tested: **1.0.3** · Minecraft 1.21.1 · Fabric Loader 0.20.1 · Fabric API 0.116.19+1.21.1
Toolchain: Gradle 8.13, Fabric Loom 1.10.5, Yarn `1.21.1+build.3`, Java 21 (Temurin 21.0.13).
Full test evidence: [TEST_REPORT.md](TEST_REPORT.md). Release changes: [CHANGELOG.md](CHANGELOG.md).

Legend: **verified by execution** (run against the built 1.0.3 JAR) · **verified by source inspection** (decompiled Minecraft 1.21.1 / mod source, not executable headless) · **unverified** (explicitly not tested here).

## Unit tests (JVM, Java 21): 104 / 104 passed

| Test area | Result |
|---|---|
| JSON5 parser (15 tests) | verified by execution |
| Config model and legacy settings-file handling (10 tests) | verified by execution |
| Settings and integration configuration: `log_level` values/alias/reject, `debug_logging` legacy mapping, `rs_maps` / `auto_detect_integrations` parsing, structure refs (valid id / valid `#tag` / 3 invalid forms), extended match spec + validation, default-file content (23 tests) | verified by execution |
| Log gating: every level filters correctly, unknown level falls back, legacy switch maps to DEBUG (9 tests) | verified by execution |
| Integration detection: installed / mixed / absent predicates, Cobbleverse coverage (4 tests) | verified by execution |
| Content comparison + component matching: price, quantity, item-id, payment and second-payment changes; name / enchantment level / extra enchantments / potion / custom-data differences; map relocation vs rebuild; strict vs partial modes (13 tests) | verified by execution |
| Component matching modes: ITEM_ONLY / PARTIAL_COMPONENTS / STRICT_COMPONENTS, recursive JSON containment vs exact equality, legacy strict mapping, component maps in content equality, payment-component change detection (10 tests) | verified by execution |
| Multi-file configuration merging: same-profession files merge, duplicate trade-id rejection with clear error, deterministic defaults (3 tests) | verified by execution |
| Datapack layer: strict-JSON profession files parse with the config schema, modded_professions routing, settings-in-datapack rejection with warning, syntax-error/unreadable-source reporting, duplicate-id rejection across datapack files, overlay precedence (config kept, datapack override in place recorded, new targets added, datapack defaults win for defined targets) (11 tests) | verified by execution |

## Integration tests (headless Fabric dedicated servers, RCON-driven)

Server stacks, world seed 12345:

1. **full**: Fabric API + Repurposed Structures 7.5.22 + VillagerConfig 4.5.4 (+ MidnightLib 1.10.1) + UVT 1.0.3
2. **cobble (Cobbleverse-equivalent)**: full **+ Cobblemon 1.8.4 + Better Nether Map 4.0.0 + Cloth Config** - the pack's dependency set
3. **minimal**: Fabric API + UVT 1.0.3 only

### COBBLEVERSE compatibility targets

| Requirement | Status | Evidence |
|---|---|---|
| Boot the actual pack dependency set | **verified by execution** | Cobblemon 1.8.4 + RS 7.5.22 + VillagerConfig 4.5.4 + BNM 4.0.0 + MidnightLib + Cloth Config booted with UVT 1.0.3 (see the 1.0.3 variant boot results below) |
| No mixin conflicts | **verified by execution** | 0 UVT mixin errors; the only warnings are Cobblemon's own pre-existing optional mixins (Adorn, client sound) and data-fixer notices, present without UVT too |
| VillagerConfig-generated trades still work | **verified by execution** | VC farmer offers present and untouched |
| UVT modifies VillagerConfig-generated offers | **verified by execution** | UVT Cobblemon trade appended at index #2 behind two VC offers |
| Cobblemon items as payment and result items | **verified by execution** | `cobblemon:poke_ball` resolved at load (0 errors) and sold by a farmer; a component-bearing payment (`item_name` "Explorer Compass") verified in offer NBT |
| Cobblemon behavior unaffected | **verified by execution (server-side)** | Cobblemon booted and resolved items. Gameplay-level regression pass (catching/battling): **unverified** (needs a player) |
| Better Nether Map does not break Nether City maps | **verified by execution (boot + server-side maps)** | BNM installed; both RS maps produced correct targets. BNM's on-screen rendering of the map: **unverified** (needs a human client; headless sandbox) |
| Repurposed Structures map trades work | **verified by execution** | Nether City [336,-4096] and Ancient End City [-5392,160] equal `/locate` output in both test worlds |
| Other villager customization mods not broken | **verified by execution** | VillagerConfig offers coexist; UVT has exactly two tail mixins (`fillRecipes` on VillagerEntity/WanderingTraderEntity), no overlap with VC's mixins |
| Missing optional dependencies | **verified by execution** | minimal server: RS/VC absent -> map rules auto-deactivate with INFO logs, `Configuration loaded without problems`, 0 exceptions |
| Multiplayer | **verified by source inspection** | server-side-only mod; offers sync via the vanilla `MerchantOffers` protocol; no client component exists that could disagree. No real second client connected |
| Server-only deployment (players join with vanilla clients) | **verified by source inspection + server execution** | 1.0.3 audit: zero `net.minecraft.client` imports, zero client mixins, zero custom packets; all dedicated-server batteries run exactly the code path a multiplayer server runs. A real vanilla client joining a live server is still **unverified** (headless sandbox) |

### Datapack trade rules

| Requirement | Status | Evidence |
|---|---|---|
| Runtime discovery of a newly added world datapack | **verified by execution** | folder dropped into `world/datapacks/`, `/reload` -> `/datapack list` shows it enabled; `/uvt info` immediately lists the file without an explicit `/uvt reload` |
| Datapack ADD/REPLACE rules apply to villagers | **verified by execution** | datapack farmer ADD on 2 farmers; datapack REPLACE of the vanilla cookie trade on a level-3 farmer with `uvt:replace` marker; level-1 farmer without a matching offer untouched |
| Datapack rule overrides a config rule with the same id - visible, not silent | **verified by execution** | config `farmer_sells_diamond` (diamond) overridden by datapack (iron ingot): override listed in `/uvt info`, offers updated, no duplication |
| Trade history preserved through overrides and edits | **verified by execution** | uses=9 (set via NBT) survived override iron -> gold -> revert-to-config cycles across `/reload` + `/uvt refresh` |
| `/reload` re-resolves edited datapack rules without restart | **verified by execution** | iron -> gold edit picked up by `/reload` alone |
| Datapack removal cleans up | **verified by execution** | datapack folder removed -> `/reload` -> `/uvt refresh` removes all datapack offers and restores the config-layer diamond trades (uses still 9) |
| `settings.json` in a datapack cannot disable the mod | **verified by execution** | hostile `{"enabled": false, "rs_maps": false}` ignored, warning reported, mod still active |
| Broken datapack file isolated | **verified by execution** | `broken.json` syntax error reported in `/uvt info` ("skipped entirely"), sibling files still loaded, no crash |
| Same schema as config files | **verified by execution + unit tests** | the shipped example datapack (`uvt-example-trades-datapack.zip`) applied unchanged on the cobble server: both RS map trades generated with real `/locate`-matching targets and listed as documented overrides |
| Pure vanilla datapack without the mod | **not possible** | Minecraft 1.21.1 datapacks have no hook into villager trade generation; documented explicitly, no false claim |

### 1.0.3 variant boots

| Variant | Result |
|---|---|
| full (RS + VillagerConfig) | regression battery **33/33** + datapack battery **28/28** |
| minimal (Fabric API only, no RS/VC/Cobblemon) | boot clean: `0 error(s), 0 warning(s)`, integrations reported absent, datapack smoke test loaded a wandering_trader rule via `/reload`, **0 exceptions** in log |
| cobble (Cobbleverse-equivalent + Cobblemon 1.8.4 + BNM) | boot clean (`Configuration loaded without problems`, Cobblemon items resolved); example datapack produced both RS maps on a summoned cartographer; `cobblemon:poke_ball` trade and named-payment trade verified on a summoned farmer |

### Explorer maps (verified for 1.0.3)

| Requirement | Status |
|---|---|
| Both trades configurable (costs, levels, independent probabilities) | **verified by execution** - live edits to price (14->5), probability (25%/15% -> 100% -> back) |
| Both locate actual structures | **verified by execution** - targets equal `/locate` output |
| Work when purchased in the Overworld, point to the correct destination dimension | **verified by execution (offer level) + source inspection (in-dimension travel)** - the map state is created in the Nether/End; the red X is visible immediately via the `map_decorations` component (decompiled `MapState.update`), terrain colors and player arrow activate on entering the dimension (vanilla dimension gating left intact). A player actually walking into the Nether/End could not happen headless |
| Correct target markers | **verified by execution** - `<target:+ 336,-4096>` / `[-5392,160]` in `/uvt debug` dumps |
| Missing structures handled safely | **verified by execution** - minimal server test; also per-rule deactivation when the structure id is unknown |
| Deterministic targets across refreshes | **verified by execution** - `skipExistingChunks=false` locate: unchanged config -> unchanged target -> offer object kept (uses preserved) |

### Trade refresh guarantees

| Requirement | Status |
|---|---|
| REPLACE trades never removed by refresh | **verified by execution** - battery: replacement survives refresh #2/#3 (`0 updated, 0 added`), updates in place, disabled -> removed with limitation, re-enabled -> re-applies |
| Trade history preserved on updates | **verified by execution** - uses=12 (set via entity NBT) survives a price change and a second refresh while the new price applies; demand/special price carried by the same code path |
| Cleanup runs with empty rule lists / disabled integrations | **verified by execution** - `rs_maps:false` and an emptied trades list both remove every UVT offer while upstream offers survive; re-enabling restores offers without duplication |

### Additional regression coverage

Refresh deduplication, invalid-configuration isolation, per-profession JSON5 files, reload-without-restart, Wandering Trader support, dimension and biome conditions, and trade-economics options are included in the release regression coverage (see TEST_REPORT.md).

## Honest limitations

- Better Nether Map rendering of the purchased map on screen and a real multiplayer session with two human clients were not executable in this sandbox.
- Cobblemon gameplay (catching/battling) was not exercised; only boot + item resolution + coexistence.
- The pack itself (COBBLEVERSE 1.8.1 launcher, its exact config/tweaks) was not downloaded; its complete mod dependency set was reproduced instead (same versions the pack ships for 1.21.1 Fabric).
