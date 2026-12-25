# King of Kings VR

![King of Kings VR](docs/images/header.jpg)

King of Kings: The Early Years, Wisdom Tree's 1991 NES game, fully decompiled and rebuilt in C, then brought into VR by
Game Or Die. The level stands in front of you, on its own ground and under its own sky, and it
goes on past the edges of the old TV picture on both sides. All three adventures are here: The
Wise Men, Flight to Egypt, and Jesus and the Temple. No headset? It plays on the monitor too.

## What you need

- Windows 10 or 11, and for VR a PC VR headset (SteamVR, Virtual Desktop, Quest Link or any OpenXR runtime).
- Your own cartridge image of King of Kings: The Early Years (NES, version 5.0): a .nes file of 256 KB, or a zip holding
  it. It is not included. Other versions of the cartridge do not work.

## Install

**The easy way:** download **[King of Kings VR Installer.exe](https://github.com/GameOrDie007/Game-Or-Die-Installer/releases/latest/download/King.of.Kings.VR.Installer.exe)**
and double-click it. In the row of games, go right to the December 25 present, press **UNWRAP IT**, then **INSTALL**.

Or by hand: download `King-of-Kings-VR-1.0-PCVR.zip` from the [latest release](https://github.com/GameOrDie007/King-of-Kings-VR/releases/latest),
unzip it, and double-click `Setup.bat`. Setup installs the game for you (no administrator) and looks for your cartridge
image in the usual places: your Desktop, Documents and Downloads (OneDrive too), LaunchBox, RetroBat, RetroArch, and the
Games and ROMs folders on each drive. If it does not find it, drag the file onto the window. It makes a desktop shortcut
and, if you want, a Steam library entry.

VR starts by itself when a headset is on.

The game's folder is portable: your saves, settings and cartridge image are kept inside it, so you can copy it to another
drive or PC. Updating keeps your saves and settings. To remove the game, run `Uninstall.bat` in its folder (your saves
stay).

## Playing in VR

- Either stick walks, and up goes through a doorway. Right A jumps, higher while you hold it.
- Right B or the right trigger throws a water ball, or kicks. Hold it to run.
- Left Y or the left trigger throws the fruit you carry. Left X pauses.
- Hold both hands together, palms up, and the Game Tome opens: the whole 1991 manual as a book, with the controls and pages
  for your own notes. The game waits while you read.
- The left Menu button opens the options: a left-handed mode, four save slots, rewind, the height of the level, and every
  button.
- Hold both grips still for half a second to put the level in front of you again.

HTC Vive: press the right pad to jump, tap the left Menu button to pause and hold it for the options. Valve Index: left B
opens the options.

On the monitor: the keyboard or a gamepad. F1 or the gamepad's Back button opens the options, and the Game Tome is there
too.

## FAQ

**Which headsets?** Any PC VR headset with OpenXR should work: Quest through Virtual Desktop or Quest Link, Valve Index, HTC
Vive, and Pico and Pimax too. Not all of them have been tried.

**Tested on:** Windows 11 with an RTX 3070 Ti.

**Do my saves survive an update?** Yes. They are in the game's `save` folder and Setup never touches them.

**Something went wrong?** Press SEND LOGS on the game's page in the Game Or Die Installer and say what happened.

## For tools and hubs

`Setup.bat -Quiet -Json [-Detect | -Uninstall | -Collect] [-NoShortcuts] [-AddToSteam | -NoSteam] [-CloseSteam]
[-Install <folder>] [-GamePath "<.nes file, zip or folder>;<another>"]`. Exit codes: 0 done, 1 no cartridge image found, 2
error. With `-Quiet` and no cartridge image found, Setup opens the Windows file picker (`-NoPrompt` keeps it shut). The
installed version is in `version.txt` in the game's folder.

## Support

Mods are always free. If you'd like to support more ports: https://patreon.com/GameOrDie

## License

Free to play; all rights reserved by Game Or Die (see LICENSE). King of Kings: The Early Years and its names belong to their
owners. Other people's parts keep their own licenses, listed in the download's licenses folder.
