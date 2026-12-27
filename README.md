# FasterExplorer

**English** | [Русский](README.ru.md)

A [Windhawk](https://windhawk.net) mod that removes the lag of a Windows 10 desktop with many icons.
Selecting icons becomes much faster, and the highlight stays under the mouse even when you move it fast.

## Selecting icons: 34 fps → 715 fps

![Selecting 205 icons with the standard Windows 10 Explorer and with FasterExplorer](media/selection.gif)

Recorded with the icons on a transparent layer, as they are with Wallpaper Engine. With an ordinary wallpaper the selection becomes about 2 times faster, see [below](#why-the-wallpaper-matters).

## Highlight: every icon instead of every fifth

![Moving the mouse over the icons with the standard Windows 10 Explorer and with FasterExplorer](media/hover.gif)

Both halves show the same mouse movement with the timing that was recorded.
The GIFs play at 50 fps, so the real difference is bigger than what you see here.
The same clips as 60 fps videos: [selection](media/selection.mp4), [highlight](media/hover.mp4).

## Before and after

Standard Windows 10 Explorer → FasterExplorer, with 205 icons on the desktop and a mouse that reports 1000 times per second:

| | With Wallpaper Engine or similar | With an ordinary wallpaper |
|---|---|---|
| Selecting all icons and going back | 34 → **730 fps** | 35 → **75 fps** |
| Selecting at a normal speed | 48 → **640 fps** | 64 → **116 fps** |
| Selecting with a quick flick | 60 → **610 fps** | 67 → **125 fps** |
| Highlight moves to the next icon | 10 → **4 ms** | 9 → **2 ms** |
| Deselecting all 205 icons | 98 → **28 ms** | no change |

fps is the number of pictures the desktop draws per second. Your monitor shows as many of them as its refresh rate allows.

### Why the wallpaper matters

Wallpaper Engine puts the icons on a transparent layer of their own. There the mod can put the frames together by itself, and the speed no longer depends on the number of icons. An ordinary wallpaper and the icons are one picture, so Windows still draws the selection, only with less unnecessary work. The highlight is faster in both cases.

## What was slow and what the mod does

### Highlight

| Standard Explorer | FasterExplorer |
|---|---|
| Looks for the icon under the mouse twice per mouse move | Looks once and uses the result again |
| With several monitors, checks all icons and measures every label each time | Measures only the labels near the mouse |
| Repaints only when no mouse input is waiting, so a fast mouse can postpone the highlight for half a second or longer | Repaints as soon as the highlight moves |
| Draws everything between the old and the new icon | Draws only the icons that have changed |

### Selection

| Standard Explorer | FasterExplorer |
|---|---|
| Draws every icon inside the selection rectangle again at every mouse move | Remembers how the desktop looked before the selection and copies from that picture |
| A selected icon takes about 0.5 ms each time | Prepares the selected look of an icon once, in about 0.08 ms, and then only copies it |
| Measures every label again at every step | Remembers the sizes until the button is released |
| Draws the icons again when they are deselected | Keeps the picture until then and copies them back |

The selection looks the same as without the mod: the fill, the outline, the shadows and the ClearType letters. In the tests the colors differed from Windows' own drawing by at most 1 of 255. In every selection, the mod also compares one icon and a corner of the rectangle with what Windows draws. If they do not match, for example because of an unusual theme or another mod, Windows draws as usual.

## Requirements

- Windows 10 x64, versions 2004 to 22H2 (`comctl32.dll` 6.0.19041). Tested on 22H2 with a display scaling of 100, 125 and 150%. The mod checks the version and does nothing on other systems, including Windows 11.
- [Windhawk](https://windhawk.net). Tested with 1.7.3.

## Installation

1. Install and open Windhawk, then choose **Create a New Mod**.
2. Replace the text in the editor with the contents of [`faster-explorer.wh.cpp`](faster-explorer.wh.cpp).
3. Click **Compile Mod**.

It works right away, without a restart. At the first start Windhawk downloads the symbols of `comctl32.dll` from Microsoft, which can take a moment. To turn the mod off, disable or remove it in Windhawk.

## Good to know

- Only the desktop is affected. Icons are not moved, and no files or settings are changed.
- Icons that overlap or are cut off by the edge of the screen are still drawn by Windows.
- Windhawk loads mods into other programs, this one only into `explorer.exe`. If you play games with a strict anti-cheat, check its rules first.

## How it was measured

The test program shows a folder with 205 icons in the same list control and with the same settings as the desktop, and plays the same mouse movement with and without the mod. The numbers come from one PC and will be different on yours. The clips are put together from such a recording: the icons and their highlight are Windows' own drawing, the wallpaper and the taskbar were added for the picture.

## License

[MIT](LICENSE)
