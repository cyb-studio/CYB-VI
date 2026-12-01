<p align="center">
  <img src="assets/banner.svg" alt="CYB VI by CYB STUDIO — Next-generation PC compatibility and platform conversion" width="100%">
</p>

<p align="center">
  <a href="https://discord.gg/MFzUYYh4UA"><img alt="Join the CYB STUDIO Discord" src="https://img.shields.io/badge/Discord-Join%20the%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>
  <img alt="Performance target" src="https://img.shields.io/badge/60%2B%20FPS-PERFORMANCE%20TARGET-00E5FF?style=for-the-badge&labelColor=0A1022">
  <img alt="Status" src="https://img.shields.io/badge/status-in%20active%20development-8B5CF6?style=for-the-badge&labelColor=0A1022">
</p>
<p align="center">
  <img alt="Launcher" src="https://img.shields.io/badge/launcher-not%20released-FFC24D?style=flat-square&labelColor=0A1022">
  <img alt="Playable" src="https://img.shields.io/badge/playable-not%20yet-E5484D?style=flat-square&labelColor=0A1022">
  <img alt="Source" src="https://img.shields.io/badge/source-private-555B6E?style=flat-square&labelColor=0A1022">
  <img alt="Runtime base" src="https://img.shields.io/badge/built%20on-VIctory%20(GPL--3.0--or--later)-4DE59A?style=flat-square&labelColor=0A1022">
  <img alt="Independent" src="https://img.shields.io/badge/independent%20project-not%20affiliated-2B3252?style=flat-square">
</p>

<p align="center">
  <a href="https://discord.gg/MFzUYYh4UA">
    <img src="assets/discord.svg" alt="Join the official CYB STUDIO Discord — discord.gg/MFzUYYh4UA" width="100%">
  </a>
</p>

<p align="center">
  <b><a href="#-current-status">Status</a></b> ·
  <b><a href="#-verified-engineering-evidence">Evidence</a></b> ·
  <b><a href="#-architecture-and-technology">Architecture</a></b> ·
  <b><a href="#-hardware-compatibility-objectives">Hardware</a></b> ·
  <b><a href="#-roadmap">Roadmap</a></b> ·
  <b><a href="#-cyb-launcher">Launcher</a></b> ·
  <b><a href="#-faq">FAQ</a></b> ·
  <b><a href="https://discord.gg/MFzUYYh4UA">Discord</a></b>
</p>

---

## What is CYB VI?

**CYB VI** is an ambitious PC compatibility and platform-conversion project by **CYB STUDIO**. It targets running a console-native 3D title on Windows PCs through Direct3D 12, by changing *how the runtime thinks* about memory, shaders and resources rather than only translating calls one at a time.

It is built on the **VIctory** runtime (GPL-3.0-or-later) and adds substantial independent engineering: a sparse memory architecture, offline conversion pipelines, a memory governor, a streaming ledger, a DXR contract analysis, and a dedicated launcher in development.

> **Independent project.** CYB VI is not affiliated with, endorsed by or sponsored by Rockstar Games, Take-Two Interactive or Microsoft. It does not include or distribute any game files. See [Legal](#-legal-credits-and-independence).

## 🎯 Performance target

<table>
<tr>
<td align="center" width="50%">

### `60+ FPS` — PERFORMANCE TARGET
This is the **goal** that drives the engineering. It is **not** a measured result and CYB STUDIO makes no release-date or performance promise.

</td>
<td align="center" width="50%">

### Honest current numbers
In owner-run test sessions the development build has rendered the in-game world at roughly **5 to 19 FPS** on one test PC, held back mainly by memory pressure and CPU-side submission cost. The gap to the target is known and is what the roadmap is about.

</td>
</tr>
</table>

## 📌 Current status

*Last updated: 2 December 2026. Evidence cut-off: CYB STUDIO internal development record of 1 December 2026 (Phase 16).*

| Question | Answer |
|---|---|
| Is it playable? | **No.** The in-game world renders in test sessions; stability, speed and some effects are not there yet. |
| Is there a public download? | **No.** No build, installer or launcher has been released. |
| Is the source public? | **No.** The engineering source is private. This repository is documentation, branding and public updates only. |
| Where do updates go first? | **[The official Discord](https://discord.gg/MFzUYYh4UA).** |
| Release date? | **None announced.** |

### How we label every feature

| Tier | Meaning |
|---|---|
| ✅ **Implemented** | Code exists in the development build. |
| 🧪 **Tested** | Checked in isolation: CPU tests, offline checks, or standalone GPU tests on synthetic data. Never proof of in-game correctness. |
| 🎮 **Observed in play** | Seen in a session the owner ran by hand on the development build. |
| 🗺️ **Planned** | Objective only. Nothing built yet. |

| Feature | ✅ | 🧪 | 🎮 | Notes |
|---|:-:|:-:|:-:|---|
| Sparse Memory Mirror | ✅ | ✅ | ✅ | Ran a 324 s owner session with no device loss; see evidence. The PC still ran short of physical memory in that session. |
| Memory governor (driver-reported budgets) | ✅ | ✅ | ✅ | Ran, but never reached its limit, so its refusal path is untried in play. |
| Offline shader translation and library | ✅ | ✅ | ✅ | Library served shaders in an owner session; 283 containers are still not served. |
| Ahead-of-time asset conversion | ✅ | ✅ | — | Run-time substitution is disabled until it is proven safe. |
| Streaming and ownership ledger | ✅ | ✅ | — | No title resource family has been promoted to native ownership yet. |
| Local pipeline warm-up tool | ✅ | ✅ | — | Offline pipeline objects are not built yet. |
| Phase 16 performance changes (five switches) | ✅ | ✅ | — | Awaiting the next owner session. No frame-time gain is claimed. |
| Ray-tracing (DXR) native structures | — | 🧪 analysis | — | 0 native structures built. 🗺️ |
| CYB Launcher | ✅ early | ✅ | — | Not released. |
| Broad GPU / CPU / RAM compatibility | — | — | — | 🗺️ Only one machine tested. |

## 🔬 Verified engineering evidence

Every figure below comes from CYB STUDIO's own internal engineering records (build identity, unit and denominator stated). The records themselves are not public; evidence can be shared privately with trackers on request. Offline and synthetic results are listed separately from in-play results on purpose.

### In owner-run sessions (hand-played on the development build)

| Result | Value | Context |
|---|---|---|
| Sparse Memory Mirror, address-window memory in use | **7.40 GiB → 1.31 GiB** (2.0 GiB of heaps) | Phase 15 build `196ac9d7`, one 324 s session; no window forced linear, no refusal, no device loss |
| Shaders served from the offline library | **3,265 served, 5 misses** | Phase 09 build, one session; a miss means a shader that was not converted |
| World rendering | **Rendered**, ≈ **19 FPS** in active windows | Phase 08 build, two sessions (S2, S3); S3 ended on commit exhaustion |
| Gameplay frame rate, latest build tested | **5.4 FPS** | Phase 15 build; PC paging to disk with < 0.5 GiB RAM free from 80 s on |
| Dead memory found and removed in the next build | **5.0 GiB** (75,610 buffers) | Found in the same session; **the effect of the fix in play is not yet measured** |

### Offline and synthetic (not gameplay)

| Result | Value | Unit / denominator |
|---|---|---|
| Console shader containers translated | **25,702 of 25,985** (98.9 %) | Containers; each equal to a fresh translation, 0 mismatches |
| Shader containers not yet served | **283** | 195 geometry-shader, 71 mesh-shader past a host output limit, 9 needing 64-lane waves, 5 descriptor-as-data, 3 without a native program |
| Assets converted offline | **9,866 of 9,875** records | 9 unresolved, 1 excluded; each independently re-derived |
| Hardware capability query | RTX 5060 Ti: Shader Model 6.8, mesh shaders, binding tier 3, DXR 1.2 | One adapter, capability only |
| Automated CPU test suites for CYB-owned components | 37 memory, 4 streaming, 61 DXR planning, 55 platform, 43 settings, 44 launcher | Test counts as recorded in the Phase 05B and Phase 06 reports |
| Synchronization models checked exhaustively | 15,552 ring schedules, 40,320 publication cases | CPU-only bounded checks of CYB-owned models |

> An isolated pass is never proof of in-game correctness. Details and limits: [docs/STATUS.md](docs/STATUS.md).

## 🧠 Architecture and technology

<p align="center">
  <img src="assets/architecture.svg" alt="CYB VI architecture: offline preparation, CYB runtime layers, Windows PC target" width="100%">
</p>

- **Sparse Memory Mirror** — the title sees large, flat address windows; physical memory is committed only for pages it actually asks for. Idle pages and empty pool heaps go back to the system. This is the core idea that cut address-window memory use from 7.40 GiB to 1.31 GiB in a real session.
- **Ahead-of-time asset conversion** — textures and other assets are converted once, offline, on the player's own PC into PC-native forms and verified independently, so conversion cost is paid before play rather than during it.
- **Offline shader and pipeline preparation** — console shader containers are translated to DXIL ahead of time into a library keyed to the translator, and a per-GPU warm-up step prepares the driver's pipeline cache locally.
- **Native resource integration** — moving resources from "emulated memory" to native driver-owned objects one *evidenced* family at a time, with a ledger that tracks pending, in-flight and finished work.
- **Intelligent memory management** — a governor that reads the driver's own memory budget, plus eviction rules for CPU and GPU writes.
- **Performance optimization** — every behaviour change lives behind a named switch and is promoted to default only after independent review and an owner-run session.
- **Advanced rendering** — mesh-shader and geometry-shader paths, wave-size adaptation, and a documented plan for native ray-tracing acceleration structures.
- **Universal hardware objective** — design choices are made to widen, not narrow, the range of PCs that can run it. This is an objective, not a claim.

## 🖥️ Hardware compatibility objectives

| | |
|---|---|
| **Tested today** | One machine: NVIDIA GeForce RTX 5060 Ti (8 GB), AMD Ryzen 5 7600, 32 GB RAM, Windows 11 |
| **Objective** | Run on a wide range of Direct3D 12 GPUs from several vendors, and on PCs with far less memory than the development machine |
| **Not claimed** | No GPU, CPU, RAM or OS is "supported" yet. Compatibility is announced only after testing. |

Memory is the first constraint being attacked: the Sparse Memory Mirror and the governor exist precisely so that ordinary PCs are not shut out.

## 🗺️ Roadmap

No dates. Order reflects dependency, not a schedule.

1. **Stop the PC from running out of memory** — validate the Phase 16 changes in an owner session; measure free RAM, commit and frame time.
2. **Frame-time work** — rank the CPU submission and write-tracking stages once the PC no longer pages; then card memory policy.
3. **Rendering completeness** — shaders not served yet (geometry, over-limit mesh, 64-lane compute), then effects that are missing or black.
4. **Ownership and streaming** — promote the first title resource family to native ownership with evidence.
5. **Ray tracing** — native acceleration-structure building from the existing contract analysis.
6. **Stability** — repeated clean sessions as the bar before anything is shown to testers.
7. **Community testing** — a controlled test group announced in Discord, then broader hardware coverage.
8. **CYB Launcher** — public release only after the build is stable and the licensing steps below are complete.

## 🚀 CYB Launcher

| | |
|---|---|
| **Availability** | **Not released.** Do not trust any download that claims to be CYB VI. |
| **Status** | Contract v1 and session tooling are in development; the launcher plans a session without starting the game. |
| **What it will do** | Convert your own files locally, prepare shaders and pipelines for your GPU, set up isolated data and cache folders, and start the game with the right settings. |
| **Where it will be announced** | **[Discord](https://discord.gg/MFzUYYh4UA)** first. |

## 🤝 Community and tracking

- **Discord (official, primary):** **<https://discord.gg/MFzUYYh4UA>** — news, progress, test calls, support.
- **PortWatch VI:** a private-build listing request is open ([issue #406](https://github.com/4lwayz/portwatch-vi/issues/406), awaiting review; [details](docs/PORTWATCH.md)). The engineering source is not public, so CYB VI does not claim a public ranking.
- **Testing:** there is no public test build. Test opportunities will be announced in Discord.

## ❓ FAQ

<details>
<summary><b>Is CYB VI playable right now?</b></summary>

No. The development build renders the in-game world in test sessions, but frame rate, memory use and several effects are not at a playable level. We will say so here and in Discord when that changes.
</details>

<details>
<summary><b>Will it reach 60+ FPS?</b></summary>

60+ FPS is the target, and the engineering work is shaped around it. It is a goal, not a promise or a measured result. Current measured numbers are in the evidence section.
</details>

<details>
<summary><b>Where can I download it?</b></summary>

Nowhere yet. There is no public build and no launcher release. Be wary of any site that offers one.
</details>

<details>
<summary><b>Which title does it target?</b></summary>

Grand Theft Auto VI, Xbox Series package build 1.0.2.1. The name is used only to describe compatibility goals; CYB VI is not affiliated with its publisher.
</details>

<details>
<summary><b>Does CYB VI include the game?</b></summary>

No. CYB VI never ships game files, keys or cracks, and it does not bypass any licensing. The project's design is that each person supplies their own lawfully obtained files.
</details>

<details>
<summary><b>Is the source code public?</b></summary>

Not at this time. This repository is documentation only. Before any build derived from GPL-covered code is distributed, CYB STUDIO will establish and satisfy the corresponding-source and licence requirements. See [docs/LICENSING.md](docs/LICENSING.md).
</details>

<details>
<summary><b>Which GPUs and PCs will it support?</b></summary>

The objective is broad Direct3D 12 compatibility. Today only one machine (RTX 5060 Ti) has been tested, so no support list exists yet.
</details>

<details>
<summary><b>How is CYB VI related to VIctory?</b></summary>

CYB VI's runtime is built on VIctory (GPL-3.0-or-later). CYB STUDIO's additions are independent engineering on top. Upstream credit is in [CREDITS.md](CREDITS.md).
</details>

<details>
<summary><b>How can I help?</b></summary>

Join the **[Discord](https://discord.gg/MFzUYYh4UA)**. That is where test calls, hardware surveys and feedback happen. Please do not send or post game files.
</details>

## ⚖️ Legal, credits and independence

- CYB VI is an **independent project**. It is **not affiliated with, endorsed or sponsored by Rockstar Games, Take-Two Interactive or Microsoft**. All trademarks belong to their owners and are used only to describe compatibility goals.
- No game files, keys, cracks, saves or logs are published here. Please do not post any in issues or in the community.
- Upstream attribution and licence obligations are preserved: [CREDITS.md](CREDITS.md), [docs/LICENSING.md](docs/LICENSING.md).
- The text and branding of this repository © 2026 CYB STUDIO, all rights reserved. There is no code in this repository.

<p align="center">
  <br>
  <a href="https://discord.gg/MFzUYYh4UA"><img alt="Join the CYB STUDIO Discord" src="https://img.shields.io/badge/Join%20the%20CYB%20STUDIO%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>
  <br><sub>CYB VI — by CYB STUDIO</sub>
</p>
