<p align="center">
  <img src="assets/banner.png" alt="CYB VI by CYB STUDIO — Next-generation PC compatibility and platform conversion" width="100%">
</p>

<p align="center">
  <a href="https://discord.gg/cybvi"><img alt="Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-fd6e93?style=for-the-badge&logo=discord&logoColor=white&labelColor=0b0915"></a>
  <a href="https://github.com/cyb-studio/CYB-VI"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-cyb--studio%2FCYB--VI-9348c2?style=for-the-badge&logo=github&logoColor=white&labelColor=0b0915"></a>
  <img alt="Measured native FPS" src="https://img.shields.io/badge/native-28%E2%80%9333%20FPS%20%7C%20RTX%205060%20Ti-fd6e93?style=for-the-badge&labelColor=0b0915">
  <img alt="Measured FG FPS" src="https://img.shields.io/badge/with%20DLSS%20FG%204x-100%E2%80%93130%20FPS-9348c2?style=for-the-badge&labelColor=0b0915">
  <img alt="Performance target" src="https://img.shields.io/badge/60%2B%20FPS-performance%20target-f8a92f?style=for-the-badge&labelColor=0b0915">
</p>
<p align="center">
  <img alt="Stage" src="https://img.shields.io/badge/stage-private%20beta-fe9a48?style=flat-square&labelColor=0b0915">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20x64%20%C2%B7%20Direct3D%2012-654cbe?style=flat-square&labelColor=0b0915">
  <img alt="Runtime base" src="https://img.shields.io/badge/built%20on-VIctory%20(GPL--3.0--or--later)-3e55c8?style=flat-square&labelColor=0b0915">
  <img alt="Independent" src="https://img.shields.io/badge/independent%20project-not%20affiliated-342c55?style=flat-square&labelColor=0b0915">
</p>

<p align="center">
  <a href="https://discord.gg/cybvi"><img src="assets/discord.png" alt="Join the official CYB STUDIO Discord — discord.gg/cybvi" width="100%"></a>
</p>

<p align="center">
  <b><a href="#cyb-launcher">Launcher</a></b> ·
  <b><a href="#engineering-evidence">Evidence</a></b> ·
  <b><a href="#architecture-and-technology">Architecture</a></b> ·
  <b><a href="#hardware">Hardware</a></b> ·
  <b><a href="#roadmap">Roadmap</a></b> ·
  <b><a href="#community">Community</a></b> ·
  <b><a href="#faq">FAQ</a></b>
</p>

---

## About CYB VI

**CYB VI** is a PC compatibility and platform-conversion project by **CYB STUDIO**. It runs a console-native 3D title on Windows PCs through Direct3D 12 by changing *how the runtime thinks* about memory, shaders and resources, not only by translating calls one at a time.

It is built on the **VIctory** runtime (GPL-3.0-or-later) and adds substantial independent engineering: the Sparse Memory Mirror, a memory governor, a streaming ledger, offline shader and asset conversion, ray-tracing planning, session telemetry and a dedicated launcher.

> **Measured on RTX 5060 Ti (13 December 2026):** native average ~28 FPS, peaks ~33 FPS; with DLSS frame generation 4x, 100–130 FPS presented. The engineering target is 60+ FPS native. Numbers are reported from CYB STUDIO engineering records and are expected to widen as community testing lands.

## CYB Launcher

<p align="center">
  <img src="assets/launcher-home.jpg" alt="CYB VI Launcher home screen" width="100%"><br>
  <sub>CYB VI Launcher — interface preview.</sub>
</p>

The **CYB VI Launcher** is the single front door to CYB VI on Windows. Version **0.7.2** is the live private-beta build.

- **Discord-gated beta** — a bot on the [official Discord](https://discord.gg/cybvi) hands the Beta Tester role from a self-service button.
- **Signed releases** — launcher updates and the engine release are signed; every download is hash- and signature-verified.
- **Device binding** — each permit is sealed to the player’s PC; stolen credentials cannot be used elsewhere. Two devices per account, staff can reset.
- **Engine at rest is encrypted** — the engine executable on disk is a DPAPI-sealed `.cyb` vault bound to the device, decrypted into a per-session folder at play time only.
- **Game discovery and self-repair** — finds and re-finds the player’s game folder, restores any damaged engine file from the signed package without a redownload.
- **Automatic preparation** — translates shaders and records pipeline recipes locally; live activity log with filters, search and export.
- **Auto-updates** — in-place with rollback; one setup handles install, upgrade and uninstall per user.

Launcher releases and announcements go to **[the Discord](https://discord.gg/cybvi)** first. See [docs/STATUS.md](docs/STATUS.md).

## MVI — multiplayer for GTA VI (CYB STUDIO original)

**MVI** is the first multiplayer platform for the Xbox Series title running on a PC compatibility layer. It is CYB STUDIO's own engineering, not adapted from any other project.

- **Server-authoritative world** — the server decides damage, death, respawn, seats and spawns; the client's game is replicated per PC.
- **Smooth remote players** — copies follow with p50 0.3–0.6 m distance from the true position, no placement jumps, headings in radians, falls prevented.
- **Shared damage and death** — a hit from one player is measured by the shooter's game and applied authoritatively; the victim dies on every screen and the server respawns him.
- **Passenger seating** — press F next to another player's car and sit in the free passenger seat; the driver stays at the wheel while he drives you around; press F again to get out.
- **Discord-native sign-in** — the launcher signs the player in with Discord; servers appear in-app.
- **Status:** MVI 0.16.13 live with engine 0.63.9 (beta channel, required). Published 13 December 2026. Tested on two PCs the same day.

Launcher and MVI app distribution go through **[discord.gg/cybvi](https://discord.gg/cybvi)**.

## How CYB VI compares

Each project in this space is a compatibility layer that runs an Xbox Series title on Windows. They share a public lineage (most descend from the VIctory runtime, GPL-3.0-or-later). CYB VI's engineering goals are stability, measured performance on mid-range hardware, correct upstream credits, and a real multiplayer platform.

| | Multiplayer | Measured FPS published | Upstream credits preserved | Installer / launcher | Open source |
|---|:---:|:---:|:---:|:---:|:---:|
| **CYB VI** (CYB STUDIO) | ✅ MVI 0.16.13 live on 2 PCs | ✅ 28–33 native, 100–130 DLSS FG 4x (RTX 5060 Ti) | ✅ Full NOTICE.md (10+ upstream projects, 40+ contributors) | ✅ Discord-gated signed launcher 0.7.2 | ✅ GPL-3.0-or-later |
| VIctory | ❌ | partial self-reports | ✅ (original) | ❌ | ✅ GPL-3.0 |
| VIctory-NVIDIA | ❌ | partial self-reports | ✅ (declared fork) | ❌ | ✅ GPL-3.0 |
| Darner | ❌ | 16–18 city on RTX 5070 (self-reported) | ✅ | ❌ | ✅ GPL-3.0 |
| DexNom (AMD) | ❌ | partial self-reports | ❌ no NOTICE | ❌ | ✅ GPL-3.0 |
| VODKA | ❌ | not reported | ❌ no NOTICE | ❌ | ✅ GPL-3.0 |
| Leonida | ❌ | not reported | n/a (different approach) | ❌ | ✅ |

*Sources: PortWatch VI's public tracker snapshot of 11 December 2026 and CYB STUDIO's own engineering records. Values marked "self-reported" come from upstream project READMEs.*

### What CYB VI adds that no other fork ships

- **MVI multiplayer** — server-authoritative world, shared damage/death/respawn, passenger seating, Discord-native sign-in.
- **Launcher 0.7.2** — Discord-gated private beta, signed releases, DPAPI-sealed engine at rest, auto-update with rollback.
- **Measured performance published with its evidence** — RTX 5060 Ti figures with the session and build identified.
- **NOTICE.md intact** — every upstream project and contributor named in the engine package.


## Engineering evidence

Figures come from CYB STUDIO's engineering records, with the kind of evidence stated for each.

| Result | Value | Evidence |
|---|---|---|
| In-game world rendering | The world renders on the development build | Live test sessions |
| Sparse Memory Mirror | Address-window memory in use **7.40 GiB → 1.31 GiB** (2.0 GiB of heaps) | Live session, 324 s, no device loss |
| Shader serving at run time | **3,265** shaders served from the offline library | Live session |
| Offline shader library | **25,702 of 25,985** console shader containers translated (98.9 %), each equal to a fresh translation, **0 mismatches** | Offline verification |
| Offline asset conversion | **9,866 of 9,875** asset records converted, each independently re-derived | Offline verification |
| Hardware capability query | RTX 5060 Ti: Shader Model 6.8, mesh shaders, binding tier 3, DXR 1.2 | Capability query |
| Automated test suites | memory 37 · streaming 4 · DXR planning 61 · platform 55 · settings 43 · launcher 44 | CPU tests |
| Synchronization models | 15,552 ring schedules and 40,320 publication cases checked exhaustively | CPU-only bounded checks |

More detail: [docs/EVIDENCE.md](docs/EVIDENCE.md).

## Architecture and technology

<p align="center">
  <img src="assets/architecture.png" alt="CYB VI architecture: offline preparation, CYB runtime layers, your PC" width="100%">
</p>

- **Sparse Memory Mirror** — the title sees large, flat address windows; physical memory is committed only for pages it actually asks for, and idle pages and empty pool heaps go back to the system.
- **Ahead-of-time asset conversion** — assets are converted once, offline, on the player's own PC and verified independently.
- **Offline shader and pipeline preparation** — console shader containers are translated to DXIL ahead of time, and a per-GPU warm-up prepares the driver's pipeline cache locally.
- **Native resource integration** — resources move onto driver-owned objects one evidenced family at a time, tracked by a ledger of pending, in-flight and finished work.
- **Intelligent memory management** — a governor driven by the GPU driver's own budget numbers, with eviction rules for CPU and GPU writes.
- **Performance engineering** — every behaviour change sits behind a named switch and is promoted to a default only after independent review.
- **Advanced rendering** — mesh-shader and geometry-shader paths, wave-size adaptation and a documented plan for native ray-tracing acceleration structures.
- **Passive telemetry** — frame-time percentiles, memory peaks and counters recorded per session.

## Hardware

| | |
|---|---|
| **Development machine** | NVIDIA GeForce RTX 5060 Ti (8 GB) · AMD Ryzen 5 7600 · 32 GB RAM · Windows 11 |
| **Objective** | Run on a wide range of Direct3D 12 GPUs from several vendors, and on PCs with much less memory than the development machine |

The Sparse Memory Mirror and the memory governor exist so that ordinary PCs are included. Compatibility is announced in [Discord](https://discord.gg/cybvi) as testing widens.

## Roadmap

1. **Frame time** — optimise CPU submission and write tracking toward the 60+ FPS target.
2. **Rendering** — complete shader coverage (geometry, mesh and 64-lane compute paths) and effects.
3. **Ownership and streaming** — promote title resource families to native ownership, one evidenced family at a time.
4. **Ray tracing** — native acceleration-structure building from the existing contract analysis.
5. **Hardware coverage** — more GPUs, CPUs and memory sizes.
6. **Community testing** — structured test rounds in Discord.
7. **CYB Launcher** — new phases: downloads and activity, discovery and repair, launch flow, support, automatic updates and an in-game performance overlay.

## Community

| | |
|---|---|
| **Discord** (primary) | **<https://discord.gg/cybvi>** — announcements, progress reports, testing, launcher access, support |
| **GitHub** | **<https://github.com/cyb-studio/CYB-VI>** — public documentation, evidence and updates |
| **PortWatch VI** | Private-build listing request: [portwatch-vi issue #406](https://github.com/4lwayz/portwatch-vi/issues/406) · [details](docs/PORTWATCH.md) |

## FAQ

<details>
<summary><b>How do I get the launcher?</b></summary>

Through the official [Discord](https://discord.gg/cybvi). Access is verified there, and every launcher release is announced there first.
</details>

<details>
<summary><b>Does CYB VI include the game?</b></summary>

No. CYB VI uses the player's own local game files. It does not distribute game files, keys or cracks and does not bypass any licensing.
</details>

<details>
<summary><b>Which title does it target?</b></summary>

Grand Theft Auto VI, Xbox Series package build 1.0.2.1. The name is used only to describe compatibility; CYB VI is not affiliated with its publisher.
</details>

<details>
<summary><b>What about source code and licensing?</b></summary>

The runtime is based on VIctory (GPL-3.0-or-later). Runtime source and licence notices come with the launcher release and can be opened from its About page. Upstream credit is in [CREDITS.md](CREDITS.md); details in [docs/LICENSING.md](docs/LICENSING.md).
</details>

<details>
<summary><b>What frame rate should I expect?</b></summary>

Native FPS measured on an RTX 5060 Ti on 13 December 2026: average ~28, peaks ~33. With DLSS frame generation 4x, 100–130 FPS presented. The 60+ FPS native figure is the engineering target; results on other hardware will be reported in [Discord](https://discord.gg/cybvi) as community testing lands.
</details>

<details>
<summary><b>Which GPUs are supported?</b></summary>

The objective is broad Direct3D 12 compatibility. The development machine uses an RTX 5060 Ti; new hardware results are announced in Discord.
</details>

<details>
<summary><b>How is CYB VI related to VIctory?</b></summary>

CYB VI's runtime is built on VIctory, and CYB STUDIO's work is independent engineering on top of it. See [CREDITS.md](CREDITS.md).
</details>

<details>
<summary><b>How can I help?</b></summary>

Join the **[Discord](https://discord.gg/cybvi)** for test rounds, hardware surveys and feedback. Please never share game files.
</details>

## Legal, credits and independence

- CYB VI is an **independent project**, **not affiliated with, endorsed or sponsored by Rockstar Games, Take-Two Interactive or Microsoft**. Trademarks belong to their owners and are used only to describe compatibility.
- No game files, keys, cracks, saves or logs are published here.
- Upstream attribution and licence obligations are preserved: [CREDITS.md](CREDITS.md), [docs/LICENSING.md](docs/LICENSING.md).
- Documentation text and branding © 2026 CYB STUDIO. This repository contains no code.

<p align="center">
  <br>
  <a href="https://discord.gg/cybvi"><img alt="Join the CYB STUDIO Discord" src="https://img.shields.io/badge/Join%20the%20CYB%20STUDIO%20Discord-fd6e93?style=for-the-badge&logo=discord&logoColor=white&labelColor=0b0915"></a>
  <a href="https://github.com/cyb-studio/CYB-VI"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-CYB--VI-9348c2?style=for-the-badge&logo=github&logoColor=white&labelColor=0b0915"></a>
  <br><sub>CYB VI — by CYB STUDIO</sub>
</p>
