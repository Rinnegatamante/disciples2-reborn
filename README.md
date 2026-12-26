# Disciples II Reborn

<img src="shot1.png"></img><br>

Disciples II Reborn is a brand new engine based on game logic from [Gallean](https://github.com/GalleanDev/Gallean), an open-source remake of Disciples II engine, targeting specifically PSVita.

## Features

- 960x544 native resolution for the world map, framerate up to 60 FPS.
- Support for both Rise of the Elves and Gallean's Return, with an edition selector at startup when both are installed.
- The whole game: campaigns, single scenarios, custom sagas and hotseat matches are supported.
- World, battle and AI rules ported from [Gallean](https://github.com/GalleanDev/Gallean)'s reimplementation of the original ones.
- Interface redesigned around physical buttons, with no mouse cursor to drag around. Touch screen is supported too.
- Multiplayer over local network or online for up to 4 players.
- Ad-hoc multiplayer between nearby PSVITA/PSTV.
- Multiplayer on same console for up to 4 players.

## Controls

### World Map

- Left Analog Stick / D-Pad = Move the cursor
- Right Analog Stick = Move the camera
- Cross = Select / Move / Confirm
- Circle = Back
- Square = Show info on what's under the cursor
- Triangle = End turn
- L / R = Select previous / next army
- Start = Access the interface buttons
- Select = Open the game menu (Opens the chat in network matches)

### Battle

- Left Analog Stick / D-Pad = Choose the target
- Cross = Attack
- Triangle = Defend
- R = Wait
- Square = Use the leader's item
- L = Show the unit card

## How to Install

- Install `libshacccg.suprx`, if you don't have it already, by following [this guide](https://samilops2.gitbook.io/vita-troubleshooting-guide/shader-compiler/extract-libshacccg.suprx).
- Install the vpk from the Release tab.
- Get the PC version of `Disciples II: Rise of the Elves` or `Disciples II: Gallean's Return` (Available on Steam). Other editions are untested.
- Copy the `Campaign`, `Exports`, `Globals`, `Interf`, `Scens`, `Sounds` (Gallean's Return only) and `vpks` folders from the game's folder to `ux0:data/disciples2`. You can skip `vpks/depot_1631_000.vpk` (Rise of the Elves) or `vpks/depot_1641_000.vpk` (Gallean's Return), since it only contains videos in a format not supported on PSVita.
- (Optional) To have both editions installed, copy each one in its own subfolder of `ux0:data/disciples2` (eg. `ux0:data/disciples2/elves` and `ux0:data/disciples2/galleans`).
- (Optional) To have videos, download and extract `d2movies.zip` from the Release tab, open a command prompt in its folder, run `d2movies "C:\path\to\the game" movies` and copy the resulting `movies` folder to `ux0:data/disciples2`. If you have both editions, run it once for each: they can share the same `movies` folder. On `N` editions of Windows, the Media Feature Pack is required.

Savegames and settings are located in `ux0:data/disciples2-native`. Each edition has its own savegames.

## Known Issues

- Switching to the other edition of the game requires restarting the app.
- Savegames can't be moved from an edition of the game to the other.
- Network matches work only between copies of this port using the same game files.

## Changelog

### v.0.5

- Initial release.

## Credits

- Everyone involved in [Gallean](https://github.com/GalleanDev/Gallean).
