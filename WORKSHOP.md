# Steam Workshop Publishing Guide — KMV Modular Series

This document contains ready-to-paste **Steam BBCode** descriptions for all 4 Workshop items in the KMV modular suite, plus the release upload checklist.

---

## 1. KMV Core (Required Engine — ~8.0 MB)

```bbcode
[h1]KMV Core — Shared Engine Framework[/h1]
[b]Required engine foundation for [i]Military Vehicles[/i], [i]Military Vehicles - NPC Factions[/i], and [i]KMV - Modern Armory[/i].[/b]

This lightweight ~8.0 MB package contains the shared native plugin, sound library, particle systems, and in-game settings UI so you can install only the content packs you want (vehicles, infantry weapons, or both) without duplicating assets or engine hooks.

[hr][/hr]
[h2]⚡ Requirements[/h2]
[list]
[*] [b]Kenshi 1.0.65+[/b] (Steam x64)
[*] [b]RE_Kenshi >= 0.3.5[/b] ([url=https://www.nexusmods.com/kenshi/mods/847]Nexus Mods[/url] or GitHub)
[*] [b]Microsoft Visual C++ 2010 SP1 Redistributable (x64)[/b]
[/list]

[hr][/hr]
[h2]🛠 What's Inside[/h2]
[list]
[*] [b]Native RE_Kenshi C++ Hook Engine ([code]KMV_Vehicles.dll[/code])[/b]: Realistic wheeled Ackermann steering & multi-point turns, tracked neutral pivot, amphibious buoyancy & swimming, smart city obstacle bypass (with street-lamp filtering and oncoming NPC yield), and true 3D helicopter flight with hover/altitude control.
[*] [b]Direct WASD Driving & Flight[/b]: Native integration with [b]WASDCombatPlugin[/b] (Direct Control [b]V[/b] steers vehicles and flies helicopters with [b]W/S/A/D[/b] + [b]Shift/K[/b], keeping WASD cameras and manual center-reticle aiming intact).
[*] [b]In-Game [KMV] Settings & Hotkey Menu (F8)[/b]: Press [b]F8[/b] or click the [b][KMV][/b] HUD button anytime to rebind all 12 hotkeys (including Mouse3–5 with live WASDCombat conflict detection), flip 15 live mod toggles (including Friendly Fire — when disabled, vehicle weapons only damage enemies and direct attack targets), adjust master audio volume, tune helicopter cruise altitude, or recover stuck vehicles with [b]Unstuck Vehicle[/b] without editing [code].ini[/code] files. [i](Tip: back up [code]KMV_Vehicles.ini[/code] if you customize many values, as Steam Workshop updates reset mod folder files.)[/i]
[*] [b]Shared Combat FX & Audio[/b]: 27 Ogre particle systems (tracers, muzzle blasts, ATGMs, proximity SAMs, MLRS salvos, 96 m SRBM explosions, rotor wash) and 18 spatial 3D [code].wav[/code] sound effects.
[*] [b]Automatic Workshop Discovery[/b]: Automatically detects enabled local and Steam Workshop KMV content modules ([code]KMV_Profiles.ini[/code] and [code]KMV_Weapons.ini[/code]). Safely idles vehicle subsystems when only weapon packs are active.
[*] [b]Zero World Edits[/b]: Does not add vehicles, weapons, or NPC squad changes by itself.
[/list]

[hr][/hr]
[h2]📜 Load Order[/h2]
Place [b]KMV Core.mod[/b] above all KMV content mods ([i]Military Vehicles[/i], [i]NPC Factions[/i], [i]KMV - Modern Armory[/i]) and below vanilla files / major overhauls ([i]Genesis[/i], [i]Reactive World[/i]).

[hr][/hr]
[h2]⚖ License & Source Code[/h2]
Released under the [b]GNU General Public License v3.0 (GPLv3)[/b] (see bundled [code]LICENSE[/code]).

[hr][/hr]
[h2]☕ Support Development[/h2]
Enjoying the first true drivable military vehicles & helicopters mod for Kenshi? You can support ongoing updates, new vehicles, and C++ engine improvements on Boosty:
[url=https://boosty.to/pedropistoletto/donate][b]>> Donate on Boosty (boosty.to/pedropistoletto/donate) <<[/b][/url]
```

---

## 2. Military Vehicles (Player Vehicles — ~218 MB 2K Lite)

```bbcode
[h1]Military Vehicles for Kenshi[/h1]
[b]16 drivable military vehicles, helicopters, artillery, and armored warfare for Kenshi.[/b]

[b]Requires: [i]KMV Core[/i][/b] (plus [b]RE_Kenshi >= 0.3.5[/b] and VC++ 2010 SP1 x64). Clean player-focused base mod with zero vanilla NPC squad or ruin conflicts.

[hr][/hr]
[h2]🚗 The Fleet: 16 Playable Vehicles[/h2]
[list]
[*] [b]Military Jeep & Jeep MG[/b]: Fast 4x4 reconnaissance and patrol vehicles. The MG variant mounts a 12.7 mm heavy machine gun in an open roof ring mount (Armour 1).
[*] [b]Military Troop & Cargo Trucks[/b]: Heavy 6x6 utility transports. The troop truck carries up to 20 personnel; the cargo truck provides a huge logistics hold (Armour 1).
[*] [b]Military Tracked IFV & Wheeled IFV (8x8)[/b]: Infantry fighting vehicles armed with rapid-fire 30 mm autocannons, coaxial 7.62 mm MGs, and ATGMs. The Tracked IFV (Armour 3) is fully amphibious; the 8x8 Wheeled IFV (Armour 2) excels on roads.
[*] [b]Military Light Tank[/b]: Narrow, agile tracked reconnaissance tank (Armour 2) with a short 105 mm cannon and coaxial MG — fits through streets that stop heavy MBTs.
[*] [b]Military Classic Tank & Main Battle Tank[/b]: Heavy armored powerhouses. The Classic Tank (Armour 4) carries a rifled 105 mm gun; the modern MBT boasts composite Armour 5, high-velocity 125 mm cannon, coaxial MG, and commander 12.7 mm AA machine gun.
[*] [b]Military Medical Carrier[/b]: Tracked armored ambulance on the IFV chassis (Armour 3) with 8 stretchers, 4 seats, and a 12.7 mm MG. Heals wounded occupants 12x faster (faster than a bed) and automatically consumes medical supplies from its stowage.
[*] [b]Military Utility & Heavy Transport Helicopters[/b]: Nimble utility helicopter (10 seats total, twin 7.62 mm door MGs) and tandem-rotor heavy-lift chopper (18 seats, 30x22 cargo hold) for airlifting entire squads and cargo over mountains and rivers.
[*] [b]Military Strike Helicopter[/b]: Heavy attack & spec-ops gunship (Armour 3) with twin 30 mm chain guns, dual 19-tube Hydra-70 rocket pods, and 4 ATGM launcher rails.
[*] [b]Military Mobile SAM (8x8)[/b]: Short-range surface-to-air missile system (Armour 2) with surveillance radar, 4 proximity-fuzed SAM missiles targeting airborne helicopters, and 7.62 mm close-defense MG.
[*] [b]Military MLRS (6x6)[/b]: Multiple launch rocket system carrying 24×122 mm rockets (2×12 area-saturation salvos at 60–350 m range).
[*] [b]Military Ballistic Launcher (8x8)[/b]: Heavy transporter-erector-launcher firing tactical short-range ballistic missiles (100–500 m range) with friendly-fire confirmation and a devastating [b]96-meter[/b] multi-zone blast radius.
[/list]

[hr][/hr]
[h2]🔧 Acquisition, Fuel & Repair[/h2]
[list]
[*] Purchase vehicle keys, schematics, and ammo from the [b]Relic Vehicle Broker[/b] in 6 neutral bars (Black Desert City, World's End, Flats Lagoon, Black Scratch, Waystation, Spring) or craft everything at the [b]Vehicle Assembly Bench[/b] after researching [i]Old Empire Vehicle Assembly[/i].
[*] [b]Right-click[/b] a [b]Vehicle Key[/b] in inventory while standing outdoors on open ground to deploy the vehicle into your squad (cannot be used inside buildings).
[*] Vehicles consume fuel from their built-in stowage, reload from finite ammo stacks, shield occupants from acid rain / gas / dust, and repair with Skeleton Repair Kits at 3x field repair speed ([code][Seats] RepairSpeed=3.0[/code]; kit charge cost per HP unchanged).
[/list]

[hr][/hr]
[h2]🎮 Controls & Hotkeys[/h2]
All controls, 15 live mod toggles (including Friendly Fire), audio volume, helicopter cruise altitude, and the [b]Unstuck Vehicle[/b] recovery tool can also be changed anytime via the in-game [b][KMV][/b] menu ([b]F8[/b] or the [b][KMV][/b] HUD button).
[list]
[*] [b]F8[/b] (or HUD [b][KMV][/b]): Open in-game KMV Hotkey & Settings Menu ([code][Menu] Key=119[/code])
[*] [b]G[/b]: Board / Dismount selected vehicles ([code][Seats] Key=71[/code])
[*] [b]Right-click key[/b] (in inventory, outdoors): Deploy vehicle on open ground
[*] [b]X[/b]: Manual fire / center-reticle fire ([code][Weapons] FireKey=88[/code])
[*] [b]Z[/b]: Helicopter takeoff / landing toggle ([code][Helicopter] Key=90[/code])
[*] [b]V[/b] / [b]Shift[/b] / [b]K[/b]: Direct WASD driving toggle & Helicopter Climb / Descend ([code][WASD][/code])
[/list]

[b]⚠ WASDCombatPlugin Note:[/b]
WASDCombatPlugin defaults collide with KMV keys ([code]SelectControl=G[/code], [code]SpeedCycle=X[/code], [code]ManualAttack=Z[/code]). KMV automatically detects conflicts at startup and highlights them inside the [b]F8[/b] menu — simply rebind either mod.

[hr][/hr]
[h2]📜 Load Order[/h2]
[olist]
[*] Vanilla base files & major overhauls ([code]Genesis.mod[/code], [code]Reactive World.mod[/code])
[*] [b]KMV Core.mod[/b] (Required)
[*] [b]Military Vehicles.mod[/b]
[*] [b]Military Vehicles - NPC Factions.mod[/b] (Optional)
[*] [b]KMV - Modern Armory.mod[/b] (Optional)
[*] Translation patches
[/olist]

[hr][/hr]
[h2]⚖ License & Source Code[/h2]
Released under the [b]GNU General Public License v3.0 (GPLv3)[/b] (see bundled [code]LICENSE[/code]).

[hr][/hr]
[h2]☕ Support Development[/h2]
Enjoying the first true drivable military vehicles & helicopters mod for Kenshi? You can support ongoing updates, new vehicles, and C++ engine improvements on Boosty:
[url=https://boosty.to/pedropistoletto/donate][b]>> Donate on Boosty (boosty.to/pedropistoletto/donate) <<[/b][/url]
```

---

## 3. Military Vehicles - NPC Factions (Optional World Addon — ~288 MB)

```bbcode
[h1]Military Vehicles — NPC Factions & Ruin Relics[/h1]
[b]Optional world expansion adding lore-balanced armored warfare, autonomous NPC helicopters, 54 2K faction/relic vehicle liveries (7 themes), and ancient ruin caches across Kenshi.[/b]

[b]Requires: [i]KMV Core[/i] + [i]Military Vehicles[/i][/b] (independent of [i]KMV - Modern Armory[/i]).

[hr][/hr]
[h2]⚔ 45 Mechanized NPC Squads (14 Factions)[/h2]
[list]
[*] [b]Commercial & Hunters[/b]: Traders Guild caravans, Slave Traders convoys, Cannibal Hunters, Mercenary Guild wanderers, and Tech Hunter ruin expeditions with cargo/troop trucks, MG jeeps, medical carriers, light/wheeled armor, and utility helicopter escorts.
[*] [b]United Cities[/b]: Regional world-state patrols, noble hunters, and Elite Hunters fielding MG jeeps, IFVs, Classic Tanks, Mobile SAMs, and utility helicopters (capped below modern heavy MBTs).
[*] [b]Raiders & Rebels[/b]: Reavers, Anti-Slavers, Rebel Swordsmen, Skeleton Bandits, Skin Bandits, Floodlands Skeletons, and Venge Thrall Masters with lore-appropriate light/medium armor.
[*] [b]Endgame — Skeleton Legion (Ashlands & Sonorous Dark)[/b]: The [b]only[/b] NPC faction fielding modern composite [b]Main Battle Tanks[/b] and [b]Strike Helicopters[/b], supported by Mobile SAMs and Classic Tanks.
[*] Holy Nation, Shek Kingdom, Hives, Nomads, Swampers, and starting bandit mobs remain vehicle-free for lore balance. MLRS & SRBM stay player/ruin-exclusive.
[/list]

[hr][/hr]
[h2]🏚 3-Tier Ruin Relics & 54 2K Faction Skins[/h2]
[list]
[*] [b]11 Old Empire Ruin Sites & Cache Map[/b]: Buy the [i]Old Empire Vehicle Cache Map[/i] in map shops / from the Relic Broker and salvage dynamically spawned abandoned vehicles across 3 danger tiers (from Tier 1 light scouts to Tier 3 heavy tanks, MLRS, and helicopters) — zero vanilla town record edits for Genesis/UWE/Reactive World compatibility. Approaching a derelict displays an in-game [b]Abandoned Relic[/b] HUD prompt with repair & claim instructions; repair with Skeleton Repair Kits and press your seat key ([b]G[/b]) to claim it!
[*] [b]54 Self-Contained 2K Faction & Relic Liveries (7 Themes)[/b]: Custom weathered paint and insignia for United Cities (ochre & sunburst), Skeleton Legion (dark steel & cyan chevron), Reavers/Bandits (red-oxide & scrap patchwork), Tech Hunters (slate expedition & compass), Rebel Swordsmen (overpainted captured desert hulls), Anti-Slavers (metallic steel armor & broken-chain emblem), and heavily rusted Old Empire Relics that automatically restore to factory paint once claimed and repaired to >= 95% (toggleable via [code][Skins] Enabled=1[/code]).
[/list]

[hr][/hr]
[h2]☕ Support Development[/h2]
Enjoying armored warfare across Kenshi? Support new vehicles, faction liveries, and native engine development on Boosty:
[url=https://boosty.to/pedropistoletto/donate][b]>> Donate on Boosty (boosty.to/pedropistoletto/donate) <<[/b][/url]
```

---

## 4. KMV - Modern Armory (Standalone Addon — <0.1 MB)

```bbcode
[h1]KMV — Modern Armory (Standalone)[/h1]
[b]Infantry anti-tank weaponry for both players and NPC factions — works standalone with [i]KMV Core[/i] alone, or alongside [i]Military Vehicles[/i]![/b]

[b]Requires: [i]KMV Core[/i] ONLY[/b] (does [b]not[/b] require downloading the vehicle pack).

[hr][/hr]
[h2]🚀 Contents[/h2]
[list]
[*] [b]Relic AT Launcher & Relic AT Rockets[/b]: Heavy Old Empire shoulder-fired anti-tank weapon capable of defeating Armour Class 5 composite MBTs (Penetration 6, 350 direct vehicle damage, explosive blast impact).
[*] [b]Shops & Ancient Ruins[/b]: Sold at [i]Scraphouse[/i] (Black Desert City), high-tier crossbow/adventure shops (Black Scratch, Flats Lagoon, World's End), and found in ancient ruin tech stock.
[*] [b]13 Elite & Scout NPC Loadouts[/b]: Rare spawns among Tech Hunters, Watchbots, Upgraded Watchbots, Legion Scouts, Sniperbots, Skeleton Drifters, Noble/Elite Hunters, Reaver Blooded, Anti-Slaver Jonins, Samurai Captains, and Mercenary Captains.
[*] [b]Data-Driven [code]KMV_Weapons.ini[/code][/b]: Automatically discovered by [i]KMV Core[/i], allowing clean customization without recompiling the plugin.
[/list]
```

---

## 5. Steam Workshop Upload Checklist

Stage a clean 2K Lite release folder outside Kenshi first:
```powershell
python tools/build_mod.py --release --stage "release/workshop"
```
This outputs 4 verified Workshop folders inside `release/workshop/mods/` (automatically excluding `Military Vehicles - Sandbox Test`), alongside `< 1 MB` JPEG preview images in `release/workshop/covers/`.

Upload in **exact dependency order** using Kenshi's mod uploader (`kenshi_x64.exe` Launcher / Workshop Upload Tool or `steamcmd` / FCS):
1. **`KMV Core`** (`release/workshop/mods/KMV Core/`)
   - Cover image: `release/workshop/covers/cover_kmv_core.jpg` (< 1 MB)
   - Required Items: *None* (note `RE_Kenshi` in description)
   - Note the published Workshop ID.
2. **`Military Vehicles`** (`release/workshop/mods/Military Vehicles/`)
   - Cover image: `release/workshop/covers/cover_military_vehicles.jpg` (< 1 MB)
   - Gallery images (`release/workshop/gallery/military_vehicles/`, all 1920×1080 < 1 MB):
     - `01_fleet_catalog_4x4.jpg` (complete 16-unit catalog — also copied at `release/workshop/covers/showcase_fleet_4x4.jpg`)
     - `02_armor_firepower.jpg` (combined-arms armor, 125 mm smoothbore, 30 mm autocannons, ATGM, F8 menu)
     - `03_aviation_air_defense.jpg` (3D helicopter flight, 18-seat heavy lift, gunship arsenal, 8×8 Mobile SAM)
     - `04_artillery_ballistic.jpg` (animated hydraulic SRBM & 24×122 mm MLRS dusk strike)
     - `05_logistics_medic_keys.jpg` (12× Medical Carrier, logistics trucks, medevac heli, real 3D inventory Key & Ammo icons)
   - Required Items: Link **`KMV Core`**
   - Note the published Workshop ID.
3. **`Military Vehicles - NPC Factions`** (`release/workshop/mods/Military Vehicles - NPC Factions/`)
   - Cover image: `release/workshop/covers/cover_npc_factions.jpg` (< 1 MB)
   - Gallery images (`release/workshop/gallery/npc_factions/`, all 1920×1080 < 1 MB):
     - `01_faction_liveries_2k.jpg` (all 7 custom 2K faction & relic livery themes + pack summary)
     - `02_ashlands_skeleton_legion.jpg` (endgame Skeleton Legion MBTs, Mobile SAM & Strike Gunship in the Ashlands)
     - `03_ruin_relics_restoration.jpg` (split-screen before/after: corroded Ruin Relic → repaired >= 95% & claimed factory paint restoration)
     - `04_great_desert_warfare.jpg` (living-world United Cities convoy clash vs Anti-Slavers & Reavers)
   - Required Items: Link **`KMV Core`** AND **`Military Vehicles`**
4. **`KMV - Modern Armory`** (`release/workshop/mods/KMV - Modern Armory/`)
   - Cover image: `release/workshop/covers/cover_modern_armory.jpg` (< 1 MB)
   - Required Items: Link **`KMV Core`** ONLY (do **not** require `Military Vehicles`)
