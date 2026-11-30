How the game's settings affect turn times and the memory the game can use, measured with Vox Populi 5.5 in test games on a Huge map with 21 AI civilizations and 41 city-states, from a turn 150 save. Numbers are from these test games; your computer and game will differ, but the direction holds.

## Memory: why late games on big maps can crash

Civilization V is a 32-bit program: whatever your computer has, the game can only use about 4 GB of address space. A late game on a Huge map uses most of it, and when it runs out the game crashes. The settings below decide how much is left over.

In the test game at turn 160 to 165 (higher is safer):

| settings | DirectX 9 | DirectX 11 |
|---|---|---|
| low settings | 1.35 GB free | 1.3 GB free |
| high settings | not measured | 1.3 GB free |
| everything at maximum | 1.1 GB free | 0.9 GB free |
| everything at maximum, with the leader settings below | not measured | 1.05 GB free |

* **Leader scenes:** at maximum settings, setting `LeaderTextureReduction = 1` and `MaxResidentScenes = 1` (in `GraphicsSettingsDX11.ini` or `GraphicsSettingsDX9.ini`, section `[LeaderheadSettings]`) left 120 to 160 MB more free memory. `MaxResidentScenes` is how many leader scenes the game keeps loaded; the maximum preset keeps all of them.
* **DirectX 9 or 11:** at maximum settings, DirectX 9 left 0.15 to 0.2 GB more free memory than DirectX 11 (also in the 43 civ version). At lower settings the difference is small.
* **No measurable effect** on free memory on a Huge map: GPU texture decompression, minimizing gray tiles, terrain page-in speed, terrain chunk caches and bicubic terrain tessellation.
* **Maps larger than Huge** (from map scripts or mods): leave `TerrainUseAdvancedGPU` at 0. With it on, a test game on a 252 x 130 map had almost no free memory left after 10 turns (under 50 MB, twice), where the same game without it kept about 340 MB.

If a late game crashes on a big map, lower the leader settings first, then other graphics settings, or play on DirectX 9.

## Turn times

Most of a late turn is the AI players taking their turns one after another, and between two AI players the game waits for the next frame to be drawn.

* **VSync:** turning VSync off (Video Options) made late turns 22 to 24 % shorter in the test games, because the waits between AI players get shorter. The game's results are the same; the cost is possible screen tearing.
* **Logging:** turning on the logs for bug reports (the AI, message and builder logs) made late turns 20 to 24 % longer, and wrote about 130 MB of log files in 10 turns. Logging is needed for bug reports (see [Making meaningful reports](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/Making-meaningful-reports)); turn it off again when you are not collecting logs.
* **Graphics quality:** low or high settings changed turn time by only a few percent in the test games.
