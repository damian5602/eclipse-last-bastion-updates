# Eclipse: Last Bastion changelog

[Player guide](README.md) · [Update instructions](README.md#updating-the-game) · [Latest release](https://github.com/damian5602/eclipse-last-bastion-updates/releases/latest)

The latest Windows release includes a full installer and the files for updating an existing installation. This page keeps the changes and save compatibility information for earlier releases.

## 0.2.19 — 2026-12-29

**Waygates and Workers** · [Travel](wiki/buildings.md#waygates) · [Worker training and coal](wiki/buildings.md#warehouses-and-workers)

- Connect more than two waygates and choose a destination on the map. Travel has a preparation phase, a visible timer and an individual cooldown.
- Workers deliver batches of five to ten harvests. Strength upgrades increase capacity. Mine coal from black veins or assign a warehouse miner.
- Live saves retry temporary Windows file locks. Save format v42 preserves cargo, mined coal, trips and cooldowns. Back up older worlds first and use matching co-op builds.

## 0.2.18 — 2026-12-29

**Expedition Fixes** · [Portal requirements](wiki/dungeons.md#ancient-portals) · [Technology tree](wiki/industry.md#technology-tree)

- Fixed attacks that never landed in magma chambers and on astral islands. Melee strikes, projectiles and poison now resolve in each expedition, even when the host is elsewhere.
- Locked expedition entrances show the missing requirement. The ancient portal points to the workbench and shows the full Technomagic shortcut. The entry prompt appears when the passage opens.
- Existing 0.2.17 worlds continue in save format v41. Update the host and guests together.

## 0.2.17 — 2026-12-27

**Wild Passages** · [Expedition guide](wiki/dungeons.md#wild-passages) · [Research requirements](wiki/buildings.md#plan-catalogue)

- Added two magma chambers and two astral islands with separate enemies, mineral deposits and personal chests. Save format v41 tracks all four areas.
- Added first-lesson prerequisites, a workbench requirements panel and consistent Military and Void plan ordering in both menus.
- Hold Space or the right stick button to gather successive resources.
- Scouts can explore the entire reachable surface. Training expands their sight radius.
- Both Watchtower tiers detect Void rifts anywhere on the map. Outcast detection is unchanged.
- The world map shows worker roles and distances. The minimap tracks nearby workers and points toward distant ones.
- Back up your world before loading it. Older builds cannot read v41 saves. Everyone in co-op needs 0.2.17.

## 0.2.16 — 2026-12-27

- Add [the Outcasts](wiki/outcasts.md), ten animated human roles, growing camps, scout interception, daylight raids and Watchtower intelligence upgrades. Set raid frequency when creating a world.
- Warn the whole team when enemies damage the base. Show the affected structure and its HP, pulse both maps and stop accelerated time.
- Use save format v40 for campaigns and alerts. Back up v39 worlds first. Multiplayer requires matching builds.
- From day two, an extra Void Rift may open during daylight. The five-site limit still applies.
- Watchtowers flash and ring a bell for the team. A six-second alert shows the direction and distance, and both maps highlight the site.
- Keep campfire and teammate directions clear of the wave panel and action bar.
- Warehouse workers walk out and return between jobs, use waygates on the way home and resume their trip after loading a save.
- Enemy animations use 24 frames with distinct strides, wingbeats, attack windups, spell recovery and hit reactions. Health bars sit above flying enemies.

## 0.2.15 — 2026-12-27

- Discover [Void Rifts](wiki/void.md) from day two. Fight six new creatures, recover a shared chest or contain a rift for a supply of Shadow Essence.
- Learn five Void plans, equip relics, hire a hunter and send a barracks escort. Gatherers avoid corrupted ground.
- Read the illustrated English **What's New** window on the first launch of each version or reopen it from the main menu.
- Saves use v39. Back up older worlds before loading them and use the same build for co-op.
- Start an update from the main menu in 0.2.15. When the updater verifies a newer package, the game installs it and restarts automatically. This works for downloads and local files.

## 0.2.14 — 2026-12-26

- Live Save continuously records solo and hosted games separately. Quick saves and six manual slots remain independent.
- Auto now restores a guest’s character using their Steam account or local IP profile. In older worlds, choose an unlinked character by number, level and free points.
- Loading another world during a session matches connected guests to their saved characters even if the player numbers differ.
- Mic Gain defaults to 200% and ranges from 50% to 400%. It affects the local meter, voice activation and push to talk.
- Saves use v38. Keep original files to play on older versions. Update everyone in the session to 0.2.14.

## 0.2.13 — 2026-12-26

- Barracks cover five tiles at tier I and six at tier II. Right-click a completed barracks and press **4** to train up to three additional defenders at tier I or five at tier II.
- The barracks panel shows the current squad, unit cap, range and next recruitment cost. Moving the barracks keeps the recruits, and dismantling refunds their cost.
- World saves now use v37 for barracks recruitment. Existing worlds retain their original squad size. Keep a backup for older versions and use matching builds for co-op.

## 0.2.12 — 2026-12-26

- Double-click an enemy to sprint into range. Space targets the closest nearby enemy, then nearby resources if no enemy is present. Works above and below ground.
- Gatherers and miners search reachable terrain across the map, including routes around mountains and through waygates.
- Gathering and mining XP belongs to the player who completes the job. Materials and combat XP stay shared. Returning characters keep their XP and new slots start at zero.
- Bind Push to Talk to a mouse button, including Mouse4 or Mouse5, in Settings → Voice.
- Hold Tab to see the team, ping to the host and voice status. Teammate names appear on the map and minimaps in the same area.
- Screen-edge arrows track the campfire and off-screen teammates, with names and distances.
- Steam P2P compresses world snapshots. The cave view interpolates player movement and guards between snapshots.
- Voice Activation keeps the preceding 100 ms and bridges pauses up to 500 ms. Effects fade with distance and personal loot sounds are private.
- Use voice and text chat over game panels. Background microphone transmission is optional and disabled by default.
- Ground enemies and route previews prioritize open corridors over breaking walls.
- Hover over character and equipment stats for weapon scaling, resource use and modifier limits.
- Multiplayer requires matching builds. World saves remain at v36.

## 0.2.11 — 2026-12-26

- Steam P2P sends changes in movement immediately and limits the queue of outgoing world updates. Teammates, names, effects and map markers move together between updates.
- Right-click a finished building between waves to move it for free or dismantle it after confirmation. Dismantling returns construction and building upgrade materials.
- Fog hides enemies and bosses in the world, on the map and on the minimap. Hidden enemies cannot be targeted.

- Fixed **Ń** appearing as an underscore in the game's pixel font.
- Use matching versions for co-op. World saves remain at v36.

## 0.2.10 — 2026-12-26

- Removed the solid background behind player names. Names and microphone icons stay clear of gathering, mining and bow progress bars.

## 0.2.9 — 2026-12-26

- Choose **New world** or **Load game** before opening a Steam lobby or IP session. Both use the same multiplayer saves. Empty or damaged slots leave the session closed.
- Fix Steam names appearing as P1 or P2 when the game font had none of the profile’s characters. Nameplates, chat, voice indicators and Team settings now support Unicode names.
- Use matching game versions for co-op. The network format changed to carry up to 16 Unicode characters. World saves remain at v36.

## 0.2.8 — 2026-12-26

- Adjust all incoming voices in **Settings → Audio → Voice Chat**. The slider shares the level saved in **Settings → Voice**. Use **Settings → Team** for one player.
- Start Steam P2P with test App ID 480 automatically when no ID is configured.
- Refresh host and guest names when Steam profiles load late. A temporary lookup failure keeps the last known name.
- Use matching versions in co-op. World saves remain at v36.

## 0.2.7 — 2026-12-26

- Choose push to talk or voice activation for IP and Steam P2P. Check the microphone locally and adjust the threshold, input device and incoming volume.
- Send voice globally or within 18 tiles in the same area. See active speakers, Steam avatars or character portraits, and mute players individually.
- Hear voices in stereo as you rotate the camera. Adjust each teammate from 0 to 200% and check the percentage of voice packets received in order.
- Press Y for timestamped global chat and Tab to whisper to one teammate.
- Use matching builds in co-op. The world save format stays at v36.

## 0.2.6 — 2026-12-26

- See player names above visible characters and in team chat. Matching names get a player number so you can tell them apart.
- Set a saved name of up to 16 characters for LAN and direct IP. Steam P2P uses Steam profile names automatically.
- Enable the optional Spacewar test from the Steam P2P menu when launching outside Steam without an App ID. Restart to use App ID 480. The game preserves any existing `steam_appid.txt`.
- Co-op requires matching game versions. World saves remain at v36.

## 0.2.5 — 2026-12-26

- Hold the middle mouse button and drag sideways for smooth camera rotation. Reverse the direction in Controls. Cloud shadows stay aligned with the terrain, and dragging with the right mouse button no longer opens buildings.
- Leave one tile between new buildings. The placement preview highlights conflicts. Walls, gates and spikes can touch. Existing bases keep their layout.
- Set a gathering preference at each staffed warehouse with **4**. A resource icon or a gold `*` above the roof shows the assignment.
- Press **Y** in co-op for team chat. Nearby players can see a speech bubble above the speaker.
- Mine copper and sapphires for the last two of five improvement ranks. Train builders in walking speed and repair rate. Research Warehouse II to assign miners and scouts.
- Build two waygates after wave 6. Workers use linked gates for free and scout or gather around the exit.
- The new save format is v36. Keep a backup for 0.2.4 and use matching builds for multiplayer.

## 0.2.4 — 2026-12-26

- The Windows x64 installer is now available directly from GitHub Releases.
- Choose English or Polish in **Settings → General**. Each co-op player can choose independently. Tabs group related actions in the inventory, character, construction, research, multiplayer and settings menus.
- The builder and three gatherers have distinct appearances and work animations. Moving cloud shadows cross land and water.
- Explore with 16 seasonal melodies and 16 nature soundscapes that change with the time of day. *Hold the Eastern Gate* plays during waves and nearby cave encounters. **Settings → Audio** has a separate music slider.
- All 48 sounds are embedded in the game. Save files stay on v34. Use the same game version on every computer in co-op.

## 0.2.3 — 2026-12-26

- Unlock the builder’s house after wave 5 with 60 XP. Research the fourth plan on the sixth workbench page. Once the builder reaches a job, construction runs at double speed. When the queue is empty, the builder repairs structures for free and takes shelter during attacks.
- Research tier II after wave 8 for triple construction speed and repairs of 4 HP per second.
- The main menu checks for updates in the background. A notification in the bottom right lets you download and verify the package before restarting.
- Save format v34 records the builder’s position. Versions through 0.2.2 cannot read v34.

## 0.2.2 — 2026-12-26

- Fixed the false `BRAK ECLIPSEUPDATE.EXE` error when starting the updater from a game launched through Explorer or a Windows shortcut. The menu distinguishes a missing file from a launch failure.
- Kept the v33 save format from 0.2.1.

## 0.2.1 — 2026-12-26

- Explore on foot to clear fog of war. Panning leaves unexplored terrain hidden. The whole team shares discoveries.
- Daytime approach lines reveal one portal per attack direction. Enemies emerge in sequence at night. Saving during a wave preserves the spawn queue.
- Hover over any of the 19 research plans available in this version to see its purpose.
- Open the backpack with **I** and press **C** to compare gear side by side. **Delete** previews salvage, **Enter** confirms and **Esc** cancels. Unequip worn items first.
- Save format v33 requires version 0.2.1 or later.

## 0.2.0 — 2026-12-26

- Right-click a building to improve its stats. Each warehouse can hire its own gatherer and improve their speed and strength.
- Unlock barracks after wave 5, the archery range after wave 8 and the ballista after wave 10 on the sixth workbench page. Improve the garrison and its attacks.
- **Enter** toggles 8× speed until the attack. **E** opens a nearby workbench.
- Equipment moves with the character. Buildings have distinct construction and research effects.
- Added updates from the main menu. Save format v32 requires version 0.2.0 or later.
