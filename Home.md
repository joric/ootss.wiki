Welcome to the ootss wiki! Also see [Maps](https://github.com/joric/maps/wiki/), [Stalker 2](https://github.com/joric/stalker/wiki/), [Supraworld](https://github.com/joric/supraworld/wiki/), [SupraTools](https://github.com/joric/SupraTools/wiki), [Subnautica](https://github.com/joric/subnautica/wiki/) and [CUE4Parse-Python](https://github.com/joric/CUE4Parse-Python/wiki) wikis.

The map features all 105 levels from Stage 2 Demo (Jun 19 2026).

* Web: https://joric.github.io/ootss/
* Source code: https://github.com/joric/ootss

Used Sysinternals Process Monitor (filtered by CreateFile) to get true level names on loading (after pressing V).

I don't know any cheats or console commands to load the levels. The names are just to identify the levels properly.
The general idea for the map is to use the game naming convention. Wasn't worth it, names are kind of random and don match the order.

<details>
<summary>I used my own numbering back then and it was way off, so I thought I'd rather use map names from the game engine.</summary>

[![](https://i3.ytimg.com/vi/lOzOaELzQ_Q/maxresdefault.jpg)](https://youtu.be/lOzOaELzQ_Q)
<br>_YouTube video with arbitrary numbering. Courtesy of YouTube, https://youtu.be/lOzOaELzQ_Q_

</details>

## Development

There's a grid system, working on it. I also managed to do a high-res screenshot from a virtual display but the quality is bad. The overhead map goes into minimal LOD (even in high quality settings). It's barely noticeable in low resolution but it's very obvious in high-res. I can't stitch local maps (Q) because of camera distortion.

Current map is 1920x1080 and the grid size is almost precisely 10 pixels with map center at 860, 740 (in pixels).

The new map size I am working on is 12288 by 6480 (will be updated). Vips adds borders up to 16k so there's a bit of odd math involved.
I tried to capture at 8192x8192 but apparently the game doesn't like square geometry (cuts the map) and if I go 16384 the game says it's out of video RAM (I only have 6gb). I'll try to find out the best settings. **Upd.** captured at 16384x9216.

<details>
<summary>Looks like cell 069, 104 is way out of the demo map if it's even coordinates. Or my coordinate system is wrong.</summary>

![](https://github.com/user-attachments/assets/be3dc756-a83b-44ea-88ab-0b0228a31483)

</details>

TL;DR: I know the image is shitty, well, that's because the map draws in lowest LOD I can't change it in settings.

## TODO

* Use single numbers for the markers, add color coding.

## References

* https://www.reddit.com/r/OrderOfTheSinkingStar/comments/1uaotqz/order_of_the_sinking_star_interactive_map_with/