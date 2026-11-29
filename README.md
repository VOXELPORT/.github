<div align="center">

<img src="https://voxelport.in/logo.png" width="100" alt="VoxelPort" />

# VoxelPort

**A public address for your game server, with no port forwarding.**

[![Website](https://img.shields.io/badge/Website-voxelport.in-5FAE3B?style=flat-square)](https://voxelport.in)
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=flat-square)](https://discord.gg/JAUfmey2fP)
[![License: MIT](https://img.shields.io/badge/License-MIT-5FAE3B?style=flat-square)](https://github.com/VOXELPORT/voxelport-agent/blob/main/LICENSE)

</div>

The VoxelPort agent runs on your computer and connects your server to a VoxelPort relay in India, Europe or Los Angeles. You create and watch tunnels on [web.voxelport.in](https://web.voxelport.in/agent.html). Minecraft is free; supporters can forward other games. Your server stays on your own machine.

## Get started

Windows (PowerShell):

```powershell
irm https://cli.voxelport.in/agent/install.ps1 | iex
```

Linux (x86-64 or ARM64):

```bash
curl -fsSL https://cli.voxelport.in/agent/install.sh | sh
```

Then run `voxelport-agent`, open the link it shows, sign in with Discord and approve. [Downloads and help](https://cli.voxelport.in/agent/).

## Repositories

| Repo | What it is |
|---|---|
| [voxelport-agent](https://github.com/VOXELPORT/voxelport-agent) | The agent |
| [relay](https://github.com/VOXELPORT/relay) | The Go relay server that bridges players to hosts |
| [website](https://github.com/VOXELPORT/website) | voxelport.in |
| [VoxelPort-App](https://github.com/VOXELPORT/VoxelPort-App) | The desktop app (closed). Its code is also used by the agent and the terminal app |

> The desktop app, the [Android app](https://github.com/VOXELPORT/voxelport-mobile) and the [Fabric mod](https://github.com/VOXELPORT/VoxelPort) are closed. If you already have one it keeps working, but it gets no more updates or fixes.

## License

MIT. See individual repository license files.

VoxelPort is not affiliated with Mojang or Microsoft. Minecraft is a trademark of Mojang AB.
