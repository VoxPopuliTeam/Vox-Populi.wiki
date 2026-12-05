Bug reports go to the [Issues](https://github.com/LoneGazebo/Community-Patch-DLL/issues) tab, using the bug report form. The form asks for everything below; this page explains why each part matters and how to collect it. Balance ideas belong on the [forum](https://forums.civfanatics.com/forums/community-patch-project.497/), not in an issue.

### Steps in brief

1. Use the latest version, and say which one you use (the Mods menu shows it in front of each mod's description, e.g. "(5.5.0)", and the installer's file name has it too).
1. Say which components you installed: Vox Populi with or without EUI, Community Patch only, and whether it is the 43 civ version.
1. Attach (or link) every other mod you use, not only their names. If you play a modpack, attach or link the modpack.
1. Describe the steps that lead to the problem, what you expected and what happened instead.
1. Attach a save from one turn before the problem.
1. Attach the `Logs` folder, with logging turned on before the problem happened.
1. For a crash to desktop, attach the `crashlogs` folder of the game installation.
1. Screenshots should show the problem clearly. If an error message appeared, a screenshot of it helps too.

## Specifics to keep in mind

### The problem
Simply stating you experienced a bug doesn't really help a great deal. The goal of reporting a bug is to get the bug fixed, and a report should make it as easy as possible to find and remove the error. Perhaps your setup is the difference, or the steps you took to get to that position were different to most players'.

### Steps to reproduce
1. Include steps to reproduce the problem as reliably as possible.
1. Include what you expected to happen.
1. Include what actually happened.

When describing the steps, don't assume the reader knows what you are thinking. If there is more than one way to do what you did, describe the way YOU did it. Screenshots help, but a single shot may not show everything, so be generous with descriptions.

### Save game
Saves are in `Documents\My Games\Sid Meier's Civilization 5\Saves`. A save from one turn before the problem lets a developer watch it happen. To always have one, set Max Autosaves to 0 (keep all) and Turns Between Autosaves to 1 in the game options.

### Logs
The logs are in `Documents\My Games\Sid Meier's Civilization 5\Logs`. They are only useful if logging was turned on **before** the problem happened: see [how to enable logging](https://github.com/LoneGazebo/Community-Patch-DLL/blob/master/DEVELOPMENT.md#to-enable-logging-for-bug-reports). Zip the whole `Logs` folder.

Logging makes turns slower, so you can turn it off again when you are not collecting logs for a report (see [Settings and performance](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/Settings-and-performance)). `ValidateGameDatabase` checks the game data for broken references every time the mods load and writes them to Database.log. It adds several seconds to each load, so you can set it back to 0 once you no longer need logs for a report.

For a multiplayer problem such as a desync, attach the `Logs` folder of every player's computer if you can.

### Crashes and error messages
When the game crashes, or when a "An error in the code has occurred" message appears, the game writes these files to the `crashlogs` folder in the Civilization V installation folder (next to `CivilizationV.exe`):
* `crashes.log`: what happened, with the version of the mod
* `CvAssert.log` (if present): the error messages of this session
* `CvMiniDump_<date>_<time>_<version>_<build>.dmp`: the crash dump

Zip the `crashlogs` folder and attach it. More about crash dumps, including where they go and how to turn them off: [Minidump Guide](https://github.com/LoneGazebo/Community-Patch-DLL/blob/master/docs/minidumps.md).

> Remember, it costs nothing to write a report except your time, and the time you spend may save the developers time in fixing it.

### Conclusion
Writing reports about issues is a collaborative effort. After posting your report, check back for questions and progress on the fix.
We all enjoy this mod and we all can share in its development.
