# Relic Military Vehicles for Kenshi (KMV) — Drivable Ground Vehicles, Artillery & Flying Helicopters

<p align="center">
  <img src="covers/cover_military_vehicles.jpg" alt="Relic Military Vehicles for Kenshi" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kenshi-1.0.65%2B%20(x64)-e39d66?style=for-the-badge" alt="Kenshi 1.0.65+" />
  <img src="https://img.shields.io/badge/Engine-RE__Kenshi%20Native%20C%2B%2B-3a6b8c?style=for-the-badge" alt="RE_Kenshi Native C++" />
  <img src="https://img.shields.io/badge/Vehicles-16%20Ground%2C%20Artillery%20%26%20Air-5b7a44?style=for-the-badge" alt="16 Vehicles" />
  <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3857995025"><img src="https://img.shields.io/badge/Steam%20Workshop-Full%20Collection-1b2838?style=for-the-badge&logo=steam" alt="Steam Workshop Collection" /></a>
  <a href="https://www.nexusmods.com/kenshi/mods/2349"><img src="https://img.shields.io/badge/Nexus%20Mods-%232349-da8e35?style=for-the-badge" alt="Nexus Mods" /></a>
  <img src="https://img.shields.io/badge/License-GPLv3-444444?style=for-the-badge" alt="GPLv3" />
</p>

**The first mod adding real drivable ground vehicles, artillery, and flying helicopters to Kenshi.**

Built as a lore-inspired take on surviving Old Empire war machines recovered from buried armouries across the continent. Powered by a custom native C++ **RE_Kenshi** plugin (`KMV_Vehicles.dll`), with real wheeled and tracked steering physics, crew boarding with weather protection, 3D helicopter flight, 360° turrets, ballistic artillery, 3D sound, city obstacle avoidance, direct WASD driving, and an in-game `F8` menu.

> ### Official Download Mirrors ([Steam 1-Click Collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3857995025) | [Nexus Mods #2349](https://www.nexusmods.com/kenshi/mods/2349) | [GitHub v1.0.0](https://github.com/Arturito-Romana/kenshi-military-vehicles/releases/latest))
> | Package | Steam Workshop | GitHub Release Archive | Contents | Size |
> | :--- | :---: | :--- | :--- | :---: |
> | **`KMV Core` *(Required)*** | [**Subscribe (#3856917363)**](https://steamcommunity.com/sharedfiles/filedetails/?id=3856917363) | [`KMV_Core_Engine.zip`](https://github.com/Arturito-Romana/kenshi-military-vehicles/releases/download/v1.0.0/KMV_Core_Engine.zip) | Native C++ `KMV_Vehicles.dll`, `RE_Kenshi.json`, `KMV_Vehicles.ini`, 3D audio, particles & `F8` UI | ~8 MiB |
> | **`Relic Military Vehicles`** | [**Subscribe (#3856921673)**](https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673) | [`Military_Vehicles_Player_Pack.zip`](https://github.com/Arturito-Romana/kenshi-military-vehicles/releases/download/v1.0.0/Military_Vehicles_Player_Pack.zip) | All 16 drivable vehicles, 2K textures, keys, ammo, crafting bench, research & 6 Relic Brokers | ~219 MiB |
> | **`NPC Factions & Ruin Relics`** | [**Subscribe (#3856925390)**](https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390) | [`Military_Vehicles_NPC_Factions.zip`](https://github.com/Arturito-Romana/kenshi-military-vehicles/releases/download/v1.0.0/Military_Vehicles_NPC_Factions.zip) | 45 mechanized NPC squads (14 factions), 11 dynamic ruin caches & 54 custom 2K skins (7 themes) | ~288 MiB |
> | **Workshop Media Pack** | — | [`Workshop_Covers_and_Gallery.zip`](https://github.com/Arturito-Romana/kenshi-military-vehicles/releases/download/v1.0.0/Workshop_Covers_and_Gallery.zip) | All `1920×1080` (`< 1 MB`) Workshop covers, gallery screenshots & `WORKSHOP.md` | ~4 MiB |

---

## Core Features

- **True Vehicle Physics:** Ackermann wheeled steering, multi-point turns, tracked neutral pivot steering, terrain slope alignment, water depth & amphibious IFV swimming, plus city obstacle bypass and oncoming NPC yield.
- **Full 3D Helicopter Flight:** Real takeoff, hover, banking, pitch-forward cruise, altitude control (`Shift` / `K`), smooth landing, and autonomous NPC helicopter escorts.
- **Independent Weapons & Ballistics:** 360° slewing turrets, 125 mm smoothbore cannons, 30 mm autocannons, ATGM rails, Hydra-70 rocket pods, proximity-fuzed Mobile SAMs, 24×122 mm MLRS saturation salvos, and a hydraulic tactical Ballistic Launcher (`96 m` blast radius).
- **Direct WASD Driving & Combat:** Native **`V`** Direct Drive mode (fully synced with `WASDCombatPlugin` when installed) with 1st/3rd-person crosshair aiming (`X`).
- **Survival & Field Support:** Fuel consumption, Skeleton Repair Kit maintenance, `12×` accelerated healing inside the 8-stretcher Medical Carrier, weather-sealed crew compartments, and large armored cargo holds.
- **In-Game `F8` Settings & Recovery Menu:** Live rebinding of all 12 hotkeys, 15 real-time gameplay toggles (including Friendly Fire & Fuel), audio volume, helicopter cruise altitude, and one-click `Unstuck Vehicle`.
- **Overhaul-Safe Modular Design:** Zero vanilla town or ruin record edits — fully compatible with **Genesis**, **UWE**, and **Reactive World**, and safe to install mid-save without importing.

---

## Required Dependencies (Install First)

Before installing these packages, make sure you have:

1. **Kenshi `1.0.65+`** (Steam 64-bit).
2. **`RE_Kenshi >= 0.3.5`** — native plugin loader ([Nexus Mods #847](https://www.nexusmods.com/kenshi/mods/847) or GitHub).
3. **Microsoft Visual C++ 2010 SP1 Redistributable (`x64`)** — required by the native C++ plugin runtime.
4. **`KMV Core`** (`KMV_Core_Engine.zip` — included in [**Releases**](https://github.com/Arturito-Romana/kenshi-military-vehicles/releases/latest)) — required shared engine package providing `KMV_Vehicles.dll`, spatial 3D audio, particle effects, and the `F8` settings menu.

---

## Quick Installation & Load Order

1. Install **RE_Kenshi >= 0.3.5** and **Visual C++ 2010 SP1 (x64)** first.
2. **Steam Workshop (easiest):** Subscribe to the [**1-Click Full Collection**](https://steamcommunity.com/sharedfiles/filedetails/?id=3857995025) (or individually: [**KMV Core**](https://steamcommunity.com/sharedfiles/filedetails/?id=3856917363), [**Relic Military Vehicles**](https://steamcommunity.com/sharedfiles/filedetails/?id=3856921673), and optionally [**NPC Factions & Ruin Relics**](https://steamcommunity.com/sharedfiles/filedetails/?id=3856925390)), or install via [**Nexus Mods (#2349)**](https://www.nexusmods.com/kenshi/mods/2349) with Vortex. Enable them in the Kenshi Launcher (`KMV_Vehicles.dll` auto-loads via `RE_Kenshi.json` — no manual DLL copying needed).
3. **Or Manual GitHub Install:** Download **`KMV_Core_Engine.zip`** (required) plus the desired content package(s) from [**Releases**](https://github.com/Arturito-Romana/kenshi-military-vehicles/releases/latest) and extract each ZIP **directly into `<Kenshi>/mods/`**, so the paths look like:
   - `<Kenshi>/mods/KMV Core/KMV Core.mod` *(plus `KMV_Vehicles.dll` & `RE_Kenshi.json`)*
   - `<Kenshi>/mods/Military Vehicles/Military Vehicles.mod`
   - `<Kenshi>/mods/Military Vehicles - NPC Factions/Military Vehicles - NPC Factions.mod`
4. Enable the mods in the Kenshi Launcher (or `data/mods.cfg`) in this exact dependency order:

```text
# 1. Base game & major overhauls
gamedata.base
Newwworld.mod
Dialogue.mod
rebirth.mod
# Genesis.mod / Reactive World.mod (if used)

# 2. KMV Core Engine (Required)
KMV Core.mod

# 3. Content Packages
Military Vehicles.mod
Military Vehicles - NPC Factions.mod   # Optional world & factions addon
KMV - Modern Armory.mod                # Optional standalone AT weapons addon
```

---

## Quick-Start Controls & Gameplay Guide

| Key | Action |
| :---: | :--- |
| **`F8`** (or **`[KMV]`** HUD button) | Open in-game **Settings, Hotkey & Unstuck Menu** (rebind any key live) |
| **Right-Click `Vehicle Key`** | Deploy a vehicle from inventory (outdoors on open ground) |
| **`G`** | **Board / Dismount** selected squad into/out of a vehicle (or claim a repaired ruin relic) |
| **`X`** | **Fire** main cannon, autocannon, rockets, SAM, or ballistic missile |
| **`Z`** | **Helicopter Takeoff / Landing** toggle |
| **`V`** | **Direct WASD Drive** toggle (`W/A/S/D` steer, pitch & throttle) |
| **`Shift` / `K`** | **Helicopter Climb / Descend** |

### How to Obtain Vehicles In-Game
- **Buy Ready Keys & Maps:** Visit a **Relic Vehicle Broker** in 6 neutral town bars — *Black Desert City*, *World's End*, *Flats Lagoon*, *Black Scratch*, *Waystation*, and *Spring*.
- **Research & Craft:** Unlock *Old Empire Vehicle Assembly*, build a **Vehicle Assembly Bench**, and fabricate keys & ordnance at your outpost.
- **Salvage Ancient Ruins (NPC Factions Addon):** Buy the *Old Empire Vehicle Cache Map* to locate 11 dynamically spawned 3-tier ruin caches; repair derelicts with Skeleton Repair Kits (`>= 95%`) and press **`G`** to claim them and restore factory paint!

> **Tip for `WASDCombatPlugin` users:** `WASDCombatPlugin` defaults (`G`/`X`/`Z`) overlap with KMV. Rebind either KMV via `F8` or set `SelectControl=N`, `SpeedCycle=L`, `ManualAttack=O` in `WASDCombatPlugin.ini` (KMV also checks for overlaps at startup).

---

## Package 1: `Military Vehicles` (Player Pack)

All **16 drivable ground, artillery & air units** with clean player-first world integration (zero vanilla NPC or ruin edits):

![Complete 16-Unit Fleet](gallery/military_vehicles/01_fleet_catalog_4x4.jpg)

| Armored Assault & Direct Fire | True 3D Flight & Air Defense |
| :---: | :---: |
| ![Armored Assault](gallery/military_vehicles/02_armor_firepower.jpg) | ![Aviation & Air Defense](gallery/military_vehicles/03_aviation_air_defense.jpg) |
| **Heavy Artillery & Ballistic Strike** | **Field Hospital, Logistics & Real 3D Keys/Ammo** |
| ![Artillery & SRBM](gallery/military_vehicles/04_artillery_ballistic.jpg) | ![Logistics & Keys](gallery/military_vehicles/05_logistics_medic_keys.jpg) |

---

## Package 2: `Military Vehicles - NPC Factions` (Optional World Addon)

<p align="center">
  <img src="covers/cover_npc_factions.jpg" alt="Military Vehicles - NPC Factions & Ruin Relics" width="100%" />
</p>

Expands the Kenshi world with **45 mechanized NPC squads (14 factions)**, **11 dynamic ruin relic sites**, and **54 self-contained 2K faction & relic liveries across 7 themes**:
- **Commercial, Hunters & Mercenaries:** Traders Guild, Slave Traders, Cannibal Hunters, Mercenary Guild, and Tech Hunters (trucks, MG jeeps, medical carriers, light/wheeled armor & utility helicopters).
- **Regional Powers, Raiders & Rebels:** United Cities patrols & Elite Hunters (up to Classic Tanks, Mobile SAMs & Utility Helis), Reavers, Anti-Slavers (new metallic steel theme), Rebel Swordsmen, Skeleton/Skin Bandits, Floodlands Skeletons, and Venge Thrall Masters.
- **Ashlands Endgame:** **Skeleton Legion** is the sole NPC faction deploying modern composite **Main Battle Tanks** and **Strike Helicopters** — while Holy Nation, Shek Kingdom, Hives, Nomads, Swampers, and starting bandits remain vehicle-free for lore balance.

| 7 Custom 2K Faction & Relic Liveries | Ashlands Armored Legion |
| :---: | :---: |
| ![7 Faction Liveries](gallery/npc_factions/01_faction_liveries_2k.jpg) | ![Ashlands Legion](gallery/npc_factions/02_ashlands_skeleton_legion.jpg) |
| **Ruin Relics Salvage & Restoration** | **Living World Armored Warfare** |
| ![Ruin Relics Restoration](gallery/npc_factions/03_ruin_relics_restoration.jpg) | ![Great Desert Warfare](gallery/npc_factions/04_great_desert_warfare.jpg) |

---

## Documentation & License

- Full Steam Workshop BBCode descriptions & upload checklist: [`WORKSHOP.md`](WORKSHOP.md)
- License: **GNU General Public License v3.0 (GPLv3)** — see [`LICENSE`](LICENSE)

---

## Support the Project / Поддержать разработку

If you enjoy driving tanks, flying helicopters, and waging mechanized warfare across Kenshi, you can support ongoing development of new vehicles, native C++ engine features, and free expansions on **Boosty**:

<p align="center">
  <a href="https://boosty.to/pedropistoletto/donate" target="_blank">
    <img src="covers/support_boosty_banner.png" alt="Support Military Vehicles for Kenshi on Boosty — https://boosty.to/pedropistoletto/donate" width="100%" />
  </a>
</p>
