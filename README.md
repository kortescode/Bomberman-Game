# Bomberman Game

![Language: C++](https://img.shields.io/badge/language-C%2B%2B-00599C)
![Platform: Linux](https://img.shields.io/badge/platform-Linux%20x86--64-lightgrey)
![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)

A Bomberman game for Linux written in C++ with OpenGL. It offers an adventure mode, configurable free games against AI opponents, local two-player play, a map editor, saved games and high scores, rendered either in 3D or in a top-down 2D view. It is based on the [Bomberman](https://en.wikipedia.org/wiki/Bomberman) video game series owned by [Konami](https://www.konami.com).

<p align="center">
  <img src="img/game3d_preview1.png" width="600" alt="Bomberman Game in 3D mode: a player and AI opponents on a grass arena with stone blocks, wooden crates and a bomb explosion">
</p>

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Build](#build)
- [Usage](#usage)
- [Controls](#controls)
- [Project structure](#project-structure)
- [License](#license)

## Features

- **Adventure Game**: a run of four stages. Each new stage adds more enemies (three per stage) and more crates. The pause menu can save progress (stage and total score), and **Load game** resumes a saved run.
- **Free Game**, with four ways to start:
  - **Default game**: one player, three enemies, an 11 x 11 map and 20% crates.
  - **Configurable game**: choose the map width and height, the number of players (1 or 2), the number of enemies and the crate percentage.
  - **Random game**: map size, enemy count and crate density are picked at random.
  - **Load map**: play on a map created with the map editor.
- **Local two-player mode** on a single keyboard.
- **AI opponents** that switch between attacking, surviving (escaping blast areas), exploring and collecting bonuses.
- **Bonuses and penalties** dropped by destroyed crates: longer flames, extra bombs and higher speed, or the opposite (shorter flames, fewer bombs, lower speed).
- **Map editor**: set the map size, place and remove crates, then save the map under a name from the pause menu.
- **Scores**: the three best scores of the Adventure Game and of the Free Game, with the player's name entered at the end of a game.
- **Preferences**: 2D or 3D video mode, music and sound effects on/off with volume, and fully remappable keys.
- **Music and sound effects**: separate themes for the intro, the menus and the game, plus sound effects when a bomb is dropped, a bonus is picked up or a player dies.
- **Animated 3D models** for the players and bombs, a textured arena and a skybox.

## Screenshots

<p align="center">
  <img src="img/menu_preview.png" width="400" alt="Main menu with Adventure Game, Free Game, Map Editor, Scores, Preferences and Quit">
  <img src="img/game3d_preview2.png" width="400" alt="3D view of a game in progress with AI opponents and bonus boxes">
</p>
<p align="center">
  <img src="img/game2d_preview.png" width="400" alt="Top-down 2D view of the arena during a game">
  <img src="img/mapeditor_preview.png" width="400" alt="Map editor">
</p>
<p align="center">
  <img src="img/preferences_preview.png" width="400" alt="Preferences screen with video mode, music, sound and key bindings">
</p>

## How it works

The game is built on **libgdl_gl**, a small OpenGL game framework shipped prebuilt in [`libgdl_gl/`](libgdl_gl/) (it provides the window, game loop, input, clock, textures, text and FBX model loading on top of SFML 1.6).

- `EnginesManagement` is the top-level game object. It inherits from `IntroEngine`, `MenuEngine` and `GameEngine` and switches between the intro, menu and game modes on every update and draw call.
- `ConfigEngine` holds the current game setup (players, enemies, map size, crate percentage, stage, score) and builds the scene: floor, walls, crates, indestructible blocks, players, enemies and skybox. It combines the lower-level `WindowEngine` (2D/3D camera and text), `InputEngine` (remappable key table), `ClockEngine` and `AudioEngine` (music and sound effects through SFML Audio).
- `Map` keeps the grid of cells, and every element on it (`Player`, `Bomb`, `Fire`, `Box`, `Hardbox`, `Bonus`, `Wall`, `Floor`, `Skybox`, `Editor`) derives from the `AObject` base class with `initialize`, `update` and `draw` methods.
- `AiEngine` drives the computer-controlled players. It computes the cells threatened by bombs and the positions of other units, evaluates a state (attack, survive, explore or collect) and turns it into a move or a bomb drop.
- `XmlEngine` uses libxml2 to store scores, saved games and custom maps in XML files.

## Requirements

- Linux on x86-64 (the bundled libraries in `libgdl_gl/lib/` are 64-bit Linux binaries)
- An X11 desktop with OpenGL support
- `g++` and `make`
- libxml2 development files (the Makefile calls `xml2-config`)
- The system libraries used by the bundled SFML 1.6 libraries: OpenGL, X11, Xrandr, FreeType, OpenAL and libsndfile

On Debian or Ubuntu, the original build environment installed them with:

```bash
sudo apt-get install xorg
sudo apt-get install libgl1-mesa-dev mesa-common-dev libglu1-mesa-dev freeglut3-dev
sudo apt-get install libsfml-dev
sudo apt-get install libxml2-dev
```

`libsfml-dev` is only used here to pull in the libraries SFML depends on: the game compiles against the SFML 1.6 headers in `include/SFML/` and links against the SFML 1.6 and libgdl_gl libraries in `libgdl_gl/lib/`.

> [!NOTE]
> This project dates from 2015 and was last updated in 2019. It compiles with `-Werror` and `-D_GLIBCXX_USE_CXX11_ABI=0` against prebuilt libraries, so recent compilers or distributions may need adjustments.

## Build

From the repository root:

```bash
make
```

Other targets: `make clean` removes the object files, `make fclean` also removes the binary and `make re` rebuilds everything.

## Usage

Run the game **from the repository root**:

```bash
./bomberman
```

The binary finds its shared libraries through the relative path `./libgdl_gl/lib/`, and textures, models, music and sounds are loaded from `img/`, `libgdl_gl/assets/`, `music/` and `sound/` relative to the current directory.

Scores, saved games and custom maps are written to `.ranking.xml`, `.saves.xml` and `.maps.xml` in the current directory.

## Controls

The menus are used with the mouse. Default in-game keys, all of which can be changed under **Preferences > Control** (click a field, then press the new key):

| Action | Gamer 1 | Gamer 2 |
| --- | --- | --- |
| Move up | `W` | `Up` |
| Move down | `S` | `Down` |
| Move left | `A` | `Left` |
| Move right | `D` | `Right` |
| Drop a bomb | `Space` | `Right Ctrl` |
| Ctrl | `Left Shift` | `Right Shift` |

| General | Key |
| --- | --- |
| Pause menu | `Escape` |
| Camera up | Keypad `+` |
| Camera down | Keypad `-` |

In the map editor, Gamer 1's movement keys move the cursor, the bomb key places a crate and the Ctrl key removes one. In the Adventure Game, Gamer 1's Ctrl key also skips to the next stage, a shortcut kept from the project's demonstration.

## Project structure

```
.
├── main.cpp, *.cpp        Game sources (engines, map elements, AI, editor)
├── Common.tpl             Template helpers included by Common.cpp
├── include/               Game headers
│   └── SFML/              SFML 1.6 headers used by libgdl_gl
├── libgdl_gl/
│   ├── include/           libgdl_gl headers (gdl namespace)
│   ├── lib/               Prebuilt libgdl_gl and SFML 1.6 shared libraries
│   └── assets/            FBX models and textures for the player and the bomb
├── img/                   Textures, menu backgrounds and screenshots
├── music/                 Music tracks (OGG)
├── sound/                 Sound effects (WAV)
└── Makefile
```

## License

Distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0). See [`LICENSE`](LICENSE) for more information.

Bomberman is a trademark of Konami. This is an unofficial fan project and is not affiliated with or endorsed by Konami.
