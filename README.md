# Purple Glow

# ⚠️ This skin was generated automatically

## It needs a designer's edits

The pictures were written by a program, not drawn by a designer. Fork it
and redraw it.

After the Winamp 2 skin "Purple Glow v2", whose archive could not be
found. Nothing of the original is copied: the look was redrawn from a
single screenshot with whole simple shapes. The buttons are rounded and
glow (an outline blurred by an SVG filter behind each one); the title
strips are one flat near-black fill, edged in the same glow as the rest of
the window whether it is focused or not; only the name dims. The look it
started from lives on as
[Neon](https://github.com/popamp/skin-neon).

It has a bar view of the main window (the main menu's Toolbar mode), a
media library window, a frame for plug-in windows, volume and balance
sliders in the shaded equalizer, and five colour sets for the glow
(Purple, Cyan, Lime, Amber and Crimson) in the main menu's Colours.

## Its files

- `skin.toml`: the windows, their elements and the colour sets.
- `title/`: the title bar every window shares (`bar.svg`), its buttons,
  each window's name (`names.svg`) and the letters plug-in windows' names
  are written in; the windows differ only in their name.
- `controls/`: the controls, one file each, with all their states:
  `transport.svg` (Previous, Play, Pause, Stop, Next, Open),
  `toggles.svg` (Shuffle, Repeat, EQ, PL), `volume.svg`, `balance.svg`,
  `position.svg`, `eq-slider.svg` and `eq-buttons.svg` (ON, AUTO,
  PRESETS). Every window and view takes its controls from here, so each is
  drawn once; Shuffle, Repeat, the volume and the balance at the height
  the bar view needs.
- `main.svg`, `equalizer.svg`, `playlist.svg`: the rest of those windows,
  the shaded strips among it, each piece once, under a comment naming
  what shows it.
- `bar/`, `ml/`: the bar view's and the media library's own pictures.
- `fonts/`: the lettering of the small texts and the play time.

Everything but `fonts/` is written by `tools/gen.py`
(`python3 -I -B tools/gen.py`). Every window is put together from the
same parts in `tools/parts.py`; the colours by role are in `tools/kit.py`.
The art is drawn on sheets in the classic Winamp layout, which stay out
of the skin: `tools/classic14.py` lays the windows out from areas of them
and `tools/cut.py` cuts those areas into the files above.
`fonts/text.svg` and `fonts/numbers.svg` are drawn by hand and the
script reads its letters from `fonts/text.svg`. The generator started as
a copy of [Popamp Default](https://github.com/popamp/popamp-skin-default)'s.

![Purple Glow: main window, equalizer and playlist in every colour set side by side at double size, and the bar below](preview.png)

A vector skin for [Popamp](https://github.com/popamp/popamp), skin format
version 1, for Popamp 1.4.0 or newer.

## Install

With Popamp 1.4.0 or newer from [apt.popamp.app](https://apt.popamp.app):

```sh
sudo apt install popamp-skin-purple-glow
```

Then pick it in the main menu's skin list. Or clone it into Popamp's
skins folder, where a copy of the same name wins over the package:

```sh
git clone https://github.com/popamp/skin-purple-glow ~/.local/share/popamp/skins/purple-glow
```

## License

Licensed under either of [Apache License 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT) at your option.
