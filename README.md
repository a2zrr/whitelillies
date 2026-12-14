# White Lily Point-Lines

A WebGL animation of white lilies drawn as a cloud of points and fine hair-like lines, with green stems and leaves and orange-tipped stamens.

![White lilies rendered as point-lines](white-lily.png)

## Run it

Open `index.html` in any modern browser. It needs WebGL, and there are no dependencies or build step.

## What it does

- Generates the flowers, stems and leaves procedurally from a fixed random seed, so the layout is the same on every load.
- Draws the surfaces as points, with thin connecting lines and hair strands on top.
- Animates the scene every frame, with a gentle hair sway and a slow pulse.
