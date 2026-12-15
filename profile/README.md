<div align="center">

<img src="https://voxelport.in/logo.png" width="100" alt="VoxelPort" />

# VoxelPort

**Host a Minecraft server from your computer. Friends join with plain Minecraft. No port forwarding.**

[![Website](https://img.shields.io/badge/Website-voxelport.in-5FAE3B?style=flat-square)](https://voxelport.in)
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=flat-square)](https://discord.gg/JAUfmey2fP)
[![License: MIT](https://img.shields.io/badge/License-MIT-5FAE3B?style=flat-square)](https://github.com/VOXELPORT/VoxelPort-App/blob/main/LICENSE)

<a href="https://github.com/VOXELPORT/VoxelPort-App/releases/latest/download/VoxelPort-Setup.exe"><img src="https://img.shields.io/badge/Download-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white&labelColor=15120F" alt="Download for Windows" height="36" /></a>
<a href="https://github.com/VOXELPORT/VoxelPort-App/releases/latest/download/VoxelPort-macOS.dmg"><img src="https://img.shields.io/badge/Download-macOS-E8E8E8?style=for-the-badge&logo=apple&logoColor=black&labelColor=15120F" alt="Download for macOS" height="36" /></a>


<a href="https://voxelport.in/download">Download</a> · <a href="https://voxelport.in/guides">Guides</a> · <a href="https://voxelport.in/features">Features</a> · <a href="https://discord.gg/JAUfmey2fP">Discord</a>

</div>

## The desktop app

Create a server (Vanilla, Paper, Fabric, Forge, NeoForge or Bedrock) or import one you already have, press **Start**, then **Make public**. You get an address like `play.voxelport.in:26137` that friends paste into Minecraft. Java and Bedrock players can join the same server. Hosts sign in with Discord once; friends never need an account.

- **Windows** 10 and 11 (64-bit): [VoxelPort-Setup.exe](https://github.com/VOXELPORT/VoxelPort-App/releases/latest/download/VoxelPort-Setup.exe)
- **macOS** 11 and later, Apple silicon and Intel: [VoxelPort-macOS.dmg](https://github.com/VOXELPORT/VoxelPort-App/releases/latest/download/VoxelPort-macOS.dmg) (the newest Mac build follows after 20 December 2026)
- **Linux**: the [terminal app](https://github.com/VOXELPORT/Voxelport-cli)

The apps are not code-signed yet. On Windows click **More info › Run anyway**; on a Mac the first launch needs **Open Anyway** in System Settings › Privacy & Security.

It also sets up Java for you, installs mods, plugins and modpacks from Modrinth (and tells you when updates are out), makes backups, shows who is online, and updates itself. Relays run in **India, Europe and Los Angeles**, and the app picks the closest one.

## Already running a server?

The **VoxelPort agent** gives a server you already run a public address, on Windows or Linux. You manage its tunnels on [web.voxelport.in](https://web.voxelport.in/agent.html). [Downloads and help](https://cli.voxelport.in/agent/).

```powershell
irm https://cli.voxelport.in/agent/install.ps1 | iex      # Windows (PowerShell)
```

```bash
curl -fsSL https://cli.voxelport.in/agent/install.sh | sh  # Linux (x86-64 or ARM64)
```

## Repositories

| Repo | What it is |
|---|---|
| [VoxelPort-App](https://github.com/VOXELPORT/VoxelPort-App) | The desktop app for Windows and macOS (Tauri + Rust), and the `voxelport-core` library the other tools share |
| [Voxelport-cli](https://github.com/VOXELPORT/Voxelport-cli) | The terminal app for Linux and Windows |
| [voxelport-agent](https://github.com/VOXELPORT/voxelport-agent) | The agent: a public address for a server you already run |
| [relay](https://github.com/VOXELPORT/relay) | The Go relay server that bridges players to hosts |
| [website](https://github.com/VOXELPORT/website) | [voxelport.in](https://voxelport.in): the site, guides and downloads |

> The [Android app](https://github.com/VOXELPORT/voxelport-mobile) and the [Fabric mod](https://github.com/VOXELPORT/VoxelPort) are closed. If you already have one it keeps working, but it gets no more updates or fixes.

## License

MIT. See each repository's `LICENSE` file.

---

<div align="center">
<sub>Not affiliated with Mojang or Microsoft. Minecraft is a trademark of Mojang AB.<br />Made by <a href="https://github.com/trazhub">trazhub</a> · <a href="https://voxelport.in">voxelport.in</a></sub>
</div>
