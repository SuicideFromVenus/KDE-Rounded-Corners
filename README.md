<div align="center">

# ◢ KDE&nbsp;Rounded&nbsp;Corners ◣

### Rounded corners, neon outlines and **animated, music‑reactive window borders** for KDE Plasma 6

<br>

[![Plasma 6](https://img.shields.io/badge/KDE%20Plasma-6-1d99f3?style=for-the-badge&logo=kde&logoColor=white&labelColor=0d0221)](https://kde.org/plasma-desktop/)
[![Qt 6](https://img.shields.io/badge/Qt-6-41cd52?style=for-the-badge&logo=qt&logoColor=white&labelColor=0d0221)](https://www.qt.io/)
[![C++20](https://img.shields.io/badge/C%2B%2B-20-00599c?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=0d0221)](https://isocpp.org/)
[![GLSL](https://img.shields.io/badge/GLSL-shaders-5586a4?style=for-the-badge&logo=opengl&logoColor=white&labelColor=0d0221)](https://www.khronos.org/opengl/wiki/OpenGL_Shading_Language)

[![Wayland](https://img.shields.io/badge/Wayland-supported-00f0ff?style=for-the-badge&logo=wayland&logoColor=white&labelColor=0d0221)](#-build-from-source)
[![X11](https://img.shields.io/badge/X11-supported-ff2d95?style=for-the-badge&logo=xdotorg&logoColor=white&labelColor=0d0221)](#building-for-x11)
[![cava](https://img.shields.io/badge/music-cava%20reactive-b026ff?style=for-the-badge&logo=musicbrainz&logoColor=white&labelColor=0d0221)](#-music-reactive-mode-cava)

[![License](https://img.shields.io/github/license/SuicideFromVenus/KDE-Rounded-Corners?style=for-the-badge&color=ff2d95&labelColor=0d0221)](LICENSE)
[![Stars](https://img.shields.io/github/stars/SuicideFromVenus/KDE-Rounded-Corners?style=for-the-badge&logo=github&color=00f0ff&labelColor=0d0221)](https://github.com/SuicideFromVenus/KDE-Rounded-Corners/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/SuicideFromVenus/KDE-Rounded-Corners?style=for-the-badge&color=b026ff&labelColor=0d0221)](https://github.com/SuicideFromVenus/KDE-Rounded-Corners/commits/master)
[![Issues](https://img.shields.io/github/issues/SuicideFromVenus/KDE-Rounded-Corners?style=for-the-badge&color=ff2d95&labelColor=0d0221)](https://github.com/SuicideFromVenus/KDE-Rounded-Corners/issues)
[![Fork of](https://img.shields.io/badge/fork%20of-matinlotfali%2FKDE--Rounded--Corners-8b949e?style=for-the-badge&logo=github&labelColor=0d0221)](https://github.com/matinlotfali/KDE-Rounded-Corners)

<br>

[**Features**](#-features) &nbsp;·&nbsp;
[**Build**](#-build-from-source) &nbsp;·&nbsp;
[**Effects**](#-animated-border-effects) &nbsp;·&nbsp;
[**Music mode**](#-music-reactive-mode-cava) &nbsp;·&nbsp;
[**Settings**](#-settings) &nbsp;·&nbsp;
[**Credits**](#-credits)

</div>

---

## ✦ What is this?

A KWin effect that rounds the corners of your windows, draws up to three outlines around them and renders shadows, all in a
single GPU shader pass so it barely touches performance.

This repository is a **fork** of [matinlotfali/KDE-Rounded-Corners](https://github.com/matinlotfali/KDE-Rounded-Corners).
On top of everything upstream does, it adds **animated border effects** that can **dance to your music**.

> [!IMPORTANT]
> The packages published by upstream (PPA, Copr, AUR, Nix, `.deb`/`.rpm` downloads) are built from the upstream code and
> **do not contain the animated effects**. To get them you have to build this fork from source, which takes a couple of minutes.

## ✦ Features

| | |
|---|---|
| 🟣 **Rounded corners** | Per‑window corner radius, optional **squircle** corner shape, antialiased on every GPU. |
| 🔵 **Three outlines** | Primary, secondary and outer outline with solid or **gradient** colors, separate for active and inactive windows. |
| 🌑 **Shadows** | Native decoration shadows or your own color and size, following the corner shape. |
| ⚡ **Animated effects** | `Pulse` · `Flame` · `Rainbow` · `Chase` · `Aurora` · `Electric` · `Neon`, drawn on the border in the shader. |
| 🎧 **Music reactive** | Every effect can swell, brighten and speed up with the music through [cava](https://github.com/karlstav/cava). |
| 🪟 **Smart exclusions** | Turn rounding or outlines off for maximized, tiled and full‑screen windows. Include or exclude apps by name. |
| 🔁 **Smooth focus transition** | Outlines and effects fade between active and inactive windows. |
| 🌍 **Translations** | German, Spanish, Hungarian, Japanese, Dutch, Russian and Chinese. |

---

## ◆ Build from source

Everything below builds **this fork**. You need the development packages for your distribution first.

<details>
<summary><b>Arch / CachyOS / Manjaro</b></summary>

```bash
sudo pacman -S --needed git cmake extra-cmake-modules base-devel vulkan-headers kwin
```
</details>

<details>
<summary><b>Debian · Ubuntu · Kubuntu · KDE Neon</b></summary>

```bash
sudo apt install git cmake g++ extra-cmake-modules kwin-dev qt6-base-private-dev qt6-base-dev-tools libkf6kcmutils-dev libkf6configwidgets-dev libdrm-dev
```
</details>

<details>
<summary><b>Fedora</b></summary>

```bash
sudo dnf install git cmake gcc-c++ extra-cmake-modules kwin-devel kf6-kconfigwidgets-devel libepoxy-devel kf6-kcmutils-devel kf6-ki18n-devel qt6-qtbase-private-devel wayland-devel libdrm-devel
```
</details>

<details>
<summary><b>openSUSE</b></summary>

```bash
sudo zypper in git cmake gcc-c++ kf6-kconfigwidgets-devel kf6-kcmutils-devel kwin6-devel kf6-kwindowsystem-devel qt6-quick-devel qt6-core-private-devel
```
</details>

<details>
<summary><b>Void</b></summary>

```bash
sudo xbps-install git cmake make extra-cmake-modules gettext-devel kwin-devel kf6-kconfigwidgets-devel kf6-kcmutils-devel
```
</details>

### 1 · Clone, compile, install

```bash
git clone https://github.com/SuicideFromVenus/KDE-Rounded-Corners
cd KDE-Rounded-Corners
mkdir build && cd build
cmake ..
cmake --build . -j"$(nproc)"
sudo make install
```

### 2 · Load it

Log out and back in, or load the effect right away from inside the `build` directory:

```bash
sh ../tools/load.sh
```

Then open **System Settings → Window Management → Desktop Effects → Rounded Corners**.

### Updating the fork

```bash
cd KDE-Rounded-Corners
git pull
cd build
cmake --build . -j"$(nproc)"
sudo make install
sh ../tools/load.sh
```

### Uninstalling

From inside the `build` directory:

```bash
sh ../tools/unload.sh
sudo make uninstall
```

<a id="building-for-x11"></a>
<details>
<summary><b>Building for X11</b></summary>

Configure with the X11 flag instead of plain `cmake ..`:

```bash
cmake .. -DKWIN_X11=ON
```
</details>

<details>
<summary><b>Building for KDE Linux and other immutable distributions</b></summary>

Immutable systems do not let you write to `/usr`, so build into a user overlay and activate it with `systemd-sysext`.
Configure with

```bash
cmake .. \
  -DCMAKE_INSTALL_PREFIX=~/kde/usr \
  -DKDE_INSTALL_PLUGINDIR=lib/qt6/plugins
```

and run `make install` **without** `sudo`. Then link the overlay where `systemd-sysext` expects it:

```bash
sh ../tools/deploy-to-overlay.sh
```
</details>

<details>
<summary><b>Rebuild automatically after KWin updates</b></summary>

An effect plugin only loads into the exact KWin it was built against, so every KWin update needs a rebuild. From inside
the `build` directory you can automate that:

```bash
sh ../tools/install-autorun-test.sh
```

It adds an autostart entry that checks whether the effect is still compatible at login and rebuilds it when it is not.

> [!NOTE]
> The script uses `qdbus` to show a progress bar. If it is missing, install the Qt6 `qdbus` package of your distribution.
</details>

---

## ◆ Animated border effects

> **System Settings → Window Management → Desktop Effects → Rounded Corners → Effects tab**

Pick an effect and it is drawn on top of your outlines. It follows the corner radius and the squircle shape, and it respects
the *disable outline when maximized / tiled / full‑screen* options.

| Effect | What you get |
|:--|:--|
| 💗 **Pulse** | The border and glow breathe between the primary and the secondary color. |
| 🔥 **Flame** | Noise‑driven flames lick up from the window edge. Primary = flame tips, secondary = hot core. |
| 🌈 **Rainbow** | One hue wheel wraps once around the border and keeps rotating. Ignores the two colors. |
| ☄️ **Chase** | A comet of light races clockwise around the border at an even speed. |
| 🌌 **Aurora** | Soft curtains of both colors drift around the window, each reaching out a different distance. |
| ⚡ **Electric** | Two crackling arcs wander along the border with a white‑hot core and sudden surges. |
| 🪧 **Neon** | A glass tube sign: segments buzz, drop out for an instant, and the whole sign stutters now and then. |

**Options:** primary and secondary color · speed · intensity · border thickness · glow size · *only animate the active window*
· *react to music* · music sensitivity.

> [!TIP]
> Keep **Only animate the active window** on. Animated effects redraw the window every frame, and with only one window
> animating the GPU cost stays tiny. The effect fades in and out smoothly as focus changes.

> [!NOTE]
> The glow is drawn in the window's shadow area, so its reach is limited by the shadow size of your window decoration.
> Windows without a shadow only get the border band.

---

## ◆ Music reactive mode (cava)

Turn on **React to music** in the Effects tab and every effect responds to what you are playing:

- the **glow and the border swell with the bass**,
- the effect gets **brighter** with the overall loudness,
- the animation **speeds up** with the music and calms down again in silence.

It works with all seven effects, and **Music sensitivity** scales how strongly it reacts.

**Requirements**

1. Install [`cava`](https://github.com/karlstav/cava) from your distribution, for example `sudo pacman -S cava` or `sudo apt install cava`,
   or build it from source.
2. That's it. The effect starts its own `cava` process with a private configuration, so **your own cava config is never
   touched**, and stops it again when you turn the option off or unload the effect.

> [!NOTE]
> Audio is captured through cava's `pulse` input with the default source. That also covers PipeWire through `pipewire-pulse`,
> which is what most distributions ship. If `cava` is not installed the effect just keeps running normally, and a warning
> shows up in the KWin log (`sh tools/show-kwin-logs.sh`).

---

## ◆ Settings

You can change the corner radius, outlines, shadows, squircle shape, effects, exclusions and more in:

> **System Settings → Window Management → Desktop Effects → Rounded Corners**

---

## ◆ Adding a translation

Translations live in `po/<lang>/kcmcorners.po`. Copy one of the existing languages into a new `po/<lang>/` directory, translate
the strings, rebuild, and the new language shows up in the settings page. Pull requests are welcome.

---

## ✦ Credits

This fork stands on the work of many people:

- **[Matin Lotfaliei](https://github.com/matinlotfali)**, author and maintainer of the upstream
  [KDE‑Rounded‑Corners](https://github.com/matinlotfali/KDE-Rounded-Corners), which this fork is based on.
- The original [shapecorners](https://sourceforge.net/projects/shapecorners/) and
  [Alex47's project](https://github.com/alex47/KDE-Rounded-Corners), which upstream grew from.
- Upstream contributors: [alex1701c](https://github.com/alex1701c) (plugin cleanups),
  [OrkenWhite](https://github.com/OrkenWhite) (active and inactive outline colors),
  [VictorR2007](https://github.com/VictorR2007) (translations) and
  [zxsleebu](https://github.com/zxsleebu) (squircle corners).
- [**cava**](https://github.com/karlstav/cava) by Karl Stavestrand, the audio visualizer that powers music mode.

<div align="center">

<a href="https://github.com/matinlotfali/KDE-Rounded-Corners/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=matinlotfali/KDE-Rounded-Corners" alt="Upstream contributors" />
</a>

<br><br>

Licensed under the **GNU GPL v3**, see [LICENSE](LICENSE).

</div>
