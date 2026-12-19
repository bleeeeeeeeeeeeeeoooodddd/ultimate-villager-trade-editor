# Changelog

## 1.0.3 - 2026-12-19

Distribution release: server-side deployment and datapack-driven trade rules. All changes verified by the rebuilt JAR (`ultimate-villager-trade-editor-1.0.3.jar`), the unit suite (**104 tests**, all passing, Java 21), the full regression battery (**33/33**) and a new datapack battery (**28/28**) on a headless Fabric server with the full stack (Repurposed Structures 7.5.22 + VillagerConfig 4.5.4), plus boot tests on the minimal (Fabric API only) and Cobbleverse-equivalent (+ Cobblemon 1.8.4, Better Nether Map) server variants. See TEST_REPORT.md.

### Added

1. **Trade rules can be distributed as datapacks** (`config/DatapackRules`, `config/DatapackResourceLoader`). Every file in a datapack (or a mod jar) under `data/<namespace>/uvt_trades/*.json[5]` is loaded with the exact same trade schema as the config directory. The loader runs on the normal datapack (re)load pipeline - at server startup and on every `/reload` - so a pack author can ship trade edits without touching server config files, and edits apply live without a restart. Documented, deterministic precedence:
   - Within the datapack layer, duplicate trade ids are rejected consistently across datapack and config files.
   - Across layers, a datapack rule **overrides** a config rule with the same trade id; every override is logged and listed by `/uvt info` (never silent). Non-conflicting rules concatenate in documented order (config rules first, datapack rules appended).
   - For a target that a datapack file defines, that file's `defaults` and `add_limits` win (a shipped profession file controls its profession).
   - Multiple datapacks resolve by the standard Minecraft pack order; two packs providing the same resource id resolve to the higher-priority pack's file.
   - `settings.json5` is deliberately **not** overridable from datapacks (a hostile datapack cannot disable the mod or its logging); a `uvt_trades/settings.json` is ignored with a warning. `rs_maps: false` still disables RS map trades defined in a datapack, because the global switch runs at rule resolution.
   - Modded professions must use `modded_professions.json` inside the datapack (datapack resource ids cannot contain `:`); broken datapack files are reported through the normal issue pipeline and skipped without preventing other files - or the server - from loading.
   Verified live: runtime discovery of a newly added world datapack via `/reload`; ADD/REPLACE rules from datapacks apply to villagers and carry the standard `uvt:add` / `uvt:replace` markers; a datapack override of a config rule replaces the existing offer in place **while preserving its trade history** (uses=9 set via NBT survived an override, a further edit cycle and the revert to the config layer); datapack removal cleans up all datapack offers on refresh and restores the config layer; a broken file is reported and skipped while sibling files still load.

2. **`/uvt info` shows the datapack layer**: number of datapack trade files found, and the list of config rule ids overridden by datapacks (capped output, full list in the log).

### Changed

3. **Server-side deployment is now the documented, tested mode.** Source audit confirmed the mod has no client entrypoints, no client mixins (only `VillagerEntity` / `WanderingTraderEntity`), and no custom networking: trade offers are generated server-side and synced by the vanilla merchant protocol, so a multiplayer server can install the mod **without any player installing it**. `environment` stays `"*"` on purpose - the same jar also runs on the singleplayer integrated server; the documented deployment options are (a) server-only mods folder + vanilla clients and (b) singleplayer. The two options are described in README and INSTALL_COBBLEVERSE.
4. **A pure datapack version of the mod is not possible and is not pretended**: Minecraft 1.21.1 datapacks have no hook into villager trade offer generation (trades are hardcoded Java, and VillagerConfig's data-driven trades are themselves mod territory). The datapack layer above is the honest equivalent: datapack-authored *rules* driven by a small server-side engine.

### Compatibility notes

- Existing trade configuration remains supported; the datapack layer is additive and empty by default, so installations without datapack rule files retain configuration-driven behavior.
- `/uvt reset` still only clears the config directory and never touches world datapacks.
