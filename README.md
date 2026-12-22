![A cyberpunk android opens two glowing white eyes behind a black visor in an animated monochrome ASCII cityscape.](assets/reboot-mono.gif)

## Kxinha

Software developer focused on native Linux desktop software. I write system utilities, tray applications and desktop components for KDE Plasma and Wayland, with an emphasis on low resource usage, correct integration with the platform (D-Bus, polkit, systemd, PipeWire) and proper packaging for the major distributions.

Most of my work fills gaps that users moving from Windows run into on Linux: process inspection, input automation under Wayland, hardware monitoring, power and fan control, and remote access.

- **Languages:** C, C++, Python, Bash, PowerShell, Java
- **Frameworks and platform:** Qt 6 / KDE Frameworks 6, PySide6, GTK 4, wlroots, systemd, D-Bus, polkit, PipeWire, eBPF, uinput
- **Packaging:** pacman, RPM, DEB, AppImage, Flatpak, with in-app updaters on every active project
- **Environments:** Arch Linux and Fedora, KDE Plasma on Wayland

### Selected projects

| Project | Description | Stack |
|---|---|---|
| [ProcForge](https://github.com/Kxinha/ProcForge) | Process manager in the style of Process Hacker / System Informer. Memory scanning and editing, library injection, live cgroup limits, eBPF tracing. | C++, Qt 6, KF6 |
| [XploraDE](https://github.com/Kxinha/XploraDE) | Lightweight Wayland desktop environment built directly on wlroots, without a GUI toolkit. Beta. | C, wlroots |
| [Xplora](https://github.com/Kxinha/Xplora) | File manager modeled on the Windows 11 File Explorer, with disk usage analysis and UDisks2 mounting. | C, GTK 4 |
| [WayClick](https://github.com/Kxinha/WayClick) | Input automation for Wayland through a virtual uinput device: high rate clicking, macros, AutoHotkey import. | Python, Qt |
| [MaxEco](https://github.com/Kxinha/MaxEco) | Power profile control for CPU, GPU and fans from the system tray. Freestanding C, about 64 KB of RAM. | C |
| [MicWatch](https://github.com/Kxinha/MicWatch) | Microphone activity indicator for PipeWire with a configurable threshold. Event driven daemon with no idle CPU usage. | C |
| [Pc-panel](https://github.com/Kxinha/Pc-panel) | Local web dashboard to monitor and control a Linux machine: CPU, RAM, VRAM, disks, network and fans. | C |
| [AgentsWeb](https://github.com/Kxinha/AgentsWeb) | Self-hosted web interface for AI coding agent CLIs, usable from desktop or phone. | Python |

### System and network tools

- [ChromeRemoteWayland](https://github.com/Kxinha/ChromeRemoteWayland) Chrome Remote Desktop for an existing KDE Wayland session, with multi monitor support and a self healing watchdog
- [RadminLinux](https://github.com/Kxinha/RadminLinux) Radmin VPN on Linux, interoperable with the official Windows client
- [ZeroTierGUI](https://github.com/Kxinha/ZeroTierGUI) Tray client for ZeroTier One
- [Tor-Tray-KDE](https://github.com/Kxinha/Tor-Tray-KDE) and [Snowflake-Control-KDE](https://github.com/Kxinha/Snowflake-Control-KDE) Tray controllers for the Tor service and Snowflake proxy, with a polkit helper
- [opensuse-network-monitor](https://github.com/Kxinha/opensuse-network-monitor) Network monitor with firewalld block logging and GeoIP
- [Aur-Sentinel](https://github.com/Kxinha/Aur-Sentinel) Static auditor for AUR PKGBUILDs and built packages against known malware patterns

### Hardware integration

- [Fan-Control-KDE](https://github.com/Kxinha/Fan-Control-KDE) CPU, case and NVIDIA GPU fan control
- [Attack-Shark-Battery-KDE](https://github.com/Kxinha/Attack-Shark-Battery-KDE) Battery readout for Attack Shark mice through an undocumented vendor HID channel
- [Corsair-VOID-Battery-Notifier](https://github.com/Kxinha/Corsair-VOID-Battery-Notifier) Battery monitor for Corsair VOID headsets
- [FanControlDell-Windows](https://github.com/Kxinha/FanControlDell-Windows) Dell BIOS fan override switch for Windows

### Distribution and setup tooling

- [BrimKDE](https://github.com/Kxinha/BrimKDE) Unified front end for DNF, Flatpak, COPR and AppImage on Fedora
- [Arch-Helper](https://github.com/Kxinha/Arch-Helper) Post install, diagnostics and maintenance toolbox for Arch Linux with KDE Plasma
- [Update-Notifier-KDE](https://github.com/Kxinha/Update-Notifier-KDE) Update status indicator for Fedora Rawhide
- [Easyinstall](https://github.com/Kxinha/Easyinstall) Windows 11 post install and maintenance toolbox in PowerShell

### Other work

- [DiscordGameDetector](https://github.com/Kxinha/DiscordGameDetector) Discord Rich Presence daemon for Proton and native Linux games, browser media and streaming sites
- [ClaudeCompanion](https://github.com/Kxinha/ClaudeCompanion) Minecraft mod (Forge, NeoForge, Fabric, Quilt) that integrates an LLM agent through MCP
- [MicroRPG](https://github.com/Kxinha/MicroRPG) Godot roguelite with cooperative multiplayer and in-game updates

---

Releases are published on both GitHub and [GitLab](https://gitlab.com/kxinha). Bug reports, issues and pull requests are welcome.
