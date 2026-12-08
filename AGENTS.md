# Flux Producer — development instructions

Read README.md first. It is the product scope and acceptance criteria. The priority is actual reliable audio playback, not a polished mockup.

## First implementation sequence

1. Scaffold a Tauri 2 + Vite + React + TypeScript application with a Rust backend. Add platform-specific setup instructions and pin dependencies in lockfiles. Keep the app buildable at each milestone.
2. Prove native audio playback with real local MP3 and WAV files, independent main/aux lanes, stop and completion notifications. Verify the engine can be driven from Tauri commands without blocking the UI. If the chosen library cannot meet the needs, document and revise the choice.
3. Add SQLite migrations and an app-data media directory. Import via native file picker; validate files, copy atomically, derive duration from actual media, handle duplicate cart IDs and errors. Do not store personal media in git.
4. Build the media library, cart wall, transport and rundown. Persist settings and emit authoritative backend playback events, including track ID and playback instance ID, to prevent stale events from advancing the rundown.
5. Add as-played history, CSV export, restart behavior, and visible errors. Run automated tests and manual playback checks.
6. Only after the first milestone works, consider OBS integration.

## UX

Desktop-first, dark neutral broadcast console, readable labels and high contrast. Provide a prominent Now Playing panel, Next item, transport, editable log, quick-cart wall, and obvious stop-all. Keep primary controls visible at typical laptop resolution. Avoid unnecessary dashboards, decorative metrics, animations and modals during playback. Use accessible controls and keyboard navigation. Prevent hotkeys from firing while typing in input fields.

## Engineering rules

- Keep persistent data local. No backend service or account required.
- Use a single source of truth for transport and rundown state, and serialize state-changing commands.
- Distinguish normal completion from interruption, failure, pause and manual stop. Automatic advance only on a matching normal completion event. Never silently skip a failed ad; hold and alert the operator.
- LIVE items never auto-advance; explicit operator action is required. Starting an auxiliary cart must not affect the rundown.
- Start in an idle/stopped state after relaunch; do not resume on-air playback without explicit operator action.
- Validate file paths and IPC parameters. Limit desktop permissions; do not grant arbitrary shell or filesystem access to web content. Do not log credentials.
- Add unit tests for the queue state machine, stale or duplicate completion events, manual holds, stop-all, missing files and restart behavior. Add integration tests where feasible. Hardware/audio listening checks must be identified as manual if they cannot run in CI.
- Run frontend type checks, tests and build; run Rust formatting, tests and checks when the toolchain is available. Report any failed or unrun checks truthfully.
- Avoid introducing cloud services, streaming keys, AI, or a production OBS connection in v0.1.
- Do not claim a working desktop build if only the browser frontend was tested.

## Deliverables

A working source tree, reproducible local development steps for macOS and Windows, a clear list of supported audio formats and limitations, a manual rehearsal checklist, and test results. Keep changes in a reviewable branch or pull request. Do not publish installers or use real broadcast credentials without the owner's approval.
