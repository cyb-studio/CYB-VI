# CYB VI on PortWatch VI

This page is the public record of CYB VI's tracking request to [PortWatch VI](https://portwatch-vi.xyz/) ([repository](https://github.com/4lwayz/portwatch-vi)). It is written to fit PortWatch's own rules: evidence-based scoring, no download links, no game files, self-reported claims labelled as such.

## Submission

- Issue: <https://github.com/4lwayz/portwatch-vi/issues/406> (opened 2 December 2026)
- Status: **open, awaiting maintainer review.** No listing, score or rank has been granted.

## Request

| Field | Value |
|---|---|
| Project name | **CYB VI** |
| Developer | **CYB STUDIO** |
| Public documentation repository | <https://github.com/cyb-studio/CYB-VI> |
| Official Discord | <https://discord.gg/MFzUYYh4UA> |
| Project type | **Private build.** The engineering source is not public. |
| Based on | VIctory (GPL-3.0-or-later); see [CREDITS.md](../CREDITS.md) |
| Requested tracking | Private-build tracking only (listed, unranked) |
| Ranking | **Not requested.** CYB STUDIO understands that PortWatch ranks public code only. |
| Community testing | **Not available yet.** No build is approved for distribution. |

## Status, stated plainly

- In owner-run sessions, the development build has rendered the in-game world, at about 19 FPS in active windows (Phase 08 build) and 5.4 FPS in the latest tested gameplay session (Phase 15 build, PC out of physical memory).
- Not playable. No stable session longer than about 5 minutes. No story progress claimed.
- Evidence is self-reported. No public recording yet; one will be linked in this file when available.
- Target: 60+ FPS. Not a measured result.

Full tables, units and uncertainty: [STATUS.md](STATUS.md).

## Supported engineering achievements

1. Sparse Memory Mirror: address-window memory in use 7.40 GiB → 1.31 GiB in one 324 s owner session, no device loss.
2. Offline shader library: 25,702 of 25,985 console shader containers translated, each equal to a fresh translation; 3,265 served and 5 missed in one owner session.
3. Offline asset conversion: 9,866 of 9,875 records, independently re-derived.
4. Memory governor on driver-reported budgets; streaming and ownership ledger; exhaustively checked CYB-owned synchronization models (CPU only).
5. Launcher contract v1 and session tooling in development (not released).

## Credits and ancestry

CYB VI's runtime is derived from VIctory and its contributors. Attribution and GPL obligations are preserved; see [CREDITS.md](../CREDITS.md) and [LICENSING.md](LICENSING.md).

## Requirements for later leaderboard participation

CYB STUDIO understands the following would be needed to move from private-build tracking to ranking, and will pursue them only when ready:

1. **Public source**, released under the applicable GPL terms (a decision for CYB STUDIO, not yet made), or an approved testable build under PortWatch's Lab process.
2. Public evidence for each milestone: a recording or stream of the real title on the build, plus a frame-time log.
3. Community testing under the Lab protocol (1440p upscaled to 4K, no frame generation), with reports from independent testers.

CYB STUDIO will not post download links or game files, will not submit evidence it cannot reproduce, and will not alter tracker data.

## Contact

Official Discord: <https://discord.gg/MFzUYYh4UA>
