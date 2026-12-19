# Ultimate Villager Trade Editor

A Minecraft **Java Edition 1.21.1 / Fabric** mod that gives you full control over villager
trading — edit, replace, remove and add trades for **any** vanilla or modded villager
profession and for the Wandering Trader, with per-trade probabilities, modded items, and
real cross-dimensional explorer maps (**Nether City** and **Ancient End City** from
*Repurposed Structures*).

> Designed for, and integration-tested against, the **COBBLEVERSE** modpack
> (Cobblemon 1.8.x, Repurposed Structures, VillagerConfig, Better Nether Map).

- License: **MIT** (see [LICENSE](LICENSE))
- Mod id: `ultimatevillagertrades`
- Runs **server-side** — clients do not need it (works in singleplayer and multiplayer;
  trade offers are generated and synced by the vanilla server protocol).

## Features

- **Per-profession JSON5 config files** (`config/ultimatevillagertrades/cartographer.json5`,
  `librarian.json5`, … plus `wandering_trader.json5` and `modded_professions.json5` for any
  modded profession). Missing files are generated automatically with documented examples.
- **Add / replace / remove** any trade, matched by item ids/counts, component criteria
  (three modes: `ITEM_ONLY`, `PARTIAL_COMPONENTS`, `STRICT_COMPONENTS`) across
  **any registered data component** - custom name, lore, enchantments, stored
  enchantments, potion contents, custom model data, damage, dyed color, fireworks, map
  data, custom data, modded components - or (for UVT map trades) by the target
  structure or `#structure_tag`.
- **Payments keep their configured components** (1.0.2): a named, enchanted or damaged
  payment item requires the player to present that exact variant.
- **Independent probability per trade** (0–100 %), deterministically stable per villager
  (`stable_seeds` — the same villager always rolls the same outcome, no re-rolls when a
  trading UI is opened), optional per-level `add_limits` with weighted selection.
- **`/uvt refresh` updates existing UVT trades and preserves their history** (1.0.2):
  price/quantity/item/component changes are applied in place while uses, demand and
  special pricing carry over; disabled trades are removed; unchanged trades keep their
  original offer object; and the command reports exactly what it changed (and what it
  deliberately left alone). REPLACE trades are tracked by an operation marker and can
  never be mistaken for obsolete ADD offers during cleanup.
- **Modded items anywhere** — payment and result items are plain registry ids
  (`cobblemon:poke_ball`, `repurposed_structures:...`, …). Payment items are validated
  independently (a missing `buy_b` rejects the whole trade instead of silently dropping
  it). If a mod is missing, its rules are skipped with a clear log message instead of
  crashing.
- **Custom enchantments** — explicit `enchantments` (checked against the item's
  enchantment compatibility) and `enchant_randomly` (one compatible enchantment, level
  1..max, deterministic under `stable_seeds`; enchanted books use stored enchantments).
- **Cross-dimensional explorer maps**: the Nether City Explorer Map and the Ancient End
  City Explorer Map are created in the destination dimension with the same machinery as
  vanilla treasure maps — the red X is visible immediately after purchase, terrain fills
  in once you enter the Nether / the End, and the map is an ordinary map state of that
  dimension (works with Better Nether Map). Structures are **really located** with
  vanilla's structure-locate algorithm (deterministic nearest structure) — never a
  random coordinate; structure **tags** (`#namespace:path`) are supported too.
- **Non-destructive**: existing villagers keep their offers, uses, demand and experience.
  Configuration changes affect fresh generation events; an optional, protected
  `/uvt refresh` re-applies rules to nearby existing villagers without wiping anything.
- **Compatible by construction** with VillagerConfig / Cobbleverse: UVT injects at the tail
  of the vanilla offer-generation method, so it applies *on top of* whatever vanilla,
  VillagerConfig data packs, or other mods generated.
- **Datapack-driven trade rules** (1.0.3): trade files can be distributed as datapacks
  (or bundled in mod jars) under `data/<namespace>/uvt_trades/*.json` — same schema as the
  config folder, loaded on every server start and `/reload`, no restart needed. Datapack
  rules override config rules with the same trade id (logged and listed by `/uvt info`,
  never silent); `settings.json5` stays server-owner-only by design.
- **Real settings** (1.0.1): `log_level` (ERROR/WARN/INFO/DEBUG) controls actual verbosity,
  `rs_maps` toggles the RS map integration, `auto_detect_integrations` runs the detection
  pass shown by `/uvt info`. The old `map_sync_fix` placeholder was removed (vanilla
  1.21.1 already syncs cross-dimensional maps); old files keep loading with a deprecation
  warning.

## Installation

1. Install **Fabric Loader ≥ 0.16** and **Fabric API** for 1.21.1 (Cobbleverse ships both).
2. Drop `ultimate-villager-trade-editor-1.0.3.jar` into the server's (or client's) `mods/`
   folder. That's it — on first boot the documented default configs are generated under
   `config/ultimatevillagertrades/`.
3. The two Repurposed Structures map trades ship **enabled** with the requested defaults
   (Nether City 25 % at journeyman cartographer, Ancient End City 15 % at expert); edit or
   disable them in `cartographer.json5`.

### Deployment modes (1.0.3)

- **Multiplayer, server only (recommended):** install the jar in the **server's** `mods/`
  folder. Players join with completely **vanilla clients** — nothing to install client-side,
  because trade offers are generated server-side and synced by the vanilla merchant
  protocol (the mod registers no custom packets and has no client entrypoints or mixins
  into client classes; verified by source audit and the dedicated-server test batteries).
- **Singleplayer:** install the jar in your client's `mods/` folder — it runs on the
  integrated server exactly like on a dedicated server.
- **Trade rules as a datapack:** instead of (or in addition to) the config folder, trade
  rules can ship as a normal world datapack under `data/<namespace>/uvt_trades/*.json`;
  see [CONFIGURATION.md](CONFIGURATION.md) for the precedence rules. A ready-made example
  datapack with the two Cobbleverse RS map trades is included in the release.
- **A pure datapack without this mod is not possible**: vanilla 1.21.1 datapacks have no
  hook into villager trade offer generation (trades are hardcoded, and VillagerConfig's
  data-driven trades are themselves part of a mod). The datapack layer is the honest
  equivalent: datapack-authored rules, driven by this small server-side engine.

For Cobbleverse-specific instructions see [INSTALL_COBBLEVERSE.md](INSTALL_COBBLEVERSE.md).
Every config option is documented in [CONFIGURATION.md](CONFIGURATION.md), and our
compatibility & testing results are in [COMPATIBILITY.md](COMPATIBILITY.md).

## Commands (permission level 2)

| Command | Effect |
|---|---|
| `/uvt reload` | Reload all config files from disk |
| `/uvt info` | Status: loaded rules, detected integrations, config issues, datapack rules |
| `/uvt debug` | Dump every villager/trader in all dimensions with full offer details |
| `/uvt debug <selector>` | Dump the merchants matched by an entity selector |
| `/uvt refresh <radius> confirm` | Safely re-apply the config to nearby existing villagers |
| `/uvt reset` | Delete all config files and regenerate the documented defaults |
| `/uvt test map <structure> [dimension]` | Create a sample explorer map in your inventory |

## Building from source

```bash
./gradlew build        # produces build/libs/ultimate-villager-trade-editor-1.0.3.jar
./gradlew test         # runs the unit tests (JSON5 parser + config model)
```

Requirements: Java 21. The Gradle wrapper downloads Gradle 8.13 and Fabric Loom 1.10.5
compiles against Minecraft 1.21.1 with Yarn `1.21.1+build.3`, Fabric Loader 0.20.1 and
Fabric API 0.116.19+1.21.1.

## Repository layout

```
src/main/java/com/uvt/ultimatevillagertrades/
  UltimateVillagerTrades.java   entrypoint
  config/    Json5Parser, ConfigModel, ConfigManager, ResolvedConfig, DefaultConfigs
  engine/    TradeEngine, TradeBuilder, CrossDimMapFactory, OfferMatcher, Markers
  command/   UvtCommands
  mixin/     VillagerEntityMixin, WanderingTraderEntityMixin (two tail injections)
src/test/                     unit tests (93)
docs: CONFIGURATION.md, INSTALL_COBBLEVERSE.md, COMPATIBILITY.md, CHANGELOG.md, TEST_REPORT.md
```
