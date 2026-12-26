# Construction and workers

[Player wiki](../README.md#player-wiki) · [Controls](../README.md#controls) · [Save files](../README.md#saves-and-settings)

| [![Plan catalogue](images/research.png)](#plan-catalogue)<br>**[Plan catalogue](#plan-catalogue)** | [![Managing buildings](images/warehouse-menu.png)](#managing-buildings)<br>**[Managing buildings](#managing-buildings)** | [![Garrison](images/military-menu.png)](#garrison)<br>**[Garrison](#garrison)** |
| :---: | :---: | :---: |

## Plan catalogue

[![The research panel with a plan description and tier preview](images/research.png)](images/research.png)

Open **J** at a workbench to learn plans between waves. Press **B** outside to build. Click any category in either menu or press **Tab** to cycle through them. A red resource count shows how much you still need. XP thresholds unlock lessons without spending your XP.

| Tab | Plans | What they do |
| --- | --- | --- |
| Defense | Palisade, watchtower, rune obelisk, spikes, workbench | Shape attack routes, add ranged fire and traps, and unlock research and crafting. |
| Camp | Gate, warehouse, forge, stone wall, drill | Control access, expand the building area, strengthen weapons and extract minerals. |
| Power | Generator, energy cannon, energy barrier | Supply power, deal splash damage and shield nearby structures. |
| Alchemy | Herb farm, laboratory | Grow herbs and brew shared health, mana and stamina potions. |
| Factory | Factory | Automatically replenish selected workshop supplies. |
| Military | Barracks, archery range, ballista, builder’s house | Recruit defenders and speed up construction and repairs. |

Construction jobs run in sequence. Work continues during a wave, but unfinished defenses cannot attack. Each plan has its own discovery, construction and upgrade effects. Learn a building's second tier at the workbench to upgrade older copies in place.

### All 20 plans

Hover over a plan in **Research** to read its purpose and operating requirements below the list. You can inspect locked plans. The card initially shows the first plan in the selected tab.

The cost columns list **wood / stone / crystals**. Times are base values at normal speed. The tier II column gives the wave you must clear before studying the upgrade. For a second-tier workbench you learn the upgrade directly. The first bench needs no lesson.

| Plan | Cost | HP | Build | XP | Lesson | Tier II | Extra requirement or use |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| Palisade | 2 / 0 / 0 | 60 | 1.5 s | 0 | 4 s | 1 | Blocks ground movement |
| Watchtower | 8 / 4 / 0 | 55 | 7 s | 24 | 12 s | 2 | Automatic arrows |
| Rune obelisk | 6 / 6 / 2 | 45 | 10 s | 72 | 18 s | 3 | Watchtower plan · magic shots |
| Spikes | 3 / 1 / 0 | 4 uses | 3 s | 12 | 6 s | 2 | Four trap charges |
| Workbench | 4 / 2 / 0 | 70 | 5 s | 0 | Open | 1 | Available at start |
| Gate | 4 / 1 / 0 | 85 | 3 s | 6 | 6 s | 1 | Press O to open or close |
| Warehouse | 6 / 3 / 0 | 90 | 6 s | 18 | 8 s | 2 | Hire one worker |
| Forge | 5 / 6 / 1 | 110 | 8 s | 36 | 12 s | 2 | Improves sword and bow damage |
| Stone wall | 1 / 3 / 0 | 160 | 3.5 s | 54 | 14 s | 3 | Built forge · blocks ground units |
| Drill | 8 / 5 / 1 | 100 | 12 s | 54 | 16 s | 3 | Built forge and Iron Guardian defeated |
| Generator | 8 / 7 / 2 | 95 | 12 s | 54 | 16 s | 3 | Engineering · supplies two connections |
| Energy cannon | 10 / 8 / 2 | 70 | 14 s | 90 | 20 s | 4 | Generator plan and Military |
| Energy barrier | 6 / 9 / 3 | 80 | 15 s | 90 | 20 s | 4 | Generator plan and Magic |
| Herb farm | 6 / 3 / 0 | 65 | 8 s | 24 | 10 s | 2 | Alchemy · grows herbs |
| Laboratory | 7 / 6 / 2 | 85 | 12 s | 54 | 16 s | 3 | Herb farm plan and Magic |
| Factory | 10 / 8 / 2 | 120 | 15 s | 72 | 18 s | 3 | Generator and forge plans |
| Barracks | 14 / 8 / 1 | 160 | 15 s | 60 | 15 s | 8 | Wave 5 |
| Archery range | 12 / 10 / 2 | 115 | 16 s | 90 | 18 s | 12 | Wave 8 and barracks plan |
| Ballista | 16 / 12 / 3 | 130 | 18 s | 108 | 20 s | 15 | Wave 10 and archery range plan |
| Builder’s house | 14 / 8 / 1 | 140 | 15 s | 60 | 15 s | 8 | Wave 5 · one per camp |

See [technologies](industry.md#technology-tree) for the research branches. One drill, herb farm, laboratory, factory and one of each garrison building are allowed per settlement.

## Managing buildings

[![Warehouse management and worker training costs](images/warehouse-menu.png)](images/warehouse-menu.png)

**Right-click a structure** to inspect its HP, tier, costs and available actions. When roofs overlap, aim at the base of the structure you want. Click an action or press its number. Right-click again or press Esc to close the panel.

Each improvement has three ranks. The first costs **4 wood and 3 stone**, the second **8 wood, 6 stone and 1 crystal**, and the third **12 wood, 9 stone and 2 crystals**.

- **Durability** adds 15 maximum HP per rank. Spikes gain one extra charge instead.
- **Attack speed** shortens the interval between attacks by 0.1 seconds per rank for towers, obelisks, cannons, ballistas and garrison defenders.
- **Attack strength** adds 4 damage per hit per rank on those buildings.
- **Warehouse training** improves the assigned worker's movement speed and gathering strength independently.

### Warehouses and workers

[![From left to right, the builder with a hammer and three gatherers](images/workers.png)](images/workers.png)

Look for the builder’s yellow helmet and hammer. The gatherers wear a feathered cap, a mining lamp or a straw hat. Each keeps the same outfit when switching between an axe and a pickaxe. All three can collect wood and stone.

A finished warehouse expands your building radius from 7 to 9 tiles, or 11 at tier II. Each warehouse supports **one worker**. Three warehouses can employ three workers.

Stand within three tiles of a finished warehouse between waves. Right-click it and choose **Hire**, or point at it and press **N**. Hiring costs four wood and two stone. Workers gather wood and stone within 24 tiles, leave player targets alone and hide at night or during combat.

Each speed rank adds 0.5 tiles per second. Each strength rank cuts three seconds from gathering. A worker who loses a warehouse can move to a vacant one and keep their training.

## Garrison

[![Builder’s house and defenses in the Military tab](images/military-menu.png)](images/military-menu.png)

You can have one of each garrison building. The defenders fight from their posts. Each plan requires both the listed XP and the completed wave.

| Building | Unlock | First tier | Second tier |
| --- | --- | --- | --- |
| Barracks | Wave 5, 60 XP | One melee defender, 24 damage, range 3 | Wave 8, two defenders, range 4 |
| Archery range | Wave 8, 90 XP, barracks plan | One archer, 15 damage, range 7 | Wave 12, two archers, range 8 |
| Ballista | Wave 10, 108 XP, archery range plan | Heavy bolts, 38 damage, range 9 | Wave 15, 76 damage, range 10 |

### Builder

[![Builder at work by a damaged wall, with the crane on the right](images/garrison.png)](images/garrison.png)

Clear **wave 5** and earn **60 XP**. At a workbench, press **J**, choose **Military**, then select **4**. You can learn this plan independently of the barracks. Open **B** and select the same slot to build the house. The builder starts work automatically when construction finishes.

| House tier | Work speed at the site | Free repair rate |
| --- | --- | --- |
| I | 2× | 2 HP per second |
| II, after wave 8 | 3× | 4 HP per second |

The builder walks to the first queued job. Construction, upgrades and manual repairs take priority. When the queue is empty, the builder restores one damaged structure at a time without spending materials. The campfire still needs **X**. The builder shelters during attacks while the regular work queue continues at normal speed. Right-click the house to check the current task.

---

← [Nightly attacks](waves.md) · [Wiki home](../README.md#player-wiki) · [Research and production](industry.md) →
