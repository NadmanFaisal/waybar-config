# My Custom Hyprland Dotfiles

This repository contains my personal configuration files for Hyprland, Waybar, and AGS. It is heavily based on [JaKooLit's Hyprland Setup](https://github.com/JaKooLit) but includes several custom tweaks for better terminal integration.

## Key Customizations
* **Alacritty Integration:** Waybar scripts completely rewritten to natively launch `btop`, `nmtui`, and `upower` using Alacritty instead of Kitty.
* **Advanced Power Management:** Integrated `power-profiles-daemon` directly into the Waybar for instant click-to-swap power modes.
* **AGS Dynamic Theming:** Fully configured to pull dominant colors from the current wallpaper and apply them to the OSD and Overview.

---

## Prerequisites

Before installing these dotfiles, ensure your system has the required base packages installed. Since this setup specifically relies on Alacritty and specific background tools, you will need:

* **Window Manager / Engine:** `hyprland`, `waybar`, `ags`
* **Terminal:** `alacritty`
* **System Tools:** `power-profiles-daemon`, `upower`, `btop`, `network-manager` (for `nmtui`)

*(Note: If you are using a Debian/Ubuntu/Mint base, make sure you are using a Wayland-compatible login manager or launching Hyprland from the TTY).*

---

## Installation
```
git clone https://github.com/NadmanFaisal/waybar-config.git ~/.config/waybar
```
