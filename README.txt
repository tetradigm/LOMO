================================================================================
  Legend of Mana - Modular TxtModLoader Edition (100% Clean-Room / 0-Attribution)
================================================================================

INSTALLATION
------------
1. Copy ALL files from this folder into your Legend of Mana game directory
   (the folder containing "Legend of Mana.exe"), e.g.:
     D:\Steam\steamapps\common\Legend of Mana\

   Files included:
     - dinput8.dll       (TxtModLoader universal x64 proxy + DX11 UI/HUD engine)
     - modloader.ini     (Loader configuration targeting Legend of Mana.exe)
     - mods\01_character_and_pets.txt  (Player Stats, Pet Growth, Fertility EXP Share)
     - mods\02_party_and_gear.txt      (Party Swapper, NPC Scaling, World Sync, Gear)
     - mods\03_crafting.txt            (Full 96-Byte Item Builder & Bag/Equip Editor)
     - mods\04_combat_and_drops.txt    (Live Combat/Boss HP HUD + All-Slot Drops HUD)
     - mods\05_abilities_and_sts.txt   (Abilities & Special Techniques Unlock Tracker)
     - mods\06_world_and_shops.txt     (World Mana, Spirit Day Lock, Town Shop Ranks)

   NOTE ON RESHADE COMPATIBILITY:
   Because this mod uses "dinput8.dll", it coexists cleanly with ReShade ("dxgi.dll").
   Keep both DLLs in your game directory.

2. If you previously installed an older legacy version (LOMO.dll / LOMO_config.ini),
   delete LOMO.dll, LOMO_config.ini, and lom_mod.log before launching.

CONTROLS
--------
- F10 : Open / Close the in-game mod menu
- F5  : Hot-reload edited .txt mod files without restarting the game
- F9  : Toggle live debug console window

INCLUDED MODULES (mods\*.txt)
-----------------------------
You can open any .txt file in mods\ to customize defaults, or change settings in
the F10 menu (saved automatically to mods\mod_settings.ini).

1. Character & Pets (01_character_and_pets.txt):
   - Live Player Stats editor (Power, Skills, Defense, Magic, HP/CON, Spirit, Charm, Luck)
   - Pet Level-Up Stat Growth Override (+5/4 or custom 1/4..12/4 per level across 6 slots)
   - Fertility Goddess Party EXP Share (+0x4E = 0x03 with automatic save/restore)

2. Party & Gear (02_party_and_gear.txt):
   - Swap Slot 0 Player appearance (Boy/Girl) while keeping abilities
   - Swap Slot 1 NPC Partners (all 12 NPCs) with automatic Placed-Land scaling,
     saved Bonus EXP preservation, 4-tier equipment presets, and My Home / World flag sync
   - Swap Slot 2 Companion (Corral Pets 1..5 with live sync, Workshop Golems 1..3)
   - Slot Locks and unlocked Party Gear assignment from Bag

3. Crafting (03_crafting.txt):
   - Full Weapon, Armor, and Instrument spawner/editor (Material, AP/DEF, Elements,
     Stat Bonuses, Status Immunities, Plunge Attacks, Mystic Cards, Spells)

4. Combat & Drops (04_combat_and_drops.txt):
   - Always-on Combat HP HUD (Player, Allies, Enemies, [BOSS] indicator, Recent Hits)
   - All-Slot Enemy Drops from windata/pack.data tables + 8-second Drop Toast HUD

5. Abilities & STs (05_abilities_and_sts.txt):
   - Live tracker for all 26 Abilities and all 11 Weapon Class Special Techniques,
     with progress bars, prerequisite counts, [READY NEXT BATTLE!], and [Shared] notes

6. World & Shops (06_world_and_shops.txt):
   - World Map Mana Editor (per-land & bulk 0..7), Auto-Max newly placed lands,
     Spirit Day selector & lock, and all 8 Town Shop Rank controls

TROUBLESHOOTING & LOGS
----------------------
All load status, hook/tick events, and errors are written to:
  modloader.log  (next to dinput8.dll)
