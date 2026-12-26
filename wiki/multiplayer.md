# Multiplayer

[Player wiki](../README.md#player-wiki) · [Controls](../README.md#controls) · [Save files](../README.md#saves-and-settings)

| [![Shared world](images/marker.png)](#shared-world)<br>**[Shared world](#shared-world)** | [![LAN and direct IP](images/menu.png)](#lan-and-direct-ip)<br>**[LAN and direct IP](#lan-and-direct-ip)** | [![Steam P2P](images/pause.png)](#steam-p2p)<br>**[Steam P2P](#steam-p2p)** |
| :---: | :---: | :---: |

## Shared world

[![Naming a marker on the world map](images/marker.png)](images/marker.png)

Use the same game version on every computer. The host runs the world and manages time, saves and restarts. Opening a menu in multiplayer leaves the world running.

The team shares the world, combat XP, building materials, crystals, research, construction queue, workers, potions and campfire. Only the player who finishes gathering a resource or mining a vein earns the XP for that job. Returning players keep their XP when they rejoin the same character. A new slot starts at zero XP. **Each player keeps** their own health, stamina, mana, skill choices, equipment, runes, loot and crafting parts. Check with your group before spending shared crystals on personal upgrades.

**Coordinate exploration.** Name a marker on the map with **M** and a right-click. Discoveries persist in the host's save. Only the host can speed up daylight with **Enter**. After a successful defense, everyone must use the cottage bed to advance to dawn.

### Host a world

[![Host menu with New World and Load Game](images/host-world.png)](images/host-world.png)

Open **Multiplayer → Steam P2P → Create private lobby** or **Multiplayer → IP → Host session**.

- **New world** opens the seed, map size, terrain and difficulty settings. Choose **Start** to begin.
- **Load game** shows the host’s live save, quick save and six manual slots. IP and Steam P2P share these saves. Solo worlds stay separate. Select a slot to open the saved world with the team’s progress.

**Esc** goes back without starting a session. An empty or damaged save leaves the list open.

### Returning players

[![Choose a saved player by number, level and unspent points](images/returning-players.png)](images/returning-players.png)

1. The host opens **Load game → Live Save** to continue the latest hosted world. For a checkpoint from before 0.2.14, open the original quick save or numbered slot instead.
2. Guests leave **Player number** on **Auto**. If the save has unlinked characters, choose your old number using the level and free points as a guide. **New character** uses a free slot if one is available. If you are unsure, press **Esc** and check with the host before choosing.
3. The host’s live save records the link as you play. Next time, load that live save or a newer manual checkpoint. Reopening the original, unchanged file will ask again.

Steam identifies you by account. IP uses a random player ID stored in your own `options.cfg`. Keep that file when moving to another PC. Sharing it with another player would give both of you the same IP profile. Steam and IP profiles are separate, so use the same connection mode to return to a linked character.

The host saves positions on the surface and inside cottages and caves, as well as levels, unspent points, talents, equipment and personal inventory. Live saves continue while the host browses a menu. To keep several worlds or a checkpoint before a difficult wave, use a numbered slot.

## Team list

Hold **Tab** while playing to see everyone connected, including players in other areas. The host has 0 ms. Other rows show round-trip time to the host. Steam supplies a connection estimate. IP sessions measure a round trip using game messages. Dashes mean no measurement yet. The last column shows current speech, local mute or recent voice reception.

[![Team list showing host ping and voice activity](images/roster.png)](images/roster.png)

Steam P2P compresses shared world updates. Underground, the client smooths the camera and cave guards between updates. The host still determines movement, hits and pickups. All players need the same build.

## Voice chat

[![Voice settings with the microphone mode, input device, threshold, volume, test and channel](images/voice-settings.png)](images/voice-settings.png)

Use the same game version on every computer. The microphone starts off. You can listen without enabling it.

1. In **Settings → Voice**, choose an input device. Turn on **Mic Test** and speak. Only your local meter responds. **Mic Gain** sets the input level for both speaking modes, from 50% to 400%. Start at 200% and try 100% if the mic picks up too much background noise. The white mark shows the activation threshold.
2. Select **Push to Talk** to hold **Z** or press and hold the left stick (**L3**). Select **Talk**, then press a letter or a mouse button. **Mouse4** and **Mouse5** are the side buttons. The left, middle and right buttons keep their gameplay actions too. Press **Esc** to cancel. With **Voice Activation**, set the threshold above the background noise and below your speaking level. Lower it if words get cut off.
3. Choose who hears you. **Global** reaches everyone, including players in caves and cottages. **Local** stays in your area, fades beyond three tiles and stops at 18 tiles. Your choice controls outgoing voice.
4. Return to play. A microphone icon marks visible speakers. The list shows names, level meters and Steam avatars when available. IP sessions use character portraits.
5. Select a player in **Settings → Team** to mute or unmute their voice for yourself. **Voice Volume** sets the level of all incoming speech.

Voice Activation keeps up to 100 ms of recent sound in memory while waiting for speech. It sends this short lead-in when you start talking. Quieter syllables keep the microphone open, and short pauses of up to half a second stay in the same phrase.

Voice works in the building menu, backpack, talent tree and pause menu. **Background Mic** starts off. Enable it under **Settings → Voice** to talk while minimized or using another app. Voice Activation can pick up nearby conversations. With Push to Talk, even pressing the assigned key or mouse button in another app can transmit your voice. **F8**, typing in chat and the Steam overlay pause transmission. Mic Test always stays local.

Tools, building work and combat sounds fade from full volume at two tiles to silence at twelve. Cave walls block sound. Only the collector hears a personal pickup. These effects are independent of the Global and Local voice channels.

### Speaker volume and reception

**Everyone.** In 0.2.8, open **Esc → Settings → Audio → Voice Chat**. This 0–100% slider shares its saved value with **Settings → Voice → Voice Volume**, also available in 0.2.7. It changes what you hear from the team without changing microphone sensitivity.

[![Audio tab showing Voice Chat below Music](images/audio-settings.png)](images/audio-settings.png)

[![Team settings with different voice volumes and reception percentages](images/team-settings.png)](images/team-settings.png)

**One player.** During co-op, open **Esc → Settings → Team**. Drag a slider or use **Left / Right** to adjust one person from 0 to 200%. The white mark is 100%. Press **Enter** or click their name to mute them. Unmuting restores their previous level. These settings apply only to your current session.

Voice follows the speaker’s position relative to your character as you rotate the camera. Inside a cottage or cave, stereo follows the interior view. Global speech from another area plays in the center.

**Received** shows the percentage of recent voice packets received in order, over up to 50 packets. Green means 96–100%, amber 85–95% and red below 85%. The readout appears after ten frames and clears after five seconds of silence. The moving bars show voice level. Silence and speech filtered out of local range do not count as lost packets.

## Team chat

From 0.2.10, player names appear without a background above each character. The name and microphone icon leave room for the progress bar [on the surface](images/mining-label.png) and [in caves](images/cave-mining-label.png).

Press **Y** during play or over an open panel, type up to 60 characters and press **Enter** to send. **Esc** cancels and leaves the panel open. Finish editing a map marker or assigning a key before chatting. Opening chat shows up to eight messages. They stay out of save files. The world keeps running while you type.

**Global** is selected each time chat opens. Press **Tab** to cycle through connected teammates and back to Global. A purple **Whisper** is shown only in the sender’s and recipient’s histories. The host relays messages. Whispers have no speech bubbles.

Everyone in the session receives global messages, including players in other areas. A speech bubble appears above each visible speaker in your area for a few seconds. The same name appears above the character and in chat. If two people share a name, the game adds their player numbers. If no supported characters remain, you’ll see a label such as **P2**.

[![Team chat and speech bubbles above the players](images/voice-chat.png)](images/voice-chat.png)

## LAN and direct IP

[![Main menu with Multiplayer and the game version](images/menu.png)](images/menu.png)

1. Open **Multiplayer → IP → Your name** before hosting or joining. Type up to 16 characters and press **Enter** to save. Leave it blank to use your player number. The host selects a network address and port, then **Host session** and [chooses a world](#host-a-world). The game uses TCP 27015 by default. Voice uses UDP on the same port number.
2. Guests choose the **LAN hosts** tab or enter the host's address and port. Discovery uses UDP 27016.
3. Keep **Player number** on **Auto**. The host occupies slot 1 and guests occupy slots 2–8. See [Returning players](#returning-players) to recover a character from an older save.

If text works but you see **No voice link**, check that UDP can reach the host on the selected game port. UDP 27016 is reserved for LAN discovery.

Use direct IP on trusted networks. This mode has no session password or transport encryption.

## Steam P2P

Movement changes go to the host immediately. Between updates, the game estimates teammates’ movement for up to 66 milliseconds. If the connection stalls, the estimate stops advancing until another update arrives. The host determines the actual positions and collisions.

[![Session menu opened with Esc during solo play](images/pause.png)](images/pause.png)

1. Each player signs into a separate Steam account with access to the same AppID and launches the same game version.
2. The host selects **Multiplayer → Steam P2P → Create private lobby** and [chooses a world](#host-a-world).
3. The host opens **Esc → Invite friends**. Guests accept the Steam invitation through the overlay with **Shift + Tab**.
4. If the overlay is unavailable, the host can share their SteamID64 for manual joining.

Steam P2P uses your Steam profile name. The game supports up to 16 Unicode characters and uses Windows fonts for names outside the pixel font. Some symbols depend on the fonts installed on each computer. The IP name stays saved for your next LAN game.

[![Steam names using Greek and Cyrillic letters](images/steam-names.png)](images/steam-names.png)

### Resume a Steam world

1. The host chooses **Multiplayer → Steam P2P → Create private lobby → Load game**.
2. Choose **Live Save**, the quick save or a numbered slot. Once the lobby opens, guests can join. During play the host can still use **Esc → Load game** or **F9** for the quick save.
3. Accept the invitation or enter the host’s SteamID64 and choose **Join by ID** with **Player number** set to **Auto**. Follow [Returning players](#returning-players) if the host opened an older save.

### Test Steam outside the client

The Windows package includes `steam_api64.dll`. Start Steam and sign in before opening Eclipse.

- **0.2.8 and later.** With no App ID configured, Eclipse creates `steam_appid.txt` next to `Eclipse.exe` with test ID **480** on startup. It preserves any existing ID. The host checks Steam names once a second.
- **0.2.6 and 0.2.7.** Without an assigned ID, choose **Multiplayer → Steam P2P → Enable Steam test**, then restart Eclipse.

Check that both players see **App ID 480** in the Steam P2P menu. Steam may call the game *Spacewar*. Launch Eclipse on both computers before accepting an invitation.

### Connection checklist

1. Compare the version shown in the main menu. Everyone should [update](../README.md#updating-the-game) before joining.
2. For LAN, check that you selected the network adapter shared by both PCs. If discovery fails, enter the host address and game port manually.
3. For Steam, check that Steam was running before launch and that both accounts use the same AppID. Only a Steam host in a lobby sees the invitation option.
4. To resume a hosted session, the host loads the multiplayer save. Guests rejoin with **Auto**.

---

← [Cottage and dungeons](dungeons.md) · [Wiki home](../README.md#player-wiki)
