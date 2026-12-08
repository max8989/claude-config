---
name: plan-to-goal-prompt
description: >-
  Generates a copy-paste-ready `/goal` multi-agent orchestrator execution prompt from
  an existing implementation plan and task breakdown (`tasks/plan.md`, `tasks/todo.md`,
  or project plan docs). Use right after creating or updating a plan when the user asks
  for a `/goal` prompt, orchestrator prompt, or multi-agent execution prompt to run
  phases autonomously with parallel worktree subagents, independent review, and
  automated/runtime verification.
---

# Plan to `/goal` Orchestrator Prompt

Turn any written implementation plan + task list into a self-contained, copy-paste-ready `/goal` prompt for a fresh Antigravity session that runs parallel Build subagents, a read-only Reviewer subagent, integration tests, and live runtime verification across every phase until all checkpoints pass.

## Workflow

### Step 1: Inspect the Plan and Repo Context (Do Not Guess)

Read before generating:
1. The active plan document and task list (e.g., `tasks/plan.md` + `tasks/todo.md`, or the plan files just created in the conversation such as `design/*/PLAN.md` + `TODO.md`).
2. Repo rules (`CLAUDE.md`, `AGENTS.md`, `~/.claude/CLAUDE.md`) for branch rules, protected paths, and verification requirements.
3. Package/build files (`package.json`, `Makefile`, `pyproject.toml`, `scripts/*`) to extract exact **real** typecheck, test, build, and pre-flight commands — never invent commands or file paths.
4. The active skill catalog to verify exact skill names and prefixes.

### Step 2: Select Only Relevant, Installed Skills

Separate skills by their exact invocation name:

- **`agent-skills:` plugin skills** (always keep the `agent-skills:` prefix):
  - Always useful for multi-phase builds: `agent-skills:incremental-implementation`, `agent-skills:code-review-and-quality`, `agent-skills:git-workflow-and-versioning`, `agent-skills:debugging-and-error-recovery`
  - Include when applicable:
    - Logic, parsers, schedulers, state, or API contracts → `agent-skills:test-driven-development`
    - High-risk phases (auth, migrations, routing/state rewrites, security) → `agent-skills:doubt-driven-development`
    - Frontend/UI changes → `agent-skills:frontend-ui-engineering`, `agent-skills:browser-testing-with-devtools`
    - Accessibility audits → `agent-skills:accessibility-engineering`
    - Security-sensitive work → `agent-skills:security-and-hardening`
    - Perf work → `agent-skills:performance-optimization`
- **Standalone / repo-local skills** (no `agent-skills:` prefix):
  - Include only the ones relevant to the plan's stack (e.g., `ui-ux-pro-max`, `ionic-react`, `capacitor-native-feel`, `capacitor-keyboard`, `safe-area-handling`, `gestures`, `expo-*`, `aws-*`, etc.).

Never list skills that are irrelevant to the plan or not installed.

### Step 3: Extract Execution Structure from the Plan

Pull these concrete details directly from the plan/todo files:
- **Phase range:** e.g., `Phases 0–6` or `Phases U1–U6`
- **Branch & worktree convention:** working branch (never `main`), worktree pattern (e.g., `work/<phase>-<lane>`), and any protected files (e.g., unrelated `tasks/plan.md`)
- **Disjoint parallel lanes & Hotspot files:** max 2–3 parallel Build subagents per phase; name hotspot files that only one lane may touch
- **High-risk & TDD targets:** call out the exact task IDs where `agent-skills:test-driven-development` or `agent-skills:doubt-driven-development` applies
- **Verification stack:**
  - Static & unit tests (exact commands from the repo)
  - Live UI / runtime verification matched to the project:
    - Web UI → Chrome DevTools MCP (`agent-skills:browser-testing-with-devtools`), light/dark, viewports, console/network errors
    - Capacitor / Mobile → iOS Simulator / Android Emulator build + Maestro YAML flows + Light/Dark visual screenshot comparison against design mockups
    - Backend / CLI → integration tests, health checks, or dry runs

### Step 4: Assemble the `/goal` Prompt

Read [references/template.md](./references/template.md) and fill every section concretely from Steps 1–3.

Ensure the generated prompt enforces these non-negotiable guardrails:
1. Starts with `/goal ` on line 1 so the user can paste it directly into a new session.
2. Enforces branch isolation (never touch `main` or deploy without explicit approval) and preserves any unrelated plan files.
3. Requires Context7 (`resolve-library-id` → `query-docs`) before introducing or changing third-party SDK/API/CLI specifics.
4. Enforces auth hygiene (never ask for or store passwords/2FA/OTP codes; pause for the user to sign in directly in browser/simulator when needed).
5. Loops cleanly through **Build (parallel worktrees) → Read-only Review → Integrate & Test → Live Verification → Checkpoint Update** for every phase, fixing failures before advancing.
6. Ends with a concrete **Final Gate** (full regression suite, live UI/runtime check, doc/tracker update, concise walkthrough).

### Step 5: Deliver & Optionally Sync to the Plan

1. Return the complete `/goal` prompt inside a single fenced `markdown` block so it can be copied in one click.
2. If the plan document has a `Master Orchestrator Prompt` section (or the user asks to save it), offer to sync it into the plan file — or update it directly when requested.

## Verification Checklist

Before outputting the prompt, confirm:
- [ ] Line 1 starts with `/goal `
- [ ] Every file path, phase ID, test command, and script named in the prompt actually exists in the repo
- [ ] Every `agent-skills` plugin skill uses the `agent-skills:` prefix; standalone/repo skills do not
- [ ] Parallel lanes respect the Hotspot Rule (no shared files across parallel lanes)
- [ ] Verification includes both automated tests and real runtime/UI checks appropriate to the project
- [ ] Auth hygiene, branch safety, and Context7 rules are explicitly included
