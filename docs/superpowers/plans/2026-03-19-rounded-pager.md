# Rounded Pager Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a custom KDE Plasma 6 pager widget with configurable rounded corners on desktop frames and window outlines.

**Architecture:** Full fork of stock pager with C++ backend copied unchanged, QML rendering replaced from SVG-based FrameSvgItem to Rectangle-based with configurable radius. New C++ property reads theme corner radius from kwinrc.

**Tech Stack:** Qt 6 / QML, KDE Frameworks 6, CMake, Plasma Applet API, LibTaskManager

---

## File Structure

```
~/git/rounded-pager/
├── CMakeLists.txt                         # Top-level project CMake
├── config-X11.h.cmake                     # X11 feature detection template
├── applets/
│   └── roundedpager/
│       ├── CMakeLists.txt                 # Applet build config
│       ├── metadata.json                  # Plugin identity
│       ├── main.xml                       # Config schema (KCFG)
│       ├── pagermodel.h                   # Copied from stock + themeCornerRadius
│       ├── pagermodel.cpp                 # Copied from stock + themeCornerRadius
│       ├── windowmodel.h                  # Copied from stock (unchanged)
│       ├── windowmodel.cpp                # Copied from stock (unchanged)
│       └── qml/
│           ├── main.qml                   # Modified rendering
│           ├── config.qml                 # Config dialog loader
│           └── configGeneral.qml          # Config UI with radius/spacing
```

---

### Task 1: Project Scaffolding

**Files:**
- Create: `CMakeLists.txt`
- Create: `config-X11.h.cmake`
- Create: `applets/roundedpager/CMakeLists.txt`

- [ ] **Step 1: Create top-level CMakeLists.txt**

```cmake
cmake_minimum_required(VERSION 3.16)
project(rounded-pager)

set(QT_MIN_VERSION "6.10.0")
set(KF6_MIN_VERSION "6.22.0")

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(ECM ${KF6_MIN_VERSION} REQUIRED NO_MODULE)
set(CMAKE_MODULE_PATH ${ECM_MODULE_PATH})

include(KDEInstallDirs)
include(KDECMakeSettings)
include(KDECompilerSettings NO_POLICY_SCOPE)

find_package(Qt6 ${QT_MIN_VERSION} REQUIRED COMPONENTS Core DBus Qml Quick)
find_package(KF6 ${KF6_MIN_VERSION} REQUIRED COMPONENTS Config WindowSystem)
find_package(Plasma REQUIRED)
find_package(PlasmaActivities REQUIRED)
find_package(LibTaskManager REQUIRED)

find_package(X11)
set(HAVE_X11 ${X11_FOUND})
find_package(XCB COMPONENTS XCB)

configure_file(config-X11.h.cmake ${CMAKE_CURRENT_BINARY_DIR}/config-X11.h)
include_directories(${CMAKE_CURRENT_BINARY_DIR})

add_subdirectory(applets/roundedpager)
```

- [ ] **Step 2: Create config-X11.h.cmake**

```cmake
#cmakedefine01 HAVE_X11
```

- [ ] **Step 3: Create applet CMakeLists.txt**

```cmake
add_definitions(-DTRANSLATION_DOMAIN=\"plasma_applet_org.kde.plasma.roundedpager\")
plasma_add_applet(org.kde.plasma.roundedpager
    QML_SOURCES
        qml/main.qml
        qml/config.qml
        qml/configGeneral.qml
    CPP_SOURCES
        pagermodel.cpp
        windowmodel.cpp
    RESOURCES
        main.xml
    GENERATE_APPLET_CLASS
)

target_link_libraries(org.kde.plasma.roundedpager PRIVATE
    KF6::ConfigCore
    KF6::WindowSystem
    Plasma::Plasma
    Plasma::Activities
    PW::LibTaskManager
    Qt::Core
    Qt::DBus
    Qt::Qml
    Qt::Quick
)
```

- [ ] **Step 4: Create directory structure**

Run: `mkdir -p applets/roundedpager/qml`

- [ ] **Step 5: Commit**

```bash
git add CMakeLists.txt config-X11.h.cmake applets/roundedpager/CMakeLists.txt
git commit -m "feat: scaffold rounded-pager project with CMake build system"
```

---

### Task 2: Copy C++ Backend

**Files:**
- Create: `applets/roundedpager/pagermodel.h`
- Create: `applets/roundedpager/pagermodel.cpp`
- Create: `applets/roundedpager/windowmodel.h`
- Create: `applets/roundedpager/windowmodel.cpp`

- [ ] **Step 1: Copy stock C++ files**

Copy these files from `/home/andrii/git/plasma-desktop/applets/pager/` to `applets/roundedpager/`:
- `pagermodel.h`
- `pagermodel.cpp`
- `windowmodel.h`
- `windowmodel.cpp`

- [ ] **Step 2: Add themeCornerRadius property to pagermodel.h**

Add after the `pagerItemSize` property declaration (line 31):

```cpp
Q_PROPERTY(int themeCornerRadius READ themeCornerRadius NOTIFY themeCornerRadiusChanged)
```

Add the public method declaration after `QSize pagerItemSize() const;` (line 74):

```cpp
int themeCornerRadius() const;
```

Add the signal after `pagerItemSizeChanged()` (line 105):

```cpp
void themeCornerRadiusChanged() const;
```

Add the include at the top of pagermodel.h:

```cpp
#include <KSharedConfig>
```

- [ ] **Step 3: Implement themeCornerRadius in pagermodel.cpp**

Add the include at the top:

```cpp
#include <KConfigGroup>
#include <KSharedConfig>
```

Add the implementation before `PagerModel::classBegin()`:

```cpp
int PagerModel::themeCornerRadius() const
{
    KConfigGroup group(KSharedConfig::openConfig(QStringLiteral("kwinrc")), QStringLiteral("Round-Corners"));
    return group.readEntry(QStringLiteral("Size"), 10);
}
```

- [ ] **Step 4: Commit**

```bash
git add applets/roundedpager/pagermodel.h applets/roundedpager/pagermodel.cpp applets/roundedpager/windowmodel.h applets/roundedpager/windowmodel.cpp
git commit -m "feat: copy stock pager C++ backend and add themeCornerRadius property"
```

---

### Task 3: Plugin Metadata and Config Schema

**Files:**
- Create: `applets/roundedpager/metadata.json`
- Create: `applets/roundedpager/main.xml`

- [ ] **Step 1: Create metadata.json**

```json
{
    "KPlugin": {
        "Authors": [
            {
                "Name": "Custom"
            }
        ],
        "Category": "Windows and Tasks",
        "Description": "Switch between virtual desktops with rounded corners",
        "Icon": "user-desktop",
        "License": "GPL-2.0+",
        "Name": "Rounded Pager"
    },
    "X-Plasma-API-Minimum-Version": "6.0"
}
```

Note: We intentionally do NOT include `"X-Plasma-Provides": ["org.kde.plasma.virtualdesktops"]` so this widget is separate from the stock pager.

- [ ] **Step 2: Create main.xml config schema**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<kcfg xmlns="http://www.kde.org/standards/kcfg/1.0"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://www.kde.org/standards/kcfg/1.0
      http://www.kde.org/standards/kcfg/1.0/kcfg.xsd" >
  <kcfgfile name=""/>

  <group name="General">
    <entry name="displayedText" type="Enum">
        <label>The text to show inside the desktop rectangles.</label>
        <choices>
            <choice name="Number"/>
            <choice name="Name"/>
            <choice name="None"/>
        </choices>
        <default>2</default>
    </entry>
    <entry name="showWindowOutlines" type="Bool">
      <label>Whether to show window outlines.</label>
      <default>true</default>
    </entry>
    <entry name="showWindowIcons" type="Bool">
      <label>Whether to show window icons inside the window rectangles.</label>
      <default>false</default>
    </entry>
    <entry name="showOnlyCurrentScreen" type="Bool">
      <label>Whether to limit the Pager to the set of windows and the geometry of the screen the widget resides on.</label>
      <default>false</default>
    </entry>
    <entry name="wrapPage" type="Bool">
        <label>Whether to wrap page when navigating with pager</label>
        <default>false</default>
    </entry>
    <entry name="currentDesktopSelected" type="Enum">
        <label>What to do on left-mouse click on a desktop rectangle.</label>
        <choices>
            <choice name="DoNothing"/>
            <choice name="ShowDesktop"/>
        </choices>
        <default>0</default>
    </entry>
    <entry name="pagerLayout" type="Enum">
        <label>The layout style used for the presentation.</label>
        <choices>
            <choice name="Default"/>
            <choice name="Horizontal"/>
            <choice name="Vertical"/>
        </choices>
        <default>0</default>
    </entry>
    <entry name="desktopCornerRadius" type="Int">
        <label>Corner radius for desktop frames. -1 means auto-match from Plasma theme.</label>
        <default>-1</default>
        <min>-1</min>
        <max>20</max>
    </entry>
    <entry name="windowCornerRadius" type="Int">
        <label>Corner radius for window outlines.</label>
        <default>2</default>
        <min>0</min>
        <max>10</max>
    </entry>
    <entry name="desktopSpacing" type="Int">
        <label>Spacing between desktop frames in pixels.</label>
        <default>1</default>
        <min>0</min>
        <max>8</max>
    </entry>
  </group>

</kcfg>
```

- [ ] **Step 3: Commit**

```bash
git add applets/roundedpager/metadata.json applets/roundedpager/main.xml
git commit -m "feat: add plugin metadata and config schema with radius/spacing options"
```

---

### Task 4: Main QML — Rounded Rendering

**Files:**
- Create: `applets/roundedpager/qml/main.qml`

This is the core task. Copy stock `main.qml` from `/home/andrii/git/plasma-desktop/applets/pager/qml/main.qml` and apply these modifications:

- [ ] **Step 1: Copy stock main.qml and update imports**

Copy the file, then change the import from:
```qml
import plasma.applet.org.kde.plasma.pager
```
to:
```qml
import plasma.applet.org.kde.plasma.roundedpager
```

- [ ] **Step 2: Remove KSvg import**

Remove this line since we no longer use FrameSvgItem:
```qml
import org.kde.ksvg as KSvg
```

- [ ] **Step 3: Add effectiveDesktopRadius and effectiveWindowRadius properties**

Add these after the `windowInactiveBorderColor` property (after line 62):

```qml
readonly property int effectiveDesktopRadius: {
    if (Plasmoid.configuration.desktopCornerRadius >= 0) {
        return Plasmoid.configuration.desktopCornerRadius;
    }
    // Auto-match: scale theme radius to pager proportions
    // Multiplier of 3 keeps rounding visible at pager scale
    return Math.max(2, Math.round(
        pagerModel.themeCornerRadius * pagerItemGrid.widthScaleFactor * 3
    ));
}

readonly property int effectiveWindowRadius: Plasmoid.configuration.windowCornerRadius
```

- [ ] **Step 4: Update Grid spacing to use config**

Change the Grid `spacing` property (line 240) from:
```qml
spacing: 1
```
to:
```qml
spacing: Plasmoid.configuration.desktopSpacing
```

- [ ] **Step 5: Add desktop color properties**

Add these after the `effectiveWindowRadius` property:

```qml
readonly property color desktopActiveColor: colorWithAlpha(Kirigami.Theme.highlightColor, 0.25)
readonly property color desktopActiveBorderColor: colorWithAlpha(Kirigami.Theme.highlightColor, 0.6)
readonly property color desktopHoverColor: colorWithAlpha(Kirigami.Theme.highlightColor, 0.15)
readonly property color desktopHoverBorderColor: colorWithAlpha(Kirigami.Theme.highlightColor, 0.4)
readonly property color desktopNormalColor: colorWithAlpha(Kirigami.Theme.backgroundColor, 0.15)
readonly property color desktopNormalBorderColor: colorWithAlpha(Kirigami.Theme.textColor, 0.15)
```

- [ ] **Step 6: Replace PagerFrame and FrameSvgItem with Rectangle**

Remove the `desktopLabelComponent`'s `desktopFrame` property references. The label component (lines 167-196) references `desktopFrame.margins` for anchoring — change to use fixed small margins instead:

Replace the label anchors from:
```qml
anchors {
    fill: parent
    topMargin: desktopFrame.margins.top
    leftMargin: desktopFrame.margins.left
    rightMargin: desktopFrame.margins.right
    bottomMargin: desktopFrame.margins.bottom
}
```
to:
```qml
anchors {
    fill: parent
    margins: 2
}
```

Remove the `required property KSvg.FrameSvgItem desktopFrame` from the label component.

Then replace the `PagerFrame` component and three instances (lines 390-408) with:

```qml
component DesktopFrame : Rectangle {
    anchors.fill: parent
    radius: root.effectiveDesktopRadius
    clip: true
    opacity: 0
}

DesktopFrame {
    id: hoverFrame
    z: 2
    color: root.desktopHoverColor
    border.width: 1
    border.color: root.desktopHoverBorderColor
    opacity: desktop.state === "hover" ? 1 : 0
}
DesktopFrame {
    id: activeFrame
    z: 3
    color: root.desktopActiveColor
    border.width: 1
    border.color: root.desktopActiveBorderColor
    opacity: desktop.state === "active" ? 1 : 0
}
DesktopFrame {
    id: normalFrame
    z: 4
    color: root.desktopNormalColor
    border.width: 1
    border.color: root.desktopNormalBorderColor
    opacity: desktop.state === "normal" ? 1 : 0
}
```

- [ ] **Step 7: Add radius to window rectangles**

In the WindowDelegate Rectangle (line 470), add the radius property after `border.color`:

```qml
radius: root.effectiveWindowRadius
```

- [ ] **Step 8: Update Component.onCompleted for desktop label**

Change the `desktopLabelComponent.createObject` call (line 581) from:
```qml
desktopLabelComponent.createObject(desktop, { index, display: desktop.display, desktopFrame });
```
to:
```qml
desktopLabelComponent.createObject(desktop, { index, display: desktop.display });
```

- [ ] **Step 9: Commit**

```bash
git add applets/roundedpager/qml/main.qml
git commit -m "feat: implement rounded rectangle rendering for desktops and windows"
```

---

### Task 5: Config UI

**Files:**
- Create: `applets/roundedpager/qml/config.qml`
- Create: `applets/roundedpager/qml/configGeneral.qml`

- [ ] **Step 1: Create config.qml**

```qml
/*
    SPDX-License-Identifier: GPL-2.0-or-later
*/

import QtQuick

import org.kde.plasma.configuration

ConfigModel {
    ConfigCategory {
         name: i18nc("@title:group for configuration dialog page", "General")
         icon: "preferences-desktop-plasma"
         source: "configGeneral.qml"
    }
}
```

- [ ] **Step 2: Create configGeneral.qml**

Copy from `/home/andrii/git/plasma-desktop/applets/pager/qml/configGeneral.qml` and add the new style controls. Add these property declarations at the top of the KCM.SimpleKCM alongside existing ones:

```qml
property alias cfg_desktopCornerRadius: desktopCornerRadiusSlider.value
property alias cfg_windowCornerRadius: windowCornerRadiusSlider.value
property alias cfg_desktopSpacing: desktopSpacingSlider.value
```

Note: The auto-match checkbox needs special handling — when checked, set `cfg_desktopCornerRadius` to -1; when unchecked, use the slider value.

Add a new "Style" section after the "Show only current screen" checkbox and before the Layout section. Insert after the `wrapPage` checkbox:

```qml
Item {
    Kirigami.FormData.isSection: true
}

QQC2.CheckBox {
    id: autoRadiusCheckbox
    Kirigami.FormData.label: i18nc("@title:group prefix for style section", "Style:")
    text: i18nc("@option:check", "Auto corner radius from theme")
    checked: root.cfg_desktopCornerRadius === -1
    onToggled: {
        if (checked) {
            root.cfg_desktopCornerRadius = -1;
        } else {
            root.cfg_desktopCornerRadius = desktopCornerRadiusSlider.value;
        }
    }
}

QQC2.Slider {
    id: desktopCornerRadiusSlider
    Kirigami.FormData.label: i18nc("@label:slider", "Desktop corner radius:")
    from: 0
    to: 20
    stepSize: 1
    value: root.cfg_desktopCornerRadius >= 0 ? root.cfg_desktopCornerRadius : 6
    enabled: !autoRadiusCheckbox.checked
    onMoved: {
        if (!autoRadiusCheckbox.checked) {
            root.cfg_desktopCornerRadius = value;
        }
    }

    QQC2.Label {
        anchors.left: parent.right
        anchors.leftMargin: Kirigami.Units.smallSpacing
        anchors.verticalCenter: parent.verticalCenter
        text: Math.round(desktopCornerRadiusSlider.value) + "px"
    }
}

QQC2.Slider {
    id: windowCornerRadiusSlider
    Kirigami.FormData.label: i18nc("@label:slider", "Window corner radius:")
    from: 0
    to: 10
    stepSize: 1
    value: root.cfg_windowCornerRadius
    onMoved: root.cfg_windowCornerRadius = value

    QQC2.Label {
        anchors.left: parent.right
        anchors.leftMargin: Kirigami.Units.smallSpacing
        anchors.verticalCenter: parent.verticalCenter
        text: Math.round(windowCornerRadiusSlider.value) + "px"
    }
}

QQC2.Slider {
    id: desktopSpacingSlider
    Kirigami.FormData.label: i18nc("@label:slider", "Desktop spacing:")
    from: 0
    to: 8
    stepSize: 1
    value: root.cfg_desktopSpacing
    onMoved: root.cfg_desktopSpacing = value

    QQC2.Label {
        anchors.left: parent.right
        anchors.leftMargin: Kirigami.Units.smallSpacing
        anchors.verticalCenter: parent.verticalCenter
        text: Math.round(desktopSpacingSlider.value) + "px"
    }
}
```

Note: Remove the `property alias cfg_desktopCornerRadius` line since we handle it manually via the checkbox/slider interaction. Keep `cfg_windowCornerRadius` and `cfg_desktopSpacing` as aliases.

- [ ] **Step 3: Commit**

```bash
git add applets/roundedpager/qml/config.qml applets/roundedpager/qml/configGeneral.qml
git commit -m "feat: add config UI with corner radius sliders and spacing control"
```

---

### Task 6: Build and Install

- [ ] **Step 1: Install build dependencies**

Run: `sudo pacman -S --needed extra-cmake-modules qt6-base qt6-declarative plasma-framework plasma-activities libksysguard kf6-kconfig kf6-kwindowsystem`

Some of these may already be installed. The key ones are the `-devel` equivalents for building Plasma applets.

- [ ] **Step 2: Build the project**

Run:
```bash
cd ~/git/rounded-pager
cmake -B build -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build
```

Fix any compilation errors. Common issues:
- Missing include paths: ensure `config-X11.h` is being generated
- LibTaskManager headers: check that `find_package(LibTaskManager)` found it

- [ ] **Step 3: Install**

Run:
```bash
sudo cmake --install build
```

- [ ] **Step 4: Test**

Run:
```bash
# Restart plasmashell to pick up the new widget
plasmashell --replace &
```

Then right-click the panel → "Add Widgets" → search for "Rounded Pager" → add it.

- [ ] **Step 5: Verify configuration**

Right-click the widget → "Configure Rounded Pager" → verify:
- Desktop corner radius slider works
- Auto checkbox reads theme value
- Window corner radius slider works
- Desktop spacing slider works
- All stock options still work

- [ ] **Step 6: Commit any build fixes**

```bash
git add -A
git commit -m "fix: resolve build issues"
```

---

### Task 7: Polish and Edge Cases

- [ ] **Step 1: Test edge cases**

Verify:
- Widget works in vertical panel (sidebar)
- Window drag-and-drop between desktops still works
- Tooltips still show window lists on hover
- Wheel scrolling changes desktops
- Context menu actions (add/remove desktop) work
- Desktop labels (number/name) render correctly inside rounded frames

- [ ] **Step 2: Fix any issues found**

Address issues discovered during testing.

- [ ] **Step 3: Final commit**

```bash
git add -A
git commit -m "fix: polish edge cases and finalize rounded pager"
```
