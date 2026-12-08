# Various projects

---

## Root Modules

List of modules I use: **[github.com/MootComb/root_modules](https://github.com/MootComb/root_modules)**

| Project | Description | Link |
|---|---|---|
| **tether_spoofer** | Makes internet tethering invisible to your mobile carrier. | [Repository](https://github.com/MootComb/tether_spoofer) |

---

## Xposed Modules

| Project | Description | Link |
|---|---|---|
| **DeviceUnlocker** | Unlocks the device screen (dismisses keyguard) via the broadcast intent. | [Repository](https://github.com/MootComb/DeviceUnlocker) |
| **AlwaysAllowBackGesture** | Forces the "back" gesture to always be available. | [Repository](https://github.com/MootComb/AlwaysAllowBackGesture) |

---

## Android System Tools

| Project | Description | Link |
|---|---|---|
| **sudo-android** | Lightweight `sudo` for Android 4.2.2+ — client-server architecture over Unix socket, PTY support, `sudoers` config, static build. | [Repository](https://github.com/MootComb/sudo-android) |
| **setools-android** | SETools for Android: `sepolicy-inject`. Supports permission lists in curly braces, wildcards, `sepolicy.rule` files, and the `--allow-all` option. | [Repository](https://github.com/MootComb/setools-android) |

---

## Linux Tools

| Project | Description | Link |
|---|---|---|
| **ntfs-autofix** | Automatically detects and repairs "dirty" NTFS file systems on USB drives via udev. | [Repository](https://github.com/MootComb/ntfs-autofix) |
| **focaltech-automation** | Turns a FocalTech 2808:c652 USB fingerprint sensor into a multitouch smart home controller via MQTT (Home Assistant). | [Repository](https://github.com/MootComb/focaltech-automation) |
| **envtool** | Standalone tool to read/write U-Boot environment variables from Linux userspace (`fw_printenv` / `fw_setenv` / `envtool`). Works with plain env devices and mtd partitions. | [Repository](https://github.com/MootComb/envtool) |
| **wpe-browser** | Minimal WPE WebKit launcher for kiosk/embedded deployments — configurable hotkeys, built-in HTML context menu, fullscreen, text-selection blocking, systemd autostart. | [Repository](https://github.com/MootComb/wpe-browser) |

---

## Self-hosted

| Project | Description | Link |
|---|---|---|
| **NextUI** | Self-hosted device management platform. Protocols: HTTP, SSH, MQTT, WebSocket, LNA. Data store: Redis. Features: interactive terminal, file transfer, device groups, family controls. | [Repository](https://github.com/MootComb/nextui) |
| **text-editor** | A simple web utility for working with text — counters, case conversion. [Demo](https://mootcomb.github.io/text-editor/) | [Repository](https://github.com/MootComb/text-editor) |
| **dashboard** | Customizable dashboard: clock, weather, crypto, currency, quotes, custom widgets. Alignment guides, HTML templates, themes, backgrounds, PIN lock, WebSocket remote control. [Demo](https://mootcomb.github.io/dashboard/) | [Repository](https://github.com/MootComb/dashboard) |

---

## Articles

| Project | Description | Link |
|---|---|---|
| **articles** | Personal blog (built with Publii, deployed via GitHub Pages). [Site](https://mootcomb.github.io/articles/) | [Repository](https://github.com/MootComb/articles) |

---

## Minecraft Plugins

| Project | Description | Link |
|---|---|---|
| **Teleporter** | Elevators and paired teleport blocks with GUI, ID binding, per-block access control, holograms, and preview mode. | [Repository](https://github.com/MootComb/Teleporter) |
| **GriefAllow** | Selectively enables griefing mechanics per world/region. For anarchy/griefing servers. | [Repository](https://github.com/MootComb/GriefAllow) |
| **Rcon** | Sends RCON commands to remote servers from in-game or console. Native protocol, async execution, multi-server, configurable messages. | [Repository](https://github.com/MootComb/Rcon) |

---

## Modding Devices

| Project | Description | Link |
|---|---|---|
| **station-max** | Toolkit for gaining root on Yandex Station Max, persisting it by replacing `/init` with `/myinit-max`, bypassing dm-verity while keeping SELinux in Enforcing mode (via `sepolicy.rule`), and full rollback. Uses `setools-android`, `sudo-android`, and more. | [Repository](https://github.com/MootComb/station-max) |
| **cproxy** | Transparent MITM proxy for Middleware-based STBs: intercepts HTTP, patches JSON/JSONP responses, blocks firmware updates, disables provider WebSocket, injects a JS control panel (WS / Console / Browser) with auth bypass. | [Repository](https://github.com/MootComb/cproxy) |

---

## Quick Reference

- **Root modules**: [root_modules](https://github.com/MootComb/root_modules), tether_spoofer
- **Xposed modules**: DeviceUnlocker, AlwaysAllowBackGesture
- **Android system**: sudo-android, setools-android
- **Linux**: ntfs-autofix, focaltech-automation, envtool, wpe-browser
- **Self-hosted**: NextUI, dashboard, text-editor
- **Articles**: articles [Site](https://mootcomb.github.io/articles/)
- **Minecraft**: Teleporter, GriefAllow, Rcon
- **Modding Devices**: station-max, cproxy
