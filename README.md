# GC Client (Valheim mod)

Compass, item comparison, sorting, trash slot, carry limit, automatic doors, area harvest and a dungeon map. Adds a menu that shows the settings of all installed mods and switches mods on or off. Works with EpicLoot. All game languages. MIT license.

Version 1.8.1 · Author: Gorduan · License: MIT

## Features

| Feature | What it does | Install on |
|---|---|---|
| **GC core** (GC_Kern) | GC Option menu (pause and main menu) with the settings of all installed mods. Switches mods on or off, compares your mods with the server when you join. Optional: enemies get stronger with every boss you defeat. | server and all clients |
| **Compass** (GC_Kompass) | Compass with map markers and other players. Alt+left click on the map sets a target. | client only |
| **Portal guard** (GC_Portalschutz) | Asks before a portal is renamed and remembers the old name. | client only |
| **Equipment comparison** (GC_Vergleich) | Shows your equipped item next to the tooltip, gains in green, losses in red. | client only |
| **Empty chest** (GC_KisteLeeren) | Shift+E takes everything out of a chest without opening it. | client only |
| **Sorting** (GC_Sortieren) | Sorts inventory and chests by button or key. Locked items and the hotbar stay in place. | client only |
| **Carry limit** (GC_Traglimit) | Picks up only as much as you can carry. | client only |
| **Trash** (GC_Vernichten) | Trash slot in the inventory, asks before it destroys an item. | client only |
| **Dungeon map** (GC_DungeonKarte) | Map inside dungeons, small in the corner, large with the map key. | client only |
| **Collect into vehicle** (GC_Einsammeln) | Items on the ground go into the cart you pull or the ship you sail. | client only |
| **Automatic doors** (GC_Tueren) | Doors open in front of you and close behind you. They stay shut when enemies are near. | client only |
| **Area harvest** (GC_UmkreisErnte) | Hold E to harvest all plants of the same kind around you. | client only |

## Compatibility

All optional unless the table says otherwise.

- **[EpicLoot](https://thunderstore.io/c/valheim/p/RandyKnapp/EpicLoot/)**
  - GC_Kern: Optional boss progression counts EpicLoot as at least +10 %.
  - GC_Vergleich: Compares with EpicLoot's magic values and replaces its Ctrl comparison while active.
  - GC_Sortieren: Enchanted items are never merged.
- **[ValheimPlus](https://thunderstore.io/c/valheim/p/Grantapher/ValheimPlus_Grantapher_Temporary/)**
  - GC_Kern: Shows the ValheimPlus settings in the GC Option menu; change them in the main menu.
- **[World Advancement Progression](https://thunderstore.io/c/valheim/p/VentureValheim/World_Advancement_Progression/)**
  - GC_Kern: Boss progression counts the bosses each player has defeated (private keys).
- **[PlantEverything](https://thunderstore.io/c/valheim/p/Advize/PlantEverything/)**
  - GC_Kern: Its texts come back after changing the language in game.
  - GC_UmkreisErnte: Also knows the plants PlantEverything adds.
- **[Mod Menu](https://thunderstore.io/c/valheim/p/Dismonder/ModMenu/)**
  - GC_Kern: The GC Option menu replaces it: switch any mod on or off, with profiles and dependencies. Its list and profiles are taken over once.
- **All other mods**
  - GC_Kern: The GC Option menu shows and edits the settings of every installed mod, server rules (Jotunn, ServerSync) only for admins. On joining, the mod check lists every mod that differs from the server.

## Setup

- Every feature can be switched off and adjusted on its own in the GC Option menu or in `BepInEx/config/gorduan.gc.<id>.cfg`. The server sets the server rules.
- Features marked "server and all clients" must be installed and switched on in the same way everywhere, otherwise the server refuses the connection.
- Needs [DeepTip](https://thunderstore.io/c/valheim/p/Gorduan/DeepTip/), which explains every feature in the game.
- Keep `GC_Kern.dll`. Every GC package contains it; BepInEx loads it once and reports the others as "duplicate".
- Available in all 35 languages of Valheim.

## Inspiration & thanks

Mods and games that inspired these features or that they build on.

- **GC_Kern**
  - [Mod Menu](https://thunderstore.io/c/valheim/p/Dismonder/ModMenu/) by Dismonder: Our Mods tab takes over all of its features and imports its lists – thank you for the idea!
  - [Jötunn](https://thunderstore.io/c/valheim/p/ValheimModding/Jotunn/) by ValheimModding: Its window after a failed join was the starting point for our mod check – thank you!
  - [World Advancement Progression](https://thunderstore.io/c/valheim/p/VentureValheim/World_Advancement_Progression/) by VentureValheim: Boss progression counts each player's own boss kills through its private keys – thank you!
  - [EpicLoot](https://thunderstore.io/c/valheim/p/RandyKnapp/EpicLoot/) by RandyKnapp: Boss progression takes its extra power into account – thanks for the great loot system!
  - [ValheimPlus](https://thunderstore.io/c/valheim/p/Grantapher/ValheimPlus_Grantapher_Temporary/) by Grantapher (continuing the original by the Valheim Plus team): The GC Option menu shows its settings – thank you!
  - [PlantEverything](https://thunderstore.io/c/valheim/p/Advize/PlantEverything/) by Advize: We keep its texts after a language change in game – thanks for the great mod!
  - [ServerSync](https://github.com/blaxxun-boop/ServerSync) by blaxxun-boop: The GC Option menu lets admins edit the server rules it syncs – thank you!
- **GC_Kompass**
  - [Compass](https://thunderstore.io/c/valheim/p/shudnal/Compass/) by shudnal: We looked at it before building our own compass – thank you!
  - [NavCompass](https://thunderstore.io/c/valheim/p/Ab5oluteZer0/NavCompass/) by Ab5oluteZer0: We looked at its pin marking before building our own compass – thank you!
  - [HUD Compass](https://thunderstore.io/c/valheim/p/Neobotics/HUDCompass/) by Neobotics: We looked at it before building our own compass – thank you!
  - [Cartur's Compass and Clock](https://thunderstore.io/c/valheim/p/Cartur/Carturs_Compass_and_Clock/) by Cartur: We looked at it before building our own compass – thank you!
- **GC_Vergleich**
  - [World of Warcraft](https://worldofwarcraft.blizzard.com/) by Blizzard Entertainment: Its 'Equipped' comparison tooltip inspired ours – thank you!
  - [Diablo IV](https://diablo4.blizzard.com/) by Blizzard Entertainment: Gains in green and losses in red follow its gear comparison – thank you!
  - [HoverCompare](https://thunderstore.io/c/valheim/p/Biozip/HoverCompare/) by Biozip: We read it before building our own comparison – thank you!
  - [ItemCompare](https://valheim.hexium.gg/mods/Azumatt/ItemCompare) by Azumatt: We looked at it before building our own comparison – thank you!
  - [InventorySlots](https://thunderstore.io/c/valheim/p/sighsorry/InventorySlots/) by sighsorry: We looked at its pinned tooltips first – thank you!
  - [Equipment Compare (Minecraft)](https://www.curseforge.com/minecraft/mc-mods/equipment-compare) by Grend_G (AHilyard): We looked at its equipped tooltip first – thank you!
  - [EpicLoot](https://thunderstore.io/c/valheim/p/RandyKnapp/EpicLoot/) by RandyKnapp: We compare with its magic values and take over its Ctrl comparison while active – thank you!
- **GC_Sortieren**
  - [Quick Stack Store Sort Trash Restock](https://thunderstore.io/c/valheim/p/Goldenrevolver/Quick_Stack_Store_Sort_Trash_Restock/) by Goldenrevolver: We looked at its sorting before building our own – thank you!
  - [InventoryActions](https://thunderstore.io/c/valheim/p/sighsorry/InventoryActions/) by sighsorry: We looked at its sorting before building our own – thank you!
  - [EpicLoot](https://thunderstore.io/c/valheim/p/RandyKnapp/EpicLoot/) by RandyKnapp: Enchanted items are never merged, so their magic stays safe – thank you!
- **GC_Traglimit**
  - [SwiftPickupMagnetFix](https://thunderstore.io/c/valheim/p/Saru/SwiftPickupMagnetFix/) by Saru: We looked at it before building our own carry limit – thank you!
- **GC_Vernichten**
  - [Quick Stack Store Sort Trash Restock](https://thunderstore.io/c/valheim/p/Goldenrevolver/Quick_Stack_Store_Sort_Trash_Restock/) by Goldenrevolver: We looked at its trash slot before building our own – thank you!
  - [RecyclePlus](https://thunderstore.io/c/valheim/p/TastyChickenLegs/RecyclePlus/) by TastyChickenLegs: We looked at it before building our own – thank you!
- **GC_DungeonKarte**
  - [DungeonMaps](https://thunderstore.io/c/valheim/p/OverDrive/DungeonMaps/) by OverDrive: We looked at its dungeon map before building our own – thank you!
- **GC_Einsammeln**
  - [StoreAndCraft](https://thunderstore.io/c/valheim/p/Morda/StoreAndCraft/) by Morda: We looked at its auto-store before building our own – thank you!
  - [CartAutoCollect](https://thunderstore.io/c/valheim/p/GrinSorrows/CartAutoCollect/) by GrinSorrows: We looked at its cart collecting before building our own – thank you!
- **GC_Tueren**
  - [DoorOpenerBruh](https://thunderstore.io/c/valheim/p/Vapok/DoorOpenerBruh/) by Vapok: We looked at its automatic doors before building our own – thank you!
  - [AutoDoors](https://thunderstore.io/c/valheim/p/Zenox/AutoDoors/) by Zenox: We looked at its automatic doors before building our own – thank you!
  - [ToggleQol](https://thunderstore.io/c/valheim/p/Benowy/ToggleQol/) by Benowy: We looked at its auto doors before building our own – thank you!
- **GC_UmkreisErnte**
  - [MassFarming](https://thunderstore.io/c/valheim/p/MainStreetGaming/MassFarming/) by Xeio, maintained by MainStreetGaming: We looked at its mass harvesting before building our own – thank you!
  - [PlantEasily](https://thunderstore.io/c/valheim/p/Advize/PlantEasily/) by Advize: We looked at its planting tools before building our own – thank you!
  - [PlantEverything](https://thunderstore.io/c/valheim/p/Advize/PlantEverything/) by Advize: Area harvest also knows the plants it adds – thank you!

Every GC package is built on [BepInExPack Valheim](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/) by denikson, [Jötunn](https://thunderstore.io/c/valheim/p/ValheimModding/Jotunn/) by ValheimModding, [HarmonyX](https://github.com/BepInEx/HarmonyX) by BepInEx.

## Requirements

- Valheim 1.0.32 with BepInExPack Valheim 5.4.2350 or newer
- Jötunn 2.30.3
- Optional: Guilds_Vehicle (some mods do more when installed)

## Building

1. Install the .NET SDK 9 or newer.
2. Copy `GamePaths.user.props.example` to `GamePaths.user.props` and set `GamePath` (your Valheim folder with BepInEx) and `JotunnDll`.
3. Run `powershell -ExecutionPolicy Bypass -File build.ps1`. The package folder and a zip for r2modman ("Import local mod") end up in `build-output/`.

`Kern/` is the GC core shared by all GC packages (the GC Option menu, settings, texts, permissions). `Patcher/` holds the preloader that lets GC Option switch mods off, `Mods/` one folder per mod, `Pakete/` the project that merges the mods into one DLL (ILRepack). Code comments and `SDK.md` are in German.

## GC packages

- [Valheim_GC_Server](https://github.com/gorduan/Valheim_GC_Server)
- [Valheim_GC_Client](https://github.com/gorduan/Valheim_GC_Client) (this repository)
- [Valheim_GC_ValheimPlusPlus](https://github.com/gorduan/Valheim_GC_ValheimPlusPlus)

## License

MIT for the code, see [LICENSE](LICENSE).
