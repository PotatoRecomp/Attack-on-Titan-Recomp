<p align="center">
  <img src="media/banner.jpg" alt="Attack on Titan Recomp for Android" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/Cholifbima/Attack-on-Titan-Recomp?label=download&color=b23a24&style=for-the-badge" alt="download"></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/Cholifbima/Attack-on-Titan-Recomp/total?label=downloads&color=2ea043&style=for-the-badge" alt="downloads"></a>
  <img src="https://img.shields.io/badge/Android-10%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white" alt="Android 10+">
  <img src="https://img.shields.io/badge/Vulkan-ARM64-ac162c?style=for-the-badge&logo=vulkan&logoColor=white" alt="Vulkan, ARM64">
</p>

<p align="center">
  <i>Attack on Titan</i> (PS Vita, 2016) as a native Android app. The game's program is compiled for ARM64 ahead of time and drawn with Vulkan; it does not run in an emulator.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download</b></a> ·
  <a href="#quick-start"><b>Quick start</b></a> ·
  <a href="#tested-phones"><b>Tested phones</b></a> ·
  <a href="docs/MODS.md"><b>Make a mod</b></a> ·
  <a href="README.id.md"><b>Bahasa Indonesia</b></a>
</p>

> **You need your own copy of the game**, US version PCSE00812. The app asks for it at the first start and does not play without it. Requests for game files are closed. This is an unofficial fan project, not connected to Koei Tecmo, Kodansha or Sony.

---

## What runs natively

All of the game's own code runs as native ARM64 code. Nothing is interpreted or translated while you play.

<p align="center">
  <img src="media/native-en.png" width="100%" alt="All 24,428 functions of the game's program are compiled for ARM64. 481 of the 586 system calls the game knows are answered by native code.">
</p>

This is static recompilation: the game's code was translated by a tool, not rewritten by hand. Of the 105 system calls left empty, 95 belong to online features. PSN does not work in this port, and some of the online calls counted as answered only reply "done".

## Screenshots

<p align="center">
  <img src="media/battle.jpg" width="49%" alt="Mikasa on a roof during a battle, with the touch controls">
  <img src="media/menu.jpg" width="49%" alt="The main menu">
</p>
<p align="center">
  <img src="media/layout-editor.jpg" width="32%" alt="The layout editor">
  <img src="media/settings.jpg" width="32%" alt="Graphics settings">
  <img src="media/mods.jpg" width="32%" alt="The mod screen with a 3D preview">
</p>

<p align="center"><sub>Taken on a moto g57 power (Adreno 710).</sub></p>

## Features

**The game.** 60 FPS at the game's normal speed, where the Vita was locked to 30. Weak phones can switch to a 30 FPS mode. The picture fills the whole screen: you see more to the left and right, nothing is stretched.

**Touch controls.** No virtual D-pad. Menus are tapped directly, dragging turns the camera, and the action button shows what it will do: mount, resupply, rescue. Every button and every part of the battle HUD can be moved, resized or hidden.

**First person.** See the fight through your character's eyes. The original does not have this.

**Graphics.** 3D resolution from 40% to 200%, FSR upscaling, smoother edges, far buildings in full detail, colour filters, and presets for weak and strong phones.

**Mods.** Swap textures and 3D models of characters, Titans, weapons and horses inside the app, with a preview you can turn. [How to make one](docs/MODS.md).

**Your saves and DLC.** Bring a save from a PS Vita or Vita3K, from any region. Your own DLC can be added too.

**Gamepads.** Bluetooth or USB. Buttons that do not match can be set one by one.

**Languages.** The game's text in English or Indonesian. Menu names that are drawn as pictures are still English.

**Updates.** The app tells you about a new version, downloads it and installs it. You can also check from *Settings > Screen*.

## Quick start

1. Download the APK from [Releases](../../releases/latest) and install it.
2. Put your own game file in the phone's `Download` folder: a `.zip` of the unpacked game, or a `.pkg` with `work.bin` from your Vita.
3. Open the app, choose a language and allow file access.
4. Tap your file and leave the screen open while it unpacks. Then press **Play**.

| | |
|---|---|
| Android | 10 or newer, 64-bit |
| GPU | Vulkan |
| Storage | about 3 GB, plus room for the game file while it unpacks |

More in [Install and first start](docs/INSTALL.md).

## Tested phones

Median frame rate in battle, from reports sent by testers of versions 0.5 to 0.7:

| GPU | Phones | 3D resolution | FPS |
|---|---|---|---|
| Adreno 735 | Xiaomi 24069PC21G | 100% | 60 |
| Adreno 710 | Xiaomi 23116PN5BC, moto g57 power | 100% | 60 |
| Adreno 618 | Xiaomi M2007J20CG | not recorded | 60 |
| Mali-G615 MC2 | Infinix X6876 | 100% | 60 |
| Mali-G76 | Xiaomi M2101K7BNY | 125% | 60 |
| Mali-G57 MC2 | Infinix X6850, X6853, X6882 | 85-100% | 52-60 |
| Mali-G72 MP3 | OPPO CPH1823 | 60% | 47 |
| Mali-G52 MC2 | vivo V2109, OPPO CPH2577 | 60-75% | 44-45 |
| Adreno 610 | OPPO CPH2565, Xiaomi 2201117TY, 220333QAG | 60-75% | 33-47 |
| PowerVR | itel A665L, A6611L, OPPO CPH2269, CPH2325 | low | 20-30 |

**Known issues**
- PowerVR phones are slow. Fixes for their freezes and black flicker are in, but no tester has confirmed them yet.
- Phones get warm at 60 FPS. The 30 FPS limit helps most.
- The newest fixes were checked on a PC and on few phones. The [changelog](docs/CHANGELOG.md) says what is unconfirmed.

The full list is in [Compatibility](docs/COMPATIBILITY.md).

## How it works

The Vita's ARM code is translated to C once, on a PC, and compiled for the phone. The console's files, threads, sound and graphics are answered by a layer underneath, and its 2,722 shader programs were translated to Vulkan's format beforehand. The touch controls, settings and mod tools are new and written for phones.

The most interesting problems on the way, and how they were found, are in the [porting notes](docs/PORTING-NOTES.md).

## Documentation

| | |
|---|---|
| [Install](docs/INSTALL.md) | Game file, saves, DLC, updating |
| [Controls](docs/CONTROLS.md) | Touch, layouts, gamepads |
| [Settings](docs/SETTINGS.md) | What each one does, and what to lower first |
| [Compatibility](docs/COMPATIBILITY.md) | Measured frame rates |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | When something goes wrong |
| [Mods](docs/MODS.md) | Make and share your own |
| [Porting notes](docs/PORTING-NOTES.md) | Bugs worth reading about |
| [Changelog](docs/CHANGELOG.md) | What is in each version |
| [Privacy](PRIVACY.md) | What a bug report contains. They are off until you turn them on |

## Reporting a bug

Turn on *Settings > Screen > Bug report*, then use the beetle button in the game: it sends the log along with your words. If the game does not start at all, [open an issue](../../issues/new/choose) with your phone model and the app version.

## Credits

Port by **Yanpei** ([Cholifbima](https://github.com/Cholifbima)). Thank you to every tester who sent a report.

The Vita3K and VitaSDK projects documented much of how the console works.

*Attack on Titan* belongs to its owners: Hajime Isayama, Kodansha, Koei Tecmo and others. PlayStation is a trademark of Sony.

The port is closed source; this repository holds its documentation and releases. The app is free: if someone sold it to you, that is misuse. Text © its author, all rights reserved.
