# CYB VI — engineering evidence

*Updated 2 December 2026. Source: CYB STUDIO engineering records through 1 December 2026. Figures are published by CYB STUDIO; the underlying records are internal and can be shared privately with trackers on request.*

## Evidence classes

| Class | Meaning |
|---|---|
| **Live session** | Observed in a session started by hand on the development build |
| **Offline verification** | Parsing, translation, hashing and comparisons run on the CPU with offline inputs |
| **CPU tests** | Automated tests of CYB-owned components with synthetic inputs |
| **Capability query** | One read-only query of the GPU's capabilities |

## Results

| Area | Result | Unit and denominator | Class | Build / scope |
|---|---|---|---|---|
| World rendering | In-game world renders | — | Live session | Phase 08 build and later |
| Sparse Memory Mirror | 7.40 → 1.31 GiB address-window memory in use, with 2.0 GiB of heaps | GiB of window memory; one 324 s session, no device loss | Live session | Phase 15 build `196ac9d7` |
| Offline shader library at run time | 3,265 shaders served | Shaders served in one session | Live session | Phase 09 build |
| Offline shader library | 25,702 of 25,985 containers translated (98.9 %); 0 mismatches against a fresh translation | Console shader containers | Offline verification | Library profile `nvidia-portable-heap` |
| Offline asset conversion | 9,866 of 9,875 records converted, each independently re-derived | Asset records | Offline verification | Package build 1.0.2.1 |
| GPU capabilities | RTX 5060 Ti: Shader Model 6.8, mesh shader tier 1, binding tier 3, wave size 32, DXR 1.2 | One adapter | Capability query | — |
| Memory and streaming ledger | 37 memory and 4 streaming tests | Tests | CPU tests | — |
| DXR planning | 61 tests; 22 contract items established | Tests; items | CPU tests | — |
| Platform requirements | 55 tests | Tests | CPU tests | — |
| Settings tooling | 43 tests; 36 title-evidenced settings | Tests; settings | CPU tests | — |
| Launcher contract | 44 tests | Tests | CPU tests | — |
| Synchronization models | 15,552 ring schedules and 40,320 publication cases | Cases checked exhaustively | CPU tests | CYB-owned models |

## Development machine

NVIDIA GeForce RTX 5060 Ti (8 GB) · AMD Ryzen 5 7600 · 32 GB RAM · Windows 11.

## Performance target

**60+ FPS** is the target. It is a goal and is not presented as a measured result.

## Notes

- Results from isolated tests are never presented as in-game correctness.
- Questions about a figure: ask in the [Discord](https://discord.gg/MFzUYYh4UA).
