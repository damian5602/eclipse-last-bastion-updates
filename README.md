# Eclipse: Last Bastion

**An isometric survival and base defense game for Windows. Play solo or in online co-op with up to eight players.**

Your campfire has 100 HP. Every night at 20:00, monsters try to put it out. You decide how to spend the daylight. A trip underground could yield enough iron to improve your defenses, but it might also leave you watching the countdown with half a wall still under construction.

There is no final wave. Every fifth night brings the Eclipse Lord, and every victory over him makes the next waves tougher. **The run ends when the fire goes out.**

[**Download for Windows x64**](https://github.com/damian5602/eclipse-last-bastion-updates/releases/download/v0.2.19/Eclipse-Last-Bastion-0.2.19-win64-Setup.exe) · [Latest release](https://github.com/damian5602/eclipse-last-bastion-updates/releases/latest) · [Changelog](CHANGELOG.md) · [Update an existing installation](#updating-the-game) · [First day](wiki/first-day.md) · [Controls](#controls) · [Multiplayer](wiki/multiplayer.md) · [Saves](#saves-and-settings)

| Public release | Platform | Players | Interface languages |
| --- | --- | --- | --- |
| 0.2.19 | Windows 10 or 11, 64-bit, Vulkan 1.3 | Solo or 2–8 in co-op | English and Polish |

**What's new** · [0.2.19 — Waygates and Workers](#new-in-0219) · [0.2.18 — Expedition Fixes](#new-in-0218) · [0.2.17 — Wild Passages](#new-in-0217) · [0.2.16 — The Outcasts](#new-in-0216) · [0.2.15 — Rifts of the Void](#new-in-0215) · [0.2.14 — Live saves and returning players](#new-in-0214) · [0.2.13 — Barracks recruitment](#new-in-0213) · [0.2.12 — Combat, workers and co-op](#new-in-0212) · [0.2.11 — Steam movement and building controls](#new-in-0211) · [0.2.10 — Clearer player names and progress bars](#new-in-0210) · [0.2.9 — Multiplayer saves and Steam names](#new-in-029) · [0.2.8 — Voice volume and Steam profiles](#new-in-028) · [0.2.7 — Stereo voice chat and whispers](#new-in-027) · [0.2.6 — Player names and Steam testing](#new-in-026) · [0.2.5 — Waygates, scouts and miners](#new-in-025) · [0.2.4 — Bilingual menus and seasonal music](#new-in-024) · [Full history](CHANGELOG.md)

## Player wiki

Select a picture to open a chapter. Each chapter has an illustrated menu. Click a screenshot below the menu to see it at full size.

| [![Your first day](wiki/images/day.png)](wiki/first-day.md)<br>**[Your first day](wiki/first-day.md)** | [![Nightly attacks](wiki/images/portal-attack.png)](wiki/waves.md)<br>**[Nightly attacks](wiki/waves.md)** | [![Construction and workers](wiki/images/research.png)](wiki/buildings.md)<br>**[Construction and workers](wiki/buildings.md)** |
| :---: | :---: | :---: |
| [![Research and production](wiki/images/production.png)](wiki/industry.md)<br>**[Research and production](wiki/industry.md)** | [![Combat and abilities](wiki/images/skills.png)](wiki/combat.md)<br>**[Combat and abilities](wiki/combat.md)** | [![Equipment and runes](wiki/images/compare.png)](wiki/equipment.md)<br>**[Equipment and runes](wiki/equipment.md)** |
| [![World and weather](wiki/images/ice.png)](wiki/world.md)<br>**[World and weather](wiki/world.md)** | [![Cottage and dungeons](wiki/images/depths.png)](wiki/dungeons.md)<br>**[Cottage and dungeons](wiki/dungeons.md)** | [![Multiplayer](wiki/images/marker.png)](wiki/multiplayer.md)<br>**[Multiplayer](wiki/multiplayer.md)** |

**Daylight threats** · [Rifts of the Void](wiki/void.md) · [The Outcasts](wiki/outcasts.md)

**Quick reference** · [All 26 building plans](wiki/buildings.md#all-26-plans) · [Technology costs](wiki/industry.md#costs-and-prerequisites) · [18 abilities](wiki/combat.md#active-abilities) · [30 runes](wiki/equipment.md#runes) · [Boss portals](wiki/dungeons.md#boss-portals)

### Language and navigation

Select **Settings → General → Language** to switch between English and Polish. The change takes effect immediately. New profiles start in English. Existing settings keep Polish until you switch. Each co-op player chooses independently. Custom map markers keep the names their authors typed.

- Click a tab to switch sections. In **Settings** and **Multiplayer**, use **Tab** to move forward or **Shift + Tab** to move back.
- Press **I** for [Pack, Basics and Runes](wiki/images/backpack.png). Press **K** for Talents and Abilities.
- Press **B** for construction or **J** at a workbench for research. Both show the same seven categories, including **Void**. Choose **Technologies** at the workbench to manage production.
- Watch [cloud shadows](wiki/world.md#weather-and-ice) move across the terrain. Each of the 16 seasonal soundscapes has its own melody for dawn, day, dusk or night. Listen for spring birds at dawn, summer insects at dusk, autumn leaves and winter wind. During waves, Outcast raids and close encounters in caves, *Hold the Eastern Gate* takes over. The game loads its sounds directly from the executable.

## What's new

### New in 0.2.19

| [![Choosing a waygate](wiki/images/waygate-map.png)](wiki/buildings.md#waygates) | [![Worker cargo and coal mining](wiki/images/coal-worker.png)](wiki/buildings.md#warehouses-and-workers) |
| --- | --- |
| **Waygate network** | **Worker capacity and coal** |

- Stand at a finished waygate between waves. Press **E** and click a blue destination. Preparation takes one second, travel takes two and each traveller has a ten-second cooldown. Moving or taking damage cancels the trip before payment.
- Workers deliver five harvests per trip. Right-click a warehouse and press **3** to train Strength for up to ten harvests. Press **4** repeatedly to select Coal. You can also use a pickaxe on black veins. Drills and crafting use personal coal first, then team supplies.
- Live saves retry brief file locks in the background. **Back up your world before loading it in 0.2.19.** This release reads older saves and writes v42, including cargo, coal and waygate timers. Versions through 0.2.18 cannot load v42. Update the host and all guests together.

### New in 0.2.18

| [![Expedition fixes in the main menu](wiki/images/expedition-fixes.png)](wiki/dungeons.md#whats-new) | [![Ancient portal on the surface](wiki/images/ancient.png)](wiki/dungeons.md#ancient-portals) |
| --- | --- |
| **Expedition combat** | **Portal requirements** |

- Attacks now deal damage in both magma chambers and on both astral islands, including when a co-op guest explores alone.
- Locked passages show the missing requirement. To research Technomagic after Engineering and Magic, stand by a workbench between waves and press **J → G → 6 → Enter**.
- Continue your 0.2.17 world. Saves still use v41. Update the host and all guests before playing together.

### New in 0.2.17

| [![Plan requirements](wiki/images/unlock.png)](wiki/buildings.md#plan-catalogue) | [![Magma chamber](wiki/images/magma.png)](wiki/dungeons.md#wild-passages) | [![Astral island](wiki/images/island.png)](wiki/dungeons.md#ancient-portals) |
| --- | --- | --- |
| **Research paths** | **Magma chambers** | **Astral islands** |

- The workbench shows requirements and follow-up plans. The Military and Void tabs use the same order in **J** and **B**.
- Learn Warehouse and Forge, defeat a gallery boss and explore its [magma chamber](wiki/dungeons.md#wild-passages). Mine two obsidian. Between waves, stand by a workbench and press **J → G → 6 → Enter** to research Technomagic after Engineering and Magic. This opens both [ancient portals](wiki/dungeons.md#ancient-portals).
- Hold **Space** or the right stick button to keep gathering. Release to finish the current target without selecting another.
- [Scouts](wiki/buildings.md#warehouses-and-workers) can explore anywhere they can reach on the surface. Training widens the area they reveal as they walk.
- Either [Watchtower](wiki/void.md#watchtower-alarm) tier alerts the team to new Void rifts anywhere on the map. Outcast detection still follows the existing intelligence rules.
- Press **M** and hover over a [green worker icon](wiki/images/worker-map.png) to see the worker’s role and distance. Green arrows on the minimap point to workers beyond its edge.
- **Back up your world before loading it in 0.2.17.** Older versions cannot open v41 saves. Everyone in co-op needs 0.2.17.

### New in 0.2.16

**The Outcasts** hunt in daylight. Intercept a returning scout to prevent a raid, or follow it to a camp and destroy the tent for supplies. [Watch the animated highlights](wiki/outcasts.md#whats-new) from the main menu.

| [![Base defense](wiki/images/outcasts.png)](wiki/outcasts.md#stop-a-raid-before-it-starts) | [![Outcast stronghold](wiki/images/outcast-camp.png)](wiki/outcasts.md#fight-the-group) |
| --- | --- |
| [Intercept scouts and defend your base](wiki/outcasts.md#stop-a-raid-before-it-starts) | [Fight ten Outcast roles and raid their camps](wiki/outcasts.md#fight-the-group) |

- **[The Outcasts](wiki/outcasts.md)** send patrols after wave 3, build camps after wave 5 and can raid after wave 7. Choose raid frequency or disable the faction when creating a world. Right-click a Watchtower to spend coins on intelligence.
- A horn, red warning panel and map markers tell your team when a building or campfire takes damage. Attacks interrupt time acceleration.
- **Back up your world before loading it in 0.2.16.** The game reads saves through v39 and writes v40. Older versions cannot open v40 saves. Use 0.2.16 for everyone in co-op.

- From day two, there is a 50% chance of an extra [Void Rift](wiki/void.md#daylight-hunts) attempt between 08:00 and 18:00. A [Watchtower alarm](wiki/images/watchtower-alarm.png) rings when a tower detects a rift. Follow the arrow or open **M** to see the pulsing marker.
- [Warehouse workers](wiki/buildings.md#warehouses-and-workers) walk out through the doors and return between jobs. Hover over the warehouse to see when someone is on the way back. Resources enter the shared stockpile at the gathering site.
- Campfire and teammate arrows stay clear of the wave panel and action bar.
- Enemies use 24 frames per animation. Watch the windup before a strike and the recovery after a spell in [combat](wiki/combat.md).

### New in 0.2.15

**Rifts of the Void** brings [daytime rifts](wiki/void.md) to the surface starting on day two. Explore wooded areas, marshes and mountains. Destroy a portal for a shared chest or contain it with an Extractor. Learn five plans in the **Void** tab, send a hunter after patrols and forge relics at the altar.

| [![What's New](wiki/images/news.png)](wiki/void.md#whats-new) | [![Rift patrol](wiki/images/rift.png)](wiki/void.md#daylight-hunts) | [![Void research](wiki/images/void-study.png)](wiki/void.md#workbench-plans) |
| :---: | :---: | :---: |
| [What's New](wiki/void.md#whats-new) | [Daylight hunts](wiki/void.md#daylight-hunts) | [Void research](wiki/void.md#workbench-plans) |

**What's New** opens once per version with animated scenes and English text. You can reopen it from the main menu. Starting with 0.2.15, [verified updates](#updating-the-game) install and restart the game automatically after you start the download.

Version 0.2.15 introduced v39 saves for Void Rifts and patrols.

### New in 0.2.14

**Live Save** keeps your latest solo run and your latest hosted world in two separate files. Open **Load game → Live Save** to continue. The host saves the whole team, including guests who have disconnected.

| [![Returning players can identify a character by level and free points](wiki/images/returning-players.png)](wiki/multiplayer.md#returning-players) | [![Microphone gain and voice threshold](wiki/images/voice-settings.png)](wiki/multiplayer.md#voice-chat) |
| :---: | :---: |
| Choose your character once when opening an older world | Adjust Mic Gain from 50% to 400% |

- **Rejoin with Auto.** Steam uses your account, including when you accept an invitation. IP uses a local player ID. Changing your name or joining in a different order keeps your level, points, gear and position.
- **Quiet microphone?** Open **Settings → Voice → Mic Gain**. The new default is 200%. Set it to 100% for the previous input level. Test your voice before adjusting the threshold.
- Version 0.2.14 introduced v38 saves. Version 0.2.13 and earlier cannot open them.

### New in 0.2.13

Right-click the [barracks](wiki/buildings.md#garrison) between waves and press **4** to recruit one defender per rank. Tier I covers five tiles and supports up to four guards. Tier II covers six tiles and supports up to seven.

| [![Cost of recruiting a guard](wiki/images/barracks-menu.png)](wiki/images/barracks-menu.png) | [![Full squad at tier II barracks](wiki/images/barracks-squad.png)](wiki/images/barracks-squad.png) |
| :---: | :---: |
| Recruit between waves | Seven defenders at tier II |

Moving your barracks keeps the squad together. Dismantling refunds the recruitment costs.

**Back up your world before saving in 0.2.13.** You can load older worlds, but version 0.2.12 cannot open the new v37 saves. Everyone in a co-op session needs the same build.

### New in 0.2.12

All players need the same build to connect. Existing v36 world saves still work.

| [![Player names, host ping and voice activity](wiki/images/roster.png)](wiki/multiplayer.md#team-list) | [![Strength and weapon damage preview](wiki/images/strength.png)](wiki/combat.md#weapon-stats) | [![Teammate names on the map](wiki/images/map.png)](wiki/world.md#exploration) |
| :---: | :---: | :---: |
| [Hold Tab for the team](wiki/multiplayer.md#team-list) | [Compare stats with K or I](wiki/combat.md#weapon-stats) | [Find teammates with M](wiki/world.md#exploration) |

- **Double-click an enemy** to sprint into weapon range and start attacking. Press **Space** to target the nearest visible enemy within ten tiles or your weapon’s reach, whichever is greater. If there’s no enemy nearby, you’ll run to a nearby resource and start gathering. Both actions work in caves.
- [Gatherers and miners](wiki/buildings.md#warehouses-and-workers) search the entire reachable map, work around mountains and use linked waygates. In 0.2.13, training extended a scout’s travel range.
- **Gathering XP** goes to the player who finishes the job. The team shares materials and combat XP.
- [Push to Talk](wiki/images/voice-settings.png) accepts mouse buttons. Select the talk binding in **Settings → Voice** and press **Mouse4**, **Mouse5** or another button.
- Steam compresses world updates. The cave camera and guards move smoothly between updates. The minimap shows teammates in your area and points toward distant players.
- [Screen-edge arrows](wiki/images/directions.png) point to the campfire in gold and to off-screen teammates in blue. Each label shows distance from your character.
- Voice Activation includes the quiet start of a phrase and stays open through short pauses. Nearby effects fade with distance. Only the player picking up personal loot hears it.
- Talk or press **Y** while building, checking equipment or browsing talents. To speak while minimized, turn on [Settings → Voice → Background Mic](wiki/multiplayer.md#voice-chat). It starts off. With push to talk, pressing the assigned key or mouse button in another app can transmit your voice.
- Ground enemies and daytime route lines follow open passages, even when the nearest wall would be quicker to break. A sealed base still forces a breach.

### New in 0.2.11

- **Steam P2P** sends movement changes immediately. Between updates, the game briefly estimates where teammates are moving. Their names, effects and map markers follow them. The host still determines movement and collisions.
- **[Building controls](wiki/buildings.md#managing-buildings)** let you move or dismantle finished structures between waves. Right-click a structure, press **8** and left-click a destination to move it for free. Press **9** twice to dismantle it and recover construction and upgrade materials.
- **[Fog of war](wiki/world.md#exploration)** hides enemies and bosses in the world and on both maps. You can no longer target them through fog. Attack routes and portals remain visible.
- **Ń** now displays correctly in menus, chat, map markers and player names.

[![Warehouse panel with Move and Dismantle actions](wiki/images/warehouse-menu.png)](wiki/buildings.md#managing-buildings)

Use the same version on every computer for co-op. Existing v36 saves still work.

### New in 0.2.10

Player names above characters now have a transparent background and a subtle text shadow. The name and microphone icon move clear of the progress bar when gathering, mining or drawing a bow. Use the same version on every computer for co-op. Your v36 saves still work.

| [![Gathering on the surface](wiki/images/mining-label.png)](wiki/images/mining-label.png) | [![Mining iron underground](wiki/images/cave-mining-label.png)](wiki/images/cave-mining-label.png) |
| :---: | :---: |
| **Surface** | **Caves** |

### New in 0.2.9

When hosting over **Steam P2P** or **IP**, choose **New world** to set up a map or **Load game** to resume a multiplayer save. Both modes share the host’s live save, quick save and six manual slots. The session opens once the world is ready.

Steam profile names can now include letters and symbols outside the pixel font. The game uses Windows fonts to display these names above players, in chat, in the speaker list and under **Settings → Team**. The limit is 16 Unicode characters. Version 0.2.9 introduced a new network format. Your v36 worlds still work.

| [![Choose New World or Load Game when hosting](wiki/images/host-world.png)](wiki/multiplayer.md#host-a-world) | [![Greek and Cyrillic player names above characters and in chat](wiki/images/steam-names.png)](wiki/multiplayer.md#steam-p2p) |
| :---: | :---: |
| **[Start or resume a world](wiki/multiplayer.md#host-a-world)** | **[Steam player names](wiki/multiplayer.md#steam-p2p)** |

### New in 0.2.8

Use the same version on every computer for co-op. Your v36 worlds still work.

- **Settings → Audio → Voice Chat** adjusts all incoming voices independently of music and effects. Open **Esc → Settings → Team** in co-op to adjust one player.
- Start Steam before Eclipse. If no App ID is configured, Eclipse uses test App ID **480** automatically. Host and guest names refresh when Steam profiles finish loading.

| [![Audio settings with the Voice Chat slider](wiki/images/audio-settings.png)](wiki/multiplayer.md#speaker-volume-and-reception) | [![Individual volume controls in the Team tab](wiki/images/team-settings.png)](wiki/multiplayer.md#speaker-volume-and-reception) |
| :---: | :---: |
| **[Adjust all voices](wiki/multiplayer.md#speaker-volume-and-reception)** | **[Adjust one player](wiki/multiplayer.md#speaker-volume-and-reception)** |

### New in 0.2.7

**Talk to your team on Steam or IP.** Voice follows each speaker’s position as you rotate the camera. Everyone needs the same game version. Your existing v36 saves still work.

| [![Voice and microphone settings](wiki/images/voice-settings.png)](wiki/multiplayer.md#voice-chat) | [![Individual volume controls and reception indicators](wiki/images/team-settings.png)](wiki/multiplayer.md#speaker-volume-and-reception) | [![Ash speaking while Rowan types a message](wiki/images/voice-chat.png)](wiki/multiplayer.md#team-chat) |
| :---: | :---: | :---: |
| **[Set up your microphone](wiki/multiplayer.md#voice-chat)** | **[Adjust each speaker](wiki/multiplayer.md#speaker-volume-and-reception)** | **[Team chat and whispers](wiki/multiplayer.md#team-chat)** |

- In **Settings → Voice**, choose **Push to Talk** and hold **Z** or **L3**, or select **Voice Activation** and check the threshold with **Mic Test**. The microphone starts off.
- **Global** reaches the whole session. **Local** fades with distance and stays within the same area. The speaker list shows a Steam avatar when available or a character portrait. In **Settings → Team**, adjust each player from 0 to 200% or press **Enter** to mute them. **Received** shows how many recent voice packets reached you.
- Press **Y** to type a global message. Press **Tab** to select a whisper recipient. **Enter** sends and **Esc** cancels.

### New in 0.2.6

[![Rowan and Ash coordinating a defense with names above their characters and in team chat](wiki/images/chat.png)](wiki/multiplayer.md#team-chat)

- **Recognize your teammates.** Names appear above visible players and in [team chat](wiki/multiplayer.md#team-chat). Steam sessions use profile names. For LAN or direct IP, set **Multiplayer → IP → Your name** before hosting or joining. The game remembers up to 16 characters.
- **Test Steam co-op.** In 0.2.6 and 0.2.7, choose **Multiplayer → Steam P2P → Enable Steam test** if you have no App ID, then restart Eclipse with Steam running. See [Steam setup](wiki/multiplayer.md#steam-p2p).

Everyone in the session needs the same game version. Your 0.2.5 worlds still use save format v36.

### New in 0.2.5

| [![A scout and a miner beside an active waygate](wiki/images/waygate.png)](wiki/buildings.md#waygates) | [![Warehouse training with copper and sapphire costs](wiki/images/specialists.png)](wiki/buildings.md#scouts-and-miners) | [![A team chat message above a player](wiki/images/chat.png)](wiki/multiplayer.md#team-chat) |
| :---: | :---: | :---: |
| **Waygates** | **Worker training** | **Team chat** |

- **Send workers on expeditions.** Right-click a staffed warehouse and press **4** to choose a resource. A gold `*` above the roof means all resources. Research **Warehouse II** to assign scouts who reveal the map or miners who seek copper and sapphires.
- **Link two locations.** After wave 6, with Warehouse II and 84 XP, learn [Waygate](wiki/buildings.md#waygates). Build one within seven tiles of a warehouse and the other near a deposit. Workers travel for free. Press **E** to travel for one sapphire, or upgrade the departure gate for free trips.
- **Improve your base.** Tier II buildings unlock [ranks four and five](wiki/buildings.md#managing-buildings). Train builders to walk faster and repair more HP per second. Leave one tile between new buildings, including diagonally. Walls, gates and spikes can touch. Older bases keep their layout.
- **Rotate the view** by dragging with the middle mouse button. Reverse the direction in [Settings → Controls](wiki/world.md#camera-controls). Cloud shadows stay aligned with the ground, and right-dragging no longer opens buildings.
- **Chat with your team.** Press **Y** to type and **Enter** to send. Speech bubbles appear above visible teammates.

Use the same build for co-op. **Back up your world before saving in v36.** Version 0.2.4 cannot load the new format.

### New in 0.2.4

| [![Language selection in General settings](wiki/images/options.png)](#language-and-navigation) | [![Builder and gatherers wearing distinct outfits](wiki/images/workers.png)](wiki/buildings.md#warehouses-and-workers) | [![Separate music and ambience controls](wiki/images/audio-settings.png)](wiki/images/audio-settings.png) |
| :---: | :---: | :---: |
| **English and Polish** | **Worker models** | **Sound and music** |

- **Choose your language** in **Settings → General**. Each player can switch independently. Tabs organize equipment, talents, construction, research, multiplayer and settings.
- **Recognize workers at a glance.** The builder and three gatherers have distinct outfits, tools and work animations. Moving cloud shadows cross land and water.
- **Hear the seasons change.** Sixteen melodies and sixteen nature soundscapes follow the season and time of day. Battle music starts during waves and nearby cave encounters. Adjust the music separately in **Settings → Audio**.
- **Install from GitHub Releases.** The Windows x64 installer includes Steam support and the updater. All 48 sounds are embedded in the game. This release keeps the v34 save format.

### New in 0.2.3

- After wave 5, learn the warehouse plan and select **Military → 2** to build a [builder’s house](wiki/buildings.md#builder). Your builder speeds up construction and restores damaged buildings between attacks.
- The main menu checks for a newer release on startup. A notification in the bottom right lets you begin the update or dismiss it.

### New in 0.2.2

The menu can now start the updater when you launch the game from Windows Explorer or a shortcut. Version 0.2.2 uses the same v33 saves as 0.2.1.

### New in 0.2.1

- Explore on foot to clear the [fog of war](wiki/world.md#exploration). Fog hides enemies and bosses in the world and on both maps. You can only target them on explored ground. Follow the forecast lines to a [portal on each attacking side](wiki/waves.md#read-the-forecast).
- Hover over a plan in **Research** to read its purpose and requirements.
- Press **I** and select an item. **C** opens a [side-by-side comparison](wiki/equipment.md#compare-gear). **Delete** previews [salvage](wiki/equipment.md#salvage-and-crafting).

## Updating the game

**First installation** · [Download the Windows x64 installer](https://github.com/damian5602/eclipse-last-bastion-updates/releases/download/v0.2.19/Eclipse-Last-Bastion-0.2.19-win64-Setup.exe) and run it. Setup includes the game, Steam support and the updater. Launch **Eclipse - Last Bastion** from the Start menu.

**Already installed?** Use the in-game update menu or download the updater and its signed game package from the [latest release](https://github.com/damian5602/eclipse-last-bastion-updates/releases/latest).

### Update notification

Starting with 0.2.3, the game checks GitHub for a newer version in the background when it starts at the main menu. The check only requests release information. Close the notice with **X** to keep playing. If you are offline, the menu still works.

**From 0.2.15**, select **Update and restart** in the bottom right. The game downloads the package, checks its signature and version, then automatically installs the newer version and restarts. You can press **Esc** to cancel during the download. If verification fails or the package is already installed, the game stays open. The same rules apply to local packages.

[![Example update notification with a simulated newer version](wiki/images/update-notice.png)](wiki/images/update-notice.png)

*The version offered in this example is simulated. See [Releases](https://github.com/damian5602/eclipse-last-bastion-updates/releases/latest) for the current download.*

### From version 0.2.0 or later

**If 0.2.0 or 0.2.1 reports a missing EclipseUpdate.exe even though it is present**, save your world, close the game and run `EclipseUpdate.exe` directly from `%LOCALAPPDATA%\Programs\Eclipse Last Bastion`. Confirm the update. This one-time workaround gets you to the fixed version. If you have an older `Eclipse.eup` in that folder, move it out first or replace it with the latest signed package.

1. Save your world and return to the main menu.
2. Select **Updates → Download and install**. On 0.2.14 and earlier, choose **Check for updates**.
3. If you are updating **from 0.2.14 or earlier**, select **Install and restart** after verification. Starting with 0.2.15, the game handles this step automatically.
4. The game restarts at the main menu. Choose **Load game** for a solo world, or load your group save as the host.

### From version 0.1.0

1. Close the game and download [EclipseUpdate.exe](https://github.com/damian5602/eclipse-last-bastion-updates/releases/latest/download/EclipseUpdate.exe).
2. Place it next to `Eclipse.exe`. The default installation folder is `%LOCALAPPDATA%\Programs\Eclipse Last Bastion`.
3. Run `EclipseUpdate.exe` and confirm the update. It downloads the package, checks its signature and version, replaces the game files and starts the game.

**Offline update.** Download [Eclipse.eup](https://github.com/damian5602/eclipse-last-bastion-updates/releases/latest/download/Eclipse.eup) on a connected device. On 0.2.0 or later, select **Updates → Select local file** and choose the file. On 0.1.0, place both downloads beside `Eclipse.exe` before running the updater.

Updates leave your saves and preferences in your Windows profile. Back up important worlds before saving them in a newer format. Everyone in a co-op session needs the same game version.

## Controls

These are the default bindings during play. Open panels use the number keys for their own choices.

| Keyboard or mouse | Action |
| --- | --- |
| WASD / left-click ground | Move manually / walk to a destination |
| Shift / double-click | Sprint / run to a destination, resource or enemy |
| Left-click a resource or enemy | Gather automatically or keep attacking the selected target |
| E | Interact, collect loot, enter, use a workbench or operate the bed |
| 1 / 2 / 3 / 4 / 5 | Starting weapon / axe / pickaxe / two other weapon slots |
| F / V / Q | Hold to attack / dodge / weapon skill |
| 6 / 7 | Equipped active abilities |
| 8 / 9 / 0 | Health / mana / stamina potion |
| B / J / K / I | Build / research / character / backpack |
| C / Delete in backpack | Compare equipment / preview salvage |
| Right-click a building / N | Manage the building / hire at a warehouse |
| 8 / 9 in the building panel | Between waves, move a finished building for free with 8 and left-click, or press 9 twice to dismantle it and recover materials |
| R / U / X / O | Rotate / upgrade / repair / operate a gate |
| H / L | Approach cottage or mine, or find stairs or tunnel underground |
| M / F7 / C | Surface map / minimap / copy seed |
| Right-drag / mouse wheel | Pan without opening building menus / zoom |
| Middle-drag left or right | Rotate the surface view. Reverse direction in [Settings → Controls → Invert camera rotation](wiki/world.md#camera-controls) |
| 4 in a staffed warehouse | Choose a resource or job. The roof icon shows the assignment, with `*` for all resources |
| Hold Tab in co-op | Show connected players, ping to the host and voice activity |
| Y / Tab in chat / Enter / Esc | Open global chat / cycle whisper recipients / send / cancel |
| Hold Z or L3 | Push to Talk. You can bind a mouse button in Settings → Voice |
| Space | Follow your hero and approach the nearest enemy or resource. Hold to keep gathering |
| Home / G | Reset camera and zoom / view campfire |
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
| Right stick click / LB + right stick click | Same as Space / operate gate |
| Back / Start | Toggle 8× time / session menu |

## Saves and settings

**Live Save** runs continuously after you choose a weapon. The game writes changed snapshots in the background. Normal exit finishes the last write. After a crash, resume from the last completed write. Starting or loading another world replaces the live save for that mode as you play.

**Keep a separate checkpoint.** Open **Esc → Save game** to choose one of six slots or the quick save. Solo and hosted worlds have separate slots. **F5** overwrites the current quick save and **F9** loads it. In multiplayer, the host saves the whole team, including disconnected characters.

**Resume a multiplayer world.** Choose **Steam P2P → Create private lobby** or **IP → Host session**, then **Load game**. Select **Live Save**, the host’s quick save or a numbered slot. Guests can [rejoin with Auto](wiki/multiplayer.md#returning-players). For an older save, pick the right character by player number, level and free points.

Your saves and preferences live in `%APPDATA%\EclipseEngine\LastBastion\`. Version 0.2.19 reads older saves and writes v42. Keep a backup before opening a world if you plan to return to an earlier version. The save records worker cargo, coal, waygate timers, expedition enemies, deposits, personal chest claims, Outcast camps, raids, Watchtower intelligence, base alerts and Void resources. Worlds from before 0.2.16 start with **Normal** raid frequency. The live files are `live.ecl` for solo and `lan-live.ecl` for co-op. Keep your own `options.cfg` when moving an IP profile to a new PC. Existing barracks keep their original squad size when you load an older world. Saves through v34 start with **All**. The v35 format keeps each worker’s filter.

Open **Settings → Audio** to adjust master volume, ambience, effects and music separately. In 0.2.8, **Voice Chat** here and **Voice Volume** under **Settings → Voice** control the same saved level. For [individual volume](wiki/multiplayer.md#speaker-volume-and-reception), open **Settings → Team** during co-op. Music starts at 60%. Set it to zero to keep nature sounds and combat cues, or press **F8** to mute sound and pause microphone transmission.

[![Audio settings with independent music volume](wiki/images/audio-settings.png)](wiki/images/audio-settings.png)

Other settings include fullscreen and automatic window sizing, frame limits, depth of field, keyboard bindings, controller dead zones and cursor sensitivity. The interface scales for high resolutions, including ultrawide displays and 4K.
