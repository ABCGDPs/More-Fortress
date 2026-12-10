**Warzone 2100 Mod: More Fortress**

Adds 18 new Fortress defenses, 1 large wall, 1 ATGM emplacement, and 1 new tank weapon to skirmish and multiplayer.

## Installation

1. Copy this folder (or its `.wz` pack) into your Warzone 2100 mods folder:
   `mods/<version>/multiplay`
2. Enable the mod when hosting a multiplay or skirmish game.

## New structures

All fortresses join onto walls. All but the Wide-Spectrum Sensor and Repair fortresses come with
their own gun. Most are 2x2; the 3x3 fortresses (3x3 Cannon Fortress, 3x3 Mass Driver Fortress, 3x3 Particle Gun Fortress, 3x3 M1299 Hellstorm) are the exception.
The Large Wall is a gunless 2x2 block.

MRT = Minimum Research Time from `research_time.py` (clean No Bases start,
1 fully-moduled lab, power cost ignored). Blocks below ordered by ascending MRT.

Large Rocket Pod Fortress:

![Large Rocket Pod Fortress](Pictures/LRP_FORT.png)

- List of Required Researches:
  - Mini-Rocket Pod (`R-Wpn-Rocket05-MiniPod`)
  - Improved Hardcrete Mk3 (`R-Defense-WallUpgrade03`)
  - HE Rockets Mk3 (`R-Wpn-Rocket-Damage03`)
- MRT: 11:23
- Build Power: 900
- Build Points: 1000
- Weapon:
- Name: Large-Rocket-Pod
- Range: 1-10 tiles
- ROF: 171/min
- Damage: 40 (114.3/s)
- Salvo: 20 Rounds
- Salvo Damage: 800
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No
- Note: can also shoot aircraft

ATGM Emplacement:

![ATGM Emplacement](Pictures/ATGM_Emplacement.png)

- List of Required Researches:
  - Anti-Tank Guided Missile (ATGM) (`R-Wpn-Rocket-ATGM`)
- MRT: 13:22
- Build Power: 250
- Build Points: 400
- Weapon:
- Name: ATGM
- Range: 5-18 tiles
- ROF: 10.9/min
- Damage: 105 (19.1/s)
- Salvo: 4 Rounds
- Salvo Damage: 420
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No

Flamer Fortress:

![Flamer Fortress](Pictures/FLAM_FORT.png)

- List of Required Researches:
  - Heavy Flamer - Inferno (`R-Wpn-Flame2`)
  - Improved Hardcrete Mk3 (`R-Defense-WallUpgrade03`)
- MRT: 15:14
- Build Power: 800
- Build Points: 1000
- Weapon:
- Name: Flamer Fortress
- Range: 0.5-9 tiles
- ROF: 30/min
- Damage: 63 (31.5/s)
- Damage Type: Heat
- Damage Mod: Flamer
- Splash: 1.5 tiles
- Radius Damage: 40 damage / 1.5 Tiles
- Burn: 1.5 tiles for 5 seconds
- Burn Damage: 28 damage

Assault Gun Fortress:

![Assault Gun Fortress](Pictures/AG_FORT.png)

- List of Required Researches:
  - Assault Gun (`R-Wpn-MG4`)
  - Improved Hardcrete Mk3 (`R-Defense-WallUpgrade03`)
- MRT: 16:04
- Build Power: 750
- Build Points: 1000
- Weapon:
- Name: Assault Gun Fortress
- Range: 11 tiles
- ROF: 120/min
- Damage: 75 (150.0/s)
- Damage Type: Kinetic
- Damage Mod: Anti-Personnel
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No
- Note: can also shoot aircraft

Large Wall:

![Large Wall](Pictures/L_Wall.png)

- List of Required Researches:
  - Supercrete Mk2 (`R-Defense-WallUpgrade05`)
- MRT: 19:53
- Build Power: 100
- Build Points: 650
- Weapon: none (gunless wall block)

Large Sunburst Array Fortress:

- List of Required Researches:
  - Sunburst AA Rocket Array (`R-Wpn-Sunburst`)
  - Supercrete Mk2 (`R-Defense-WallUpgrade05`)
- MRT: 21:14
- Build Power: 1250
- Build Points: 2000
- Weapon:
- Name: Large Sunburst Array
- Range: 1-17 tiles
- ROF: 171/min
- Damage: 110 (314.3/s)
- Salvo: 36 Rounds
- Salvo Damage: 3960
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: 1.5 tiles
- Radius Damage: 50 damage / 1.5 Tiles
- Burn: no
- Burn Damage: No
- Note: targets aircraft only
- Note: triple-size turret, stock rockets at double speed

Mortar Fortress:

![Mortar Fortress](Pictures/Mort_FORT.png)

- List of Required Researches:
  - Supercrete Mk2 (`R-Defense-WallUpgrade05`)
  - HEAP Mortar Shells (`R-Wpn-Mortar-Damage04`)
- MRT: 21:42
- Build Power: 1000
- Build Points: 2000
- Weapon:
- Name: Mortar Fortress
- Range: 5-22 tiles
- ROF: 6.7/min
- Damage: 350 (38.9/s)
- Damage Type: Kinetic
- Damage Mod: Artillery Round
- Splash: 2 tiles
- Radius Damage: 175 damage / 2 Tiles
- Burn: no
- Burn Damage: No
- Note: Radar-Assisted Mortar Targeting (`R-Wpn-Mortar-Acc04`) adds another 10% accuracy after Target Acquisition shells

ATGM Array Fortress:

- List of Required Researches:
  - Anti-Tank Guided Missile (ATGM) (`R-Wpn-Rocket-ATGM`)
  - HESH Rocket Warhead Mk2 (`R-Wpn-Rocket-Damage08`)
  - Thermal Imaging Rockets (`R-Wpn-RocketSlow-Accuracy02`)
  - Supercrete Mk2 (`R-Defense-WallUpgrade05`)
- MRT: 26:38
- Build Power: 1250
- Build Points: 2000
- Weapon:
- Name: ATGM Fortress
- Range: 5-30 tiles
- ROF: 7.5/min
- Damage: 280 (35.0/s)
- Salvo: 4 Rounds
- Salvo Damage: 1120
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No

AA Flak Fortress:

![AA Flak Fortress](Pictures/AA_FLAK_FORT.png)

- List of Required Researches:
  - AA Tornado Flak Cannon (`R-Wpn-AAGun02`)
  - Supercrete Mk2 (`R-Defense-WallUpgrade05`)
- MRT: 27:14
- Build Power: 1200
- Build Points: 2000
- Weapon:
- Name: AA Flak Fortress
- Range: 20 tiles
- ROF: 41.4/min
- Damage: 250 (172.4/s)
- Salvo: 4 Rounds
- Salvo Damage: 1000
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: 5 tiles
- Radius Damage: 180 damage / 5 Tiles
- Burn: no
- Burn Damage: No
- Note: targets aircraft only

Laser Fortress:

![Laser Fortress](Pictures/LAS_FORT.png)

- List of Required Researches:
  - Pulse Laser (`R-Wpn-Laser02`)
  - Plascrete Mk2 (`R-Defense-WallUpgrade08`)
- MRT: 40:24
- Build Power: 1300
- Build Points: 2000
- Weapon:
- Name: Laser Fortress
- Range: 20 tiles
- ROF: 50/min
- Damage: 225 (187.5/s)
- Salvo: 6 Rounds
- Salvo Damage: 1350
- Damage Type: Heat
- Damage Mod: Anti-Personnel
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No
- Note: can also shoot aircraft

3x3 Cannon Fortress (concept test):

![3x3 Cannon Fortress](Pictures/3x3Can_FORT.png)

- List of Required Researches:
  - Cannon Fortress (`R-Defense-Super-Cannon`)
  - Plascrete Mk2 (`R-Defense-WallUpgrade08`)
  - HVAPFSDS Cannon Rounds Mk3 (`R-Wpn-Cannon-Damage09`)
  - Cannon Autoloader Mk3 (`R-Wpn-Cannon-ROF03`)
- MRT: 40:24
- Build Power: 2000
- Build Points: 4000
- Weapon:
- Name: 3x3 Cannon Fortress
- Range: 15 tiles
- ROF: 4.8/min
- Damage: 560 (44.8/s)
- Damage Type: Kinetic
- Damage Mod: All Rounder
- Splash: 3 tiles
- Radius Damage: 370 damage / 3 Tiles
- Burn: no
- Burn Damage: No

Repair Fortress:

- List of Required Researches:
  - Advanced Repair Facility (`R-Struc-RprFac-Upgrade06`)
  - Plascrete Mk2 (`R-Defense-WallUpgrade08`)
- MRT: 40:24
- Build Power: 900
- Build Points: 2000
- Weapon: none (repair facility, limited to 1 per player)

M1299 Howitzer Fortress:

![M1299 Howitzer Fortress](Pictures/H_FORT.png)

- List of Required Researches:
  - HEAP Howitzer Shells (`R-Wpn-Howitzer-Damage04`)
  - Plascrete Mk2 (`R-Defense-WallUpgrade08`)
- MRT: 42:22
- Build Power: 2250
- Build Points: 2000
- Weapon:
- Name: M1299 Howitzer
- Range: 5-80 tiles
- ROF: 2.4/min
- Damage: 1400 (56.0/s)
- Damage Type: Kinetic
- Damage Mod: Artillery Round
- Splash: 3 tiles
- Radius Damage: 1400 damage / 3 Tiles
- Burn: no
- Burn Damage: No

Wide-Spectrum Sensor Fortress:

![Wide-Spectrum Sensor Fortress](Pictures/WideSpec_FORT.png)

- List of Required Researches:
  - Wide Spectrum Sensor Tower (`R-Sys-Sensor-WSTower`)
  - Plascrete Mk2 (`R-Defense-WallUpgrade08`)
- MRT: 42:22
- Build Power: 2000
- Build Points: 4000
- Weapon: none (unarmed sensor, 26.5 tile range, limited to 3 per player)

Plasma Cannon Fortress:

![Plasma Cannon Fortress](Pictures/PC_FORT.png)

- List of Required Researches:
  - Plasma Cannon (`R-Wpn-PlasmaCannon`)
  - Cannon Fortress (`R-Defense-Super-Cannon`)
  - Plascrete Mk3 (`R-Defense-WallUpgrade09`)
- MRT: 48:29
- Build Power: 2800
- Build Points: 2500
- Weapon:
- Name: Plasma Cannon Fortress
- Range: 5-15 tiles
- ROF: 1.5/min
- Damage: 2000 (50.0/s)
- Damage Type: Heat
- Damage Mod: All Rounder
- Splash: 4 tiles
- Radius Damage: 2000 damage / 4 Tiles
- Burn: no
- Burn Damage: No

Nexus Link Fortress:

![Nexus Link Fortress](Pictures/NLINK_FORT.png)

- List of Required Researches:
  - Nexus Link Turret (`R-Sys-SpyTurret`)
  - Plasteel (`R-Defense-WallUpgrade10`)
- MRT: 54:02
- Build Power: 5000
- Build Points: 4000
- Weapon:
- Name: Nexus Link Fortress
- Range: 17.5 tiles
- ROF: 600/min
- Damage: 20 (200.0/s)
- Damage Type: Heat
- Damage Mod: Anti-Personnel
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No
- Limit: 1 per player (`userLimits`)

Super RIM-116 AA Fortress:

![Super RIM-116 AA Fortress](Pictures/RIM116_FORT.png)

- List of Required Researches:
  - Avenger SAM (`R-Wpn-Missile-LtSAM`)
  - Plasteel (`R-Defense-WallUpgrade10`)
  - Advanced Missile Allocation System Mk3 (`R-Wpn-Missile-ROF03`)
  - Sensor Upgrade Mk3 (`R-Sys-Sensor-Upgrade03`)
- MRT: 59:45
- Build Power: 2250
- Build Points: 2000
- Weapon:
- Name: RIM-116 AA Missile
- Range: 1-32 tiles
- ROF: 37.5/min
- Damage: 550 (343.8/s)
- Salvo: 20 Rounds
- Salvo Damage: 11000
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: 0.5 tiles
- Radius Damage: 100 damage / 0.5 Tiles
- Burn: no
- Burn Damage: No
- Note: targets aircraft only

3x3 Particle Gun Fortress:

- List of Required Researches:
  - Laser Fortress (`R-Defense-Super-Laser`)
  - Particle Gun (`R-Wpn-ParticleGun`)
  - Hi-Energy Laser Emitter Mk3 (`R-Wpn-Energy-Damage03`)
  - Ultra-High Performance Concrete (`R-Defense-WallUpgrade13`)
- MRT: 1:24:10
- Build Power: 3600
- Build Points: 4000
- Weapon:
- Name: Particle Gun Fortress
- Range: 30 tiles
- ROF: 2.5/min
- Damage: 6000 (250.0/s)
- Damage Type: Heat
- Damage Mod: All Rounder
- Splash: 2.5 tiles
- Radius Damage: 900 damage / 2.5 Tiles
- Burn: no
- Burn Damage: No

3x3 Mass Driver Fortress:

- List of Required Researches:
  - Mass Driver Fortress (`R-Defense-MassDriver`)
  - Ultra-High Performance Concrete (`R-Defense-WallUpgrade13`)
- MRT: 1:26:26
- Build Power: 3800
- Build Points: 4000
- Weapon:
- Name: 3x3 Mass Driver
- Range: 20 tiles
- ROF: 4/min
- Damage: 2700 (180.0/s)
- Damage Type: Kinetic
- Damage Mod: All Rounder
- Splash: 3 tiles
- Radius Damage: 900 damage / 3 Tiles
- Burn: no
- Burn Damage: No

3x3 M1299 Hellstorm:

- List of Required Researches:
  - Laser Fortress (`R-Defense-Super-Laser`)
  - Rotary Howitzer - Hellstorm (`R-Wpn-Howitzer03-Rot`)
  - Howitzer Fast Loader (`R-Wpn-Howitzer-ROF04`)
  - Ultra-High Performance Concrete (`R-Defense-WallUpgrade13`)
- MRT: 1:26:26
- Build Power: 4500
- Build Points: 4000
- Weapon:
- Name: 3x3 M1299 Hellstorm
- Range: 5-86 tiles
- ROF: 3.6/min
- Damage: 1500 (90.0/s)
- Salvo: 3 Rounds
- Salvo Damage: 4500
- Damage Type: Heat
- Damage Mod: Artillery Round
- Splash: 2 tiles
- Radius Damage: 1500 damage / 2 Tiles
- Burn: 3 tiles for 6 seconds
- Burn Damage: 130 damage

## Research upgrades

Ultra-High Performance Concrete, Carbon-Fibre Reinforced Concrete and
Self-Healing Nano-Concrete:
- Three final wall upgrades, researched in order after "Plasteel Mk3"
  (`R-Defense-WallUpgrade12`), each adding 100% hit points to every wall,
  bunker and fortress on top of the twelve base wall tiers
- Together they add 300%, turning a Laser, RIM-116 or M1299 Howitzer
  Fortress from 3200 hit points into 24320, and every 3x3 fortress from
  4800 into 36480
- Brutally expensive: 65535 research points and 4500 research power each,
  the most expensive research in the game, for 196605 research points and
  13500 research power to get all three
- They add hit points only, so armour still comes from the Plasteel tiers

## New weapon

Anti-Tank Guided Missile Launcher:
- A designable turret for your own tank designs
- List of Required Researches:
  - Lancer AT Rocket (`R-Wpn-Rocket01-LtAT`)
- Build Power: 250
- Build Points: 1500
- Weapon:
- Name: ATGM
- Range: 5-18 tiles
- ROF: 10.9/min
- Damage: 105 (19.1/s)
- Salvo: 4 Rounds
- Salvo Damage: 420
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No
- MRT: 12:34
