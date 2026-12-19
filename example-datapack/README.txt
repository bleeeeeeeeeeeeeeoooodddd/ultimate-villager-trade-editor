Ultimate Villager Trade Editor - example trade datapack
=======================================================

This datapack carries the two Repurposed Structures explorer-map trades for
cartographers in datapack form instead of server config files:

  data/cobbleverse/uvt_trades/cartographer.json
    - nether_city_explorer_map     (master cartographer, emeralds + compass)
    - ancient_end_city_explorer_map (master cartographer, emeralds + compass)

Requirements
------------
- Minecraft 1.21.1 with Fabric Loader + Fabric API
- The Ultimate Villager Trade Editor mod, installed on the SERVER (or in
  singleplayer). Players do not need to install anything.
- Repurposed Structures (for the two structures)

Install
-------
1. Drop this folder (or the .zip) into <world>/datapacks/ .
2. Run /reload.
3. Verify with /uvt info - it lists the datapack file under
   "datapack rules".

How it interacts with the config folder
---------------------------------------
- The file uses the exact same trade schema as
  config/ultimatevillagertrades/*.json5, so you can copy rules between the two.
- If a config rule with the same trade id also exists, THE DATAPACK RULE WINS
  and the override is listed by /uvt info (never silent).
- If you want the server config layer to keep those trades, delete the two
  trade ids from config/ultimatevillagertrades/cartographer.json5 or remove
  this datapack.
- settings.json5 (enabled, rs_maps, stable_seeds, log_level, ...) cannot be
  configured from datapacks by design; rs_maps: false also disables the map
  trades defined here.

Notes
-----
- Trade ids of modded professions belong in modded_professions.json because
  datapack resource ids cannot contain ':'.
- All datapack files are re-read on every /reload; no restart is needed.
