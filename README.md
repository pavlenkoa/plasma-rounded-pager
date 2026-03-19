# Rounded Pager

A custom KDE Plasma 6 virtual desktop pager widget with configurable rounded corners on desktop frames and window outlines.

![Rounded Pager](https://img.shields.io/badge/KDE_Plasma-6.0+-blue)

## Features

- **Rounded corners** on desktop frames and window outlines
- **Auto-match** corner radius from your KDE window decoration theme settings
- **Filled / Outlined** style toggle — filled matches the stock Breeze pager look, outlined gives a border-only style
- **Configurable spacing** between desktops
- All stock pager functionality: drag-and-drop windows between desktops, tooltips, wheel navigation, context menu actions, keyboard accessibility

## Installation

### Dependencies

- KDE Plasma 6.0+
- Qt 6.10+
- KDE Frameworks 6.22+
- Extra CMake Modules (ECM)

On Arch Linux / CachyOS:

```bash
sudo pacman -S --needed extra-cmake-modules qt6-base qt6-declarative libplasma plasma-activities plasma-workspace kconfig kwindowsystem
```

### Build & Install

```bash
git clone https://github.com/pavlenkoa/plasma-rounded-pager.git
cd plasma-rounded-pager
cmake -B build -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build
sudo cmake --install build
```

Then restart Plasma to load the widget:

```bash
plasmashell --replace &
```

### Add to Panel

Right-click your panel > **Add Widgets...** > search for **"Rounded Pager"** > click to add.

## Configuration

Right-click the widget > **Configure Rounded Pager...**

| Option | Description |
|--------|-------------|
| Style | **Filled** (stock-like opacity fills) or **Outlined** (transparent with borders) |
| Auto corner radius | Reads corner radius from your KDE window decoration settings |
| Desktop corner radius | Manual override (0-20px) |
| Window corner radius | Corner radius for window outlines (0-10px) |
| Desktop spacing | Gap between desktop frames (0-8px) |

All stock pager options are also available (show window outlines, show icons, text display, wrap navigation, etc.).

## Uninstall

```bash
sudo rm /usr/lib/qt6/plugins/plasma/applets/org.kde.plasma.roundedpager.so
plasmashell --replace &
```

## License

GPL-2.0-or-later (same as the original KDE Plasma pager widget)
