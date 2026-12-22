# 2nd Super Robot Wars Original Generation — English Fan Translation

![Platform: PlayStation 3](https://img.shields.io/badge/platform-PlayStation%203-555555)
![Translation: Japanese to English](https://img.shields.io/badge/translation-Japanese%20%E2%86%92%20English-blue)
![Status: release candidate](https://img.shields.io/badge/status-release%20candidate%201-orange)
![Font: VWF](https://img.shields.io/badge/font-variable--width%20(VWF)-purple)
[![Latest release](https://img.shields.io/badge/release-RC01%20(pre--release)-yellow)](https://github.com/Nrlemo/2nd-Super-Robot-Wars-Original-Generation/releases/tag/RC01)
[![RC01 downloads](https://img.shields.io/github/downloads/Nrlemo/2nd-Super-Robot-Wars-Original-Generation/RC01/apply_patch.py?label=RC01%20downloads&color=brightgreen&cacheSeconds=300)](https://github.com/Nrlemo/2nd-Super-Robot-Wars-Original-Generation/releases/download/RC01/apply_patch.py)
[![Total downloads](https://img.shields.io/github/downloads/Nrlemo/2nd-Super-Robot-Wars-Original-Generation/total?label=total%20downloads&cacheSeconds=300)](https://github.com/Nrlemo/2nd-Super-Robot-Wars-Original-Generation/releases)
[![Open issues](https://img.shields.io/github/issues/Nrlemo/2nd-Super-Robot-Wars-Original-Generation?label=issues&cacheSeconds=300)](https://github.com/Nrlemo/2nd-Super-Robot-Wars-Original-Generation/issues)
[![License: GPL-3.0](https://img.shields.io/github/license/Nrlemo/2nd-Super-Robot-Wars-Original-Generation?cacheSeconds=300)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/Nrlemo/2nd-Super-Robot-Wars-Original-Generation?cacheSeconds=300)](https://github.com/Nrlemo/2nd-Super-Robot-Wars-Original-Generation/commits/main)

An English fan translation of **2nd Super Robot Wars Original Generation** (*Dai-2-Ji Super Robot Taisen OG*, BLJS10133, version 01.03) for the PlayStation 3, distributed as a patch that you apply to your own copy of the game.

<p align="center">
  <img src="screenshots/cover.png" width="720" alt="Start screen of the English patch">
</p>

**Download:** [**RC01 (pre-release)**](https://github.com/Nrlemo/2nd-Super-Robot-Wars-Original-Generation/releases/tag/RC01) · [All releases](https://github.com/Nrlemo/2nd-Super-Robot-Wars-Original-Generation/releases)

> ⚠️ **RC01 is a test build.** It has been tried on the RPCS3 emulator only, has not been played from start to finish and has **not been tested on a real PlayStation 3**. Please read the [known issues](#known-issues) before you start.

### We need your support! 💫

We are looking for players to test this build. Please report any visual bugs 🐛 or text issues in the [Issues tab](https://github.com/Nrlemo/2nd-Super-Robot-Wars-Original-Generation/issues).

**AND CONSIDER SUPPORTING FURTHER DEVELOPMENT!**

<a href="https://www.buymeacoffee.com/Srwa_en" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-blue.png" alt="Buy Me a Coffee" style="height: 60px !important;width: 217px !important;" ></a>

## Project status: RC01

- ✅ **Text:** story dialogue, battle quotes, menus, unit, pilot and weapon names, encyclopedia, dictionaries, Strategy Q&A and trophies.
- ✅ **Fonts:** a new Latin font with variable width (VWF).
- ✅ **Graphics:** part of the text drawn inside textures has been redrawn in English.
- ⏳ **Real PS3 hardware, Windows and macOS have not been tested.**

See the [changelog](CHANGELOG.md).

## Screenshots

Captured on RPCS3 from pre-release test builds.

| | |
|---|---|
| <img src="screenshots/gallery/03-story-bridge.png" alt="Story dialogue" width="100%"><br><sub>Story dialogue</sub> | <img src="screenshots/gallery/01-story-tutorial-arado.png" alt="Guidance scenario" width="100%"><br><sub>Guidance scenario</sub> |
| <img src="screenshots/gallery/09-battle-quote-yang-long.png" alt="Battle quotes" width="100%"><br><sub>Battle quotes</sub> | <img src="screenshots/gallery/12-battle-preview.png" alt="Battle preview" width="100%"><br><sub>Battle preview</sub> |
| <img src="screenshots/gallery/19-intermission.png" alt="Intermission" width="100%"><br><sub>Intermission</sub> | <img src="screenshots/gallery/22-pilot-stats.png" alt="Pilot stats" width="100%"><br><sub>Pilot stats</sub> |
| <img src="screenshots/gallery/23-weapon-stats.png" alt="Weapon stats" width="100%"><br><sub>Weapon stats</sub> | <img src="screenshots/gallery/18-strategy-qa.png" alt="Strategy Q&amp;A" width="100%"><br><sub>Strategy Q&A</sub> |
| <img src="screenshots/gallery/29-robot-encyclopedia.png" alt="Robot Encyclopedia" width="100%"><br><sub>Robot Encyclopedia</sub> | <img src="screenshots/gallery/07-stage-title.png" alt="Stage title" width="100%"><br><sub>Stage title</sub> |

**[📁 More screenshots (30) →](screenshots/)**

## Installation

You need **your own copy** of the Japanese game. No game files are distributed here, only the differences to apply to your copy.

**1. What you need**

- The game as an **unpacked folder** (not an ISO) containing `PS3_GAME`.
- [RPCS3](https://rpcs3.net/) with the PS3 firmware, with the Japanese game already booting.
- Python 3.8 or newer. `pycryptodome` is also required (the script offers to install it; on Linux distributions that block pip, install your distribution's package).
- About 6 GB of free disk space while patching.

**2. Download the patch**

Download `apply_patch.py` from the [RC01 release](https://github.com/Nrlemo/2nd-Super-Robot-Wars-Original-Generation/releases/tag/RC01). Its SHA-256 is:

```
00014817525af75f6fc5faf5dd9c89c94cbe6cf0ee889bbd23111f190985007c
```

**3. Apply it**

Close RPCS3 and run (use `python3` on Linux):

```sh
python apply_patch.py --game "PATH/TO/GAME/FOLDER"
```

For a portable RPCS3 install, add `--rpcs3 "PATH/TO/RPCS3"`.

The script checks your files, builds the new ones, verifies them and only then installs them. Your originals are moved to a `srw_og2_backup` folder next to the game folder. **Keep it.** If RPCS3 recompiles on the first start, wait a few minutes.

**4. Uninstall, verify, update**

```sh
python apply_patch.py --game "PATH/TO/GAME/FOLDER" --restore
python apply_patch.py --game "PATH/TO/GAME/FOLDER" --verify
```

To update, run `--restore` with the **old** patch first, then apply the new one.

**Original files the patch expects**

| File | SHA-256 |
|---|---|
| `PS3_GAME/USRDIR/EBOOT.BIN` | `71e0cf8715bc930eae4fb72df40b4d3679b1e06428112c00883b4c9f4ddf1882` |
| `PS3_GAME/USRDIR/PSARC/Battle.psarc.sdat` | `6d12bc7d2d29ccc07e4ac80f9b3a86e3c7050d4910aad6f9f6d4410e93ff9e30` |
| `PS3_GAME/USRDIR/PSARC/Common.psarc.sdat` | `ae102cdfd0b90d60cb1eafb2bec242cb885236264e271e867d36dcd8e17eb8da` |
| `PS3_GAME/USRDIR/PSARC/General2d.psarc.sdat` | `f43d2d76bc2879274cf5e5451f156bf71969385f2aaaf98a920f8047c0cfab85` |
| `PS3_GAME/USRDIR/PSARC/General3d.psarc.sdat` | `8a97962585ae304ab183dec2611ad6f55d040fb339e4ea329b642941a33a9e87` |
| `PS3_GAME/USRDIR/PSARC/Logic.psarc.sdat` | `94ef97ef99bed3e701b812d3171fef177f57303ff063a3f73f5c23a18bbf4ed0` |
| `PS3_GAME/TROPDIR/NPWR01565_00/TROPHY.TRP` | `53de7bbf11d1092c1610767552874804b7e82680078fb05b2f57c0f47ecdea07` |

## Known issues

- Some lines may overflow their box or overlap other elements.
- Some Japanese text may remain, especially inside images.
- Trophy names are changed in a way RPCS3 accepts; real PS3 hardware probably would not.

Found something else? Please [open an issue](https://github.com/Nrlemo/2nd-Super-Robot-Wars-Original-Generation/issues) with a screenshot.

## Reporting bugs and testing

Helpful details: the first line printed by `apply_patch.py`, your operating system and RPCS3 version, the scenario or menu, a screenshot (F12 in RPCS3) and the steps to reproduce. Please do not attach game files.

## FAQ

**The script says my file "is neither the original nor the patched file".** Your copy is a different version, a damaged dump or was modified by another patch. Nothing was changed.

**It says the GameData file does not match.** Move `dev_hdd0/game/BLJS10133` elsewhere and let the game reinstall it, or use `--no-gamedata`. Back up your saves first.

## How does it work?

The game stores text in several formats, and some labels live inside graphics. The project extracts the text into editable files, translates it with a shared glossary, fits it with a variable-width font and checks text widths before rebuilding the game files. The patch contains only the differences against the original files.

## Tools and sources

- [**Ghidra**](https://ghidra-sre.org/): static analysis of the executable.
- [**RPCS3**](https://rpcs3.net/): testing and debugging.
- [**xdelta3**](https://github.com/jmacd/xdelta): patch generation.
- **Python 3** (Pillow, pycryptodome): extraction, reinsertion, font and texture tooling.
- [**Noto Sans**](https://fonts.google.com/noto): base of the English font.
- [**Akurasu Wiki**](https://akurasu.net/wiki/Super_Robot_Wars) and [2ndsrwoge.com](http://2ndsrwoge.com/): references for names and terms.

## Project scope and rights

This is an unofficial, non-commercial fan translation. It is not affiliated with or endorsed by Banpresto, Bandai Namco or the original rights holders. No game image, BIOS or game data is provided; use only game data from a copy you are legally entitled to use. All trademarks and copyrighted material, including the artwork and screenshots shown here, belong to their respective owners. The contents of this repository are licensed under the [GPL-3.0](LICENSE); that license does not cover the game or its assets. Please support the official releases.

<a href="https://www.buymeacoffee.com/Srwa_en" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 60px !important;width: 217px !important;" ></a>
