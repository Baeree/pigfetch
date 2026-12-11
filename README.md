# pigfetch 🐷

A tiny fetch tool with a pig mascot. Shows system info next to ascii art of a pig.

## Features

- Pure bash — no dependencies beyond coreutils
- Shows: user@host, OS, kernel, uptime, packages, shell, DE, WM, CPU, memory
- Detects Hyprland, Sway, niri, other Wayland compositors, and common X11 WMs
- Works on Arch-family systems (pacman package count); falls back gracefully elsewhere

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/Baeree/pigfetch/main/pigfetch -o ~/bin/pigfetch
chmod +x ~/bin/pigfetch
```

(or clone the repo and copy the script into your `PATH`)

## Usage

```bash
pigfetch
```

## Example output

```
   _,--.       ,--._   x@myhost
   \  > `-"""-' <  /   OS:      EndeavourOS
    `-.         .-'    Kernel:  7.3.6-arch1-2
      / 'e___e` \      Uptime:  13h 7m
     (   (o o)   )     Packages: 1342 (pacman)
     _\_  `='  _/_     Shell:   bash
    / /|`-._.-'|\ \    DE:      Hyprland
   / /||_______||\ \   WM:      Hyprland
 _/ /_||=======||_\ \_ CPU:     AMD Ryzen 5 4500U
/ _/==||       ||==\_ \ Memory:  5.1/7.1 GiB
`'(   ^^       ^^   )`'
   \               /
    \______|______/
    |______|______|
      )__|   |__(
     /   ]   [   \
     `--'     `--'
```
