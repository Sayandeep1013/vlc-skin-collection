<h1 align="center">VLC Skin Collection</h1>

<p align="center"><b>Hand-picked skins for VLC 3, ready to drop in: VeLoCity (five colour schemes) and Materia.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/VLC-3.x-ff8800" alt="For VLC 3.x">
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-0078d4" alt="Platform: Windows | Linux">
  <img src="https://img.shields.io/badge/skins-6-555" alt="6 skins">
</p>

<p align="center">
  <a href="#the-skins">Skins</a> ·
  <a href="#install">Install</a> ·
  <a href="#switch-back-to-the-normal-vlc-look">Switch back</a> ·
  <a href="#whats-in-this-repository">Contents</a> ·
  <a href="#credits-and-licenses">Credits</a>
</p>

<p align="center">
  <img src="screenshots/velocity-demo-1.gif" alt="VeLoCity skin playing music, then shrinking from the full window to the mini player">
</p>

Every skin here is a `.vlt` file for VLC's own skins engine. You don't need any extra software: download a file, point VLC at it, restart VLC.

> [!TIP]
> Want more than a skin can do? **[VLC Redesign](https://github.com/Sayandeep1013/vlc-redesign)** is a standalone Windows player built on VLC's engine, with auto-hiding bars, seek-bar previews and dark menus, which skins can't do.

## The skins

| Skin | Download | Style |
|---|---|---|
| **VeLoCity Dark Mist** | [`VeLoCity-Dark-Mist.vlt`](https://github.com/Sayandeep1013/vlc-skin-collection/raw/main/skins/VeLoCity-Dark-Mist.vlt) | Dark grey, soft contrast |
| **VeLoCity Dark** | [`VeLoCity-Dark.vlt`](https://github.com/Sayandeep1013/vlc-skin-collection/raw/main/skins/VeLoCity-Dark.vlt) | Dark, higher contrast |
| **VeLoCity Deep Blue** | [`VeLoCity-Deep-Blue.vlt`](https://github.com/Sayandeep1013/vlc-skin-collection/raw/main/skins/VeLoCity-Deep-Blue.vlt) | Dark navy |
| **VeLoCity Light** | [`VeLoCity-Light.vlt`](https://github.com/Sayandeep1013/vlc-skin-collection/raw/main/skins/VeLoCity-Light.vlt) | Light, higher contrast |
| **VeLoCity Light Mist** | [`VeLoCity-Light-Mist.vlt`](https://github.com/Sayandeep1013/vlc-skin-collection/raw/main/skins/VeLoCity-Light-Mist.vlt) | Light grey, soft contrast |
| **Materia** | [`Materia.vlt`](https://github.com/Sayandeep1013/vlc-skin-collection/raw/main/skins/Materia.vlt) | Material Design, one slim bar |

VeLoCity Dark Mist and Materia were installed and tested in VLC 3 on Windows. The other four VeLoCity files are the same skin in different colours, taken unchanged from the upstream release.

### VeLoCity

By [dmtiir](https://github.com/dmtiir/VeLoCity-Skin-for-VLC). A light, compact skin with a built-in playlist, a mini player for music and internet radio, and a small fullscreen controller. The time slider is forgiving: it still works if you click slightly off it.

<p align="center">
  <img src="screenshots/velocity-dark-mist-preview.png" width="720" alt="VeLoCity Dark Mist: main window with playlist, video window, mini players, fullscreen controller and about box">
  <br><sub><b>Dark Mist:</b> main window with playlist, video-only window, mini players, fullscreen controller and the about box</sub>
</p>

<details>
<summary><b>The other four colour schemes</b></summary>
<br>

| Dark | Deep Blue |
|---|---|
| ![VeLoCity Dark](screenshots/velocity-dark-preview.png) | ![VeLoCity Deep Blue](screenshots/velocity-deep-blue-preview.png) |
| **Light** | **Light Mist** |
| ![VeLoCity Light](screenshots/velocity-light-preview.png) | ![VeLoCity Light Mist](screenshots/velocity-light-mist-preview.png) |

</details>

<details>
<summary><b>A tour of VeLoCity's buttons</b></summary>
<br>

<p align="center"><img src="screenshots/velocity-demo-2.gif" alt="VeLoCity's toolbar buttons with their tooltips: skin info, repeat and shuffle"></p>

</details>

A few things no VLC skin can do, because VLC's skins engine doesn't allow them: drag the window by the video, click the video to pause, swipe to seek, or resize from the top or left edge.

### Materia

By the [Papirus Development Team](https://github.com/PapirusDevelopmentTeam/materia-vlc). A minimal Material Design skin: one slim bar under the video, a built-in playlist, and cover art for audio files (double-click the cover for file info). Resize it from the bottom-right corner.

<p align="center">
  <img src="screenshots/materia-preview.png" width="720" alt="Materia skin playing a video, with a single control bar under the picture">
</p>

## Install

1. **Download** a `.vlt` from [the table above](#the-skins). To get them all: *Code* → *Download ZIP*, then look in `skins/`.
2. **Put it in VLC's skins folder:**

   | System | Folder |
   |---|---|
   | Windows | `C:\Program Files\VideoLAN\VLC\skins` |
   | Linux | `~/.local/share/vlc/skins2` (create it if it doesn't exist) |

   On Windows, copying into `Program Files` asks for administrator permission. You can skip this step and keep the file anywhere; you'll pick it in the next step.
3. **Turn it on:** in VLC, open *Tools* → *Preferences* (<kbd>Ctrl</kbd>+<kbd>P</kbd>) → *Interface*. Under *Look and feel*, choose **Use custom skin** and set *Skin resource file* to the `.vlt`.
4. **Save** and restart VLC.

Once a skin is on, you can switch to another skin in the skins folder by right-clicking the player → *Interface* → *Select skin*.

> [!NOTE]
> VLC for macOS doesn't support skins, so none of these work on a Mac.

## Switch back to the normal VLC look

Open the preferences again (right-click the player → *Tools* → *Preferences*), choose **Use native style** under *Look and feel*, save and restart VLC.

If a skin won't load and VLC doesn't open properly, start VLC once with its normal interface from a terminal and change the setting there:

```sh
vlc --intf qt
```

## What's in this repository

| Path | What |
|---|---|
| [`skins/`](skins) | All six ready-to-install `.vlt` files |
| [`screenshots/`](screenshots) | The preview images and GIFs in this README, from the upstream projects |
| [`VeLoCity-Skin-for-VLC/`](VeLoCity-Skin-for-VLC) | The upstream VeLoCity release: one `.zip` per colour scheme, with its README and license |
| [`materia-vlc/`](materia-vlc) | The upstream Materia source (`Materia/theme.xml` and its images) and the packaged [`dist/Materia.vlt`](materia-vlc/dist/Materia.vlt) |

<details>
<summary>Rebuild Materia from source</summary>
<br>

Open `materia-vlc/Materia/theme.xml` in the [VLC Skin Editor](https://www.videolan.org/vlc/skineditor.html) and choose *Export as VLT*. A `.vlt` is just a zip of the skin's files, so zipping the *contents* of `Materia/` (not the folder itself) and renaming the zip to `Materia.vlt` also works.

</details>

## Credits and licenses

Each skin keeps its original license. If you share or change a skin, follow its license.

| Skin | Author | License |
|---|---|---|
| VeLoCity (all five schemes) | [dmtiir](https://github.com/dmtiir/VeLoCity-Skin-for-VLC) | MIT ([`VeLoCity-Skin-for-VLC/LICENSE`](VeLoCity-Skin-for-VLC/LICENSE)) |
| Materia | [Papirus Development Team](https://github.com/PapirusDevelopmentTeam/materia-vlc) | GPL-3.0 ([`materia-vlc/LICENSE`](materia-vlc/LICENSE)) |

The preview images and GIFs come from those projects. This repository only collects and packages the skins; the design credit goes to their authors.

"VLC" and the cone logo are trademarks of VideoLAN. This collection isn't affiliated with VideoLAN.
