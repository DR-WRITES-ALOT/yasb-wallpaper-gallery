# YASB Wallpaper Gallery

A Windows 11 **Windhawk mod** for browsing and switching desktop wallpapers with a keyboard shortcut. It shows a frameless strip of tilted thumbnails, then applies your selection with an optional circular reveal. The gallery is inspired by YASB's wallpaper widget and runs independently of YASB.

![YASB wallpaper gallery showing the wallpaper picker and circular reveal](yasb-wallpaper-gallery-demo.gif)

The mod targets Windows 11. Follow the Windhawk install steps below and set your wallpaper folder before trying the gallery.

## Install with Windhawk

1. Install [Windhawk](https://windhawk.net/) on Windows 11.
2. Open [yasb-wallpaper-gallery.wh.cpp](yasb-wallpaper-gallery.wh.cpp) and select **Raw** to view the full source.
3. In Windhawk, choose **Create a new mod**. Replace the example code with the full source, then select **Compile mod** and **Exit editing mode**.
4. Open the mod's **Settings**, set **Wallpaper Folder** to a folder containing your images, and save. The default is `C:\Users\Public\Pictures`.

Windhawk loads the mod into Windows Explorer (`explorer.exe`). See [Windhawk's editing mode guide](https://github.com/ramensoftware/windhawk/wiki/Editing-mode-guidelines) for help with the editor.

## Controls

| Action | Result |
| --- | --- |
| Press `Ctrl+Alt+N` | Open the gallery and advance the selection. Press again to keep cycling. The mod applies the selected wallpaper about one second after the last press. |
| Left-click the tray icon | Open or close the gallery. It closes after about two seconds of inactivity. |
| Right-click the tray icon | Switch directly to the next wallpaper. |

The gallery scans the selected folder for `.jpg`, `.jpeg`, `.png`, `.bmp`, and `.webp` images.

## Settings

| Setting | Default |
| --- | --- |
| Wallpaper folder | `C:\Users\Public\Pictures` |
| Thumbnail size | 250 × 400 px |
| Corner radius | 8 px |
| Circular reveal | On |
| Transition duration | 500 ms |
| Global hotkey | `Ctrl+Alt+N` |

Created by [Sreejith S H](https://github.com/DR-WRITES-ALOT).
