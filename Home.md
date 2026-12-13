Welcome to the ootss wiki! Also see [Maps](https://github.com/joric/maps/wiki/), [Stalker 2](https://github.com/joric/stalker/wiki/), [Supraworld](https://github.com/joric/supraworld/wiki/), [SupraTools](https://github.com/joric/SupraTools/wiki), [Subnautica](https://github.com/joric/subnautica/wiki/), and [Fallout-London](https://github.com/joric/folon/wiki/) wikis.

**New!** There's a new Order of the Sinking Star custom level editor, see https://github.com/joric/ootss/wiki#level-editors

* Web: https://joric.github.io/ootss/
* Source Code: https://github.com/joric/ootss
* PuzzleScript port: https://joric.github.io/ootss/play.html
* Reddit: https://reddit.com/r/OrderOfTheSinkingStar/comments/1uaotqz/order_of_the_sinking_star_interactive_map_with/

<details>
<summary>The map was updated to Order of the Sinking Star release build (click to expand update history)</summary>
<br>

* 2026-10-28 Added Intro map with Intro entities, 946 levels total
* 2026-10-19 Updated to latest patch (17 Oct 2026), added new 64k maps
* 2026-10-10 Updated to release version (8 Oct 2026), 920 levels
* 2026-06-22 Updated to Demo Phase 2 (20 Jun 2026), 105 levels
* 2026-06-20 Initial version, Demo Phase 1 (15 Jun 2026), 75 levels

Track game updates here: https://steamdb.info/app/499170/patchnotes/

</details>

## Usage

* Use key shortcuts 1-9 to switch base map layers, use layers menu in the top right to toggle grid/freezers/levels/etc.
* Click on level name in the popup to copy name, click chain icon to link, e.g. https://joric.github.io/ootss/#heroes1_1
* Use `Import Save File` to mark solved levels (use `Copy Save Path` and paste path to the file dialog to find your save).
* You can use reverse image search level by uploading, dropping, or pasting (`Ctrl+V`) screenshot anywhere on the map.
* Run [ootss-cmd](https://github.com/qiekn/ootss-cmd) to play solutions - copy [solutions.json](https://github.com/joric/ootss/blob/main/data/solutions.json) to data, then `~`, `go <levelname>`, `edit` or `do` (also see [#12](https://github.com/joric/ootss/issues/12)).

## Video

[![](https://i3.ytimg.com/vi/JgYVn0HSFb8/hqdefault.jpg)](https://youtu.be/JgYVn0HSFb8)

## Solutions

* Progress tracker (imports save, implements pathfinding): https://sinkingstar.xpaw.me
* Wikitactics, featuring a text-based solution player: https://sinkingstar.wikitactics.com
* Text walkthroughs, organized by zone: https://sinkingstarwalkthrough.com/#zones
* Video playlist by Mikan Hako: https://youtu.be/3ZdBV8QsnIA?list=PLBav8vmlgKYU

Combined together they have both text and video solutions for the vast majority of the world.

The best way to play solutions is to use ootss-cmd player:

* ootss-cmd by @qiekn, https://github.com/qiekn/ootss-cmd - provides the best UI, recommended!
* An issue about adding more solutions to ootss-cmd: https://github.com/qiekn/ootss-cmd/issues/2
* Autoconverted solution.json (may be broken): https://github.com/joric/ootss/blob/main/data/solutions.json
* Original solution.json (fewer solutions): https://github.com/qiekn/ootss-cmd/blob/main/data/solutions.json

Put `solutions.json` to data folder, enter level, open console (~), enter `edit`. Alternatively, you can just put `do` on a hotkey in `config.rc`, e.g. `map f="do"` then you just press F and it plays automatically. To open a level by name, use `go` command, e.g. `go mirror_non_turner_v3`.

There's a lot of to improve in `solutions.json`, so go for it (I only accept converter changes, not `solutions.json` changes).
A weird thing, both "trader" and "sailor" can be "pusher" in those solutions (e.g. `3d_intro_mirrors`), and there's no sailor, so you cant assign "7" to anyone. A sailor girl in `lily_falls_intro_v2` is marked as "Guy" in solutions and has pusher id 95420430, same id as mirror guy in `3d_intro_mirrors`, so it needs some work to tell "pushers" from each other.

<details>
<summary>Older (Demo) solutions and other solution players (click to expand)</summary>

All demo levels (except promesst) have text solutions in RLE format (see [data/solutions.txt](https://github.com/joric/ootss/tree/main/data/solutions.txt)). There are a few solution players:

* Puzzlescript OotSS port, that runs level solutions in a browser (allows to play too): https://joric.github.io/ootss/play.html
* AutoHotkey [player.ahk](https://github.com/joric/ootss/blob/main/scripts/player.ahk) (loads from `../data/solutions.txt`). Alt+E to play, Ctrl+E to record, Alt+[] to step, ESC to stop.

AutoHotkey solution player sends keystrokes with 150 ms interval by default, so record carefully, use single keypresses.
![](https://github.com/user-attachments/assets/1ad3dc71-2b8c-4030-a06e-080765bb2f07)

</details>

## Level Editors

### Sinking StarWright

There's a new level editor and it's amazing. Can run maps in a game, adds stars to the beginning of the overworld.

* Web: https://sinkingstarwright.com
* Reddit: https://redd.it/1xh78dt
* Issue tracker: https://github.com/isuckatooss/sinkingstarwright (it's NOT open-source though)

I managed to convert 4 custom Silverbyte's maps to it, here:

* Example maps: https://github.com/joric/ootss/tree/main/scripts/levels
* Video: https://youtu.be/rsRHpuMO_1I

<details>
<summary>Editor screenshot (click to expand)</summary>
<br>

![editor](https://github.com/user-attachments/assets/3289f2bc-2f16-4795-af8a-aed37781bb44)

</details>

<details>
<summary>Editor paths (click to expand)</summary>
<br>

* `C:\Users\user\AppData\Local\Sinking StarWright` installation folder
* `C:\Users\user\AppData\Local\com.sinkingstarwright.desktop\EBWebView` Edge Web View app folder
* `C:\Users\user\AppData\Local\com.sinkingstarwright.desktop\logs` logs folder
* `C:\Windows\System32\tasklist.exe` constant access, probably monitors game process to kill/re-launch
* `C:\Users\user\Saved Games\Order of the Sinking Star` scans upon compilation
* `E:\Games\Order of the Sinking Star\data\levels.package` reads/repacks upon compilation
* `C:\Users\user\AppData\Roaming\com.sinkingstarwright.desktop` saves backups to

</details>

## Gallery

Press Escape or click on the image in the marker popup to toggle image gallery (swiper lib). Select map image in the gallery, click on it (or press Enter) and it brings you to location. You can also reverse search image by pasting it with Ctrl+V in the map.

## Development

### Levels

The names are just to identify the levels properly. The general idea for the map was to use the original naming.

Now you can also load a level by its name in ootss-cmd with `switch`, e.g. `switch heroes1_1`. It also shows level name in a built-in OSD. You can quickly peek up level name with `show level` command and use `show position` command to get coordinates.

* New markers by qiekn, 920 markers ripped from overworld.entities, https://github.com/qiekn/ootss-cmd/issues/1
* My Python script to export markers, based on ootss-cmd: https://github.com/joric/ootss/blob/main/scripts/simp_tool.py

The map now supports importing a save file to mark solved levels automatically.

<details>
<summary>I used my own numbering back then and it was way off, so I thought I'd rather use map names from the game engine.</summary>

[![](https://i3.ytimg.com/vi/lOzOaELzQ_Q/maxresdefault.jpg)](https://youtu.be/lOzOaELzQ_Q)
<br>_YouTube video with arbitrary numbering. Courtesy of YouTube, https://youtu.be/lOzOaELzQ_Q_

</details>

<details>
<summary>Older method to get level names using Sysinternals Process Monitor (click to expand)</summary>
<br>

Launch game, launch [Sysinternals Process Monitor](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon). Add filters `Process Name` - `is` - `sinking_star.exe`, `Operation` - `is` - `CreateFile`, `Path` - `contains` - `levels`. Load the level in the game, you will see all the file names the game reads.

The release version doesn't read from `levels` anymore but you can filter on `.history`.

* 10 Oct. 2026: I started adding release levels to heroes3 area, see `compactor_v2`, etc. Level screenshots are webp with quality 70, saved with `vips webpsave <src.png> <dest.webp> --Q 70 --vips-progress`. Sliced tileset is from [#9](https://github.com/joric/ootss/pull/9).

</details>


Also see [[Custom Levels]], [[Save Format]], [[Progression Rules]].

### Map Capture

A new way to capture, python bindings to internal screenshot function, kudos to xPaw. Got perfect 64k tilesets this way.

* https://github.com/joric/ootss/blob/main/scripts/map_capture.py - universal capture script with embedded signatures
* https://github.com/joric/ootss_tileset - tileset repository

When capturing tall levels, like sky, put the character on the tallest point (like the glass bridge on the Antipode High) and start capture, the camera adjusts automatically.

To capture minimaps use that experimental script (Oct. 17 update only), use overworld entities for teleports:

* https://gist.github.com/joric/29330440150152538177d61c96a5b86e (see script source for exact location options)

Layers info (got with `--info`, height range is approximate, minimaps use the main camera, use the script above):

Name                     | size      | corner    | height range
-------------------------|:---------:|:---------:|:------------:
overworld                |  160, 156 |  -24, -2  |   -4, 10   
overworld_high           |  160, 156 |  -24, -2  |   10, 75   
overworld_low            |  160, 156 |  -24, -2  |   -57, -4 
minimap                  |  59, 34   |  -18, -11 |   89, 89     
minimap_high             |  59, 34   |  -18, -11 |   100, 110
minimap_low              |  59, 34   |  -18, -11 |   78, 78
skipping_stones          |  126, 101 |  -25, -17 |   -1, 1

<details>

<summary>Old method, ootss-cmd capture (click to expand)</summary>

When capturing, ootss-cmd needs plan.json. Run console command, e.g. `capture start C:\Temp\Capture\plan.json` to save chunks to plan directory. Use `stitch_map.py` to combine tiles into a map (you can also feed it to `vips` for very high-resolution maps). Capture resolution depends on z and crop_world_size (tile size in game units), with z=16 and crop_world_size 4, the output map is about 8192x8192 pixels. You must be in the play mode, (not in the overview mode) to start capture. Zoom 20 is roughly equal to play mode, zoom 32 is local map, zoom 64 is overview. Don't forget to `unfog` before and `fog` after. The overworld size is 190,156 with offset -24,-2.


<br>

```json
{
  "version": 3,
  "run_id": 133890000000000000,
  "scene": "overworld",
  "xmin": -40,
  "ymin": -20,
  "xmax": 180,
  "ymax": 170,
  "z": 80,
  "ground": 0,
  "overlap": 0.3,
  "crop_world_size": 9,
  "settle_ms": 200,
  "center_first": true,
  "center_x": 80,
  "center_y": 69,
  "freeze_time": true,
  "require_map_view": true
}
```

</details>

<details>
<summary>Old method with 16k virtual display (click to expand)</summary>
<br>

On the 1920x1080 overhead screenshot the grid size is precisely 10 pixels with map center at 860,740 but the resolution is low. Download [Universal Virtual Display Driver](https://github.com/timminator/Virtual-Display-Driver/releases). Unpack to `C:\IddSampleDriver`. Edit `option.txt`, add `16384, 9216, 30`. Do not install .inf from explorer, use Device Manager - Action - Add legacy hardware - Display Drivers - Have disk. Set virtual display resolution to 16384x9216, run the game, open map, press Win+Shift+Right to move the game to Virtual Display, press PrnScr, paste image into editor. I tried to capture at 8192x8192 but apparently the game doesn't like square geometry (cuts the map). Meshes are broken, because the map draws in lowest LOD. Local maps (Q) can't be used because of perspective projection.

</details>

Also see [[Map Capture]] for ootss-cmd method (lower quality).

### Regions

Used the same tech as in [Subnautica 2](https://github.com/joric/subnautica/wiki/#regions) (raster map traced with `rasterio` and cleaned up with `mapshaper`). Regions appear to be slightly off in the demo, e.g. `heroes2_10` entry point does not belong to any region at all. These are real in-game regions that you can track by observing how region labels appear and disappear as you walk.

Real areas are a bunch of axis-aligned 3D boxes (Markers with script_name local_area targeting an Area_Pin), see https://github.com/xPaw/order-of-the-sinking-cost/issues/1

Region labels are (mostly) not averaged markers or area pins, they are special markers referenced by Area_Pin map_label_marker_id and have their own placement. Some areas ("Goblin Turning", "Strength") don't have label markers for some reason.

Many levels don't get into hit-test for areas, e.g. there's no "Heroes and Stones" area, only West and East ones, so no localized names for those (they are assigned to internal level groups that don't have a string table entry).

### Grid

Added grid and new overworld overlay image in 3840x2160 from the [YouTube trailer](https://youtu.be/4m8R1BjjioU) to the map. Seems kind of aligned to fog of war (especially on the demo overworld map). I couldn't really find a good fit for the grid. Fog of war seems a bit off, and the cell size is weird (my version is 19x13 units), so I am pretty sceptical about this. Many regions on the map simply don't fit this grid. People already tried to align the game map to the grid, the grid size varies but still doesn't fit: https://redd.it/1ualmcn

According to this video with internal ootss editor there is a grid still https://youtu.be/Kl9RqnZXWCI it looks like 19x13 cells.
It's the very same grid that's used to define camera bounds when you walk between screens. The intro map grid is different, it appears to be 13x7 cells and the camera there uses a wider shot.

### Save Format

Game save is in `C:\Users\user\Saved Games\Order of the Sinking Star\default\Status.sokoban_status`. It's a binary format, it contains all names of currently opened levels, can be used for tracking the items. Example script to read .status tables:

* https://gist.github.com/joric/2d59f6d96ce51207c5b6a272b6eac172
* Advanced example: https://github.com/xPaw/order-of-the-sinking-cost

Also see [[Save Format]].

The interactive map supports importing the save file to mark visited levels automatically (bottom left corner, Import Save File).

## Secrets


The 069,104 plaque implies that you are the 069,105th person to enter (it's an old Zork-related joke, see [#1](https://github.com/joric/ootss/issues/1)). 

**New!** Thorin ([discord](https://discord.com/channels/1445454668170924072/1569509842769420318/1569639801458794568)) says that the [walkable water cell](https://youtu.be/vToP0PL222o) can be found if you "go 69 tiles right and 104 down from crossroads you end up on the invisible path". I couldn't really proof that. Crossroads cell is 80,69 and the cell where you normally step on water is 157,121 so the math doesn't really check out (?) If you consider wrapping, the world size is 160,156. We actually get exact vertical match (69 - 104 = -35 => mod 156 = 121) and semi-correct horizontal (80 + 69 = 149 => x = 149), off by 8 cells (149,121).

* Video: https://youtu.be/vToP0PL222o
* Destination: https://joric.github.io/ootss/#115601710

![](https://github.com/user-attachments/assets/94c79203-25f9-404b-a488-b8783f7851b2)


<details>
<summary>Shortly after start, in the introductory world there's a plaque with number 069,104. Looks like location on the map.</summary>

![](https://github.com/user-attachments/assets/be3dc756-a83b-44ea-88ab-0b0228a31483)

</details>


<details>
<summary>The cage in the center of the map is at 80,69 and Y grows up (you can search for player coordinates in memory)</summary>

![](https://github.com/user-attachments/assets/e8f9fd34-e67a-418d-8530-88c1f87dbd87)

* CheatEngine file: [sinking_star.CT](https://github.com/joric/ootss/blob/main/scripts/sinking_star.CT)

</details>



<details>
<summary>After centering the overworld map at 80,69, the point at 69,104 is to the left of heroes region, nothing fancy there.</summary>

![](https://github.com/user-attachments/assets/5d1f3470-937b-4fd2-99b6-1e0c65af6848)

</details>



<details>
<summary>In the introductory world (pick up a map item above the level exit to zoom out), 069,104 is in the credits hall.</summary>

![](https://github.com/user-attachments/assets/eb52a33c-0951-479c-b58b-7a899551adbd)

</details>


* https://www.reddit.com/r/OrderOfTheSinkingStar/comments/1u9vanc/069_104/
* https://www.reddit.com/r/OrderOfTheSinkingStar/comments/1u8q385/what_do_numbers_069104_mean/

## Characters

It's always the same keybinds, reserved for the future when characters start to crossover.

| Key | Class   | Name      | Subtitle ID | Comment
|:---:|:-------:|:---------:|-------------|-----------
|1   | Warrior | Valens    | warrior     | Fighter in the Puzzlescript code
|2   | Thief   | Tif       | thief       | A girl kleptomaniac
|3   | Wizard  | Isidore   | wizard      | AKA Izzy. Wiki says Isidore is a male name.
|4   | Cleric  | Aiah      | priestess   | Subtitle id "priestess", so a girl
|5   | Bard    | ?         | bard        | Also a girl, but there's no such word as a bardess
|6   | Druid   | ?         | druid       | Can turn everything into stone and back
|7   | Sailor  | Janaila, Surveyor  | sailor, sailor_alt   | Pushes things
|8   | Gemsman | Caver     | gemsman     | Collects and places gems
|9   | Trader  | ?         | trader, trader_clone_1 | Mirror guy, shares 9 shortcut with a clone
|-   | Queen   | ?         | queen       | Overworld player, can change suits
|-   | Sokoban | Sokoban   | sokoban     | Dude who left recordings on the map for "Mr. Quigley"
|-   | Boat    | Borraidus | boat        | A non-playable character

* https://www.reddit.com/r/OrderOfTheSinkingStar/comments/1xcr00g/names_of_the_heroes/

All characters with the same ability share the same shortcut.
When you have levels with multiple sailors, they share the 7 shortcut, despite being different controllable characters.

Some levels (e.g. `heroes1_19_jail`) change the character swap order on `C`, Thief is selected second after Wizard, though it would be Warrior on other levels. Probably depends on character's location (`heroes1_19_jail` is the only affected level so far).

## Prototypes

From: https://x.com/banteg/status/2067583047491289256

_The four main **Order of the Sinking Star** sections/sub-games map pretty directly to earlier free puzzle games - more than "inspired by," really: they were licensed/expanded and then smashed together._

| Sinking Star section | Original inspiration / starting point | Designer | Core idea |
|----------------------|----------------------------------------|----------|-----------|
| **North: The Hearty Heroes of Hauling** | **Heroes of Sokoban I–III** | Jonah Ostroff | Sokoban, but with RPG-party classes: warrior pushes, thief pulls, wizard swaps, etc. |
| **East: The Mirror Isles** | **Mirror Isles** | Alan Hazelden / Draknek | Move mirrors, swap with reflections, eventually duplicate yourself. |
| **South: Skipping Stones to Lonely Homes** | **Skipping Stones to Lonely Homes** | Alan Hazelden / Draknek | Stones skip across water; lily pads/rivers create chain-reaction routing puzzles. |
| **West: The Promise** | **Promesst / Promesst series** | Sean Barrett | Gems and colored beams grant abilities like smashing boulders, phasing through walls, opening barriers. |


Also see: https://www.reddit.com/r/OrderOfTheSinkingStar/comments/1pnfkl3/who_we_know_has_helped_design_ootss/

Rules are about the same, many levels are new, some are flipped or copied almost verbatim, water levels seem original. 

* https://www.puzzlescript.net/play.html?p=219a7db6511dad557b84 Mirror Isles by Alan Hazelden
* https://www.puzzlescript.net/play.html?p=d6fd6fcf84de185e2584 Skipping Stones to Lonely Homes by Alan Hazelden
* https://www.puzzlescript.net/play.html?p=6860122 Heroes of Sokoban by Jonah Ostroff
* https://www.puzzlescript.net/play.html?p=6891949 Heroes of Sokoban 2: Monsters by Jonah Ostroff
* https://www.puzzlescript.net/play.html?p=7072276 Heroes of Sokoban 3: Bard and Druid by Jonah Ostroff
* https://silverspaceship.com/promesst/ Promesst by Sean Barrett ("inspired by Corrypt and Game Title")
* https://silverspaceship.com/promesst2/ Promesst 2 by Sean Barrett

"Corrypt" and "Game Title" by Michael Brough ("promesst" is an anagram of "smestorp"): https://www.smestorp.com

For the Puzzlescript games, you may click the "hack" link to open Puzzlescript editor. Promesst is not made in Puzzlescript, but there is an open-source remake by @szymor: https://github.com/szymor/promesst

Also see post by draknek here: https://bsky.app/profile/draknek.bsky.social/post/3m7qybidq7k2s

## PuzzleScript

There are a lot of PuzzleScript forks besides the original PuzzleScript by Increpare.

* [PuzzleScript](https://www.puzzlescript.net/) ([GitHub](https://github.com/increpare/puzzlescript)) ([Editor](https://www.puzzlescript.net/editor.html)) - base version by Increpare (an author of Stephen's Sausage Roll).
* [Pattern:Script](https://github.com/ClementSparrow/Pattern-Script/wiki) ([GitHub](https://github.com/ClementSparrow/Pattern-Script/)) ([Editor](https://clementsparrow.github.io/Pattern-Script/src/editor.html)) - Open Source HTML5 Game Engine based on PuzzleScript
* [PuzzleScriptPlus](https://auroriax.github.io/PuzzleScript/) ([GitHub](https://github.com/Auroriax/PuzzleScriptPlus)) ([Editor](https://auroriax.github.io/PuzzleScript/editor.html)) - Supports `level_select` so you can implement level menu or [a hub](https://gist.github.com/joric/d29cdce052bf2dfa41b4ed4a6d84ecac).
* [PuzzleScriptNext](https://puzzlescriptnext.polyomino.com/) ([GitHub](https://github.com/david-pfx/PuzzleScriptNext)) ([Editor](https://puzzlescriptnext.polyomino.com/editor.html)) - Supports `load_images` so you can use a spritesheet in png format.
* [Super-Puzzlescript](https://super-puzzlescript.github.io/) ([GitHub](https://github.com/super-puzzlescript)) - Vanilla PuzzleScript wrapped in UMD module, used that in my first solution player.
* [PuzzleScriptNext fork by xxuurruuii](https://xxuurruuii.github.io/PuzzleScriptNext/src/index.html) ([GitHub](https://github.com/xxuurruuii/PuzzleScriptNext)) ([Editor](https://xxuurruuii.github.io/PuzzleScriptNext/src/editor.html)) adds features like 3d and [more action keys](https://xxuurruuii.github.io/PuzzleScriptNext/src/Documentation/more_action_keys.html) (only exist in this fork).

My PuzzleScript port has all levels from the demo, except "The Promise" which was written in C++. Some demo levels are taken from the prototypes and mirrored or flipped, but most are completely new. It features an updated rule set to match the solutions and uses xxuurruuii's fork for keybinding and 3D support (use RMB to rotate).

* [x] Most PuzzleScript engines only support one "fire" button (X, C, and Space all do the same thing) and no other keybindings at all. Picking action from context breaks existing solutions. It's possible to use action modifiers - fire, left/right to select, fire to confirm, and emulate X/C in the solution player (example: [test.pz](https://gist.github.com/joric/016815118e1c8b91cd5dfaf3bc20dade)). You could also use @xxuurruuii's fork.
It's pretty easy, you bound object creation like `actionkey c CharacterSwap` and then do `[ CharacterSwap MirrorGuy ] [ SMirrorGuy] -> [ SMirrorGuy] [ MirrorGuy ]`. You would need an UMD wrapper for the player (see [#16](https://github.com/super-puzzlescript/puzzlescript/issues/16)). **Upd.** it's actually easier to use global API from `play.html`. Working version: https://joric.github.io/ootss/play.html
* [x] Some levels calculate the length of secondary reflection wrong. Commit [133469cd](https://github.com/joric/ootss/commit/133469cd7bbec06065dc3c04fb595841691da5c9) and a few following commits supposed to fix this but there was an issue with reflective crates so I had too roll it back. Finally fixed in [0e19f375](https://github.com/joric/ootss/commit/0e19f375dc7be005c362adbb3c5c3fc1c4de8b58).
* [x] Levels with Bard and crates in water introduce a new mechanics. Nothing fancy, just a lot of new rules.
* [x] Inverted doors. Currently solved with a few extra states and an initialization code.
* [x] Sublevel or "basement" doors. Vanilla PuzzleScript allows one symbol per cell, so that would exhaust the entire symbol budget. Solved with a "seed" object that "digs" holes in a cross shape. The level geometry allows this so far.
* [x] Some levels (`one_fire_v2`) allowed dragons to make a move on character switch, failing the solution, it was fixed also.

## Solvers

Sokoban solvers are all about heuristics, fixed rules and meta-moves, it's hard to make a solver that's both fast and universal.

<details>
<summary>Puzzlescript Plus solver works with any rules, can even solve some mirror isles, but it's quite slow (chokes on the 3rd level).</summary>

![](https://github.com/user-attachments/assets/532c3768-94c6-431a-91f2-e60d97df789e)
<br>_The first Mirror Isles map (it's flipped, I had to flip it back) the solution is "drdrx llxll llllu", and it works._

</details>

* Mirror Isles in PS+: https://auroriax.github.io/PuzzleScript/editor.html?hack=219a7db6511dad557b84
* To load level into level editor, simply Ctrl+click on the level text in the text editor, then click "Solve".
* There's also that PuzzleScript solver: https://github.com/icelabMIT/PuzzleScriptAI
* There's also that [Solvers](https://github.com/joric/sokoban/wiki/Solvers) article in my [Sokoban](https://github.com/joric/sokoban/wiki) wiki.
* Wikitactics claims to have a solver that solves the release version of the game: https://redd.it/1x66cdd

## Shout Outs

* [@PassionSausage](https://www.twitch.tv/passionsausage/) for finding the memory locations for the player's coordinates, and the true center or the map.
* [@TEEHEETUMMYTUMMS](https://github.com/joric/ootss/pull/2) for a more than a half of demo solutions, it's a huge amount of work, thank you, man!
* [@Silverbee-byte](https://github.com/joric/ootss/pull/5) for optimizing a bunch of solutions, for bonus PuzzleScript maps, and for general help.
* [@qiekn](https://github.com/joric/ootss/pull/9) for capturing the overworld map and a fantastic in-game console tool https://github.com/qiekn/ootss-cmd.
* [@xPaw](https://github.com/xPaw) for helping with jai headers, and the the progress tracking tool https://github.com/xPaw/order-of-the-sinking-cost
* [@rhenandias](https://github.com/joric/ootss/pull/10) for 900+ level images used in reverse search and investigating new features (audio logs, subtitles, etc.)

## References

* https://store.steampowered.com/app/499170/Order_of_the_Sinking_Star/
* https://steamcommunity.com/app/499170/discussions/0/569290593938787992/
* https://github.com/qiekn/ootss Wiki-like notes of Order of the Sinking Star
* https://youtu.be/lOzOaELzQ_Q My Mirror Isles solutions from Demo Phase 1
* https://youtu.be/H01krPef69U Demo Phase 1 speedrun in 32 minutes
* https://youtu.be/evjZ_kY9hOk Demo Phase 2 full playthrough, 105 levels
* https://youtu.be/4QAmwa5BHzM The Promise solution in 3:49
* https://youtu.be/oY_Oc9b9R4o Sped-up run of prologue+Promise in 1:11
* https://www.youtube.com/@Silvergrooves42 speedruns by Silver Grooves
* https://www.youtube.com/@jasonmiller7474 speedruns by Jason Miller
* https://youtu.be/b5QdpY1YZho Gamirror China, July 30, 2026, Full Video of Speech/Q&A

