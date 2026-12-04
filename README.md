# MechSim playtest build (Windows)

A grey-box mech sim made in Godot 4.6: one mech body on spring legs and thrusters. Walk, boost, hover (VTOL), fly in zero G, slide down slopes, fly over a city and a 54 x 40 km map, and break buildings in a destruction park. It is a test build, not a finished game.

**Download:** go to [Releases](../../releases/latest) and get `MechSim-playtest-win64-2026-12-03.zip` (136 MB, 690 MB unzipped).

## Run it

1. Unzip the whole folder (keep `MechSim.exe` and `MechSim.pck` together).
2. Double-click `MechSim.exe`. `MechSim.console.exe` is the same game with a log window, handy for bug reports.
3. Windows may say "Windows protected your PC" because the file is not code-signed: More info, then Run anyway. You can compare the zip's SHA-256 with the number on the release page first.

You need Windows 10 or 11 (64-bit), a Vulkan-capable graphics card, and a mouse and keyboard (a gamepad also works). We aim for a 6 GB graphics card, 16 GB RAM and 6 cores as the floor. The City test and the Metropolis are very heavy: start them on the lowest draw preset.

`HOW-TO-PLAY.txt` in the zip lists the levels and the default keys.

## The mech and the guns

The menu starts on the grey box doll (movement only, no guns). Open the Garage tab and pick the segmented mech to get two guns, weapon racks and the lock box; the Destruction park starts on it by itself. `HOW-TO-PLAY.txt` has the keys. The mech and gun models are the author's own work: please do not take them out of the game or reuse them.

## Licence

All rights reserved. This is a playtest build, not a licensed release, and no source code is included. It runs on the Godot Engine (MIT) and uses a wide-angle lens routine by MMqd (MIT); both licence texts are in `THIRD-PARTY-NOTICES.txt` inside the zip.
