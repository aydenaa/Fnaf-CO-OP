# FNaF Co-op

Two players, one night shift. A co-op mod and one-click launcher for **Five Nights at Freddy's 1, 2, 3 and 4**, **Sister Location** and **Freddy Fazbear's Pizzeria Simulator** on Windows.

![FNaF Co-op launcher](docs/screenshots/launcher.jpg)

The host's game runs the night. The guest's copy of the game follows it: the same night, the same clock, the same animatronics, mask, flashlight and music box. Both players share one office, but each player has their own monitor, cameras, hallway lights and cursor.

---

## Download

The game download is the built launcher only, in the public repo **[aydenaa/Fnaf-CO-OP](https://github.com/aydenaa/Fnaf-CO-OP/releases/latest)**:

| File | What it is |
| --- | --- |
| `fnaf-coop-ui.exe` | The launcher. The co-op mods for FNaF 1, 2, 3, 4, Sister Location and Pizzeria Simulator are inside it. |

The source code is in this repo (`aydenaa/Fnaf-CO-OP-Source`), which is private. The public repo has only a README and the launcher exe.

**Auto-update:** the launcher checks the newest release of `Fnaf-CO-OP` when it starts. When a newer version is out, a green line says `UPDATE TO vX.Y.Z - click to get it`. One click downloads the new launcher, replaces itself and starts again. Your game folders and settings stay.

**Zips for a friend:** `fnaf1-coop.zip`, `fnaf2-coop.zip`, `fnaf3-coop.zip`, `fnaf4-coop.zip`, `fnaf5-coop.zip` and `fnaf6-coop.zip` (launcher, fonts, default `.ini`, `START-HERE.txt`) are in this repo's Releases. They are for you to send to your friend; they are not public.

## Quick start

1. Run `fnaf-coop-ui.exe`.
2. Pick your game in the tab row: **FNAF 1**, **FNAF 2**, **FNAF 3**, **FNAF 4**, **FNAF SL** or **FNAF 6**.
3. If the launcher says `no game selected`, press **change folder...** and pick the folder that holds the game exe.
4. **Host:** press **HOST**, then **LAUNCH GAME**. Give your friend the address the session panel shows (Radmin VPN or LAN).
5. **Guest:** type the host's address in **HOST IP**, press **JOIN**, then **LAUNCH GAME**.
6. Press **Allow** if Windows Firewall asks.

To play over the internet, both players install [Radmin VPN](https://www.radmin-vpn.com/) (free) and join the same network. LAN works too. The host and the guest need the same game and the same version.

### Keys in the game

| Key | Action |
| --- | --- |
| `Enter` | Open the co-op chat (`Enter` sends, `Esc` cancels) |
| `F4` | Your name |
| `F5` | Choose night (1-6) (host) |
| `F6` | Host address box (guest) |
| `F7` | Co-op HUD on/off |
| `F8` | Become host |
| `F9` | Join with the saved address |
| `F10` | Co-op off |

## What is shared

| Shared (the host is the source of truth) | Own on each PC |
| --- | --- |
| Night number, hour, clock | Monitor up/down and the camera view |
| Animatronics: position and state (FNaF 2: all 11, including Balloon Boy, the Puppet and Paper Pals) | Camera selected |
| Mask (put on / take off) | Office pan, hallway light buttons |
| Flashlight (Ctrl) and battery | Your own cursor |
| FNaF 2 music box winding | |
| FNaF 4: where you look (bed, left and right hall, closet), the hall flashes (Ctrl), the doors (Shift), the clicks | The game's own hotkeys and popup boxes (FNaF 4) |
| Sister Location: the current room (frame), the game objects in it (positions, visible/hidden, animations, their values) | Your own cursor |
| Pizzeria Simulator: the current room (frame), the game objects in it, the save (both players use the host's save) | Your own cursor |
| Guest clicks: the host holds its mouse button from the guest's press until the guest releases it | |
| Danger, jumpscare, game over, 6 AM, next day, title | |

The other player's cursor shows as a ring on your window: green = host, amber = guest. The HUD shows your role, the link state and the night.

Text chat goes both ways: the guest types to the host and the host types to the guest. The sender's name is added on the other PC.

## In-game chat

Press `Enter` in any of the six games to open the chat at the bottom-left of the game window. Type your message, press `Enter` to send, or `Esc` to cancel. `Backspace` deletes. The last 6 lines stay for 9 seconds.

The chat never takes the game's focus: the game window stays the front window while you type. The mod reads your keys itself and hides them from the game. The chat is a click-through overlay, so your mouse still works on the game. `Esc` closes the chat only after you let the key go, so it does not quit the game.

![Co-op chat](docs/screenshots/chat.png)

### Screenshots

| | |
| --- | --- |
| ![FNaF 2 night](docs/screenshots/fnaf2-office.jpg) | ![FNaF 2 cameras and the other player's cursor](docs/screenshots/fnaf2-cam11.jpg) |
| FNaF 2: the shared office | The guest's monitor, CAM 11, and the other player's cursor ring (red dot) |
| ![How to play](docs/screenshots/launcher-how-to-play.jpg) | ![Credits](docs/screenshots/launcher-credits.jpg) |
| The launcher's how-to-play page | The credits page |

## How it works

- The mod is a **`winmm.dll`** proxy in the game folder. The game loads it, and it ticks on the game's own frame clock (`timeGetTime`). Nothing in a single-player game changes: with `role=off` it only wraps the clock.
- The **host** sends a full snapshot of the shared state over UDP (`45871` FNaF 1, `45872` FNaF 2, `45873` FNaF 3, `45875` FNaF 4, `45876` Sister Location, `45877` Pizzeria Simulator) many times a second. For Sister Location and Pizzeria Simulator it sends a chunked state blob: the frame, the counters, and the game objects (position, hidden flag, animation, values). FNaF 4 also sends the input its game saw and the guest replays it, so both players see the same bedroom.
- The **guest** copies the snapshot into its own game and sends its actions as **intents** (mask up/down, flashlight on/off, wind the music box, a click at a point of the game window). For Sister Location and Pizzeria Simulator a click is a press intent and a release intent, so the host's button stays down as long as the guest holds it. The host applies each intent with the game's own rules, so animations, sounds and battery drain behave like the normal game.
- The launcher talks to the game DLL over a local link (`127.0.0.1:45874`) to show the live session state.
- No game files are included or changed. The launcher writes `winmm.dll` next to the game exe. Co-op is turned on and off by `role=` in the game's `.ini` (`fnaf1coop.ini`, `fnaf2coop.ini`, `fnaf3coop.ini`, `fnaf4coop.ini`, `fnaf5coop.ini`, `fnaf6coop.ini`): `off`, `host` or `guest`.
- Saves: FNaF 1/2/3/4 write to `%APPDATA%\MMFApplications\` (`freddy`, `freddy2`, `freddy3`, `fn4`) and Sister Location writes `sl`. The mod does not touch these. Pizzeria Simulator writes `FNAF6`; for that game the host sends its save to the guest, so both players have the same save.

## Supported game versions

| Game | Exe | Size | Check |
| --- | --- | --- | --- |
| FNaF 1 | `FiveNightsatFreddys.exe` | 231,442,963 bytes | PE time stamp `0x5562D670` |
| FNaF 2 | `FiveNightsatFreddys2.exe` | 217,749,606 bytes | PE time stamp `0x58CFD2A9` |
| FNaF 3 | `FiveNightsatFreddys3.exe` | 116,634,069 bytes | PE time stamp `0x58CFD2A9` (the size tells it from FNaF 2) |
| FNaF 4 | `FiveNightsatFreddys4.exe` | 522,913,104 bytes | PE time stamp `0x5562D670` + image size `0x105000` (the time stamp is the same as FNaF 1) |
| Sister Location | `SisterLocation.exe` | 950,556,728 bytes | PE time stamp `0x5774E053` |
| Pizzeria Simulator | `pizzeria-simulator.exe` | 308,254,063 bytes | PE time stamp `0x594CAB29` |

Other builds, repacks or wrapper tools may not work.

## Repository layout

```
fnaf-coop-ui/   the launcher (C, Win32): tabs, session panel, auto-update (GitHub Releases)
fnaf1-coop/     the FNaF 1 mod (C, x86 DLL) + its README and START-HERE.txt
fnaf2-coop/     the FNaF 2 mod
fnaf3-coop/     the FNaF 3 mod (also the shared net code and the sync tests)
fnaf4-coop/     the FNaF 4 mod (shared bedroom: world mirror + input replay)
fnaf5-coop/     the Sister Location mod (state blob mirror + guest clicks)
fnaf6-coop/     the Pizzeria Simulator mod (state blob mirror, guest clicks, save sync)
docs/           screenshots
```

Each game folder has its own `README.md` with the details of what is shared, the `.ini` keys and the HUD.

## Build from source

You need [Zig](https://ziglang.org/download/) 0.17 or newer and Python 3 on `PATH` (Git Bash on Windows).

```sh
# 1. the six mods (x86 winmm.dll in each */dist/)
(cd fnaf1-coop && sh build.sh)
(cd fnaf2-coop && sh build.sh)
(cd fnaf3-coop && sh build.sh)
(cd fnaf4-coop && sh build.sh)
(cd fnaf5-coop && sh build.sh)
(cd fnaf6-coop && sh build.sh)
# 2. the launcher, with the six mods inside it (+ the zips, + the exe in the root)
sh fnaf-coop-ui/make-release.sh
```

`make-release.sh` also prints the files to attach to a GitHub Release. The release steps are in [fnaf-coop-ui/RELEASING.md](fnaf-coop-ui/RELEASING.md).

## Status and limits

- Tested on one PC with a host copy and a guest copy of the game: link, mirror, mask, flashlight, music box, monitors/cameras, jumpscare, game over, 6 AM and the next night.
- Real mouse and keyboard input was tested with the launcher's two windows on one PC (`FNaF 2`).
- Chat was tested on one PC: two linked FNaF 3 games (messages both ways, the game keeps focus, `Esc` cancels), and FNaF 1, 2, 3 and 4 alone (open, type, send, cancel).
- FNaF 4 was tested with two copies on one PC: link, the night, the world mirror, the host's clicks and hovers, the guest's hovers and clicks, Ctrl and Shift on the focused window. Two PCs, jumpscares and the popup boxes are not tested yet for FNaF 4.
- Sister Location was tested with two copies on one PC: link, frame follow, object mirror (frame 2 and frame 5), a host change mirrored to the guest, a guest press-hold-release click on the title menu (the host keeps the button down until the guest releases it). Not tested: a full night, menus and minigames, and two PCs.
- Pizzeria Simulator was tested with two copies on one PC: link, frame follow, object mirror (frame 5 and frame 20), a host change mirrored to the guest, and the save sync (the host's `FNAF6` save goes to the guest, and a guest click that places an item writes the same save on both). Not tested: a full night and two PCs.
- **Not yet tested:** two separate PCs over Radmin VPN or LAN, and a full night played by two people. Please report what you find in [Issues](../../issues).
- Only the host's game runs the night. If the host quits or disconnects, the night stops.

## Credits

- Creator: **[@aydenaa](https://github.com/aydenaa)**
- Fonts: Silkscreen and VT323 (SIL Open Font License, in `fnaf-coop-ui/assets/fonts/`)
- Five Nights at Freddy's is made by Scott Cawthon. This is a free fan project, not affiliated with him. It contains no game files: you need your own copy of the game.

## License

[MIT](LICENSE)
