# LibertyIV x64

![Target: Windows x64](docs/assets/badge-target.svg)
![Game: GTA IV Complete Edition](docs/assets/badge-game.svg)
![Language: C++20](docs/assets/badge-language.svg)

LibertyIV x64 is a 64-bit build of **Grand Theft Auto IV: Complete Edition** (version 1.2.0.59). The original game is a 32-bit program, so it can use at most 4 GB of memory, however much your PC has. A 64-bit build doesn't have that limit.

Instead of rewriting the game by hand, a tool translates the original game's 32-bit code into C++, which we compile as a 64-bit Windows program. Hand-written code covers the places where 32 and 64 bits differ: memory, and how the game talks to Windows, graphics, sound and Rockstar's Social Club.

**It isn't playable yet, and the tools aren't published yet.**

## Status

<img src="docs/assets/status.svg" width="720" alt="Status. Start-up and main menu: Working. Opening mission: Working. Game memory above 4 GB: Working. Rest of the story: Not tested. Online play and Social Club sign-in: Not tested.">

## Script commands

The game's missions and background scripts control the game through 3,031 script commands. Each square below is one command.

<img src="docs/assets/coverage.svg" width="720" alt="Script commands, one square each, grouped by what each command does. How many ran in the 64-bit build, and how many of those were checked against the original game: Vehicles: 51 of 402 ran, 2 of them checked; People: 58 of 327 ran, 6 of them checked; Multiplayer: 5 of 276 ran, 0 of them checked; AI and tasks: 17 of 257 ran, 0 of them checked; Text and on-screen info: 32 of 231 ran, 4 of them checked; Camera: 22 of 176 ran, 2 of them checked; Scripts and game flow: 34 of 129 ran, 6 of them checked; Player: 19 of 127 ran, 7 of them checked; Sound, radio and phone: 22 of 123 ran, 3 of them checked; Objects and pickups: 33 of 117 ran, 1 of them checked; World and time: 27 of 106 ran, 3 of them checked; Weapons and damage: 9 of 104 ran, 3 of them checked; Map and radar: 12 of 84 ran, 0 of them checked; Controls and settings: 19 of 58 ran, 0 of them checked; Debug tools: 2 of 37 ran, 0 of them checked; Maths and helpers: 10 of 30 ran, 1 of them checked; Other: 10 of 95 ran, 0 of them checked; Not publicly named: 34 of 352 ran, 3 of them checked.">

## Mods

32-bit ASI mods won't load in LibertyIV x64. Recompiling a mod for x64 isn't enough if it hooks the original 32-bit `GTAIV.exe`, because that code doesn't exist in the 64-bit build.

## Support

[![Support on Ko-fi](docs/assets/badge-kofi.svg)](https://ko-fi.com/xm0x_)
