# 🎨 AnyVector – Vector Graphics Editor Guide

## ✅ What is AnyVector?

**AnyVector** is a vector graphics editor for Windows and Linux, designed with an interface inspired by CorelDRAW.

It is intended for graphic designers, print shops, prepress operators, and users who need to work with vector graphics and CorelDRAW-compatible documents.

### ✨ Main Features

✔ **CorelDRAW-style interface** – familiar menus, toolbars, tools and workspaces.

✔ **CDR compatibility** – work with CorelDRAW-compatible `.cdr` files and `.cdrt` templates.

✔ **Vector editing** – Bézier, Pen, Shape, Freehand and other drawing tools.

✔ **Interactive effects** – Blend, Contour, Distort, Drop Shadow, Envelope and Transparency.

✔ **PowerTRACE** – convert bitmap images into editable vector graphics.

✔ **Text and typography** – artistic text, paragraph text and text formatting.

✔ **Professional export** – PDF, SVG, DXF and bitmap formats.

✔ **Offline operation** – no cloud account or subscription required.

---

## 🐧 Quick Start: Linux Installation

**Installation method:** AppImage  
**Architecture:** x86_64  
**Linux version:** 0.1.2 Beta  
**Desktop environments:** KDE Plasma, GNOME, XFCE, i3 and others.

Supported distributions:

- Arch Linux / Manjaro / EndeavourOS
- Ubuntu / Debian / Linux Mint
- Fedora
- openSUSE Leap / Tumbleweed

Application directory:

`~/Applications/AnyVector/`

### 📦 Step 1: Install Dependencies

#### Arch Linux / Manjaro / EndeavourOS

```bash
sudo pacman -Syu

sudo pacman -S --needed \
    curl \
    fuse2 \
    xdg-desktop-portal \
    zenity
```

Optional:

```bash
sudo pacman -S --needed \
    cups \
    hunspell \
    hunspell-en_US \
    ttf-liberation \
    ttf-carlito \
    ttf-caladea
```

#### Ubuntu / Debian / Linux Mint

Update the package database:

```bash
sudo apt update
sudo apt upgrade -y
```

Install dependencies:

```bash
sudo apt install -y \
    curl \
    libfuse2 \
    xdg-desktop-portal \
    zenity
```

**Ubuntu 24.04 and newer:** if `libfuse2` is unavailable under that package name, install:

```bash
sudo apt install -y libfuse2t64
```

Optional:

```bash
sudo apt install -y \
    cups \
    hunspell \
    hunspell-en-us \
    fonts-liberation \
    fonts-crosextra-carlito \
    fonts-crosextra-caladea
```

#### Fedora

Update the system:

```bash
sudo dnf upgrade --refresh -y
```

Install dependencies:

```bash
sudo dnf install -y \
    curl \
    fuse-libs \
    xdg-desktop-portal \
    zenity
```

Optional:

```bash
sudo dnf install -y \
    cups \
    hunspell \
    hunspell-en
```

#### openSUSE Leap / Tumbleweed

Update the system:

```bash
sudo zypper refresh
sudo zypper update
```

Install dependencies:

```bash
sudo zypper install -y \
    curl \
    libfuse2 \
    xdg-desktop-portal \
    zenity
```

Optional:

```bash
sudo zypper install -y \
    cups \
    hunspell \
    liberation-fonts
```

**Note:** Package availability may vary depending on the distribution version and enabled repositories. If FUSE is unavailable, use the AppImage extraction method described in the troubleshooting section.

---

### ⬇️ Step 2: Download AnyVector

Create the application directory:

```bash
mkdir -p ~/Applications/AnyVector
cd ~/Applications/AnyVector
```

Download the Linux AppImage:

```bash
curl -L \
  -o AnyVector-0.1.2-linux-x86_64.AppImage \
  https://github.com/toim22/AnyVector/releases/download/v0.1.2-linux/AnyVector-0.1.2-linux-x86_64.AppImage
```

Make the application executable:

```bash
chmod +x AnyVector-0.1.2-linux-x86_64.AppImage
```

Run AnyVector:

```bash
./AnyVector-0.1.2-linux-x86_64.AppImage
```

---

### 🚀 Step 3: Configure Application Launcher

Create the local application directories:

```bash
mkdir -p ~/.local/share/applications
mkdir -p ~/.local/bin
```

Create a launcher script:

```bash
nano ~/.local/bin/anyvector
```

Insert:

```bash
#!/bin/bash

APP="$HOME/Applications/AnyVector/AnyVector-0.1.2-linux-x86_64.AppImage"

exec "$APP" "$@"
```

Make it executable:

```bash
chmod +x ~/.local/bin/anyvector
```

Create a desktop entry:

```bash
nano ~/.local/share/applications/anyvector.desktop
```

Insert:

```ini
[Desktop Entry]
Version=1.0
Name=AnyVector
GenericName=Vector Graphics Editor
Comment=Professional Vector Graphics Editor
Exec=/home/USER/.local/bin/anyvector
Terminal=false
Type=Application
Categories=Graphics;VectorGraphics;
StartupNotify=true
```

Replace `USER` with your Linux username.

Refresh the desktop database:

```bash
update-desktop-database ~/.local/share/applications
```

Launch:

```bash
~/.local/bin/anyvector
```

AnyVector should now be available in your desktop application menu and Rofi.

---

### 🔧 Step 4: Troubleshooting

**1. AppImage does not start – FUSE error**

If you see:

```text
dlopen(): error loading libfuse.so.2
```

Install the FUSE 2 compatibility package for your distribution:

| Distribution | Package |
|---|---|
| Arch Linux | `fuse2` |
| Ubuntu 22.04 / Debian | `libfuse2` |
| Ubuntu 24.04+ | `libfuse2t64` |
| Fedora | `fuse-libs` |
| openSUSE | `libfuse2` |

Alternatively, run without mounting FUSE:

```bash
./AnyVector-0.1.2-linux-x86_64.AppImage \
    --appimage-extract-and-run
```

**2. Application does not open file dialogs**

Install:

```bash
# Arch Linux
sudo pacman -S xdg-desktop-portal zenity

# Ubuntu / Debian
sudo apt install xdg-desktop-portal zenity

# Fedora
sudo dnf install xdg-desktop-portal zenity

# openSUSE
sudo zypper install xdg-desktop-portal zenity
```

**3. Graphics or rendering problems**

Check Vulkan support:

```bash
vulkaninfo --summary
```

Check OpenGL:

```bash
glxinfo -B
```

Install diagnostic utilities if needed:

```bash
# Arch Linux
sudo pacman -S vulkan-tools mesa-utils

# Ubuntu / Debian
sudo apt install vulkan-tools mesa-utils

# Fedora
sudo dnf install vulkan-tools glx-utils

# openSUSE
sudo zypper install vulkan-tools Mesa-demo-x
```

**4. Wayland drag-and-drop limitation**

The current Linux beta has a known limitation: dragging files into the application window does not work on Wayland.

On X11, drag-and-drop is supported.

You can still open files using:

`File → Open`

---

### 🔄 Step 5: Update AnyVector

AnyVector includes automatic update functionality.

The application checks for new versions in the background and may download and install updates after prompting you to save your drawings.

To update manually:

1. Visit the official GitHub releases page.
2. Download the latest Linux AppImage.
3. Replace the old AppImage.
4. Make sure the new file is executable.

```bash
chmod +x ~/Applications/AnyVector/*.AppImage
```

Official releases:

https://github.com/toim22/AnyVector/releases

---

### 🗑️ Step 6: Uninstall AnyVector

Remove the application:

```bash
rm -rf ~/Applications/AnyVector
```

Remove the launcher script:

```bash
rm -f ~/.local/bin/anyvector
```

Remove the desktop entry:

```bash
rm -f ~/.local/share/applications/anyvector.desktop
```

Refresh the desktop database:

```bash
update-desktop-database ~/.local/share/applications
```

**Note:** This does not remove personal drawings or documents stored elsewhere.

---

## 📁 Supported File Formats

| Format | Support |
|---|---|
| CDR | Open / Save |
| CDRT | Open / Save |
| SVG | Import / Export |
| PDF | Import / Export |
| DXF | Import / Export |
| PNG | Import / Export |
| JPEG | Import / Export |
| CMX | Export compatible copies |

### ⚠️ Known Limitations

- Linux version is currently in beta.
- Some interface controls are not yet functional.
- Licensed color palette libraries (PANTONE, TRUMATCH, etc.) are not included.
- CorelDRAW workspace files (`.cdws`) cannot yet be imported.
- Printing and scanning compatibility depends on the device and configuration.
- Wayland drag-and-drop is not supported in the current beta.

Always keep backup copies of important CDR documents before editing them.

---

## 📚 Additional Resources

- **Official GitHub Repository:** https://github.com/toim22/AnyVector
- **Latest Releases:** https://github.com/toim22/AnyVector/releases
- **Linux AppImage:** https://github.com/toim22/AnyVector/releases/tag/v0.1.2-linux
- **Report Bugs / Feature Requests:** https://github.com/toim22/AnyVector/issues
- **AppImage Documentation:** https://docs.appimage.org/
- **Arch Linux Wiki:** https://wiki.archlinux.org/
- **Ubuntu Documentation:** https://help.ubuntu.com/
- **Fedora Documentation:** https://docs.fedoraproject.org/
- **openSUSE Documentation:** https://doc.opensuse.org/

---

## 📝 Notes

- AnyVector is proprietary software distributed through a public GitHub repository.
- Linux builds have independent version numbers from Windows builds.
- The Linux release is an early beta; expect occasional bugs.
- The application does not require Wine, Windows compatibility layers or a virtual machine.
- The AppImage uses system graphics drivers and fonts.
- Installation instructions use a common AppImage workflow across all supported distributions.

**Recommended for:** Linux users, CorelDRAW users, vector designers, print production and prepress workflows.
