
# Water Drain Tools

**Mod ID:** `water-drain-tools`  
**Version:** 1.0.0  
**Minecraft:** 1.21.11  
**Loader:** Fabric Loader ≥ 0.19.5  
**Java:** 21+  
**Fabric API:** 0.141.6+1.21.11  
**License:** CC0-1.0  

> Custom Fabric mod originally made for Kingslet's video. Adds a configurable area-mining pickaxe and a villager trade for it.

---

## Table of Contents

- [Features](#features)
- [Items](#items)
- [Villager Trades](#villager-trades)
- [Data Components](#data-components)
- [Technical Overview](#technical-overview)
- [Project Structure](#project-structure)
- [How the Area Pickaxe Works](#how-the-area-pickaxe-works)
- [Build & Run](#build--run)
- [Dependencies](#dependencies)
- [License](#license)
- [Known Limitations / Notes](#known-limitations--notes)

---

## Features

| Feature | Description |
|--------|-------------|
| **Area Pickaxe** | Custom pickaxe that mines a rectangular plane of blocks in one action |
| **Configurable mining size** | Width & height stored as data components (default 3×3, max 15×15) |
| **Facing-aware mining** | Mining plane is perpendicular to the direction the player is looking |
| **Tool correctness check** | Only breaks blocks the pickaxe is the correct tool for |
| **Durability handling** | Damages the pickaxe for every extra block broken |
| **Villager trade** | Toolsmith villagers offer the Area Pickaxe at level 1 |
| **Creative tab** | Item appears in the Tools & Utilities creative tab |

---

## Items

### Area Pickaxe (`water-drain-tools:area_pickaxe`)

- **Material:** Iron (`ToolMaterial.IRON`)
- **Attack damage:** 1.0 (base)
- **Attack speed:** -2.8
- **Display name:** `Area Pickaxe`
- **Creative tab:** Tools & Utilities

**Behavior when mining a block:**

1. The originally mined block is broken normally by vanilla.
2. The mod then breaks additional blocks in a plane centered on the broken block.
3. Plane size is taken from the item’s data components (`mining_width` / `mining_height`), defaulting to **3 × 3**.
4. Width and height are clamped between **1** and **15**.
5. The plane is oriented perpendicular to the player’s look direction (X, Y, or Z axis).
6. The center block is skipped (already broken).
7. Blocks that are:
   - Air
   - Unbreakable (`destroySpeed < 0`)
   - Not the correct tool for the pickaxe  
   are skipped.
8. Each successfully broken extra block damages the pickaxe by 1. If durability reaches 0 the item is removed.

**Right-click:** Currently does nothing (`InteractionResult.PASS`). Intended for a future configuration GUI.

---

## Villager Trades

**Profession:** Toolsmith (`VillagerProfession.TOOLSMITH`)  
**Trade level:** 1 (novice)

| Cost | Result | Max uses | Villager XP | Price multiplier |
|------|--------|----------|-------------|------------------|
| 3× Iron Ingot | 1× Area Pickaxe | 5 | 10 | 0.05 |

---

## Data Components

Two custom persistent + network-synced integer data components:

| Component | Registry ID | Default | Purpose |
|-----------|-------------|---------|---------|
| `MINING_WIDTH` | `water-drain-tools:mining_width` | 3 | Horizontal size of the mining plane |
| `MINING_HEIGHT` | `water-drain-tools:mining_height` | 3 | Vertical size of the mining plane |

Both use `Codec.INT` for persistence and `ByteBufCodecs.VAR_INT` for network synchronization.

These components can be set on the item stack (via commands, NBT, or a future GUI) to change the mining area size.

---

## Technical Overview

### Entrypoints

| Side | Class | Purpose |
|------|-------|---------|
| Common | `com.king.drainhelper.WaterDrainTools` | Registers components, items, and trades |
| Client | `com.king.drainhelper.client.WaterDrainToolsClient` | Placeholder (no client logic yet) |

### Mixins

The project still contains the default Fabric template mixins (they do nothing useful):

- `ExampleMixin` → injects into `MinecraftServer.loadLevel`
- `ExampleClientMixin` → injects into `Minecraft.run`

These can be safely removed if desired.

### Assets

| Path | Description |
|------|-------------|
| `assets/water-drain-tools/icon.png` | Mod icon |
| `assets/water-drain-tools/textures/item/area_pickaxe.png` | Item texture |
| `assets/water-drain-tools/models/item/area_pickaxe.json` | Item model (handheld parent) |
| `assets/water-drain-tools/items/area_pickaxe.json` | Item model definition (1.21.11 style) |
| `assets/water-drain-tools/lang/en_us.json` | English localization |

---

## Project Structure

```
water-drain-tools/
├── build.gradle
├── gradle.properties
├── settings.gradle
├── LICENSE                          # CC0 1.0 Universal
├── README.md
├── .github/workflows/build.yml      # CI build on push/PR
│
└── src/
    ├── main/
    │   ├── java/com/king/drainhelper/
    │   │   ├── WaterDrainTools.java              # Main entrypoint
    │   │   ├── item/
    │   │   │   ├── AreaPickaxeItem.java          # Core area-mining logic
    │   │   │   ├── ModItems.java                 # Item registration
    │   │   │   └── ModComponents.java            # Data component registration
    │   │   ├── village/
    │   │   │   └── ModTrades.java                # Toolsmith trade
    │   │   └── mixin/
    │   │       └── ExampleMixin.java             # Template mixin (unused)
    │   │
    │   └── resources/
    │       ├── fabric.mod.json
    │       ├── water-drain-tools.mixins.json
    │       └── assets/water-drain-tools/
    │           ├── icon.png
    │           ├── items/area_pickaxe.json
    │           ├── lang/en_us.json
    │           ├── models/item/area_pickaxe.json
    │           └── textures/item/area_pickaxe.png
    │
    └── client/
        ├── java/com/king/drainhelper/client/
        │   ├── WaterDrainToolsClient.java        # Client entrypoint (empty)
        │   └── mixin/
        │       └── ExampleClientMixin.java       # Template mixin (unused)
        └── resources/
            └── water-drain-tools.client.mixins.json
```

---

## How the Area Pickaxe Works

### Facing detection

The mod inspects the player’s look vector and picks the dominant axis:

- Mostly looking up/down → mining plane is horizontal (XZ)
- Mostly looking east/west → mining plane is YZ
- Mostly looking north/south → mining plane is XY

### Plane generation

Given a center position, width, and height:

```
widthStart  = -(width  / 2)
widthEnd    = widthStart + width - 1
heightStart = -(height / 2)
heightEnd   = heightStart + height - 1
```

Offsets are applied on the two axes perpendicular to the facing direction. The center offset `(0, 0)` is skipped because that block was already broken by vanilla.

### Safety & correctness

- Width/height are clamped to `[1, 15]`
- Unbreakable blocks and incorrect-tool blocks are ignored
- Durability is checked after every extra block; the loop stops if the item breaks

---

## Build & Run

### Requirements

- JDK 21 or newer
- Git (optional)

### Commands

```bash
# Build the mod
./gradlew build

# Run Minecraft client with the mod
./gradlew runClient

# Run dedicated server with the mod
./gradlew runServer
```

The built jar will be located at:

```
build/libs/water-drain-tools-1.0.0.jar
```

### CI

A GitHub Actions workflow (`.github/workflows/build.yml`) automatically builds the project on every push and pull request using Java 25 and uploads the resulting jars as artifacts.

---

## Dependencies

| Dependency | Version | Scope |
|------------|---------|-------|
| Minecraft | 1.21.11 | required |
| Fabric Loader | ≥ 0.19.5 | required |
| Fabric API | 0.141.6+1.21.11 | required |
| Java | ≥ 21 | required |

Mappings: Official Mojang mappings (via Loom).

---

## License

This project is released under the **CC0 1.0 Universal** public domain dedication.  
You are free to copy, modify, distribute, and use the work for any purpose without restriction.

---

## Known Limitations / Notes

1. **No configuration GUI yet** – Right-click currently does nothing. Mining size can only be changed by setting the data components externally (commands / other mods).
2. **Default size is hardcoded** – If the components are missing, the pickaxe falls back to 3×3.
3. **Template mixins remain** – `ExampleMixin` and `ExampleClientMixin` are empty placeholders from the Fabric template and can be deleted.
4. **No recipe** – The only way to obtain the Area Pickaxe in survival is the Toolsmith trade (or creative).
5. **Durability calculation** – Each extra block costs exactly 1 durability, regardless of the block’s hardness.
6. **Author field** – `fabric.mod.json` currently lists the author as `"Me!"` and has empty contact fields; update these before publishing.
7. **Mod description** – Currently says “This Mod is just a custom mod made for Specially Kingslet's Video”. Consider rewriting for a public release.

---

## Suggested Improvements for Public Release

- Add a crafting recipe (or multiple tiers)
- Implement the planned right-click configuration GUI
- Remove unused template mixins
- Add more language files
- Update author / contact / description in `fabric.mod.json`
- Consider supporting higher tool materials (Diamond / Netherite variants)
- Add tooltips showing the current width × height

---
