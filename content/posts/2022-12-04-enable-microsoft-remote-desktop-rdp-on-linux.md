---
title: Enable Microsoft Remote Desktop (RDP) on Linux
slug: enable-microsoft-remote-desktop-rdp-on-linux
author: Haozhe Xie
type: post
date: 2022-12-04T14:15:00+00:00
readingTime: 5
categories:
  - Operating System
tags:
  - Remote Desktop
  - Linux
---

Gnome 42 has a fantastic new feature that allows Linux users to share their desktops with Microsoft’s Remote Desktop Protocol remotely, namely GNOME remote desktop. In this tutorial, we’ll show you how you can use this great new feature. 

Without this feature, an alternative solution is `<a rel="noreferrer noopener" href="https://github.com/neutrinolabs/xrdp" data-type="URL" data-id="https://github.com/neutrinolabs/xrdp" target="_blank">xrdp</a>`. However, `xrdp` cannot provide a consistent desktop environment as used in current Linux.

### Enable Automatic Login and Disable Screen Lock

For the remote desktop to work on GNOME, we have to **enable automatic login** and **disable automatic screen lock**. Otherwise, it is unable to connect to the Linux PC remotely from Windows 10/11 using the Remote Desktop Connection app.

### Enable Remote Desktop

For Ubuntu 22.04 (or other Linux distributions with GNOME>=42), the RDP-based remote desktop can be enabled from Settings ➜ Sharing ➜ Remote Desktop.

The username and password should be set in the authentication section.

![Ubuntu-RDP-Settings][1]

The image below shows the Ubuntu desktop connected from Microsoft Remote Desktop (for macOS).

![Ubuntu-RDP.jpg][2]

For several distributions like Arch Linux, **the remote desktop client may show a blank/black screen after connected**.

The following command may help (run as `root`), where the `archuser` should be replaced with your username.

```bash
groupadd pipewire
usermod -a -G pipewire archuser
mv /etc/pipewire /tmp/pipewire
pacman -S pipewire pipewire-media-session gst-plugin-pipewire
reboot
``````

The image below shows the Arch Linux desktop connected from Microsoft Remote Desktop (for macOS).

![ArchLinux-RDP][3]

### References

  * https://linuxhint.com/enable-remote-desktop-ubuntu-access-from-windows/
  * https://www.addictivetips.com/ubuntu-linux-tips/how-to-use-the-new-gnome-shell-remote-desktop-feature/
  * https://forum.manjaro.org/t/gnome-remote-desktop-blank-screen/122345/4

 [1]: /2022/12/Ubuntu-RDP-Settings.jpg
 [2]: /2022/12/Ubuntu-RDP.jpg
 [3]: /2022/12/ArchLinux-RDP.jpg