# Multiplayer

[Player wiki](../README.md#player-wiki) · [Controls](../README.md#controls) · [Save files](../README.md#saves-and-settings)

| [![Shared world](images/marker.png)](#shared-world)<br>**[Shared world](#shared-world)** | [![LAN and direct IP](images/menu.png)](#lan-and-direct-ip)<br>**[LAN and direct IP](#lan-and-direct-ip)** | [![Steam P2P](images/pause.png)](#steam-p2p)<br>**[Steam P2P](#steam-p2p)** |
| :---: | :---: | :---: |

## Shared world

[![Naming a marker on the world map](images/marker.png)](images/marker.png)

Use the same game version on every computer. The host runs the world and manages time, saves and restarts. Opening a menu in multiplayer leaves the world running.

The team shares the world, XP, building materials, crystals, research, construction queue, workers, potions and campfire. **Each player keeps** their own health, stamina, mana, skill choices, equipment, runes, loot and crafting parts. Check with your group before spending shared crystals on personal upgrades.

**Coordinate exploration.** Name a marker on the map with **M** and a right-click. Discoveries persist in the host's save. Only the host can speed up daylight with **Enter**. After a successful defense, everyone must use the cottage bed to advance to dawn.

## Team chat

Press **Y** during play, type up to 60 characters and press **Enter** to send. **Esc** cancels. Opening chat shows the last eight messages. They stay out of save files. The world keeps running while you type.

Everyone in the session receives messages, including players in other areas. A speech bubble appears above each visible speaker in your area for a few seconds. The number after **P** identifies the player slot.

[![Team chat and speech bubbles above the players](images/chat.png)](images/chat.png)

## LAN and direct IP

[![Main menu with Multiplayer and the game version](images/menu.png)](images/menu.png)

1. Open **Multiplayer → IP**. The host selects a network address and port, then **Host session**. The default game port is TCP 27015.
2. Guests choose the **LAN hosts** tab or enter the host's address and port. Discovery uses UDP 27016.
3. Choose **Auto** for a first connection. The host occupies slot 1 and guests occupy slots 2–8. Note your slot and select it when reconnecting to recover your character.

Use direct IP on trusted networks. This mode has no session password or transport encryption.

## Steam P2P

[![Session menu opened with Esc during solo play](images/pause.png)](images/pause.png)

1. Each player signs into a separate Steam account with access to the same AppID and launches the same game version.
2. The host selects **Multiplayer → Steam P2P → Create private lobby** and starts a world.
3. The host opens **Esc → Invite friends**. Guests accept the Steam invitation through the overlay with **Shift + Tab**.
4. If the overlay is unavailable, the host can share their SteamID64 for manual joining.

The Windows package includes `steam_api64.dll`. The development file `steam_appid.txt` is separate. For a local test outside Steam, place that file next to `Eclipse.exe` with the test AppID `480` on a single line. Steam may display *Spacewar* during this test.

### Connection checklist

1. Compare the version shown in the main menu. Everyone should [update](../README.md#updating-the-game) before joining.
2. For LAN, check that you selected the network adapter shared by both PCs. If discovery fails, enter the host address and game port manually.
3. For Steam, check that Steam was running before launch and that both accounts use the same AppID. Only a Steam host in a lobby sees the invitation option.
4. To resume a hosted session, the host loads the multiplayer save. Guests should return to their previous slots.

---

← [Cottage and dungeons](dungeons.md) · [Wiki home](../README.md#player-wiki)
