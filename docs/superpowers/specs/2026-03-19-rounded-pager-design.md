# Rounded Pager — Design Spec

## Overview

A custom KDE Plasma 6 virtual desktop pager widget that replaces SVG-based rendering with QML `Rectangle` elements, enabling configurable rounded corners on both desktop frames and window outlines. Forked from the stock `org.kde.plasma.pager` applet.

## Motivation

The stock Plasma pager uses `KSvg.FrameSvgItem` for desktop frames, which renders whatever the theme SVG provides — typically sharp corners. There is no way to configure the corner radius. This widget replaces that with dynamic `Rectangle` rendering so corners can be rounded to match the KDE window decoration style, with full user control.

## Plugin Identity

- **Plugin ID**: `org.kde.plasma.roundedpager`
- **Display Name**: Rounded Pager
- **Category**: Windows and Tasks
- **Does NOT provide**: `org.kde.plasma.virtualdesktops` (separate widget, no conflict with stock pager)

## Project Structure

```
~/git/rounded-pager/
├── CMakeLists.txt                    # Top-level KDE project setup
├── applets/
│   └── roundedpager/
│       ├── CMakeLists.txt            # Applet build config
│       ├── metadata.json             # Plugin metadata
│       ├── main.xml                  # Configuration schema (KCFG)
│       ├── pagermodel.h / .cpp       # C++ desktop/activity model (from stock)
│       ├── windowmodel.h / .cpp      # C++ window filter model (from stock)
│       └── qml/
│           ├── main.qml              # Main rendering (modified)
│           ├── config.qml            # Config dialog loader
│           └── configGeneral.qml     # Config UI (modified)
```

## Rendering Changes

### Desktop Frames

**Stock**: Three `KSvg.FrameSvgItem` elements with `imagePath: "widgets/pager"` and prefixes `hover`, `active`, `normal`. Only one visible at a time based on state. No corner radius control.

**New**: Three `Rectangle` elements replacing the FrameSvgItems. Each has:
- `radius`: bound to `effectiveDesktopRadius` (auto-match or user override)
- `clip: true`: clips child window rectangles at rounded edges
- Colors from `Kirigami.Theme`:
  - **Active**: `Kirigami.Theme.highlightColor` with alpha (~0.25)
  - **Hover**: `Kirigami.Theme.highlightColor` with lower alpha (~0.15)
  - **Normal**: `Kirigami.Theme.backgroundColor` with alpha (~0.08)
- Borders: `Kirigami.Theme.highlightColor` or `textColor` with alpha, matching state

### Window Rectangles

**Stock**: `Rectangle` with sharp corners, colors based on active/inactive state and desktop.

**New**: Same `Rectangle` with `radius: Plasmoid.configuration.windowCornerRadius` added. All existing color logic, drag-and-drop, window icons, and tooltip behavior preserved unchanged.

### Clipping

The desktop `Rectangle` uses `clip: true` so window rectangles that extend to the desktop edges are naturally clipped by the rounded frame.

## Configuration

### New Settings (added to main.xml)

| Setting | Type | Default | Range | Description |
|---------|------|---------|-------|-------------|
| `desktopCornerRadius` | Int | -1 | -1 to 20 | Desktop frame corner radius. -1 = auto-match from Plasma theme |
| `windowCornerRadius` | Int | 2 | 0 to 10 | Window rectangle corner radius |
| `desktopSpacing` | Int | 1 | 0 to 8 | Gap between desktop frames in pixels |

### Preserved Settings (from stock pager)

- `displayedText` (Enum: Number/Name/None)
- `showWindowOutlines` (Bool)
- `showWindowIcons` (Bool)
- `showOnlyCurrentScreen` (Bool)
- `wrapPage` (Bool)
- `currentDesktopSelected` (Enum: DoNothing/ShowDesktop)
- `pagerLayout` (Enum: Default/Horizontal/Vertical)

### Auto-Match Logic

When `desktopCornerRadius` is -1 (default):
1. `PagerModel.themeCornerRadius` reads `Size` from `~/.config/kwinrc` section `[Round-Corners]` (defaults to 10 if key not found)
2. QML scales it: `themeCornerRadius * widthScaleFactor * 3`, clamped to minimum 2px
3. The `* 3` multiplier is empirically tuned — pure proportional scaling (e.g., 12px on a 1920px screen → ~0.75px on a 120px pager) produces an invisible radius. The multiplier ensures the rounding is visible at pager scale while staying proportional to the theme value. May need adjustment if pager sizing behavior changes significantly.

### Config UI Additions

New "Style" section in `configGeneral.qml`:
- **Desktop corner radius**: Slider (0-20) with "Auto (from theme)" checkbox. Checking auto sets value to -1.
- **Window corner radius**: Slider (0-10)
- **Desktop spacing**: Slider (0-8)

## C++ Changes

### PagerModel Addition

One new property added to `pagermodel.h/.cpp`:

```cpp
Q_PROPERTY(int themeCornerRadius READ themeCornerRadius NOTIFY themeCornerRadiusChanged)
```

Reads `KSharedConfig::openConfig("kwinrc")` → group `"Round-Corners"` → entry `"Size"`. Defaults to 10 if not found. No new library dependencies — `KConfig` is already available via `KF6::WindowSystem`.

### QML Usage

```qml
readonly property int effectiveDesktopRadius: {
    if (Plasmoid.configuration.desktopCornerRadius >= 0) {
        return Plasmoid.configuration.desktopCornerRadius;
    }
    return Math.max(2, Math.round(
        pagerModel.themeCornerRadius * pagerItemGrid.widthScaleFactor * 3
    ));
}
```

### WindowModel

No changes from stock.

## Build System

### Top-level CMakeLists.txt

Standard KDE Plasma applet project. Dependencies:
- `Qt6::Core`, `Qt6::DBus`, `Qt6::Qml`, `Qt6::Quick`
- `KF6::WindowSystem`
- `Plasma::Plasma`
- `Plasma::Activities`
- `PW::LibTaskManager`

### Install

```bash
cmake -B build && cmake --build build && sudo cmake --install build
```

Widget appears in "Add Widgets" as "Rounded Pager".

## Preserved Functionality

All stock pager features remain unchanged:
- Virtual desktop switching (click, wheel, keyboard)
- Window drag-and-drop between desktops
- External drag-and-drop (DnD.DropArea) with auto-switch timer
- Tooltips with window lists
- Window icons
- Desktop labels (number/name)
- Activity pager support (can be extended later if needed)
- Responsive sizing (horizontal/vertical panel support)
- Accessibility (keyboard navigation, screen reader names)
- Context menu actions (add/remove desktop, configure)

## Scope Exclusions

- No custom color configuration — follows Kirigami.Theme (matches current Plasma theme)
- No activity pager variant (stock pager has a separate `activitypager` metadata.json — can be added later)
- No custom SVG/theme integration — intentionally replaced with Rectangle rendering
