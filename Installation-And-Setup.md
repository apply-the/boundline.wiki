# Installation And Setup

Boundline setup has three layers: CLI installation, workspace initialization, and optional assistant command packages.

## CLI Installation

Use a release channel when you want the supported product path:

```bash
brew tap apply-the/boundline
brew install boundline
boundline doctor --install
```

`boundline doctor --install` verifies the installed Boundline executable, the supported Canon companion target for the current release line, and the local pairing state. It does not provision a separate Python or Node runtime.

```powershell
winget install ApplyThe.Boundline
boundline doctor --install
```

Use source install for local development, unreleased validation, or when release channels are unavailable:

```bash
git clone https://github.com/apply-the/boundline.git
cd boundline
cargo install --path .
boundline doctor --install
```

## Workspace Initialization

Workspace setup is local to the repository you operate on:

```bash
boundline doctor --workspace <workspace>
boundline init --workspace <workspace>
```

Use `init` when you want Boundline to create local state and optional setup surfaces. Depending on flags, it can write:

- `.boundline/config.toml`
- `.boundline/session.json` during active sessions
- `.boundline/traces/`
- `.boundline/checkpoints/`
- assistant package folders such as `.codex-plugin/` or `.claude-plugin/`
- generated docs when `--export-docs` is requested

Initialize with a specific assistant package:

```bash
boundline init --workspace . --assistant codex
```

Initialize with Canon defaults when governed delivery is expected:

```bash
boundline init \
  --workspace . \
  --canon-mode-selection auto-confirm \
  --risk medium \
  --zone engineering \
  --owner platform \
  --assistant codex
```

## Global Assistant Package Setup

Global bootstrap packages are user-scoped and available before a workspace has been initialized, when the host supports them:

```bash
boundline assistant install --host codex --scope user
boundline assistant install --host claude --scope user
boundline assistant install --host cursor --scope user
```

Global commands are intentionally limited. They cover bootstrap and readiness tasks such as `/boundline:init`, `/boundline:doctor`, `/boundline:help`, `/boundline:status`, and `/boundline:continue`.

Copilot and Gemini may use documented fallback paths rather than universal global plugin installation, depending on host support.

## Repository-Local Assistant Setup

Repository-local packages are generated into a workspace by `boundline init --assistant <host>`.

```bash
boundline init --workspace . --assistant claude
boundline init --workspace . --assistant codex
boundline init --workspace . --assistant cursor
boundline init --workspace . --assistant copilot
```

Typical package folders:

- Claude Code: `.claude-plugin/`
- Codex: `.codex-plugin/`
- Cursor: `.cursor-plugin/`
- Copilot prompt environments: `.copilot-prompts/` plus `.github/prompts/`

The CLI remains authoritative even when commands are exposed through a chat host.

## Provider And Host Assumptions

Boundline can define routes for planning, implementation, verification, and review slots, but it does not make a provider magically available. Before relying on assistant routes, confirm:

- the host can run local shell commands or can receive pasted CLI JSON
- provider authentication is complete
- the selected runtime and model are available in that host
- the workspace has `.boundline/` state when using repo-local commands
- chat history is not being treated as authoritative session state

When in doubt, run:

```bash
boundline config show --workspace . --scope effective
boundline status --workspace . --json
```

## Troubleshooting Setup Failures

Use the reported command from `doctor` or `status` first. Common setup failures:

- install diagnostics report a blocked companion state
- workspace is not writable
- assistant package exists but host has not registered it
- route points at an unavailable runtime
- `.boundline/session.json` does not exist yet
- global bootstrap command is being used where repo-local runtime command is required

See [Troubleshooting](Troubleshooting) for recovery paths.
