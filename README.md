# Water Drain Tools

**Mod ID:** `water-drain-tools`  
**Version:** 1.0.0  
**Minecraft:** 1.21.11  
**Loader:** Fabric Loader ≥ 0.19.5  
**Java:** 21+  
**Fabric API:** 0.141.6+1.21.11  
**License:** CC0-1.0  

> Custom Fabric mod made for Kingslet's video. Adds an **Area Pickaxe**, a **water event system**, and a **shopkeeper**, designed to work with **[Flowing Fluids](https://www.curseforge.com/minecraft/mc-mods/flowing-fluids)**.

**Requires:** [Flowing Fluids](https://www.curseforge.com/minecraft/mc-mods/flowing-fluids/files/all?page=1&pageSize=20&gameVersionTypeId=4&showAlphaFiles=hide)

---

## Table of Contents

- [Required Dependency](#required-dependency)
- [Features](#features)
- [Installation](#installation)
- [Commands](#commands)
- [How to Use](#how-to-use)
- [Area Pickaxe](#area-pickaxe)
- [Villager Trades](#villager-trades)
- [Data Components](#data-components)
- [Setup for Developers](#setup-for-developers)
- [Project Structure](#project-structure)
- [Known Limitations](#known-limitations)

---

## Required Dependency

| Mod | Link | Why |
|-----|------|-----|
| **Flowing Fluids** | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/flowing-fluids) | Makes water finite so the water event / draining gameplay works properly |

Also needs **Fabric API** for 1.21.11.

---

## Features

| Feature | Description |
|--------|-------------|
| **Area Pickaxe** | Mines a rectangular plane (default 3×3, max 15×15) |
| **Water Event system** | Set two positions, then start leveled water events (`/waterevent`) |
| **Shopkeeper** | Spawn a shopkeeper NPC at your location (`/shopkeeper create`) |
| **Toolsmith trade** | Novice Toolsmith sells the Area Pickaxe for 3 iron ingots |
| **Configurable pickaxe size** | `mining_width` / `mining_height` data components |

---

## Installation

1. Install Fabric Loader for **Minecraft 1.21.11**
2. Put in `mods` folder:
   - Fabric API (1.21.11)
   - [Flowing Fluids](https://www.curseforge.com/minecraft/mc-mods/flowing-fluids) (Fabric)
   - `water-drain-tools-1.0.0.jar`
3. Launch

---

## Commands

All commands require **Game Master** permission (OP level for commands).

### `/waterevent` — Water Event

Controls the water event system: set the area, start levels, end the event.

#### Set positions

Stand where you want each corner and run:

```mcfunction
/waterevent set pos1
/waterevent set pos2
```

| Command | What it does |
|---------|--------------|
| `/waterevent set pos1` | Sets **Position 1** to your current block position |
| `/waterevent set pos2` | Sets **Position 2** to your current block position |

Chat feedback: `Position 1 set!` / `Position 2 set!`

#### Start event

```mcfunction
/waterevent start
/waterevent start <level>
```

| Command | What it does |
|---------|--------------|
| `/waterevent start` | Starts **preparing** the event (uses `WaterEventManager.startPreparing`) |
| `/waterevent start lvl1` or `/waterevent start 1` | Starts **Level 1** (normal) |
| `/waterevent start lvl2` or `/waterevent start 2` | Starts **Level 2** (normal) |
| `/waterevent start lvl3` or `/waterevent start 3` | Starts **Level 3** (normal) |
| `/waterevent start dirlvl1` | Starts **Level 1** in **direct** mode |
| `/waterevent start dirlvl2` | Starts **Level 2** in **direct** mode |
| `/waterevent start dirlvl3` | Starts **Level 3** in **direct** mode |

- **Normal** (`lvl1` / `1`, etc.) → `startLevel(world, level, false)`
- **Direct** (`dirlvl1`, etc.) → `startLevel(world, level, true)`

#### End event

```mcfunction
/waterevent end
```

Stops / ends the current water event.

---

### `/shopkeeper` — Shopkeeper

```mcfunction
/shopkeeper create
```

| Command | What it does |
|---------|--------------|
| `/shopkeeper create` | Spawns a shopkeeper at the executing player’s location |

---

### Full command list (quick reference)

```mcfunction
# Water event – positions
/waterevent set pos1
/waterevent set pos2

# Water event – start
/waterevent start
/waterevent start 1
/waterevent start 2
/waterevent start 3
/waterevent start lvl1
/waterevent start lvl2
/waterevent start lvl3
/waterevent start dirlvl1
/waterevent start dirlvl2
/waterevent start dirlvl3

# Water event – end
/waterevent end

# Shopkeeper
/shopkeeper create
```

---

## How to Use

### Typical water event setup

1. Stand at the first corner of the area →  
   `/waterevent set pos1`
2. Stand at the opposite corner →  
   `/waterevent set pos2`
3. Start preparing or a level:  
   `/waterevent start`  
   or  
   `/waterevent start lvl1`
4. When finished:  
   `/waterevent end`

### Shopkeeper

1. Stand where you want the NPC  
2. Run:  
   `/shopkeeper create`

### Area Pickaxe (draining / digging)

1. Get the pickaxe (creative, Toolsmith trade, or `/give @s water-drain-tools:area_pickaxe`)
2. Optional custom size:  
   `/give @s water-drain-tools:area_pickaxe[water-drain-tools:mining_width=5,water-drain-tools:mining_height=3]`
3. Mine blocks — it breaks a plane perpendicular to your look direction  
4. With **Flowing Fluids** installed, water can drain through the channels you dig

---

## Area Pickaxe

| Property | Value |
|----------|-------|
| ID | `water-drain-tools:area_pickaxe` |
| Material | Iron |
| Default size | 3 × 3 |
| Max size | 15 × 15 |
| Creative tab | Tools & Utilities |

- Mining plane is perpendicular to look direction  
- Skips air, unbreakable blocks, wrong-tool blocks  
- 1 durability per extra block  

---

## Villager Trades

**Toolsmith – Level 1**

| Cost | Result | Max uses | XP |
|------|--------|----------|-----|
| 3× Iron Ingot | Area Pickaxe | 5 | 10 |

---

## Data Components

| Component | Default | Range |
|-----------|---------|-------|
| `water-drain-tools:mining_width` | 3 | 1–15 |
| `water-drain-tools:mining_height` | 3 | 1–15 |

---

## Setup for Developers

```bash
./gradlew genSources
./gradlew runClient
./gradlew runServer
./gradlew build
```

Jar: `build/libs/water-drain-tools-1.0.0.jar`

Command classes (from the extra sources):

- `com.king.drainhelper.command.WaterEventCommand`
- `com.king.drainhelper.command.ShopkeeperCommand`

These register:

- `/waterevent` → `WaterEventManager` (pos1, pos2, start, levels, end)
- `/shopkeeper` → `ShopkeeperManager.createShopkeeper`

Related managers (not in the original zip, but referenced by the commands):

- `com.king.drainhelper.event.WaterEventManager`
- `com.king.drainhelper.shop.ShopkeeperManager`

---

## Project Structure

```
com.king.drainhelper/
├── WaterDrainTools.java              # Main entrypoint
├── command/
│   ├── WaterEventCommand.java        # /waterevent
│   └── ShopkeeperCommand.java        # /shopkeeper
├── event/
│   └── WaterEventManager.java        # Positions + levels + start/end
├── shop/
│   └── ShopkeeperManager.java        # createShopkeeper
├── item/
│   ├── AreaPickaxeItem.java
│   ├── ModItems.java
│   └── ModComponents.java
└── village/
    └── ModTrades.java
```

---

## Known Limitations

1. Original template zip did not include the command / manager classes — they were provided separately.
2. No pickaxe config GUI yet (right-click is unused).
3. No crafting recipe for the Area Pickaxe.
4. Update `fabric.mod.json` author/description before publishing.
5. Consider adding Flowing Fluids to `depends` in `fabric.mod.json`.

---

## Links

- Flowing Fluids: https://www.curseforge.com/minecraft/mc-mods/flowing-fluids  
- Flowing Fluids files: https://www.curseforge.com/minecraft/mc-mods/flowing-fluids/files/all?page=1&pageSize=20&gameVersionTypeId=4&showAlphaFiles=hide  
- Fabric API: https://modrinth.com/mod/fabric-api  
