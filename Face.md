# Face

The player's own face: what the panel shows while the fabric plays. It is a consumer of the fabric, not a plugin: it reads the `playback` and `delivery` projections and draws Now Playing on the board's 240 by 320 panel, in the evo family's themes, in two styles, at all four rotations. The same code draws to a PNG on the host, which is where these renders come from.

![The disc style in portrait and the card style in landscape, Evo Default](images/face/hero-evo-default.png)

## What it shows

Title, artist and album; the source and the stream's format (codec, rate, bits) in the corner; the time played and the duration; previous, play/pause and next; the volume with its level; the album's picture; and a bar for Now Playing, the library and settings. Two styles:

- **Disc.** The art sits in a vinyl ring and the progress is the arc around it; the strip below the text is the volume.
- **Card.** The art is a rounded square. In portrait the title, artist and album sit on its foot, the picture showing through a scrim under them; in landscape the text is beside it. The strip is the progress and the volume has its own row.

In landscape the bar becomes a rail on the left. Rotations 0, 90, 180 and 270 share one layout engine; a theme and a style look the same at any of them.

![The two styles at the two orientations, Night Sky](images/face/styles-night-sky.png)

## Themes

The five themes are evo-ui's, token for token: each colour is taken from the shell's style sheet, converted to sRGB once and quantised to the panel's RGB565, so the face and the shell share a palette by construction.

![The disc style in the five themes](images/face/themes-disc-portrait.png)

![The card style in the five themes, landscape](images/face/themes-card-landscape.png)

Evo Default, Night Sky, Sunrise, Air and Liquid, left to right.

## How it is drawn

Text is Inter (SIL Open Font License), rasterised when the firmware is built into a four-bit glyph atlas at the sizes the face uses, so the board renders no fonts at run time. Every shape is drawn as anti-aliased rows blended against what is under it; the panel is 240 by 320 and the smooth edges in the renders are what the board shows. A full frame costs tens of milliseconds over the panel's SPI, so the face repaints the whole screen only when the scene changes (track, status, format, style, theme) and otherwise only what moved: the second's worth of progress, or the volume slider.

## The other two pages

Behind the navigation are two list pages in the same frame: a header with a back chevron, rows, and at the foot a bar with the track in hand and its play/pause. **Library** lists the sources — Card and Network — and their folders as each source does, folders first, with the track in hand in the accent and a track above the board's rate ceiling greyed. **Settings** lists the player's facts, and the rows marked `›` are settings a tap changes; see [[Configuration]]. Both scroll by a drag.

## Where it stands

On the board, playing from the card, taking touch: the transport, a drag on the volume, a lift on the ring or a drag on the strip to seek, the library and the settings. The album's `cover.jpg` (or `folder.jpg`, `albumart.jpg`, `front.jpg`) is decoded on a worker thread and shown in the disc or on the card; a folder without one shows the note. The renders on this page are made with `evo-esp32-host --gallery DIR`, one frame for every rotation, style and theme, each with a made-up cover.
