> Part of the [TizWildin Entertainment HUB](https://garebear99.github.io/TizWildinEntertainmentHUB/) ecosystem.
>
> [Lucid Terminal](https://garebear99.github.io/lucid-terminal/) · [Gatorrent](https://garebear99.github.io/Gatorrent/) · [FreeEQ8](https://github.com/GareBear99/FreeEQ8) · [ADMENSION](https://garebear99.github.io/ADMENSION/) · [VALLIS](https://garebear99.github.io/VALLIS/)
>
> **SoundCloud:** [TizWildin on SoundCloud](https://soundcloud.com/tizwildin)
> **Awesome Audio:** [awesome-audio-plugins-dev](https://github.com/GareBear99/awesome-audio-plugins-dev)
> **Voxel Audio:** [Voxel_Audio](https://github.com/GareBear99/Voxel_Audio)

<div align="center">

# Lucid Terminal

**LLMBuilder is the driving intelligence. LuciferAI is a toggleable overlay.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)](https://www.typescriptlang.org/)
[![Electron](https://img.shields.io/badge/Electron-Latest-purple)](https://www.electronjs.org/)
[![Stars](https://img.shields.io/github/stars/GareBear99/lucid-terminal?style=flat&label=Stars&color=eab308)](https://github.com/GareBear99/lucid-terminal)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?style=flat&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/GareBear99)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-ff5e5b?style=flat&logo=ko-fi&logoColor=white)](https://ko-fi.com/luciferai)

**Website:** https://garebear99.github.io/lucid-terminal/ · **Download:** [Lucid Terminal v1.1.0](https://github.com/GareBear99/lucid-terminal/releases/tag/v1.1.0) · **All releases:** https://github.com/GareBear99/lucid-terminal/releases

</div>

Lucid Terminal is a local-first terminal. **LLMBuilder is the driving intelligence** and runs in the **terminal Agent mode windows**, one and the same with the terminal — it is not the synth. **LuciferAI is a separate toggleable intelligence overlay** that gets **its own synth later** and has **nothing to do with the terminal or LLMBuilder**: turn it off and Lucid is a plain terminal with zero residue, Agent mode unaffected. Anchored surfaces are Synth, AI Chat, and LuciferAI; opt-in add-ons are never preinstalled.

## Current status

| | |
|---|---|
| **Product** | Lucid Terminal — local-first terminal; LLMBuilder driving intelligence in Agent mode; LuciferAI toggleable overlay |
| **Released** | [v1.1.0](https://github.com/GareBear99/lucid-terminal/releases/tag/v1.1.0), 2026-11-09 — macOS (Intel and Apple Silicon), Linux AppImage, Linux .deb |
| **Development** | `master`, 63 commits past v1.1.0, not yet packaged; `package.json` still reads 1.1.0 |
| **License** | MIT |
| **Sentinel** | Dormant, until deliberately woken |
| **CI** | Tests workflow currently failing on `master` (same failure since November) — stated honestly, fix in progress |
| **Next release gate** | No new release packaged until all features are in and tested and the temp verification flow is heavily checked |

## Screenshots

### Terminal + AI Chat
![Lucid Terminal terminal and AI Chat](docs/images/lucid-terminal-ai-chat.jpg)
*Terminal and AI Chat together, full window: a real conversation beside the shell at DEFCON 3, chat on its own surface. No cursor.*

### Settings
![Lucid Terminal Settings](docs/images/lucid-terminal-settings.jpg)
*Settings full window: Appearance themes and every settings section. Real panel, no cursor.*

### Synth
![Lucid Terminal synth mounted](docs/images/lucid-terminal-synth.jpg)
*Synth full window with Lucifer the Sentinel mounted: Proto-Synth shell, wireframe globe, Neural Synth mounted in the glowing eye. Not a musical synthesizer, and no AI chat on the synth. No cursor.*

### Profiles
![Lucid Terminal profiles](docs/images/lucid-terminal-profiles.jpg)
*Profile picker: Default first, created profiles, and Guest Access.*

## Landed on master since v1.1.0

- Split panes with stable pane homes, split/unsplit, equalize, detach/resnap, tab/split sweeps.
- Editor depth: Monaco inline completions, tree-sitter structure, TypeScript language server contract, command palette, fuzzy finder, git gutter and git panel, find-and-replace, checkpoints with Keep/Reject, workspace persistence.
- Agent surfaces: driving-agent picker, agent loop with file index, verify loop with edit contract, pattern completions learned from the user's own code, Copilot client and picker.
- FixNet: Pages publish channel, pull-only sync, verified SP grant, genesis root, live-measured offline status instead of a fixed percentage.
- Session persistence, local index, GPU terminal, crash capture with Crash log tab, renderer-crash guards.
- Profiles and security: per-profile command history and SP buckets, guest session-only history, logout rules, Security tab, Authenticator label sync, Stripe connect in Settings > Security.
- Updates: Settings > Updates tab, startup alert, per-profile do-not-show-again.
- SPSC tick stream with counts by construction and per-producer refusal visibility; Memory tab in Settings.
- NCO toolbar section and NCO view.
- Web search for the driving intelligence through the browser tab; right-click Paste panel; main window opens on the primary display.

## The anchored surfaces

In order: **Synth > AI Chat > LuciferAI**. Persona, MCP, gh-ai, and Android are opt-in add-ons, none preinstalled. These surfaces are separate from the driving intelligence: **LLMBuilder runs in the terminal Agent mode windows**, and LuciferAI is a toggleable overlay with nothing to do with the terminal or LLMBuilder.

### Synth

The synth is not a musical synthesizer. It is the Proto-Synth Grid Engine shell — Iteration 10 matrix synth v67, a wireframe globe with an eye at its centre, blueprint-gated and empty in `WAIT_BLUEPRINT` until a blueprint mounts. The Iteration 11 Neural Synth sits mounted in the eye. The synth is on the LuciferAI overlay side: **LuciferAI gets its own synth later**, separate from the terminal. It is **not LLMBuilder** — the driving intelligence runs in terminal Agent mode, never in the synth. A vessel, not an instrument. AI Chat is its own separate surface.

### AI Chat

AI Chat is its own surface, separate from the terminal. It has nothing to do with terminal execution; mundane asks cost 0 SP.

### LLMBuilder — the driving intelligence

LLMBuilder is the driving intelligence. It runs in the terminal Agent mode windows, one and the same with the terminal: the agent requests a tool and the driving intelligence allows that pass. It is not the synth, and it is not LuciferAI. Turning LuciferAI off does not touch Agent mode.

### LuciferAI

LuciferAI is a toggleable intelligence overlay. It does not drive the terminal, it is not driven by LLMBuilder, and it has nothing to do with the terminal or LLMBuilder. It gets its own synth later — which is why the synth belongs to the overlay side, not to the terminal and not to the driving intelligence.

### Blood drop

The blood drop is a silencer, not an off switch. Silenced means greyed, visible, and clickable while the runtime and ticks keep running. It disappears only when LuciferAI is turned off in Settings — then Lucid is a plain terminal with zero residue. The bubbles are the blood drop: one toggle, never two.

### DEFCON 3

DEFCON 3 always, until the revamp just before the Creator Build. Non-devmode matches a clean terminal layout; devmode opens the multitask zone with the terminal above and LuciferAI below. The main screen is splashscreen misty black.

## Later

- LuciferAI's own synth, as the overlay's separate embodiment, later.
- Premium accounts: blood grid theme, living golems, marker collectibles tab unlocked in summons (first markers replace homunculi briefly or permanently, mouse-facing toggle like homunculi eyes).
- User-to-user widget marketplace, Discord-like, inside Lucid.

## Install and run

Download the packaged build from the [v1.1.0 release](https://github.com/GareBear99/lucid-terminal/releases/tag/v1.1.0), or run current development from source:

```bash
git clone https://github.com/GareBear99/lucid-terminal.git
cd lucid-terminal
npm install
npm run dev
```

Build a production package with the platform scripts in `package.json` (for example `npm run build` on macOS). The live branch is `master`, not `main`.

## Documentation

- Website: https://garebear99.github.io/lucid-terminal/
- Docs index: [docs/README.md](docs/README.md)
- Command reference: [docs/COMMANDS.md](docs/COMMANDS.md)
- Architecture: [ARCHITECTURE.md](ARCHITECTURE.md)
- Known issues: [KNOWN_ISSUES.md](KNOWN_ISSUES.md)
- Changelog: [CHANGELOG.md](CHANGELOG.md)
- Releases: https://github.com/GareBear99/lucid-terminal/releases

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Security reports: [SECURITY.md](SECURITY.md).

## Support

- GitHub Sponsors: https://github.com/sponsors/GareBear99
- Ko-fi: https://ko-fi.com/luciferai

## License

MIT. See [LICENSE](LICENSE).
