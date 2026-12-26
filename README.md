# Hyprland, now with global tearing.
**Hyprland version:** 0.57.0  
**Last upstream commit:** [`ec07a8189`](https://github.com/hyprwm/Hyprland/commit/ec07a818989bf55bea9e0dfc4a595977d841bdbb) (event-loop: reuse idle callback buffer)

### This is a personal fork of Hyprland with the express purpose of enabling global tearing, meaning EVERYTHING will tear in regular desktop usage, including the cursor.

> [!NOTE]
> This has been entirely vibecoded and its only purpose is to measure latency. Use at your own discretion.

Otherwise, follow the usual manual build instructions, making sure to build [the accompanying aquamarine fork](https://github.com/faustisle/aquamarine) as well, then set the configuration option:
```lua
hl.config({
    general = {
        force_tearing = true,
    }
})
```

## Building (machine-local)

The build is tuned for this fork's target machine: `-march=native`, `-O3`,
`-fno-plt`, function/data sections and `--gc-sections`. Build directories are
disposable; delete `build/` if a stale CMake cache gets in the way. Aquamarine
must be installed **before** Hyprland is configured.

### Dependencies

#### Arch Linux

```sh
sudo pacman -S --needed base-devel cmake ninja git pkgconf python \
    wayland wayland-protocols libxkbcommon libinput libei seatd \
    mesa libglvnd libdrm libdisplay-info hwdata \
    cairo pango pixman libxcursor glib2 re2 muparser lcms2 libcanberra lua \
    libxcb xcb-util-wm xcb-util-errors \
    systemd-libs util-linux-libs \
    hyprutils hyprlang hyprcursor hyprgraphics hyprtoolkit \
    hyprwayland-scanner hyprland-protocols
```

`hyprtoolkit-lua` is the only build dependency that is not packaged. The AUR
package `hyprtoolkit-lua-git` depends on the outdated `hyprtoolkit-git` (0.5.4),
which conflicts with `hyprtoolkit` 0.8.0 in `extra`, so build it from source
against the packaged hyprtoolkit instead:

```sh
git clone https://github.com/hyprwm/hyprtoolkit-lua
cd hyprtoolkit-lua
cmake --no-warn-unused-cli -DCMAKE_BUILD_TYPE:STRING=Release -DCMAKE_INSTALL_PREFIX:PATH=/usr -S . -B ./build
cmake --build ./build --config Release --target all -j"$(nproc)"
sudo cmake --install ./build
```

`glaze` is optional: Hyprland downloads a pinned copy with FetchContent at
configure time when it is not installed, and `extra` has a system package if you
prefer that. `udis86` is optional as well, only used for crash reports; it is in
the AUR and Hyprland falls back to its bundled copy when it is missing.

#### Void Linux

```sh
sudo xbps-install -S base-devel cmake ninja git pkgconf python3 \
    wayland-devel wayland-protocols libxkbcommon-devel libinput-devel \
    libei-devel seatd libseat-devel \
    mesa libglvnd-devel libgbm-devel libdrm-devel libdisplay-info-devel \
    hwids cairo-devel pango-devel pixman-devel libXcursor-devel glib-devel \
    re2-devel muparser-devel lcms2-devel libcanberra-devel \
    lua55 lua55-devel libuuid-devel \
    libxcb-devel xcb-util-wm-devel xcb-util-errors-devel \
    eudev-libudev-devel tomlplusplus-devel libzip-devel librsvg-devel \
    libjpeg-turbo-devel libwebp-devel file-devel libpng-devel \
    iniparser-devel abseil-cpp-devel \
    hyprwayland-scanner
```

Notes:

- `hwids` is Void's name for `hwdata`; it installs `hwdata.pc`.
- Only `hyprwayland-scanner` and an outdated `hyprutils` (0.11.0, this fork needs
  0.14.3 or newer) are in `current`. The rest of the stack is not packaged:
  there is no official Void repository for it, so build each project from
  source or write [xbps-src](https://github.com/void-linux/void-packages)
  templates. Install them in this order before building Hyprland:
  `hyprutils`, `hyprlang`, `hyprcursor`, `hyprgraphics`,
  `hyprland-protocols`, `aquamarine`, `hyprtoolkit`, `hyprtoolkit-lua`.
- `hyprtoolkit-lua` is not packaged; build it from
  [hyprwm/hyprtoolkit-lua](https://github.com/hyprwm/hyprtoolkit-lua) with the
  same clone/CMake/install commands shown for Arch.
- `glaze` is not packaged. Hyprland fetches it with FetchContent at configure
  time (this needs network access), or you can build it from source.
- `udis86` is packaged, but optional (crash reports only).

#### Fedora

```sh
sudo dnf install --best \
    gcc-c++ make cmake ninja-build git pkgconf-pkg-config python3 \
    wayland-devel wayland-protocols-devel libxkbcommon-devel libinput-devel \
    libei-devel libeis-devel libseat-devel seatd \
    mesa-libEGL-devel mesa-libgbm-devel libglvnd-devel libdrm-devel \
    libdisplay-info-devel hwdata \
    cairo-devel pango-devel pixman-devel libXcursor-devel glib2-devel \
    re2-devel muParser-devel lcms2-devel libcanberra-devel lua lua-devel \
    libxcb-devel xcb-util-wm-devel xcb-util-errors-devel \
    systemd-devel libuuid-devel
```

Notes:

- Fedora's own `hyprutils` (0.7.1) and `hyprgraphics` (0.1.5) are older than
  this fork's minimums, and `aquamarine`, `hyprtoolkit`, `hyprtoolkit-lua`,
  `hyprwayland-scanner`, `hyprland-protocols` and `glaze` are not packaged at
  all. The [lionheartp/Hyprland](https://copr.fedorainfracloud.org/coprs/lionheartp/Hyprland/)
  COPR tracks current versions for Fedora 44, 45 and rawhide:
  ```sh
  sudo dnf copr enable lionheartp/Hyprland
  sudo dnf install --best aquamarine-devel hyprutils-devel hyprlang-devel \
      hyprcursor-devel hyprgraphics-devel hyprtoolkit-devel \
      hyprtoolkit-lua-devel hyprwayland-scanner-devel \
      hyprland-protocols-devel glaze-devel
  ```
- The muparser package is called `muParser-devel`; its pkg-config name is still
  `muparser`.
- `udis86-devel` is optional (crash reports only); Hyprland falls back to its
  bundled copy when it is missing.

> [!IMPORTANT]
> On Arch and Fedora, `hyprtoolkit` pulls the distribution's `aquamarine`
> package. This fork still needs its own aquamarine installed over it, as shown
> below. Do not let the package manager reinstall `aquamarine` afterwards
> without rebuilding aquamarine and then Hyprland: mixing a distro aquamarine
> with this Hyprland can shift the `IOutput` vtable and crash at startup.

### Build

```sh
# 1. aquamarine
cd aquamarine
cmake --no-warn-unused-cli -DCMAKE_BUILD_TYPE:STRING=Release -DCMAKE_INSTALL_PREFIX:PATH=/usr -S . -B ./build
cmake --build ./build --config Release --target all -j2
sudo cmake --install ./build

# 2. Hyprland (hyprpm/tests are not built)
cd ../Hyprland
cmake --no-warn-unused-cli -DCMAKE_BUILD_TYPE:STRING=Release -DCMAKE_INSTALL_PREFIX:PATH=/usr -DNO_HYPRPM=ON -S . -B ./build
cmake --build ./build --config Release --target all -j2
sudo cmake --install ./build
```

Latency defaults in this build:

- `general:force_tearing` and `render:async_commit` default to on.
- Forced tearing is paced to one frame per output vblank by default
  (`render:tearing_vblank_sync`), starting just after the scanout boundary so
  the tear phase stays stable and commits stay immediate. Set it to `0` to use
  the free-running `render:tearing_max_fps` cap (default 150, `0` = unlimited).
- Forced tearing scanouts any fullscreen window, including XWayland/Proton games
  that cannot advertise the `game` content type.
- Client buffers that cannot be flipped asynchronously are composited into the
  tearing swapchain instead of being scanout with a vsync-paced sync flip
  (`render:tearing_ds_async_only`, on by default).
- `misc:transaction_timeout` uses the upstream default of `50`. Set it to `0`
  to publish layout changes immediately.
- `HYPRLAND_TEARING_STATS=1` prints per-output tearing/submit/flip latency
  statistics once per second.

### Special thanks to the [urayde/niri](https://github.com/urayde/niri) fork for being the main inspiration for this.

##

<br>

<div align = center>

<img src="https://raw.githubusercontent.com/hyprwm/Hyprland/main/assets/logo/header.svg" width="750" height="300" alt="banner">

<br>

[![Badge Workflow]][Workflow]
[![Badge License]][License] 
![Badge Language] 
[![Badge Pull Requests]][Pull Requests] 
[![Badge Issues]][Issues] 
![Badge Hi Mom]<br>

<br>

Hyprland is a 100% independent, dynamic tiling Wayland compositor that doesn't sacrifice on its looks.

It provides the latest Wayland features, is highly customizable, has all the eyecandy, the most powerful plugins,
easy IPC, much more QoL stuff than other compositors and more...
<br>
<br>

---

**[<kbd> <br> Install <br> </kbd>][Install]** 
**[<kbd> <br> Quick Start <br> </kbd>][Quick Start]** 
**[<kbd> <br> Configure <br> </kbd>][Configure]** 
**[<kbd> <br> Contribute <br> </kbd>][Contribute]**

---

<br>

</div>

# Features

- All of the eyecandy: gradient borders, many types of blur, animations, glow, shadows and much more
- A lot of customization
- 100% independent, no wlroots, no libweston, no kwin, no mutter.
- Custom bezier and spring curves for the best animations
- Powerful plugin support
- Built-in plugin manager
- Tearing support for better gaming performance
- Easily expandable and readable codebase
- Fast and active development
- Not afraid to provide bleeding-edge features
- Config reloaded instantly upon saving
- Global keybinds passed to your apps of choice
- Tiling/pseudotiling/floating/fullscreen windows
- Special workspaces (scratchpads)
- Window groups (tabbed mode)
- Powerful window/monitor/layer rules
- Socket-based IPC
- Native IME and Input Panels Support
- Fully dynamic workspaces
- Extensive layout support
    - Dwindle
    - Scrolling
    - Master
    - Monocle
    - Custom layout with Lua
    - Custom layouts with plugins
- Per Workspace Layouts
- and much more...

<br>
<br>

<div align = center>

# Gallery

<br>

![Preview A]

<br>

![Preview B]

<br>

![Preview C]

<br>
<br>

</div>

# Special Thanks

<br>

**[wlroots]** - *For powering Hyprland in the past*

**[tinywl]** - *For showing how 2 do stuff*

**[Sway]** - *For showing how 2 do stuff the overkill way*

**[Vivarium]** - *For showing how 2 do stuff the simple way*

**[dwl]** - *For showing how 2 do stuff the hacky way*

**[Wayfire]** - *For showing how 2 do some graphics stuff*


<!----------------------------------------------------------------------------->

[Configure]: https://wiki.hypr.land/configuring/
[Stars]: https://starchart.cc/hyprwm/Hyprland
[Hypr]: https://github.com/hyprwm/Hypr

[Pull Requests]: https://github.com/hyprwm/Hyprland/pulls
[Issues]: https://github.com/hyprwm/Hyprland/issues
[Todo]: https://github.com/hyprwm/Hyprland/projects?type=beta

[Contribute]: https://wiki.hypr.land/contributing-and-debugging/
[Install]: https://wiki.hypr.land/getting-started/installation/
[Quick Start]: https://wiki.hypr.land/getting-started/master-tutorial/
[Workflow]: https://github.com/hyprwm/Hyprland/actions/workflows/ci.yaml
[License]: LICENSE


<!----------------------------------{ Thanks }--------------------------------->

[Vivarium]: https://github.com/inclement/vivarium
[WlRoots]: https://gitlab.freedesktop.org/wlroots/wlroots
[Wayfire]: https://github.com/WayfireWM/wayfire
[TinyWl]: https://gitlab.freedesktop.org/wlroots/wlroots/-/blob/master/tinywl/tinywl.c
[Sway]: https://github.com/swaywm/sway
[DWL]: https://codeberg.org/dwl/dwl

<!----------------------------------{ Images }--------------------------------->

[Preview A]: ./assets/prev1.png
[Preview B]: ./assets/prev2.png
[Preview C]: ./assets/prev3.png


<!----------------------------------{ Badges }--------------------------------->

[Badge Workflow]: https://github.com/hyprwm/Hyprland/actions/workflows/ci.yaml/badge.svg

[Badge Issues]: https://img.shields.io/github/issues/hyprwm/Hyprland
[Badge Pull Requests]: https://img.shields.io/github/issues-pr/hyprwm/Hyprland
[Badge Language]: https://img.shields.io/github/languages/top/hyprwm/Hyprland
[Badge License]: https://img.shields.io/github/license/hyprwm/Hyprland
[Badge Lines]: https://img.shields.io/tokei/lines/github/hyprwm/Hyprland
[Badge Hi Mom]: https://img.shields.io/badge/Hi-mom!-ff69b4
