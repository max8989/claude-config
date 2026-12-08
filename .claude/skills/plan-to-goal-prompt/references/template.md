# `/goal` Orchestrator Prompt Template

Fill every `<placeholder>` with verified values from the plan and repository. Omit sections that do not apply (for example, omit mobile simulator steps for a web-only project).

```markdown
/goal Execute the <Plan Title> end-to-end across <Phase Range>, using parallel subagents on isolated git worktrees, independent code review, automated tests, and real runtime verification.

## Required Reading First
Read these files before taking any action:
1. `CLAUDE.md` and `~/.claude/CLAUDE.md` (and `AGENTS.md` if present)
2. `<path/to/plan.md>` and `<path/to/todo.md>`
3. <Design specs / architecture docs, if any>
4. Skills:
   - Engineering disciplines: `agent-skills:incremental-implementation`, `agent-skills:code-review-and-quality`, `agent-skills:git-workflow-and-versioning`, `agent-skills:debugging-and-error-recovery` <+ relevant: `agent-skills:test-driven-development`, `agent-skills:doubt-driven-development`, `agent-skills:frontend-ui-engineering`, `agent-skills:accessibility-engineering`, `agent-skills:browser-testing-with-devtools`, `agent-skills:security-and-hardening`, `agent-skills:performance-optimization`>
   - Domain / platform skills: <only relevant installed standalone/repo skills, e.g. `ui-ux-pro-max`, `ionic-react`, `capacitor-native-feel`>

## Non-Negotiable Ground Rules
- Work strictly on branch `<working-branch>` (use isolated git worktrees `<prefix>/<phase>-<lane>` for parallel build lanes). Never touch `main`, never deploy, and never overwrite unrelated plan files.
- Call Context7 (`resolve-library-id` → `query-docs`) before introducing or changing any third-party SDK, framework, CLI, or test-runner API.
- Preserve existing invariants: <key invariants from the plan, e.g. scheduling/offline semantics, backwards-compatible APIs, deep links>.
- Never ask for or store passwords, tokens, or OTP/2FA codes. If a browser or simulator needs sign-in, pause and ask the user to sign in directly.

## Pre-Flight Check
<Run repo environment check script or verify git branch, toolchain, and booted simulator/services. If any check fails, stop and report the exact fix.>

## Autonomous Multi-Agent Loop (Repeat for <Phase Range>)
For EACH phase `<phase-id>` in `<path/to/todo.md>`:

1. **Parallel Build Subagents (2–3 max, disjoint file ownership):**
   - Launch one subagent per lane defined in `<path/to/plan.md>` using isolated git worktrees (`<prefix>/<phase>-<lane>`).
   - Strictly enforce the Hotspot Rule (no two parallel lanes in the same phase edit the same file).
   - Each build subagent must follow `agent-skills:incremental-implementation`, `agent-skills:git-workflow-and-versioning`, <plus UI/platform skills>, use `agent-skills:test-driven-development` on <logic/state/API task IDs>, and use `agent-skills:debugging-and-error-recovery` on failures.
   - Each lane must pass `<focused typecheck & unit test commands>` before reporting back.

2. **Independent Code & Spec Reviewer Subagent (read-only):**
   - Follow `agent-skills:code-review-and-quality` (and `agent-skills:doubt-driven-development` on high-risk phases: <phase IDs>) to audit every lane branch against `<plan/design docs>`, acceptance criteria, security/accessibility/performance rules, and zero regressions.
   - If high or medium findings exist, message the Build subagent to fix them and re-review until approved.

3. **Integrate & Test:**
   - Merge approved lane branches into `<working-branch>`, remove merged worktrees, and run the full `<typecheck + test + build commands>`.

4. **Live Runtime Verification Subagent:**
   - <Project-specific live check: e.g., Web UI via Chrome DevTools MCP (`agent-skills:browser-testing-with-devtools`) across viewports & light/dark checking console/network; or iOS Simulator/Android Emulator build + Maestro flows + Light/Dark screenshots compared against design mockups; or API/CLI end-to-end check.>
   - Record evidence in `<verify report path or phase notes>`. If any visual, behavioral, or E2E assertion fails, spawn a Build fix subagent (`agent-skills:debugging-and-error-recovery`) and re-verify until the checkpoint passes 100%.

5. **Checkpoint Update:**
   - Check off completed tasks and phase checkpoints in `<path/to/todo.md>`, commit cleanly on `<working-branch>`, and proceed immediately to the next phase.

## Final Gate
- Full test, typecheck, and build suites pass with zero regressions.
- End-to-end runtime / UI verification passes across all target viewports, themes, and environments.
- Update any tracking table in `<plan/orchestrator doc>` and present a concise final walkthrough with verification evidence and test counts.
```
