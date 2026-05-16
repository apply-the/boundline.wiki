# Quick Start ⚡

Get Boundline up and running in less than 2 minutes.

## 1. Install

```bash
brew install apply-the/boundline/boundline
```

## 2. Initialize

Go to your project folder and set up your preferred assistant (e.g., `codex`, `claude`, `copilot`, `gemini`):

```bash
boundline init --workspace . --assistant codex
```

## 3. Run Your First Goal

You don't need to manually start, capture, and plan. Use the all-in-one command:

```bash
boundline run --workspace . --goal "Add a README description of the login flow"
```

## 4. Check Status

```bash
boundline status --workspace .
```

---

### What just happened?
1. **Initialize:** Boundline created a `.boundline/` folder to track your session.
2. **Run with Goal:** Boundline automatically started a session, captured your goal, assembled the necessary context, and generated a plan.
3. **Execution:** It executed the changes and verified them using local guardians.

**Next Step:** Read the [Daily Operating Guide](Daily-Operating-Guide) to learn how to handle complex tasks and recovery.
