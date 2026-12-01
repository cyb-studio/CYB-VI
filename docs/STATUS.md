# CYB VI — status and evidence notes

*Updated 2 December 2026. Evidence cut-off: CYB STUDIO internal development record of 1 December 2026 (Phase 16).*

This page states what the evidence is, what it is not, and how uncertain it is. The underlying records are internal and are not published; CYB STUDIO can share them privately with a tracker on request.

## Milestone ladder

Using the common "exe runs → first frame → world → playable" ladder:

| Milestone | Status | Basis |
|---|---|---|
| Runtime starts on the development build | Reached | Owner-run sessions on several builds |
| World rendered | Reached, intermittently | Owner sessions S2 and S3 (Phase 08 build): world rendered, ≈ 19 FPS in active windows. The first session (Phase 07A build) showed a black world with stalls. |
| Sustained session | **Not reached** | Sessions end in 2 to 6 minutes: commit exhaustion, device removal or out-of-memory. Longest recent: 324 s, closed by the owner (no device loss). |
| Playable | **No** | — |
| Story progress | **None claimed** | — |

Evidence is **self-reported** by CYB STUDIO. No public recording exists yet; a recording will be linked here and in Discord when one is available.

## Measured performance (all self-reported, one test PC)

| Build | Where | Result | Unit | Uncertainty |
|---|---|---|---|---|
| Phase 08 (7385b905) | Owner sessions S2, S3 | ≈ 19 | FPS, active windows | Single machine; warm cache; approximate |
| Phase 15 (196ac9d7) | Owner session 20261201-211550 | 5.4 | FPS, gameplay | PC was paging (< 0.5 GiB RAM free from 80 s on), so the figure reflects memory pressure, not the engine's ceiling |
| Phase 16 | — | **not measured** | — | Built and tested in isolation; no owner session yet |

**Target: 60+ FPS. This is a goal. It is not a measured value and no release date is implied.**

## What each evidence class means

- **Observed in play** — an owner-run session on the development build. CYB engineering does not run the game itself; sessions are started by hand by the owner.
- **Offline / static** — parsing, translation, hashing and comparisons on the CPU with offline inputs. Not gameplay evidence.
- **Isolated tests** — CPU tests and standalone GPU tests with synthetic data and CYB-owned test shaders. Not gameplay evidence.
- **Hardware query** — one capability query on the RTX 5060 Ti; not a compatibility result.

## Known gaps (not hidden)

| Gap | Size |
|---|---|
| Shader containers not served | 283 of 25,985: 195 geometry-shader, 71 mesh-shader past a host output limit, 9 needing 64-lane waves, 5 descriptor-as-data, 3 without a native program |
| Native ray-tracing structures | 0 built |
| Title resource families promoted to native ownership | 0 |
| Offline pipeline objects | 0 built |
| Asset records unresolved | 9 of 9,875 (1 more excluded) |
| Hardware tested | 1 GPU, 1 CPU, 1 RAM configuration |
| Release blockers | The internal pre-release gate still reads "not ready for public gameplay" |

## Not claimed

CYB VI does not claim: playability, any stable frame rate, support for any hardware beyond the tested machine, a release date, or that isolated test results transfer to gameplay.
