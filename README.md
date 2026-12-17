# Nightmare CPU for Recharged

**A much stronger CPU opponent for [Recharged](https://github.com/previouslevelgames/recharged),**
the PC port of Mario Strikers Charged. It is meant as an offline training partner for competitive players: CPU teams make better decisions and use moves the original CPU never makes. It works by algorithms written on the game's own code, not by machine learning.

This is an unofficial mod and not part of Recharged. Please report problems [here](https://github.com/Jimboom7/recharged-nightmare-cpu-mod/issues), not to the Recharged project.

## Features

- [x] **Offline only:** Your own CPU teammates keep the original AI, and online matches are never affected
- [x] **Plays like a human:** Controls one character at a time, like a player with a controller
- [x] **Better decision making:** Weighs every option and picks the best one
- [x] **Dribbling:** Tries to pick the best ways to dribble past defenders
- [x] **Backslides:** Will do backslides when appropriate
- [x] **Tricks:** Self Pass and Serve it Up
- [x] **Better movement:** Uses Z-Chips for positioning
- [x] **Shells:** Thrown at the defender who is about to tackle

## Planned

- [ ] **Better defense:** Chasing, pressing, slides and tackles (currently the original AI is used for defense)
- [ ] **More tricks:** Belgium Waffle, Quick Pick, Serve it In, Midcourt Chip and more
- [ ] **Difficulty levels:** From insane reflexes to fair but strong
- [ ] **Items:** Smarter use of every item (so far only shells while dribbling)
- [ ] **A gameplan for all characters:** Optimize gameplay for all characters (so far only Waluigi and Boo have been optimized)

## Install

Each release is made for exactly one Recharged version. With another version the game may not start or may misbehave. Mod support is planned for the future, but for now exchanging the DLLs is the way to go (Windows only at the moment).

1. Download the release for your Recharged version from the [releases](https://github.com/Jimboom7/recharged-nightmare-cpu-mod/releases) page.
2. Close Recharged. To switch back quickly later, keep a copy of your `recharged_game_us.dll`, `recharged_game_eu.dll`, `recharged_game_jp.dll` and `recharged_game_kr.dll` or copy the whole folder.
3. Copy the four DLLs (or just the one for your region) from the archive into your Recharged folder (next to `recharged.exe`) and replace the existing ones.
4. Play any offline match against a CPU team and get rekt.

**Back to the original CPU:** Copy your saved DLLs (or folder) back, or reinstall Recharged.

**Recharged updates:** Update from the launcher as usual. Then get the new version of Nightmare CPU here and redo install.

## How it works

The original CPU follows scripted rules for every character. The Nightmare CPU instead tries to think like a human player:

- **The pilot:** In each CPU team, one character at a time is controlled the way a human controls one: the ball carrier, the player a pass goes to, or whoever is best placed to win the ball. A faded number above its head shows
  which one. Its teammates keep the original AI.
- **The same choices as a human:** Every moment, the pilot looks at the actions a human could take right now (move, pass, shoot, charge, deke, trick, item etc.). Each one gets an **expected value** which is calculated by algorithms to determine how good the action is in that situation, taking in all the factors (like the pilot's/teammates/opponents positions, charge of the ball etc.). These basic factors are first transformed into intermediate factors, such as the time until the first possible tackle, the open passing lanes, open ways for dribbling and more. The pilot compares all the expected values and takes the best action.
- **Human moves:** Every action is a move a human can make with a controller.
- **Difficulty:** The difficulty you choose for a CPU team (1 to 5) sets how precisely the pilot plays: at lower skills it sees tackles a little later and rethinks less often (Not yet implemented completely!). The rest of the team plays the original AI at its highest skill (the same as human teammates).

## Source

Branch `nightmare-cpu` holds the mod: The patches `patches/mscharged-decomp-tweaks/1001-…` to `1010-…`, applied to the game's
decompiled code when Recharged is built, and small changes to `src/platform/match_replay.cpp` and `src/platform/competitive_match.cpp`, which are compiled into the game modules too. `recharged.exe` stays Recharged's own. Branch `stable` follows Recharged unchanged. See [LICENSE](LICENSE) for the license.
