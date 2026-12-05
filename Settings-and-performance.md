How the game's settings affect turn times and the memory the game can use, measured with Vox Populi 5.5 in test games on a Huge map with 21 AI civilizations and 41 city-states, from a turn 150 save. Numbers are from these test games; your computer and game will differ, but the direction holds.

## Memory: why late games on big maps can crash

Civilization V is a 32-bit program: whatever your computer has, the game can only use about 4 GB of address space. A late game on a Huge map uses most of it, and when it runs out the game crashes. The settings below decide how much is left over.

In the test game at turn 160 to 165 (higher is safer):

| settings | DirectX 9 | DirectX 11 |
|---|---|---|
| low settings | 1.35 GB free | 1.3 GB free |
| high settings | 1.3 GB free | 1.3 GB free |
| everything at maximum | 1.1 GB free | 0.9 GB free |
| everything at maximum, keeping one leader scene loaded | 1.2 GB free | 1.05 GB free |

The test games for this table showed leaders as still pictures. With animated leaders at High, the same game at maximum settings on DirectX 11 had about 0.74 GB free.

* **Leader quality (Video Options):** this setting matters most for memory. At High and Medium the game keeps the scene of every leader you have met loaded; at Low the leaders stay animated, but the game keeps only one scene loaded and uses smaller leader textures. In a test game at maximum settings on DirectX 11 (turns 150 to 160), Low left about 350 MB more free memory than High (1.08 GB against 0.74 GB). On DirectX 9 the highest choice is Medium, so Low is the step that helps there too.
* **Leader scenes in the settings file:** `MaxResidentScenes` (in `GraphicsSettingsDX11.ini` or `GraphicsSettingsDX9.ini`, section `[LeaderheadSettings]`) is how many leader scenes the game keeps loaded; Low sets it to 1. Setting only this to 1 at maximum settings left 90 to 160 MB more free memory in the test games.
* **DirectX 9 or 11:** at maximum settings, DirectX 9 left 0.15 to 0.2 GB more free memory than DirectX 11 (also in the 43 civ version). At lower settings the difference is small.
* **No measurable effect** on free memory on a Huge map: GPU texture decompression, minimizing gray tiles, terrain page-in speed, terrain chunk caches and bicubic terrain tessellation.
* **Maps larger than Huge** (from map scripts or mods): leave `TerrainUseAdvancedGPU` at 0. With it on, a test game on a 252 x 130 map had almost no free memory left after 10 turns (under 50 MB, twice), where the same game without it kept about 340 MB.

* **Later turns:** in the same test game, free memory dropped by only about 30 MB between turn 150 and turn 235.
* **Standard map:** a test game on a Standard map (8 civilizations, 16 city-states) had about 1.6 GB free at turn 150.

If a late game crashes on a big map, set Leader quality to Low first, then other graphics settings, or play on DirectX 9.

## Turn times

Most of a late turn is the AI players taking their turns one after another, and between two AI players the game waits for the next frame to be drawn.

* **VSync:** with VSync working normally it costs little turn time (about 3 % of a late turn at 60 Hz in test games, nothing measurable at 144 Hz). On some high-refresh laptops the game runs near 30 frames per second with VSync on in windowed mode; there, turning VSync off (Video Options) made late turns about a quarter shorter. In windowed mode, VSync off does not tear.
* **Logging:** turning on the logs for bug reports (the AI, message and builder logs) made late turns 20 to 24 % longer, and wrote about 130 MB of log files in 10 turns. Logging is needed for bug reports (see [Making meaningful reports](https://github.com/LoneGazebo/Community-Patch-DLL/wiki/Making-meaningful-reports)); turn it off again when you are not collecting logs.
* **Graphics quality:** low or high settings changed turn time by only a few percent in the test games.
* **DirectX 9, DirectX 11 or the Tablet version:** no measurable difference in late-turn time; in six paired test rounds the three were never more than 7 % apart.
* **EUI:** with EUI installed, late turns were 8 to 11 % shorter than without it in the test games, with the same game results.
* **Map size:** on a Standard map (8 civilizations, 16 city-states) a late turn at turn 150 took about 17 seconds in the test games.
* **Watching or playing:** the test games were watched as an observer, who sees the whole map. Playing a civilization made the same turns about 6 % longer.

## Display

* **Screens wider than 2048 pixels:** in a window wider than 2048 pixels, DirectX 9 drew the map only up to 2048 pixels across and left a grey band on the right; DirectX 11 drew the full width. On such screens, use DirectX 11.
* **Smoother frames on DirectX 11 and the Tablet version:** `config.ini` (in Documents\My Games\Sid Meier's Civilization 5) already lists `ThreadedExecute = 0` in its `[Debug]` section. With the game closed, setting it to `1` lets the game hand most of its drawing work to a separate thread; it takes effect at the next start. In late-game test games on a Huge map, the zoomed-out map took up to 13 ms less per frame when the computer was busy with other programs, and on NVIDIA graphics long stutter frames became much rarer; on a fast, otherwise idle computer the gain was under 1 ms. It does not change turn times, game results or multiplayer, and DirectX 9 ignores it. It is one of the game's own settings that is off by default, so if anything looks wrong, set it back to 0.
