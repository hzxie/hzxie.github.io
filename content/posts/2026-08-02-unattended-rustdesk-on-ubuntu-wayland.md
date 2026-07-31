---
title: "Enable Unattended RustDesk Access on Wayland"
author: Haozhe Xie
type: post
date: 2026-08-02T22:30:00+08:00
readingTime: 4
featureImg: /2026/08/rustdesk-wayland-thumbnail.webp
categories:
  - Operating System
tags:
  - Linux
  - Remote Desktop
---

Ubuntu uses GNOME on Wayland by default. RustDesk works well once the desktop session is running, but unattended access can become awkward around the graphical login screen.

On my Ubuntu 26.04 system, the practical solution was to use an X11-based LightDM login screen while keeping the normal Ubuntu GNOME Wayland desktop after login:

```text
LightDM + Slick Greeter + X11
                ↓
Ubuntu + GNOME + Wayland
```

This gives RustDesk access to the login screen without replacing the everyday Ubuntu desktop.

> **Compatibility:** This guide uses Ubuntu 26.04 LTS as an example. The same approach may work on other Ubuntu releases, but the package names and session configuration are Ubuntu-specific. It should not be treated as a universal solution for every Wayland desktop.

![RustDesk connected to the Ubuntu login screen and Wayland desktop](/2026/08/Ubuntu-Lightdm.webp)

## The Problem

Wayland provides stronger isolation between applications than X11. This is useful for security, but it also means remote-desktop applications cannot always capture the screen as freely as they could under X11.

RustDesk supports Wayland, but the graphical login screen is a special case: it exists before the user's Wayland session starts. For unattended access, RustDesk must be able to reach that screen without someone physically present.

The goal is therefore not to replace Wayland completely. It is to use X11 only for the login screen.

## How the Setup Works

The relevant components have different roles:

| Component | Role |
|---|---|
| **GDM3** | Ubuntu's default display manager |
| **LightDM** | An alternative display manager |
| **Slick Greeter** | The login interface shown by LightDM |
| **GNOME** | Ubuntu's desktop environment |
| **Wayland** | The display system used after login |
| **X11** | The display system used by the LightDM greeter |

GDM3 and LightDM are display managers. They show the login screen, authenticate the user, and launch the selected desktop session.

GNOME is the desktop shown after login. Replacing GDM3 with LightDM does not replace GNOME.

With the configuration below:

- Before login: LightDM + Slick Greeter + X11
- After login:  Ubuntu + GNOME + Wayland

The `gdm3` package may remain installed, but LightDM becomes the active display manager.

## Setup

### 1. Install LightDM and Slick Greeter

```bash
sudo apt update
sudo apt install lightdm slick-greeter
```

When prompted to choose a display manager, select:

```text
lightdm
```

If the prompt does not appear, run:

```bash
sudo dpkg-reconfigure lightdm
```

### 2. Configure LightDM

Create the configuration directory:

```bash
sudo install -d -m 755 /etc/lightdm/lightdm.conf.d
```

Create the local configuration:

```bash
sudo tee /etc/lightdm/lightdm.conf.d/90-local.conf >/dev/null <<'EOF'
[LightDM]
sessions-directory=/usr/share/lightdm/sessions:/usr/share/xsessions:/usr/share/wayland-sessions

[Seat:*]
greeter-session=slick-greeter
user-session=ubuntu
EOF
```

The two important settings are:

```ini
greeter-session=slick-greeter
user-session=ubuntu
```

`greeter-session=slick-greeter` gives LightDM a polished login screen with the classic Ubuntu look. No custom wallpaper configuration is required.

`user-session=ubuntu` launches the standard Ubuntu GNOME session after login. On Ubuntu 26.04, that session runs on Wayland.

The `sessions-directory` line allows LightDM to discover both X11 and Wayland sessions.

### 3. Reboot and Verify

Reboot the system:

```bash
sudo reboot
```

After logging in, verify the desktop session:

```bash
echo "$XDG_SESSION_TYPE"
echo "$DESKTOP_SESSION"
```

Expected output:

```text
wayland
ubuntu
```

This confirms that the login screen is managed by LightDM, while the desktop remains the standard Ubuntu Wayland session.

To confirm the active display manager:

```bash
readlink -f /etc/systemd/system/display-manager.service
```

The result should point to `lightdm.service`.

You can also check:

```bash
systemctl status display-manager
```

## Restore the Default Configuration

To switch back to Ubuntu's default display manager:

```bash
sudo dpkg-reconfigure gdm3
sudo reboot
```

Select `gdm3` when prompted.

After confirming that GDM3 works, LightDM can optionally be removed:

```bash
sudo apt purge lightdm slick-greeter
sudo apt autoremove --purge
```

The final setup is simple:

- LightDM + Slick Greeter for login
- Ubuntu + GNOME + Wayland for the desktop

It keeps the normal Ubuntu experience while making unattended RustDesk access around the login screen much more practical.

## Known Issues

With LightDM as the display manager, pressing <kbd>Super</kbd> + <kbd>L</kbd> no longer locks the screen. GNOME's built-in shortcut relies on GDM3's screen locking, which is unavailable under LightDM.

The workaround is to rebind <kbd>Super</kbd> + <kbd>L</kbd> to LightDM's own lock command. First, release the built-in binding:

```bash
gsettings set org.gnome.settings-daemon.plugins.media-keys screensaver "[]"
```

Then, in **Settings → Keyboard → Custom Shortcuts**, add a new shortcut that runs:

```bash
dm-tool lock
```

and assign <kbd>Super</kbd> + <kbd>L</kbd> to it. This restores manual screen locking.

However, automatic screen locking (after the idle timeout) still does not work under this setup. Only manual locking via the shortcut is available.
