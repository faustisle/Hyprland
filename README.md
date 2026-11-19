# Hyprland, now with global tearing.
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
- Forced tearing scanouts any fullscreen window, including XWayland/Proton games
  that cannot advertise the `game` content type.
- Forced tearing pipelines one frame ahead of the in-flight flip
  (`render:tearing_pipeline`, on by default). Set it to `0` to trade latency
  for less GPU work.
- Client buffers that cannot be flipped asynchronously are composited into the
  tearing swapchain instead of being scanout with a vsync-paced sync flip
  (`render:tearing_ds_async_only`, on by default).
- Async tearing is gated to one frame per vblank (`render:tearing_pace`, on by
  default). Rendering starts at the scanout boundary and the commit is
  submitted immediately, so the frame tears into the refresh that just
  started. `render:tearing_offset` (percent of a refresh, default `5`) delays
  the frame start slightly so it cannot race the boundary. Set
  `render:tearing_pace = 0` for raw immediate submission.
- `misc:transaction_timeout` defaults to `0`, so layout changes are published
  immediately. Set it to `50` to restore the old wait-for-client behaviour.
- `HYPRLAND_TEARING_STATS=1` prints per-output tearing/submit/flip latency
  statistics once per second.

### Special thanks to the [urayde/niri](https://github.com/urayde/niri) fork for being the main inspiration for this.

##

<br>

<div align = center>

<img src="https://raw.githubusercontent.com/hyprwm/Hyprland/main/assets/header.svg" width="750" height="300" alt="banner">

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
