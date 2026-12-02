# Uriel Ayayi

Cybersecurity student at EFREI, in France. Togo before that.

I build tools I actually use, then a game when the tooling stops being interesting. Most of it stays in private repos: notes, paths, a half-finished game. Ask about any of them and I'll give you the tour.

**Looking for an alternance or an internship in cybersecurity.** France, or remote.

## Things I built

| Project | The problem it solves | Stack |
|---|---|---|
| **AEGIS** | Notes, QCMs, flashcards, exam practice and a throwaway Linux box for labs lived in five different apps. Now it's one local dashboard: drop a PDF, get a graded test, and the weak cards come back on their own. Course notes are encrypted at rest. | Next.js 16 · Prisma/SQLite · QEMU · DeepSeek |
| **Atlas** *(public)* | An agent burns tokens rediscovering a disk it could know. Atlas indexes the home directory into SQLite and answers five cheap questions under a hard token budget. Secrets denied by default, `.gitignore` respected. | Python · SQLite · MCP |
| **NERV** | A game session ends and nobody knows whether the laptop throttled. It samples CPU, GPU and RAM at 1 Hz, opens a session on sustained load, closes it when the machine calms down, then writes the report. Built to stay under 1% CPU while you play. | C# · .NET 10 · SQLite |
| **End Valley** | A 1v1 where you describe the move in your own words and an arbiter decides whether it lands. The model narrates and judges; a deterministic engine keeps it honest. LAN duel, or two players on one keyboard. | React · Node WS · DeepSeek |
| **BallFight** | Anime fights between pixel balls, rendered 9:16 for TikTok. Deterministic simulation, multi-process render, slow motion on the finisher. | Python · ffmpeg |

## On the bench

**PACT** — a turn-based strategy game against fifteen AI nations. Pax Historia bills credits because every move is a full-context LLM call. Here the model only proposes JSON orders. A deterministic engine owns the state, so a turn costs nothing. The spec is done, the build starts next.

## Upstream

13 pull requests merged into [**workless**](https://github.com/iruzen-dono/workless), a Laravel + Next.js workflow engine I don't own. Three are still open. Same pattern every time: read the file, find the actual cause, send the smallest patch that holds.

| Pull request | What it fixed |
|---|---|
| [#36](https://github.com/iruzen-dono/workless/pull/36) | Indexed the foreign keys and status columns the list queries scan |
| [#24](https://github.com/iruzen-dono/workless/pull/24) | Checked `step_type` against the runner registry before it reached the queue |
| [#23](https://github.com/iruzen-dono/workless/pull/23) | Clamped `per_page` to 1–100 across every paginated endpoint |
| [#37](https://github.com/iruzen-dono/workless/pull/37) | Validated cron and timezone, surfaced parse failures instead of a silent no-op |
| [#38](https://github.com/iruzen-dono/workless/pull/38) | One SMTP integration with two names, UI and resource |
| [#40](https://github.com/iruzen-dono/workless/pull/40) | Shipped Node in the backend image, so code steps could actually run |
| [#42](https://github.com/iruzen-dono/workless/pull/42) | Throttled the authenticated API and the writes that create work |
| [#46](https://github.com/iruzen-dono/workless/pull/46) | Published the execution pack as a JSON Schema |

Five more merged: pagination controls, French labels tied to their fields, a demo seed, the real route count in the docs, Dependabot kept current.

## Background

**EFREI** — Bachelor 3, cybersecurity. 2026 → now.
Before that, two years of networks and sysadmin at **Collège de Paris Supérieur** (2023 → 2025): VLANs, AD DS, DNS and DHCP relay, Nagios. A lab I build, break and rebuild.
**Bac C** — maths and physics (2023).

At EFREI I worked on CityLens, the DataCity project: local news for Villejuif, one map, live transport and air-quality data. A team project with a real deadline.

## Languages

French native · English B2–C1, fine for a code review.

## Contact

[atayiuriel014@gmail.com](mailto:atayiuriel014@gmail.com) · [GitHub](https://github.com/UnoriginalDude14)
