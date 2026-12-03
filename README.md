# HyprQuickPaper Launcher for KDE Plasma 6

A lightweight KDE Plasma 6 panel or desktop widget for opening the **HyprQuickPaper Coverflow Clear** wallpaper picker.

HyprQuickPaper Launcher adds a convenient Plasma entry point to an existing HyprQuickPaper installation. Click its panel icon to open the gallery, or assign a KDE global keyboard shortcut to launch the picker from anywhere on the desktop.

> **Important:** This repository contains the Plasma launcher widget only. It does not bundle or install Quickshell or the HyprQuickPaper wallpaper picker itself. Install and configure the separate picker first.

## Preview

```markdown
![The preview](screenshot/preview.png)
```

## Requirements

- KDE Plasma 6.
- `kpackagetool6` for installing the widget.
- Plasma 5 Support QML compatibility module:
  - Debian/Parrot package: `qml6-module-org-kde-plasma-plasma5support`.

### For the wallpaper picker

- Quickshell (`qs`).
- A working installation of the separate HyprQuickPaper project.
- An executable launcher, defaulting to:

```bash
~/.local/bin/hyprquickpaper-coverflow
```

Upstream project: https://github.com/ujjalsigdel/hyprquickpaper

The widget is intended for KDE Plasma 6. The Quickshell picker is designed for Wayland, so a Plasma Wayland session is recommended.

## Install dependencies on Debian-based systems

Check package availability:

```bash
apt-cache policy kpackagetool6 qml6-module-org-kde-plasma-plasma5support
```

If both packages have installation candidates:

```bash
sudo apt update
sudo apt install kpackagetool6 qml6-module-org-kde-plasma-plasma5support
```

Package availability depends on your distribution and configured repositories.

## Installation

### Install from source

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/hyprquickpaper-plasma6-launcher.git

cd hyprquickpaper-plasma6-launcher
```

Run the installer:

```bash
chmod +x install.sh
./install.sh
```

After installation:

1. Right-click your KDE panel.
2. Open **Enter Edit Mode**, if necessary.
3. Select **Add Widgets**.
4. Search for **HyprQuickPaper Launcher**.
5. Add it to your panel.
6. Click its icon to open Coverflow Clear.

### Install from a `.plasmoid` release

Download the `.plasmoid` from the project's GitHub Releases page.

Install it:

```bash
kpackagetool6 --type Plasma/Applet \
  --install ./HyprQuickPaper-Launcher-1.0.1.plasmoid
```

## Configure the launch command

Open the widget's context menu and select **Configure**.

Under General, edit the Launch command.

Default:

```bash
~/.local/bin/hyprquickpaper-coverflow
```

The command is executed through `bash -lc` as the logged-in user, allowing shell expansion such as `~` and `$HOME`.

For a different installation, set the command to your own launcher path.

Only enter commands you trust. They execute with your normal user permissions.

## Global keyboard shortcut

The widget itself does not automatically register or reserve a global keyboard shortcut. Users can choose their own shortcut through KDE, avoiding conflicts with existing system shortcuts.

To launch HyprQuickPaper from anywhere:

1. Open **System Settings**.
2. Navigate to **Keyboard → Shortcuts**.
3. Select **Add New → Command or Script**.
4. Name the shortcut `Open HyprQuickPaper`.
5. Set the command to the absolute path of your launcher.

Example:

```text
/home/$USER/.local/bin/hyprquickpaper-coverflow
```

 Assign a free key combination, for example `Meta+W` if it is available.
 Apply the changes.

Now pressing your shortcut launches the Coverflow Clear wallpaper picker from anywhere on your desktop.

The panel widget and keyboard shortcut are independent ways to open the same application.

## Troubleshooting

### Widget does not appear in Add Widgets

Check the installed applets:

```bash
kpackagetool6 --type Plasma/Applet --list | grep -i hyprquickpaper
```

If missing, run the installer again.

### Plasma5Support or DataSource is not a type

Install the required Qt 6 QML module:

```bash
sudo apt install qml6-module-org-kde-plasma-plasma5support
```

Then restart Plasma Shell or log out and back in.

### Clicking the widget does nothing

Check that the launcher exists:

```bash
ls -l ~/.local/bin/hyprquickpaper-coverflow
```

Try launching it directly:

```bash
~/.local/bin/hyprquickpaper-coverflow
```

If it works in the terminal, check the Launch command in widget configuration.

### Wallpaper picker does not display correctly

This widget only launches the picker. It does not modify Quickshell, KWin, Wayland layer-shell support, wallpaper paths, thumbnail generation or the picker's own configuration.

Investigate those issues in the separate HyprQuickPaper installation.

## Uninstall

From the source directory:

```bash
chmod +x uninstall.sh
./uninstall.sh
```

Alternatively:

```bash
kpackagetool6 --type Plasma/Applet \
  --remove com.github.slayerrr.hyprquickpaper
```

Uninstalling the widget does not remove Quickshell, HyprQuickPaper, wallpaper files, thumbnails or picker configuration.

## Project structure

```text
hyprquickpaper-plasma6-launcher/
├── LICENSE
├── NOTICE
├── README.md
├── install.sh
├── uninstall.sh
└── package/
    ├── metadata.json
    └── contents/
        ├── config/
        │   ├── config.qml
        │   └── main.xml
        └── ui/
            ├── configGeneral.qml
            └── main.qml
```

## Development

- Package ID: `com.github.larper069.hyprquickpaperkde6`
- Package type: `Plasma/Applet`
- Minimum Plasma version: `6.0`
- Language: QML
- Frameworks: KDE Plasma, Kirigami and Plasma5Support.

The widget starts a configured command using the Plasma executable data engine. It does not embed or reimplement the wallpaper picker.

## License and attribution

The launcher wrapper in this repository is licensed under the MIT License. See [LICENSE](LICENSE).

HyprQuickPaper is a separate upstream project by **ujjalsigdel**:

https://github.com/ujjalsigdel/hyprquickpaper

This launcher is an unofficial community integration and is not the upstream wallpaper picker itself.


## Credits

- HyprQuickPaper: https://github.com/ujjalsigdel/hyprquickpaper
- KDE Plasma: https://kde.org/plasma-desktop/
- KDE Kirigami: https://develop.kde.org/frameworks/kirigami/

## Contributing

Issues and pull requests are welcome.

When reporting a problem, include:

- Your Plasma version (`plasmashell --version`).
- Your session type (`echo "$XDG_SESSION_TYPE"`).
- Your distribution and version.
- Relevant widget or Quickshell error messages.
- Your configured launch command, with private information removed.

Please keep bug reports focused on the Plasma launcher. Problems with the wallpaper carousel, Quickshell rendering or wallpaper backend may belong in the upstream HyprQuickPaper project or your KDE-specific picker fork.
