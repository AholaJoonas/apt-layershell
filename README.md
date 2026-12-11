# APT with a layer-shell shim

Started as a fix for my personal setup but I've tried to make it more accommodating for other similar setups.

Status: early. Built and used on niri with Path of Exile 1. Preliminary support for
[Exiled Exchange 2](https://github.com/Kvan7/Exiled-Exchange-2) (APT's fork for Path of Exile 2), see
[below](#exiled-exchange-2-preliminary).

![The APT Layer UI: status of APT, the game and the overlay, Start and Launch Path of Exile, settings and app-menu shortcuts](docs/images/apt-layer-ui.png)

## The Problem with APT + niri

**TL;DR:** [Awakened PoE Trade](https://github.com/SnosMe/awakened-poe-trade) (APT) on Linux normally draws its price
checks as an X11 overlay over Path of Exile. On niri that overlay can't be shown because niri runs X11 apps through xwayland-satellite, which has no support for those kinds of overlays. This project
draws APT's UI in a Quickshell layer-shell overlay instead. Exiled Exchange 2 has the same problem and gets the
same fix.


## Requirements
- A Wayland compositor with layer-shell: **niri** (tested). Hyprland, Sway, KDE and others may work. Not GNOME.
- Path of Exile and APT running on **X11** (Xwayland / xwayland-satellite). **NOTE:** Don't add
  `PROTON_ENABLE_WAYLAND=1` to PoE's launch options as APT can't capture keypresses when running a Wayland native window. You should see a warning in the UI if that's the case
- **[Quickshell](https://quickshell.org)** + **Qt WebEngine**, and **python3**.
  
Not sure what you have? Just install Quickshell and run `./apt-layer-ui`: the APT Layer UI checks the rest
and tells you what's missing and how to install it.

## Getting started

1. **Get it:** `git clone https://github.com/AholaJoonas/apt-layershell` & `make dist`, or download and unpack the latest
   [release](https://github.com/AholaJoonas/apt-layershell/releases).
2. **Install [Quickshell](https://quickshell.org/docs/guide/install-setup/)** if you don't have it.
3. **Run `./apt-layer-ui`** in the folder.
4. If everything is ok - press **Start APT + overlay** (or **Start EE2 + overlay**) and start PoE.

**APT Layer doesn't modify any PoE, Awakened PoE Trade or Exiled Exchange 2 files, so you won't break your
installations by running it.**

Nothing is installed into your system, you can keep the unpacked folder anywhere you like

## Exiled Exchange 2 (preliminary)

Exiled Exchange 2 (EE2) is a fork of APT for Path of Exile 2 with the same UI and internals, so APT Layer runs
it the same way; only names differ (its executable, process, the `Path of Exile 2` window and Steam app).

- **Verified** (EE2 0.16.3, niri): EE2 is found and started for APT Layer, the overlay connects to it, and
  EE2's "running in the background" popup shows in the overlay when Path of Exile 2 starts.
- **Not yet verified in game:** price checks (`Ctrl+D`, `Ctrl+Alt+D`), closing them by moving the mouse away,
  and the overlay key (`Shift+Space`).
- With both APT and EE2 installed, APT Layer uses the one that's running, else the one whose game is running.
  You can also pick one in the UI's *Trade tool* setting, or with `bin/apt-layer config TOOL ee2` (or `apt`,
  `auto`).
- EE2 from the AUR `-bin` package runs on the system `electron`, so APT Layer can't recognise its process: use
  the AppImage (or the `-appimage` package).

Reports of how it works for you are welcome in the
[issues](https://github.com/AholaJoonas/apt-layershell/issues).

## Issues & limitations

- PoE's *Windowed Fullscreen* and *Fullscreen* both work (Wayland has no
  exclusive fullscreen). In *Windowed* mode APT's panels may land next to the game instead of its inventory.
- Only tested with the game on a monitor at position 0,0 and scale 1. Other layouts may misplace clicks.
- Depends on APT's internals (tested with 3.29.108; Exiled Exchange 2 checked against 0.16.3); an update of
  either may need an APT Layer update.
- **Currently no support for APT's built-in browser, every link opens in your normal browser instead.**
- Bit of a memory hog: about 450 MB on top of APT. APT's UI is a web page that APT normally shows in its own
  window; that window can't be an overlay on niri, so APT Layer shows the page itself, with a Chromium-based
  engine (Qt WebEngine). [Why not lighter?](docs/technical.md#memory)

## More

- [docs/technical.md](docs/technical.md) — how it works, launching, all commands, install / development.
- [docs/apt-integration.md](docs/apt-integration.md) — how APT's UI is adapted.

## License

MIT — see [LICENSE](LICENSE). Bundled python-xlib (LGPL-2.1-or-later) and six (MIT): see `lib/vendor`.
Awakened PoE Trade and Exiled Exchange 2 are separate projects you install yourself. Not affiliated with
Grinding Gear Games or the APT / EE2 authors.
