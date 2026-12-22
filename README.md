# Dai-2-Ji Super Robot Taisen OG — English fan translation (test release)

PS3, **BLJS10133**, disc version **01.03**, for the **RPCS3** emulator.

The patch contains **no original game files**, only the differences to apply to your own copy.

## Status

Test build. Expect problems.

- English text uses a new font with proportional spacing (variable width).
- Some lines may overflow or overlap, and some Japanese text may remain.
- Not tested on Windows, macOS or real PS3 hardware.

## What you need

- Your own copy of the game as an **unpacked folder** (not an ISO) containing `PS3_GAME`.
- RPCS3 with the PS3 firmware, with the Japanese game already booting.
- Python 3.8 or newer. `pycryptodome` is also required (the script offers to install it;
  on Linux distributions that block pip, install your distribution's package).
- About 6 GB of free disk space while patching.

## Install

Close RPCS3, download `apply_patch.py` from the [Releases](../../releases) page, and run (use `python3` on Linux):

    python apply_patch.py --game "PATH/TO/GAME/FOLDER"

For a portable RPCS3 install, add `--rpcs3 "PATH/TO/RPCS3"`.

The script checks your files, builds the new ones, verifies them and only then installs them.
Your originals are moved to a `srw_og2_backup` folder next to the game folder. **Keep it.**
If RPCS3 recompiles on the first start, wait a few minutes.

## Uninstall, verify, update

    python apply_patch.py --game "PATH/TO/GAME/FOLDER" --restore
    python apply_patch.py --game "PATH/TO/GAME/FOLDER" --verify

To update, run `--restore` with the **old** patch first, then apply the new one.

## Problems

- *"is neither the BLJS10133 v01.03 original nor the patched file"*: different version, damaged dump
  or a file modified by another patch. Nothing was changed.
- *"the GameData file ... does not match"*: move `dev_hdd0/game/BLJS10133` elsewhere and let the game
  reinstall it, or use `--no-gamedata`. Back up your saves first.
- Run `python apply_patch.py --help` for all options.

When reporting a problem, include the first line printed by the script, a screenshot (F12 in RPCS3),
the scenario number and what you were doing.

## Checksum

    00014817525af75f6fc5faf5dd9c89c94cbe6cf0ee889bbd23111f190985007c  apply_patch.py

## Legal

Unofficial, non-commercial fan project, not affiliated with or endorsed by Bandai Namco Entertainment.
Super Robot Taisen and all related characters and assets belong to their respective owners.
Buy the game.
