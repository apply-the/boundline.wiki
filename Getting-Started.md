# Getting Started

This page gets you from no local Boundline run to one inspected bounded session. [Quick Start](Quick-Start) is the fast path; this page is the guided walkthrough.

## 1. Install Or Build Boundline

Use the release channel that matches your machine when available:

```bash
brew tap apply-the/boundline
brew install boundline
```

On Windows, use the published winget package when the release manifest is available:

```powershell
winget install ApplyThe.Boundline
```

For source validation or unreleased branches:

```bash
git clone https://github.com/apply-the/boundline.git
cd boundline
cargo install --path .
```

## 2. Verify The Install

Run the install diagnostic command before changing a workspace:

```bash
boundline doctor --install
```

Read the grouped output literally. The important fields are:

- `boundline_version`: the CLI version you are actually running.
- `supported_canon_version`: the Canon compatibility target for this Boundline release.
- `companion_state`: whether the local Canon pairing is ready, already satisfied, blocked, or repair-needed.
- `actions`: the next command or repair step Boundline recommends.

Do not start a workspace run until install diagnostics are ready or you have consciously accepted the reported limitation.

## 3. Verify Or Initialize A Workspace

From the target repository:

```bash
cd <workspace>
boundline doctor --workspace .
```

Initialize only when you want Boundline to write workspace-local state, route defaults, assistant packages, or setup metadata:

```bash
boundline init --workspace . --assistant codex
```

The workspace-local state lives under `.boundline/`. The active session state is `.boundline/session.json`.

Host support modes stay explicit in `0.63.0`: Claude, Codex, and Copilot keep
repo-local full command-pack parity after init; Cursor remains a
`copy-ready-assets` path; Gemini remains a `manual-fallback` CLI-first path.

## 4. Run One Minimal Local Session

Use the explicit session-native flow when you want to review the plan before execution:

```bash
boundline start --workspace .
boundline capture --workspace . --goal "Fix the failing add test"
boundline plan --workspace .
boundline plan --workspace . --confirm
boundline run --workspace .
boundline status --workspace .
boundline inspect --workspace .
```

Plain English version:

- `start` opens the session.
- `capture` records the goal or brief.
- `plan` proposes bounded work from evidence.
- `plan --confirm` approves that proposal.
- `run` executes the next bounded action.
- `status` shows the current state and next command.
- `inspect` shows trace and evidence details.

## 5. Check That Setup Worked

After the first run, verify:

```bash
boundline status --workspace .
boundline inspect --workspace .
```

Look for:

- a clear `session_status`
- a `next_command` or terminal state
- trace location
- reasoning-profile disclosure or fallback lines when stronger challenge is active
- inspect closure lines such as `inspect_context`, `inspect_council`, or `inspect_timeline`
- delight usefulness lines such as `time_to_first_useful_answer_ms` when the session has already produced a useful answer
- context credibility
- changed files and validation status when the run performed work
- guardian findings or degradations, if guardians ran

If planning stops for weak context, narrow the goal or provide a brief:

```bash
boundline capture --workspace . --goal "Fix login timeout in src/auth/session.rs" --brief docs/incident-notes.md
boundline plan --workspace .
```

## Next Pages

- [Daily Operating Guide](Daily-Operating-Guide) for the command loop.
- [Installation And Setup](Installation-And-Setup) for setup variants.
- [Troubleshooting](Troubleshooting) when diagnostics, planning, or provider setup fails.
