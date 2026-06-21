Welcome to the ootss wiki! Also see [Maps](https://github.com/joric/maps/wiki/), [Stalker 2](https://github.com/joric/stalker/wiki/), [Supraworld](https://github.com/joric/supraworld/wiki/), [SupraTools](https://github.com/joric/SupraTools/wiki), and [Subnautica](https://github.com/joric/subnautica/wiki/) wikis.

The map features all 105 levels from Stage 2 Demo (Jun 19 2026).

* Web: https://joric.github.io/ootss/
* Source code: https://github.com/joric/ootss

Uses Sysinternals Process Monitor (filtered by CreateFile) to get level names, uses 16k virtual display to capture the map.

I don't know any cheats or console commands to load the levels. The names are just to identify the levels properly.
The general idea for the map is to use the game naming convention. Wasn't worth it, names are kind of random and don match the order.

<details>
<summary>I used my own numbering back then and it was way off, so I thought I'd rather use map names from the game engine.</summary>

[![](https://i3.ytimg.com/vi/lOzOaELzQ_Q/maxresdefault.jpg)](https://youtu.be/lOzOaELzQ_Q)
<br>_YouTube video with arbitrary numbering. Courtesy of YouTube, https://youtu.be/lOzOaELzQ_Q_

</details>

## Solutions

A few marker popups have solutions too. It's kind of tedious to record and there's no solver (yet). They also become kind of long after the second level. If you wish to share, write me to the issues section. You can use [AHK2-Macro-Recorder](https://github.com/ArtyMcLabin/AHK2-Macro-Recorder) to record keystrokes. F2 - Start/Stop recording macro, F3 - Edit macro in Notepad, F6 - Play macro. You only need WASD, X, and C keys for the solution.

I am still figuring out the best way to share those solutions. They become kind of long after the second map and you often makes mistakes and I am not sure how to keep the solution readable. I'd rather have a sequence of moves than a sequence of keystrokes and delays. Sequence of moves could be rle-encoded probably, but that would complicate replay a little bit. Now you can just paste a string to autohotkey. It's just strings of lowercase chars, e.g mirror_1 is `ddxaaaaxaaaaaaw`, mirror_2 is `dsdxaaadddxsssssawwwssssxdd` and they keep getting longer, there's no good repetition syntax in AHK.

* I added some solutions in autohotkey format, see: https://github.com/joric/ootss/tree/main/scripts/solutions

## Development

There's no tools for that game just yet, the engine is totally custom, let alone custom compiler, so it's all human labour.

### Level Names

Launch game, launch [Sysinternals Process Monitor](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon). Add filters `Process Name` - `is` - `sinking_star.exe`, `Operation` - `is` - `CreateFile`, `Path` - `contains` - `levels`. Load the level in the game, you will see all the file names the game reads.

### Map Capture

Download [Universal Virtual Display Driver](https://github.com/timminator/Virtual-Display-Driver/releases). Unpack to `C:\IddSampleDriver`. Edit `option.txt`, add `16384, 9216, 30`. Do not install .inf from explorer, use Device Manager - Action - Add legacy hardware - Display Drivers - Have disk. Set virtual display resolution to 16384x9216, run the game, open map, press Win+Shift+Right to move the game to Virtual Display, press PrnScr, paste image into editor. I tried to capture at 8192x8192 but apparently the game doesn't like square geometry (cuts the map).

The overhead map goes into minimal LOD (even in high quality settings). It's barely noticeable in low resolution but it's very obvious in high-res. I can't stitch local maps (Q) because of camera distortion. I know the meshes on the image are broken, that's because the map draws in lowest LOD, I can't change it in settings and I don't have other options for now.

### Grid System

There's a grid system, working on it. On the 1920x1080 screenshot the grid size is about 10 pixels with map center at 860,740.

<details>
<summary>Looks like cell 069, 104 is way out of the demo map if it's even coordinates. Or my coordinate system is wrong.</summary>

![](https://github.com/user-attachments/assets/be3dc756-a83b-44ea-88ab-0b0228a31483)

</details>

## TODO

* Use single numbers for the markers, add color coding.

## References

* https://www.reddit.com/r/OrderOfTheSinkingStar/comments/1uaotqz/order_of_the_sinking_star_interactive_map_with/