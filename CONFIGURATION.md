# Configuration reference

All configuration lives in `config/ultimatevillagertrades/*.json5` (JSON5: comments,
trailing commas, unquoted keys, single quotes are allowed). Files are generated on first
boot. After editing run `/uvt reload`. Errors never crash the game — they are logged and
shown in `/uvt info`, and only the affected rule is disabled.

## File layout

| File | Target |
|---|---|
| `settings.json5` | Global switches |
| `cartographer.json5`, `librarian.json5`, `armorer.json5`, `butcher.json5`, `cleric.json5`, `farmer.json5`, `fisherman.json5`, `fletcher.json5`, `leatherworker.json5`, `mason.json5`, `shepherd.json5`, `toolsmith.json5`, `weaponsmith.json5` | The matching vanilla profession |
| `wandering_trader.json5` | The Wandering Trader |
| `modded_professions.json5` | Any modded profession, keyed by registry id (`"mymod:my_prof": { … }`) |
| `<anything>.json5` | Any other file name is treated as a profession id: `mymod:nitwit_wizard.json5` works, as does `minecraft:nitwit.json5` |

## settings.json5

```json5
{
    enabled: true,                  // master switch - false disables the whole mod
    auto_detect_integrations: true, // detect Repurposed Structures / VillagerConfig /
                                    // Cobblemon / Better Nether Map; result is shown by
                                    // /uvt info. false = skip detection entirely
                                    // (missing mods are always handled gracefully).
    rs_maps: true,                  // the Repurposed Structures explorer-map integration:
                                    // false disables every map trade whose structure is a
                                    // repurposed_structures:* structure or tag (after
                                    // /uvt reload). All other trades are unaffected.
    stable_seeds: true,             // true: probability decisions derived from villager UUID
                                    // + trade id (never re-roll); false: fresh roll per generation
    log_level: "INFO",              // ERROR | WARN | INFO | DEBUG - the printed verbosity.
                                    // DEBUG logs every trade decision (rolls, updates, targets)
    debug_logging: false,           // compatibility alias: true sets the effective
                                    // level to DEBUG. Prefer log_level.

}
```

## Trade rules (used in every profession file)

Each entry in `trades` is one rule. Common fields:

```json5
{
    id: "my_trade",            // required, unique within the file, [a-z0-9_.-]
    enabled: true,             // false = rule ignored
    action: "add",             // "add" (new offer) | "replace" (swap matching offers in place)
                               //     | "remove" (delete matching offers)
    level: 3,                  // villager level (1 novice … 5 master). Omit or "any" = all levels.
                               // add: the trade appears once the villager has reached this level
                               //      (and at every later generation event).
                               // replace/remove: applies once the villager has reached this level.
    probability: 25,           // 0..1 fraction or 0..100 percent. 0 disables the trade.
    weight: 1,                 // selection weight, used when add_limits picks N candidates

    // --- content (required for add/replace) ---
    buy:   { item: "minecraft:emerald", count: 14 },            // first payment item
    buy_b: { item: "minecraft:compass", count: 1 },             // optional second payment item
    sell:  { item: "minecraft:diamond", count: 3,
             custom_name: "A shiny diamond",                    // optional display name
             enchantments: { "minecraft:sharpness": 5 },        // optional (enchanted_book uses
                                                                // stored enchantments)
             enchant_randomly: false },                         // optional: one random enchantment
                                                                // of the level range 1..enchantment max

    // --- matching (required for replace/remove) ---
    match: { sell_item: "minecraft:potion", sell_count: 1,
             buy_item: "minecraft:emerald", buy_count: 12,
             buy_b_item: "minecraft:compass",
             map_structure: "#repurposed_structures:explorer_maps/city_nether",  // id or #tag

             // match_mode: how criteria compare. Default: PARTIAL_COMPONENTS.
             match_mode: "PARTIAL_COMPONENTS",

             // Convenience component matching keys:
             custom_name: "Swift Elixir",                     // plain text of the display name
             enchantments: { "minecraft:sharpness": 3 },      // id (namespace optional) + exact level
             potion: "minecraft:swiftness",                   // base potion id of potion_contents
             custom_data: "{some:tag}",                       // raw custom_data NBT (partial = contains)

             // Generic component matcher: ANY registered data component,
             // vanilla or modded, keyed by component id with a codec-shaped value.
             // Decoded with the component's registry codec at load time; unknown ids
             // and undecodable values are load errors that reject the rule.
             components: {
                 "minecraft:potion_contents": { potion: "minecraft:healing" },
                 "minecraft:custom_model_data": 7,
                 "minecraft:enchantments": { "minecraft:sharpness": 3 },
                 "minecraft:stored_enchantments": { "minecraft:mending": 1 },
                 "minecraft:custom_name": { extra: [{ text: "Lucky", italic: false }] },
                 "minecraft:lore": { extra: [[{ text: "One of a kind", italic: false }]] },
                 "minecraft:damage": 120,
                 "minecraft:dyed_color": { rgb: 16711680 },
                 "minecraft:fireworks": { explosions: [{ shape: "large_ball" }], flight_duration: 2 },
                 "minecraft:map_decorations": { target: { type: "minecraft:target_x", x: 336, z: -4096 } },
                 "minecraft:custom_data": { mytag: 1 },
                 // "mymod:my_component": { ... }   // works for any modded component too
             },
    },

    // --- trade economics (optional; fall back to the file's defaults, then vanilla-ish) ---
    max_uses: 12,
    villager_experience: 2,
    price_multiplier: 0.2,
    demand_bonus: 0,

    // --- optional conditions (all empty = always) ---
    conditions: {
        dimensions: ["minecraft:the_nether"],   // villager must live in one of these dimensions
        biomes: ["minecraft:desert"],           // villager must stand in one of these biomes
    },

    // --- explorer-map trades (instead of 'sell') ---
    map: {
        structure: "repurposed_structures:city_nether",   // a structure id, or "#namespace:tag"
        dimension: "minecraft:the_nether",                // where the structure generates;
                                                          // omit = the villager's dimension
        display_name: "Nether City Explorer Map",
        decoration: "minecraft:target_x",                 // map icon (default: red X)
        scale: 2,                                         // 0..4 (vanilla treasure maps use 2)
        search_radius: 100,                               // in chunks (vanilla uses 100)
    },
}
```

Notes:

- **Both mechanisms are configurable**: `probability` decides whether a trade joins a
  villager's offers at generation; `weight` (plus the optional file-level `add_limits`,
  below) is the selection weighting when several custom trades compete for the limited
  slots. Vanilla/VillagerConfig pool selection itself stays untouched — UVT applies on top.
- If a `map` trade's structure or tag is not registered (Repurposed Structures missing)
  the rule is deactivated automatically; if the structure cannot be located within the
  radius, no offer is created for that villager (exactly like vanilla map trades). The
  locate is deterministic (nearest structure from the villager), so an unchanged
  configuration always produces the same target.
- Every generated UVT offer is marked with its trade id **and its operation** (`add` or
  `replace`); re-generation and `/uvt refresh` never duplicate an existing UVT trade,
  and the refresh cleanup can tell an ADD offer from a live REPLACE offer.
- Every payment item is validated independently: an unresolvable `buy_b` rejects the
  whole trade with a clear error - a trade never silently loses its second payment.
- **Payment items keep their configured components**: a payment with a custom
  name, enchantment, potion contents, damage or other components becomes a vanilla
  component predicate, so the player must present that exact variant, not just any item
  with the same base id.
- Explicit `enchantments` are checked against the item's enchantment compatibility
  (enchanted books store any enchantment); an incompatible pairing rejects the trade
  with a clear error. `enchant_randomly` picks one compatible enchantment (any
  enchantment for books) at level 1..max; with `stable_seeds` the pick is deterministic
  per villager and trade.
- Unknown keys produce a warning listing likely typos.

## Matching modes

The `match_mode` key of the `match` object selects how criteria compare:

| Mode | Item id | Listed components | Unlisted components |
|---|---|---|---|
| `ITEM_ONLY` | compared | ignored | ignored |
| `PARTIAL_COMPONENTS` (default) | compared | listed value must be **contained** in the actual value (recursive JSON containment) | ignored |
| `STRICT_COMPONENTS` | compared | listed value must be **exactly equal** (recursive JSON equality) | ignored |

- "Components" here covers both the convenience keys (`custom_name`, `enchantments`,
  `potion`, `custom_data`) and the generic `components` object.
- Partial containment makes simple criteria practical: matching
  `"minecraft:potion_contents": { potion: "minecraft:healing" }` matches a healing
  potion that also carries custom effects, while a speed potion does not match.
- Strict mode keeps unlisted components unchecked, so strict matching stays usable on
  stacks that carry unrelated vanilla components; explicitly listed enchantment
  criteria can still require an exact set of enchantments.
- Because matching compares canonically encoded component values, modded components
  work exactly like vanilla ones. A component id that is not registered, or a value
  that does not decode against the component's codec, produces a load error naming the
  trade and the component - it is never silently ignored.
- Payment criteria (`buy_item`, `buy_count`, `buy_b_item`) compare the item id and the
  original (pre-discount) count, so Hero of the Village discounts
  do not break matching.

## Datapack trade files

Trade rules can be distributed as **datapacks** (or bundled inside mod jars) instead of
server config files. Every file under

    data/<namespace>/uvt_trades/<name>.json      (.json5 is also accepted)

uses **exactly the same schema** as the config-directory profession files, so a working
config rule can be copied into a datapack unchanged. Files are read on every server
startup and on every `/reload`; edits go live without a restart (existing villagers
update on their next genuine generation event or after `/uvt refresh`, as with
`/uvt reload`).

Precedence (documented, deterministic):

- **Datapack rule vs config rule with the same trade id**: the datapack rule wins, the
  offer is updated in place with its trade history preserved, and the override is listed
  by `/uvt info` and logged - never silent. Non-conflicting config rules of the same
  profession keep working.
- **Within the datapack layer**: duplicate trade ids are rejected exactly like duplicate
  config ids; two datapack files addressing the same profession merge their rules
  (processed in sorted resource-id order).
- **`defaults` and `add_limits`**: for a profession that a datapack file defines, that
  file's defaults and add_limits are used (a shipped profession file controls its
  profession).
- **Multiple datapacks**: standard Minecraft pack order - two packs providing the same
  resource id resolve to the higher-priority pack's file.
- **`settings.json5` cannot come from a datapack** by design: a downloaded pack must not
  be able to disable the mod or change its logging. A `uvt_trades/settings.json` is
  ignored with a warning. The global `rs_maps: false` switch still disables RS map
  trades defined in datapacks.
- **Modded professions**: datapack resource ids cannot contain `:`, so file names like
  `mymod:my_profession.json` are impossible; use `modded_professions.json` inside the
  datapack instead. `wandering_trader.json` works directly.
- **Errors**: a datapack file with a syntax error, unknown item or invalid component is
  reported through the normal issue pipeline (server log + `/uvt info`) and skipped;
  other files still load and the server always starts.

`/uvt info` shows how many datapack files were found and which config rules they
override. `/uvt reset` never touches datapacks. A ready-made example datapack with the
two Cobbleverse RS map trades ships with the release (`uvt-example-trades-datapack.zip`).

## Rule ordering and conflicts (documented, deterministic)

For each merchant, rules evaluate in this fixed order, each group in configuration
order: **REMOVE -> REPLACE -> ADD (update existing, then add new) -> cleanup**
(cleanup only runs on `/uvt refresh`). Consequences:

- A REMOVE rule that matches the same original offer as a REPLACE rule wins: the offer
  is deleted before REPLACE runs, and no replacement is created that pass.
- Multiple REPLACE rules matching the same original offer: the first in configuration
  order wins; a REPLACE rule never touches offers marked by other rules, so it cannot
  steal or double-replace another rule's replacement.
- Duplicate trade ids across files are rejected at load time (the later definition is
  an error), so a trade id always maps to exactly one rule. Two files addressing the
  same profession merge their trades; the first file's defaults/add_limits win.
- With datapack rules the "configuration order" is: config-directory rules
  first, then the datapack rules of the same profession; a datapack rule with the same
  trade id replaces the config definition at its original position. See the datapack
  chapter above.

## Refresh behaviour

`/uvt refresh` aligns nearby villagers with the current configuration:

- an existing UVT offer whose content matches the current configuration is kept
  untouched (uses, demand and special pricing are preserved);
- an offer whose configuration changed (price, result quantity, item id, enchantment,
  map target, any component, ...) is updated in place at its original position, and its
  **trading history is preserved**: uses are carried over (clamped to the new
  max_uses if that was lowered), as are demand and special price. Max uses, experience
  and price multiplier intentionally follow the configuration. A villager's trading
  history is never silently reset;
- an offer whose rule no longer wants the trade (`enabled: false`, `probability: 0`,
  or - under `stable_seeds` - a deterministic failed roll) is removed; a rule removed
  from the configuration entirely has its offers removed too;
- offers whose rule is inactive only because its structure/tag is temporarily
  unavailable are **kept** and reported as a limitation instead of being destroyed;
- **REPLACE offers are tracked by their operation marker and never mistaken for ADD
  offers: a replacement survives every refresh while its rule is
  active. Disabling the rule removes the replacement; because the original upstream
  offer object was consumed by the replacement, it cannot be restored from nothing -
  it reappears at the villager's next offer regeneration (level-up or villager
  rebalance), and the refresh feedback reports this limitation explicitly;
- vanilla and VillagerConfig offers are never touched;
- the cleanup runs even when a profession has no rules at all (empty trades list,
  disabled integration, deleted file) - obsolete UVT offers are still cleaned up;
- the command feedback lists what happened (`N updated / N added / N unchanged /
  N removed`) plus every limitation encountered.

## Per-file extras

```json5
{
    defaults: { max_uses: 4, villager_experience: 10, price_multiplier: 0.2 },  // rule fallbacks
    add_limits: { "3": 4 },        // max custom adds selected for level 3 (weighted by 'weight')
    trades: [ /* rules */ ],
}
```

## Wandering trader

The wandering trader has no villager levels; `level` is ignored for its rules and
`add_limits` uses key `1`. Its vanilla offer list (5 common + 1 rare trades) is generated
once per spawn — `remove`/`replace` rules match its current offers by content, `add`
rules append.

## VillagerConfig interplay

VillagerConfig (used by Cobbleverse) replaces profession trade tables data-drivenly. UVT
runs *after* VillagerConfig generated its offers, so:

- `remove`/`replace` rules match VillagerConfig-generated offers by content.
- Rules with a `level` target the villager's reached level (VillagerConfig generates all
  tiers at once for fresh villagers, so prefer `level: "any"`/omitted when targeting its
  output).
- Cobbleverse's own custom trades stay intact unless you explicitly write a rule that
  matches them.
