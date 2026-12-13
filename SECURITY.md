# Security

## Reporting a vulnerability

Please report security issues privately via the **CYB STUDIO Discord** (<https://discord.gg/cybvi>): open a DM to any staff member or post in `#support` with "security" in the title. Do not file public GitHub issues for unpatched vulnerabilities.

Please include: the component (engine, launcher, MVI server, MVI client/agent, Discord bot), the version, a reproduction, and the impact. You will get an acknowledgement within 72 hours.

## Scope

- CYB VI engine (binary and source)
- MVI server, client, agent, link, bot
- Launcher (the signed CYB VI Launcher)
- Services (<https://mvi-services-production.up.railway.app/>)

## Out of scope

- The underlying game files; CYB VI does not distribute or protect them.
- Any third-party mods loaded into the engine from the user's own `mods\` folder.

## Disclosure timeline

- Day 0: report received, acknowledged.
- Day 7: triage and severity classified.
- Day 14 to 90: patch landed in a release depending on complexity.
- Day 90: public disclosure if the reporter agrees. Earlier disclosure is possible for low-impact issues.

## Credit

Reporters are credited in the engine's `NOTICE.md` under "Security reports" unless they request anonymity.
