# Quick Start

Get Boundline running quickly. Use this page for the fast path; use [Getting Started](Getting-Started) when you want the guided walkthrough.

## 1. Install

```bash
brew tap apply-the/boundline
brew install boundline
boundline doctor --install
```

## 2. Initialize

Go to your project folder and set up your preferred assistant package surface (for example `codex`, `claude`, `copilot`, `cursor`, or `gemini`). Cursor is a `copy-ready-assets` path and Gemini is a `manual-fallback` path, so do not expect richer package parity than those support modes declare:

```bash
boundline init --workspace . --assistant codex
```

## 3. Run Your First Goal

You do not need to manually run `start`, `capture`, and `plan` for a first bounded pass. Use the direct command:

```bash
boundline run --workspace . --goal "Add a README description of the login flow"
```

## 4. Check Status

```bash
boundline status --workspace .
```

If you need the deeper explanation path, follow with `boundline inspect --workspace .` and read any `inspect_context`, `inspect_council`, `inspect_timeline`, reasoning-profile, or delight-signal lines literally.

## What This Path Does

1. `init` creates the local `.boundline/` surface and any requested assistant package files.
2. `run --goal` opens the session, captures the goal, assembles bounded context, and executes the next credible action.
3. `status` shows the current session state, validation posture, and next command.

Next step: read the [Daily Operating Guide](Daily-Operating-Guide) when you want the full session-native loop and recovery flow.
