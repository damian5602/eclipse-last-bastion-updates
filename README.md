# Eclipse: Last Bastion

**An isometric survival and base defense game for Windows. Play solo or in online co-op with up to eight players.**

Your campfire has 100 HP. Every night at 20:00, monsters try to put it out. You decide how to spend the daylight. A trip underground could yield enough iron to improve your defenses, but it might also leave you watching the countdown with half a wall still under construction.

There is no final wave. Every fifth night brings the Eclipse Lord, and every victory over him makes the next waves tougher. **The run ends when the fire goes out.**

[Latest release](https://github.com/damian5602/eclipse-last-bastion-updates/releases/latest) · [Update an existing installation](#updating-the-game) · [First day](#your-first-day) · [Controls](#controls) · [Multiplayer](#multiplayer) · [Saves](#saves-and-settings)

| Current release | Platform | Players | In-game menus |
| --- | --- | --- | --- |
| 0.2.0 | Windows 10 or 11, 64-bit, Vulkan 1.3 | Solo or 2–8 in co-op | Polish |

This guide uses English names and includes the Polish labels for key menu options.

**Game guide** · [Nightly attacks](#nightly-attacks) · [Building](#building-the-settlement) · [Workers](#warehouses-and-workers) · [Garrison](#garrison) · [Production](#research-and-production) · [Combat and skills](#combat-and-character-progression) · [Gear and runes](#equipment-crafting-and-runes) · [World map](#map-and-expeditions) · [Dungeons](#cottage-mines-and-dungeons)

## Updating the game

This repository distributes updates for an **existing installation**. For a first installation, use the Windows setup package supplied separately. The two assets on the [Releases page](https://github.com/damian5602/eclipse-last-bastion-updates/releases/latest) are the updater and its signed game package.

### From version 0.2.0 or later

1. Save your world and return to the main menu.
2. Select **Aktualizacje** (Updates) → **Sprawdź aktualizacje** (Check for updates).
3. When a newer package passes signature verification, select **Zainstaluj i uruchom ponownie** (Install and restart).
4. The game restarts at the main menu. Choose **Wczytaj grę** (Load game) for a solo world, or load your group save as the host.

### From version 0.1.0

1. Close the game and download [EclipseUpdate.exe](https://github.com/damian5602/eclipse-last-bastion-updates/releases/latest/download/EclipseUpdate.exe).
2. Place it next to `Eclipse.exe`. The default installation folder is `%LOCALAPPDATA%\Programs\Eclipse Last Bastion`.
3. Run `EclipseUpdate.exe` and confirm the update. It downloads the package, checks its signature and version, replaces the game files and starts the game.

**Offline update.** Download [Eclipse.eup](https://github.com/damian5602/eclipse-last-bastion-updates/releases/latest/download/Eclipse.eup) on a connected device. On 0.2.0 or later, select **Aktualizacje → Wybierz plik z dysku** and choose the file. On 0.1.0, place both downloads beside `Eclipse.exe` before running the updater.

Updates leave your saves and preferences in your Windows profile. Back up important worlds before saving them in a newer format. Everyone in a co-op session needs the same game version.

## Your first day

Choose **Nowa gra** (New game), pick a map size and difficulty, then roll a seed or enter one you want to revisit. Select **Rozpocznij** (Start) and pick a weapon.

| Starting weapon | Starting bonus | How it plays |
| --- | --- | --- |
| Sword | +4 strength | Fight up close, time your dodges and interrupt enemy attacks. |
| Bow | +20 stamina | Shoot at range and save stamina for movement and abilities. |
| Staff | +20 mana | Spend mana on powerful single-target shots. Learn Flash to hit nearby enemies. |

You start at 09:00 with **5 minutes and 30 seconds** until the first attack at normal speed. The starting weapon is free. You can craft the others later.

1. **Gather supplies.** Left-click a tree or boulder. Your hero picks the tool, walks over and starts working. Two trees and two boulders give you the four wood and two stone needed for a workbench. Double-click to run to a target.
2. **Build a workbench.** Press **B → 5** and click a clear spot near the fire. Alternatively, walk to the cottage with **H**, enter with **E** and use **B → 1** to add an indoor workbench.
3. **Learn the palisade.** Stand by the finished bench, press **J → 1** and stay nearby until the four-second lesson finishes. **E** at the bench also opens research.
4. **Cover the approach.** Check the red route leading to your camp. Gather two more wood per wall section. Choose **B → 1**, hold the left mouse button and drag a line. Check the total cost, then release to build. Press **Esc** to put the plan away.
5. **Defend the fire.** Equip your starting weapon with **1**. Click an enemy to keep attacking it in range, or hold **F** to attack a nearby target. Move out of marked strike zones or dodge with **V**.
6. **Collect the reward.** Look for a chest near the last enemy you defeated. Walk up and press **E**. Repair the fire if necessary, then use the cottage bed to sleep until dawn.

**Ready early?** Press **Enter** to run the whole simulation at 8× speed. Workers keep gathering, construction and production advance, and cooldowns tick down. Press Enter again to slow down. Normal speed returns automatically when the wave starts. Only the host controls time in co-op.

## Nightly attacks

During daylight, red lines on the ground, map and minimap show predicted attack routes. Solid lines trace ground enemies to the fire or the first obstacle in their way. Dashed lines show flying routes. Closing a gate, adding a wall or freezing a river can change the forecast. On **Easy**, the indicators also show group sizes, enemy positions and the boss location.

| Wave | What changes |
| --- | --- |
| 1 | Five attackers approach from one direction. |
| 2 | Flying enemies arrive. A wall alone cannot stop them. |
| 3 | Heavy enemies and shamans join the attack. Leave the purple spell circles. |
| 4 | Sappers target structures. Interrupt them or get clear of the orange blast zone. |
| 5 and every fifth wave | The Eclipse Lord calls down meteors. At half health he speeds up and marks multiple impact points. |
| 6 onward | Attacks can come from four directions. The wave grows from 26 enemies to a maximum of 36. Each defeated Eclipse Lord adds 30% of base health to future enemies. |

**Repairing the campfire.** Between waves, point at the flames or stone ring and press **X**. Three wood and one stone restore up to 20 HP in five seconds. The cost stays the same even if you only need a few HP. Start before the countdown drops below five seconds.

**Rewards.** Each player can claim personal gear and crafting parts from the wave chest. The team receives a shared material reward once per wave. Only the last five completed waves keep their chests on the map. Collect the first chest before clearing wave six.

## Building the settlement

Open **J** at a workbench to learn plans between waves. Press **B** outside to build. Both menus use the same six pages. **Tab** turns the page. A red resource count shows how much you still need. XP thresholds unlock lessons without spending your XP.

| Page | Plans | What they do |
| --- | --- | --- |
| 1 | Palisade, watchtower, rune obelisk, spikes, workbench | Shape attack routes, add ranged fire and traps, and unlock research and crafting. |
| 2 | Gate, warehouse, forge, stone wall, drill | Control access, expand the building area, strengthen weapons and extract minerals. |
| 3 | Generator, energy cannon, energy barrier | Supply power, deal splash damage and shield nearby structures. |
| 4 | Herb farm, laboratory | Grow herbs and brew shared health, mana and stamina potions. |
| 5 | Factory | Automatically replenish selected workshop supplies. |
| 6 | Barracks, archery range, ballista | Station defenders and add long-range fire after clearing milestone waves. |

Construction jobs run in sequence. Work continues during a wave, but unfinished defenses cannot attack. Each plan has its own discovery, construction and upgrade effects. Learn a building's second tier at the workbench to upgrade older copies in place.

### Managing a building

**Right-click a structure** to inspect its HP, tier, costs and available actions. When roofs overlap, aim at the base of the structure you want. Click an action or press its number. Right-click again or press Esc to close the panel.

Each improvement has three ranks. The first costs **4 wood and 3 stone**, the second **8 wood, 6 stone and 1 crystal**, and the third **12 wood, 9 stone and 2 crystals**.

- **Durability** adds 15 maximum HP per rank. Spikes gain one extra charge instead.
- **Attack speed** shortens the interval between attacks by 0.1 seconds per rank for towers, obelisks, cannons, ballistas and garrison defenders.
- **Attack strength** adds 4 damage per hit per rank on those buildings.
- **Warehouse training** improves the assigned worker's movement speed and gathering strength independently.

### Warehouses and workers

A finished warehouse expands your building radius from 7 to 9 tiles, or 11 at tier II. Each warehouse supports **one worker**. Three warehouses can employ three workers.

Stand within three tiles of a finished warehouse between waves. Right-click it and choose **Zatrudnij** (Hire), or point at it and press **N**. Hiring costs four wood and two stone. Workers gather wood and stone within 24 tiles, leave player targets alone and hide at night or during combat.

Each speed rank adds 0.5 tiles per second. Each strength rank cuts three seconds from gathering. A worker who loses a warehouse can move to a vacant one and keep their training.

### Garrison

You can have one of each garrison building. The defenders fight from their posts. Each plan requires both the listed XP and the completed wave.

| Building | Unlock | First tier | Second tier |
| --- | --- | --- | --- |
| Barracks | Wave 5, 60 XP | One melee defender, 24 damage, range 3 | Wave 8, two defenders, range 4 |
| Archery range | Wave 8, 90 XP, barracks plan | One archer, 15 damage, range 7 | Wave 12, two archers, range 8 |
| Ballista | Wave 10, 108 XP, archery range plan | Heavy bolts, 38 damage, range 9 | Wave 15, 76 damage, range 10 |

### Research and production

Press **J → G** at a workbench between waves. Your team starts with one research point and earns another for each wave cleared and dungeon boss defeated. Select a technology to see its prerequisites and material cost. Press **Enter** to research it. For the first six branches, press Enter again to order a batch. **Backspace** cancels the last manual order.

| Branch | Product | When it helps |
| --- | --- | --- |
| Crafting | Repair kits | Restore 30 HP when a surviving building falls to half health or below. Spikes are excluded. |
| Alchemy | Bandages | Heal a player who survives a hit with 35% health or less. |
| Engineering | Shields | Absorb hits against the campfire. |
| Magic | Lenses | Add 12 damage to obelisk shots. |
| Military | Arrowheads | Add 8 damage to watchtower shots. |
| Technomagic | Emergency cores | Save the fire from a lethal hit after shields run out and restore it to 25 HP. |

After **wave 10**, Logistics reduces the base gathering time from 30 to 20 seconds. Ballistics adds 4 damage to watchtower shots. Both are permanent team upgrades.

The workbench can queue four manual jobs. A powered factory runs one automatic line, or two at tier II. Select a researched product and press **Tab** in the production menu to toggle a line. Each generator powers two devices, or four at tier II. Cannons, barriers and factories each use one connection. If you see an orange cross, check the power balance on page 3.

For potions, build a herb farm and laboratory. On research page 4, choose **3**, **4** or **5** to brew health, mana or stamina potions. Each dose takes two herbs. The team can store three doses of each kind. Drink them with **8**, **9** and **0** respectively.

## Combat and character progression

A red outline shows the reach of an incoming strike. The hit lands when the bright ring reaches the edge. Arrows, bolts and staff shots take time to reach their targets. A dodge costs 20 stamina. If sprinting exhausts you, release **Shift** or **LT** to start recovering.

| Weapon family | Weapons and tactics | First weapon skill on Q |
| --- | --- | --- |
| Melee | The sword balances speed and damage. A spear can hit a second enemy in line. A club hits hard and briefly stuns ordinary enemies. | Cleave hits up to three enemies. |
| Ranged | The bow fires at range without spending stamina on basic shots. The crossbow trades a longer reload for greater range and damage. | Volley targets up to three visible enemies. |
| Magic | The staff spends mana to hit one target with a basic shot. Intelligence increases mana and spell damage. | Flash hits visible enemies within three tiles. The Flash talent and Halo rune extend the radius to five together. |

### Talents and active abilities

A golden ring marks a level gain. Click the flashing **Wolne punkty** (Unspent points) prompt or press **K**. Your first point arrives at 24 XP. Use **Tab** or **Shift + Tab** to move between the 12 branches. Select a talent and press **Enter** to buy a rank.

- **Vitality, endurance and defense** improve recovery, stamina use and protection.
- **Strength, intelligence and dexterity** affect damage, mana and critical hits.
- **Gathering, engineering and alchemy** improve mining, construction, repairs and recovery.
- **Archery, swordsmanship and magic** unlock weapon skills and their upgrades.

Press **K → G** to learn active abilities. Each family offers six choices. Melee fighters can charge, block or steal life. Archers can lay traps, poison enemies or call down arrows. Mages can teleport, chain lightning or summon an ally.

The first two abilities you learn in each family fill slots **6** and **7**. Select a learned ability and use **Shift + 6** or **Shift + 7** to reassign it. The action bar shows cooldowns. To redistribute your points, press **R** in the talent tree and confirm. The reset costs three shared crystals and affects only your character.

### Equipment, crafting and runes

Press **I** to open your 40-slot backpack. Compare equipment, then double-click, press Enter or drag an item onto its slot to equip it. Armor, boots, helmets, gloves and amulets move with your character. Collect glowing drops with **E** and salvage spare gear for parts.

Visit a workbench between waves to craft equipment. **I → G** opens basic recipes. Better items require parts, crystals, completed waves and the right facilities.

| Rarity | Wave cleared | Workbench | Forge | Parts | Crystals |
| --- | --- | --- | --- | ---: | ---: |
| Common | None | I | — | 3 | 0 |
| Uncommon | 1 | I | — | 5 | 1 |
| Rare | 2 | I | I | 9 | 2 |
| Epic | 3 | II | I | 15 | 4 |
| Legendary | 4 | II | II | 22 | 7 |
| Mythic | 5 | II | II | 32 | 10 |

**U** previews an upgrade. The initial cap is +2 and rises by two after each of the first four waves, reaching +10. Lock the traits you want to keep before pressing **R** to reroll unlocked traits for one crystal. Legendary and mythic equipment also has unique effects.

**I → Tab** opens runes. Each weapon family has ten runes and two sockets. A tier I workbench lets you fill the first socket. Tier II unlocks the second. Inserting a rune costs one crystal. Removing it is free and does not refund the crystal. Spears and clubs share the sword's runes and abilities. Crossbows share the bow's.

## Exploring the world

Choose a seed and one of four map sizes, from **129 × 129** to **1025 × 1025** tiles. Press **C** to copy the seed. Difficulty changes incoming player damage by −25% on Easy and +25% on Hard compared with Normal.

The ten biomes include plains, dense forest, swamps, autumn forest, mountains, snowfields, wastelands, magical forest, volcanic terrain and the Eclipse lands. Swamps slow movement. Snow makes sprinting more expensive. Magical forests restore mana, while the Eclipse lands halve health regeneration.

A day lasts 12 minutes at normal speed. Weather changes every three days at dawn. Wind moves trees, grass, smoke and lake surfaces. Currents follow river bends. Cloud shadows, mist and eight moon phases change how the landscape looks and how much you can see at night.

**Winter changes your defenses.** You can wade across shallows and use bridges over deep water. During a worldwide freeze, players and ground enemies can walk across rivers and lakes. You cannot build on ice. Check the red approach lines again when the water freezes or thaws.

### Map and expeditions

Open the surface map with **M**. Drag with the left mouse button to pan. Click explored ground to travel there. Right-click a discovered location to add a marker, enter a name, select its icon with **Tab** and confirm with **Enter**. Click a marker to track it. **F7** toggles the minimap. Time keeps passing while you look at the map.

Search herbalist clearings for healing herbs, anomalies for mana essence, coal pits for fuel and ruined watchtowers for parts. At a finished drill, press **E** to load coal. One unit produces two iron and three stone.

### Cottage, mines and dungeons

Use **H** to approach the cottage and **E** to enter. The cottage starts with a bed. Tier II adds a workbench. After researching the tier II bench, upgrade the cottage to tier III for a master workshop that halves research time.

After clearing a night wave, use the bed before 05:00 to sleep until dawn. Everyone wakes with full health, stamina and mana. In co-op, every connected player must use the bed. Moving, leaving or pressing E again cancels readiness.

Use **L** on the surface to approach the Iron Mine. A second entrance leads to the Amethyst Depths. Underground, follow the tracks or press **L** to approach the connecting tunnel. Press **E** to cross. Click veins to approach and mine them. Each area contains six deposits, and monsters can attack even in daylight.

| Dungeon | Boss | What to watch for | Portal destination |
| --- | --- | --- | --- |
| Iron Mine | Iron Guardian | A wide, delayed ground slam | Ruined watchtower |
| Amethyst Depths | The Seer | A targeted strike that becomes three circles in a line in phase two | Anomaly |

Both bosses become faster below half health. Defeat them for loot, research points and access to their portals. To learn the drill plan, defeat the Iron Guardian and build a forge. Underground areas have their own minimap and enemies. Players inside disappear from the surface view. The world clock keeps running, and the next attack brings you back to camp.

## Multiplayer

Use the same game version on every computer. The host runs the world and manages time, saves and restarts. Opening a menu in multiplayer leaves the world running.

The team shares the world, XP, building materials, crystals, research, construction queue, workers, potions and campfire. **Each player keeps** their own health, stamina, mana, skill choices, equipment, runes, loot and crafting parts. Check with your group before spending shared crystals on personal upgrades.

### LAN and direct IP

1. Open **Multiplayer → Adres IP i sieć lokalna**. The host selects a network address and port, then **Utwórz sesję** (Create session). The default game port is TCP 27015.
2. Guests choose **Szukaj hostów w LAN** (Find LAN hosts) or enter the host's address and port. Discovery uses UDP 27016.
3. Choose **Auto** for a first connection. The host occupies slot 1 and guests occupy slots 2–8. Note your slot and select it when reconnecting to recover your character.

Use direct IP on trusted networks. This mode has no session password or transport encryption.

### Steam P2P

1. Each player signs into a separate Steam account with access to the same AppID and launches the same game version.
2. The host selects **Multiplayer → Steam P2P → Utwórz prywatne lobby** (Create private lobby) and starts a world.
3. The host opens **Esc → Zaproś znajomych** (Invite friends). Guests accept the Steam invitation through the overlay with **Shift + Tab**.
4. If the overlay is unavailable, the host can share their SteamID64 for manual joining.

The Windows package includes `steam_api64.dll`. The development file `steam_appid.txt` is separate. For a local test outside Steam, place that file next to `Eclipse.exe` with the test AppID `480` on a single line. Steam may display *Spacewar* during this test.

## Controls

These are the default bindings during play. Open panels use the number keys for their own choices.

| Keyboard or mouse | Action |
| --- | --- |
| WASD / left-click ground | Move manually / walk to a destination |
| Shift / double-click | Sprint / run to a destination or resource |
| Left-click a resource or enemy | Gather automatically or keep attacking the selected target |
| E | Interact, collect loot, enter, use a workbench or operate the bed |
| 1 / 2 / 3 / 4 / 5 | Starting weapon / axe / pickaxe / two other weapon slots |
| F / V / Q | Hold to attack / dodge / weapon skill |
| 6 / 7 | Equipped active abilities |
| 8 / 9 / 0 | Health / mana / stamina potion |
| B / J / K / I | Build / research / character / backpack |
| Right-click a building / N | Manage the building / hire at a warehouse |
| R / U / X / O | Rotate / upgrade / repair / operate a gate |
| H / L | Approach cottage or mine, or find stairs or tunnel underground |
| M / F7 / C | Surface map / minimap / copy seed |
| Right-drag terrain / mouse wheel | Pan camera / zoom |
| Space / Home / G | Follow hero / reset camera and zoom / view campfire |
| Enter / F8 | Toggle 8× time / toggle sound |
| F5 / F9 | Quick save / quick load |
| Esc | Cancel a plan, close a panel or open the session menu |

### Controller

| Input | Action |
| --- | --- |
| Left stick / right stick | Move / point the cursor |
| A / X / Y / B | Click or drag / interact / dodge / back |
| LT / RT / RB | Sprint / attack / weapon skill or next panel page |
| D-pad up / down / left / right | Build / backpack / character / research |
| LB + D-pad up / down / left / right | Cottage / mine / weapon slot 4 / weapon slot 5 |
| LB + X / Y / RB | Upgrade / rotate or reroll / repair |
| Right stick click / LB + right stick click | Follow hero / operate gate |
| Back / Start | Toggle 8× time / session menu |

## Saves and settings

**Save before quitting.** There is no autosave. Open **Esc → Zapisz grę** (Save game) to choose one of six slots or the quick save. Solo and hosted worlds have separate slots. **F5** overwrites the current quick save and **F9** loads it. In multiplayer, the host saves the whole team, including disconnected characters.

Your saves and preferences live in `%APPDATA%\EclipseEngine\LastBastion\`. Version 0.2.0 reads earlier save formats through v31 and writes v32. Older builds cannot open a world after you save it in v32.

The settings menu includes separate master, ambience and effects volume, fullscreen and automatic window sizing, frame limits, depth of field, keyboard bindings, controller dead zones and cursor sensitivity. The interface scales for high resolutions, including ultrawide displays and 4K.
