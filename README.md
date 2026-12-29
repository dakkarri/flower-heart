# flower-heart

A heart made of 5,736 spider lilies, one flower inside it, beating sixty times a minute.
Every petal is calculated while you watch: no photos, no video, no 3D program.

**This repository is a modified version of someone else's work, not mine.**
The original script, `the heart`, is not by me (dakkarri). It is licensed
**CC BY-NC 4.0**: it asks to be credited and not sold. That licence is kept here.
`flower_heart_original.py` is the original file, unchanged, so the provenance is
visible. The author's name and link are not written in the file; if you are the
author, say so and the credit here will name you and link your page.

I changed four things and nothing else: the palette, the canvas, the duration and
the last camera move. The heart itself is untouched — same shape, same 5,736
flowers, same code-built petals, same 60 bpm beat.

## The two variations

| | the mass of lilies | the one flower |
|---|---|---|
| **A** | white and silver, cool and quiet | deep red, the only warm thing in the frame |
| **B** | the original red, rose and violet | a white rose, opening, in a colder light |

Both are portrait 9:16 at 1080 x 1920, 30 fps, 15 seconds (the original runs 10),
and both end with the camera slowing down and coming to rest on the one flower.

Final frames:

![A](heart-A-final.png)
![B](heart-B-final.jpg)

Videos: `flower_heart_A.mp4` and `flower_heart_B.mp4`.

## Running it

```
python flower_heart.py --variant A          # a window
python flower_heart.py --variant B
python flower_heart.py --render out/ 0 450 --variant A    # frames 0..449 as PNG
```

`F` or a double click: full screen. `Esc`: close.

It needs Python 3.10 or newer, 64 bit. The first time it installs numpy, scipy,
opencv, pillow and scikit-image into `~/.python-flowers` (a few minutes, once),
and compiles its painter with gcc. After that it starts right away.

To turn the frames into a video:

```
ffmpeg -framerate 30 -i out/%05d.png -c:v libx264 -pix_fmt yuv420p -crf 18 flower_heart_A.mp4
```

## How it works

A formula describes the shape of the heart. Python plants a flower wherever there
is room on its skin, lets the veins grow down to the tip, and moves the camera and
the light. The drawing itself — millions of small strokes for every picture —
would take Python hours, so that part is written in C (the long text called
`PAINTER`), compiled once at the first start. Then every core of your computer
draws.

## In the browser

There is a browser version at **https://dakkarri.github.io/flower-heart/**. It plays
in the page: no download, no video file.

Be clear about what it is. It is a reimplementation, not the same renderer. The
Python and C program in this repository made the videos. The page draws the same
idea again from scratch in JavaScript on a 2D canvas: the same heart-shaped mass
of lilies, the same 60 bpm beat, the same slow settle onto the one flower, but
with its own petal sprites, its own camera and its own light. It is not the same
code, and it will not look frame for frame like the videos. It uses the palette
of variant A.

About 2,000 flowers are drawn per frame, in roughly 3 ms at phone width, so it
runs well past 60 fps. The canvas follows the screen's pixel ratio, and if a frame
ever takes more than 19 ms the page lowers the flower count, so a slow device
gets a lighter picture instead of a stutter. Add `?t=17.2` to the URL to freeze a
single moment.

Same credit, same licence as the rest of the repository.

## Licence

CC BY-NC 4.0, as the original. Share it, learn from it, change it — credit the
original author and do not sell it.
