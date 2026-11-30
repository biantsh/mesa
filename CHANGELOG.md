# Changelog

## v0.1.3

### Features

- Videos are now sent to the model whole, with their soundtrack, instead of being split into separate frames. Set `MESA_VIDEO_FRAMES=1` to keep the old frame-by-frame indexing.

- Mesa for Windows now also comes as a portable version. Unzip it anywhere and run it without installing. It also keeps all its data inside that folder.

### Fixes

- On computers with both integrated and dedicated graphics, Mesa now uses the dedicated graphics card. Thanks to DrScarab for the fix.

## v0.1.2

### Features

- Files are now indexed in two passes, so they are searchable quickly and more detail is added later in the background.

- The update window has been redesigned.

## v0.1.1

### Features:

- In the Index view, each folder in the grid now fills up to show its share of the supported files in the folder you're in, so the folders worth excluding stand out.

- Stopping or removing a folder that already has 500 or more files indexed now asks first.

### Fixes:

  - On macOS, the logo and title at the top of the window now line up with the window buttons.
  - A thin orange line no longer appears below the top of the window.

## v0.1.0

The first release.
