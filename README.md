# Lucid Terminal

**Website:** https://garebear99.github.io/lucid-terminal/ · **Download:** [Lucid Terminal v1.1.0](https://github.com/GareBear99/lucid-terminal/releases/tag/v1.1.0) · **Sponsor:** https://github.com/sponsors/GareBear99

Lucid Terminal, LuciferAI built in. A local-first terminal with its own anchored surfaces — Synth, AI Chat, and LuciferAI — a plain terminal when LuciferAI is off, and opt-in add-ons that are never preinstalled.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)](https://www.typescriptlang.org/)
[![Electron](https://img.shields.io/badge/Electron-Latest-purple)](https://www.electronjs.org/)

## Screenshots

### Terminal
![Lucid Terminal](docs/images/lucid-terminal-main.jpg)
*Terminal with History, DEFCON 3, FixNet status line, blood drop in the prompt bar, and the Sentinel face button. Current development build, November 2026.*

### Profiles
![Lucid Terminal profiles](docs/images/lucid-terminal-profiles.jpg)
*Profile picker: Default first, created profiles, and Guest Access.*

## Status: release vs. current development

- **Released:** [v1.1.0](https://github.com/GareBear99/lucid-terminal/releases/tag/v1.1.0), 2026-11-09 — macOS (Intel and Apple Silicon), Linux AppImage, and Linux .deb downloads.
- **Current development (`master`):** 63 commits past the v1.1.0 tag, 561 files changed, about 123,655 insertions. Source and Electron files grew from 260 at the tag to 468 on `master`. This work is not in a packaged release yet; `package.json` still reads 1.1.0.
- **Sentinel:** dormant. It stays dormant until it is deliberately woken; nothing in the release or on `master` claims otherwise.

### Landed on `master` since v1.1.0

- Split panes with stable pane homes, split/unsplit, equalize, detach/resnap, and tab/split sweeps.
- Editor depth: Monaco inline completions, tree-sitter structure, TypeScript language server contract, command palette, fuzzy finder, git gutter and git panel, find-and-replace, checkpoints with Keep/Reject, workspace persistence.
- Agent surfaces: driving-agent picker, agent loop with file index, verify loop with edit contract, pattern completions learned from the user's own code, Copilot client and picker.
- FixNet: Pages publish channel, pull-only sync, verified SP grant, genesis root, live-measured offline status instead of a fixed percentage.
- Session persistence, local index, GPU terminal, command palette, crash capture with a Crash log tab, renderer-crash guards.
- Profiles and security: per-profile command history and SP buckets, guest session-only history, logout rules, Security tab, Authenticator label sync, Stripe connect in Settings > Security.
- Updates: Settings > Updates tab, startup alert, per-profile do-not-show-again.
- SPSC tick stream with counts by construction and per-producer refusal visibility; Memory tab in Settings.
- NCO toolbar section and NCO view.
- Web search for the driving intelligence through the browser tab; right-click Paste panel; main window opens on the primary display.

## The anchored surfaces

In order: **Synth > AI Chat > LuciferAI**. Persona, MCP, gh-ai, and Android are opt-in add-ons, none preinstalled.

### Synth

The synth is not a musical synthesizer. It is the Proto-Synth Grid Engine shell — Iteration 10 matrix synth v67, a wireframe globe with an eye at its centre, blueprint-gated and empty in `WAIT_BLUEPRINT` until a blueprint mounts. The Iteration 11 Neural Synth sits mounted in the eye — planner, critic, repair, memory, routes, receipts, archive, runtime — as the embodiment mount for LuciferAI and the Sentinel. A vessel, not an instrument.

### AI Chat

AI Chat is its own surface, separate from the terminal. It has nothing to do with terminal execution; mundane asks cost 0 SP.

### LuciferAI

LuciferAI is built in, driven by LLMBuilder, which works without a mount. Two mounts exist: the brain GGUF sidecar, and the synth embodiment above.

### Blood drop

The blood drop is a silencer, not an off switch. Silenced means greyed, visible, and clickable while the runtime and ticks keep running. It disappears only when LuciferAI is turned off in Settings — then Lucid is a plain terminal with zero residue. The bubbles are the blood drop: one toggle, never two.

### DEFCON 3

DEFCON 3 always, until the revamp just before the Creator Build. Non-devmode matches a clean terminal layout; devmode opens the multitask zone with the terminal above and LuciferAI below. The main screen is splashscreen misty black.

## Install and run

Download the packaged build from the [v1.1.0 release](https://github.com/GareBear99/lucid-terminal/releases/tag/v1.1.0), or run current development from source:

```bash
git clone https://github.com/GareBear99/lucid-terminal.git
cd lucid-terminal
npm install
npm run dev
```

Build a production package with the platform scripts in `package.json` (for example `npm run build` on macOS). The live branch is `master`.

## Documentation

- Website: https://garebear99.github.io/lucid-terminal/
- Command reference: [docs/COMMANDS.md](docs/COMMANDS.md)
- Releases: https://github.com/GareBear99/lucid-terminal/releases

## License

MIT. See [LICENSE](LICENSE).
