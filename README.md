# Flux Producer

**The control center for modern live broadcasting.**

Flux Producer is a local-first desktop application for radio-style media playout, show automation and live video production. It is the software foundation for a future dedicated touchscreen broadcasting appliance (Flux One).

## Product direction

Start with independent live talk shows, radio-style digital broadcasters and small sports production teams. The first product must work on ordinary computers with existing broadcast hardware. Do not build custom hardware, cloud streaming infrastructure, or a full radio station traffic system before proving the core workflow.

## First milestone — v0.1: digital cart machine

Build a real, installable desktop application that works without OBS, an account or an internet connection after installation.

- Import MP3 and WAV audio from the local filesystem; copy it into a managed library, never modify the source.
- Store persistent metadata: unique cart number, title, category, duration and file location.
- Search and filter media; edit metadata; report missing or unsupported files clearly.
- Create a customizable, color-coded quick-cart wall with assignable keyboard shortcuts.
- Play, pause, resume, stop and seek; show elapsed and remaining time and a playback progress indicator.
- Provide independent main and auxiliary playback lanes (auxiliary for music beds or effects), each with gain, stop and mute; include a global stop-all control.
- Create, reorder, save and reload a rundown with audio and manual LIVE events.
- Support AUTO (advance when playback actually completes) and MANUAL (wait for operator) transitions; LIVE events always wait for operator.
- Show current and next items and total remaining scheduled media duration.
- Record local as-played history with timestamps, cart identifiers and outcome (completed, stopped or failed). Export CSV.
- Preserve the library, rundown, cart assignments and settings across restarts. On restart, never unexpectedly resume on-air playback.
- Prevent overlapping instances of a main cart and accidental double advancement; never report failed or interrupted playback as completed.

### Out of scope for v0.1

OBS integration, camera switching, multistreaming, native iPad app, cloud sync, login, advertising billing, AI, hardware manufacture, unattended 24/7 terrestrial radio, EAS, guaranteed gapless playback and independent hardware output routing. The first release is a supervised prototype, not broadcast-certified automation.

## Architecture (initial decisions)

- Tauri 2 desktop shell, React + TypeScript + Vite interface.
- Rust backend for file management, SQLite persistence and authoritative transport/queue commands.
- Start with a local native playback engine (evaluate Rodio or another maintained Rust audio library); validate decoder, device compatibility, stop/seek and completion reporting with a small proof of concept before locking the dependency.
- SQLite schema and managed media directory under the OS application data directory.
- Separate playback, rundown, media library and UI modules. Keep playback and scheduling state out of component-local timers; use engine events for authoritative transitions. Use monotonic timing for durations.
- Make the production integration an adapter boundary. OBS WebSocket 5 is the first planned external integration; the core cart machine must not depend on it.
- No Vercel or Supabase requirement for the first release. No secrets or media files in git.
- Target macOS first for hardware testing, keep Windows compatibility in the design. Linux/appliance support is a later milestone.

## Acceptance tests for v0.1

1. Launch the app and import several actual MP3/WAV files; invalid files are rejected without crashing.
2. Assign an intro, three ads, a rejoin and music bed to carts. Trigger carts and adjust levels.
3. Run a rundown: intro → LIVE → three spots → rejoin → LIVE. Verify manual holds and automatic transitions, with no duplicate playback.
4. Play an auxiliary bed under a main cart and stop each independently; stop-all silences both.
5. Seek, pause and resume. Missing files and audio errors stop safely and visibly; no false completion.
6. Close and reopen; library, assignments and rundown persist, but nothing plays automatically.
7. Run at least one supervised 60-minute rehearsal with Wi-Fi off; check logs, memory use and audible playback.
8. Export the as-played log and compare it with actual test playback.
9. Confirm UI controls and hotkeys remain responsive; never label a control or feature functional if it is only mocked.

## Roadmap

| Milestone | Deliverable |
| --- | --- |
| 0.1 | Local cart machine and supervised audio rundown |
| 0.2 | Reusable show clocks, commercial blocks, hard/soft timing, segue/fades, output selection and audition |
| 0.3 | OBS connection, scenes, streaming/recording status, and one-button break/rejoin sequences |
| 0.4 | Video previews, graphics, production workspace and device integrations |
| 0.5 | Authenticated local-network tablet control; production continues if controller disconnects |
| 0.6 | Dedicated touchscreen mini-PC prototype, supervised field tests |
| 1.0 | Supported commercial software after reliability and licensing review |
| 2.0 | Purpose-built Flux One appliance, contingent on validated demand and engineering |

## Development

This repository currently contains the product specification and development instructions. It does not yet contain a runnable application.

Begin with the instructions in [AGENTS.md](AGENTS.md). Build and test a minimal native playback proof of concept, then implement the first milestone in small reviewable commits. Document platform prerequisites, exact build/run commands and known limitations once the application scaffold exists.

## Safety and reliability

Use private/off-air rehearsals before real broadcasts. Make stop-all and a manual fallback obvious. Do not expose local control ports or stream credentials in the first release. Later, review all dependency licenses, codec redistribution, hardware compliance and operational requirements before commercial distribution.
