---
name: rc-gh-fix-issues
description: |
  RedClaw wrapper around the generic /gh-fix-issues workflow: autonomous
  GitHub-issue processing (triage the in-scope open issues, fix them by group
  in throwaway git worktrees with one end review per group, verify, FF-merge
  to master, auto-clean, close with a commit reference). Accepts the same
  scope forms as gh-fix-issues including group batches like (12, 15), (7).
  Parameterized with the RedClaw project profile below (bun/cargo setup and
  gates, isolation ports, fastembed quirk, conventions). Issue
  labels, Ready, and approval policy come from the RedClaw repo's
  docs/github-issues.md (see Profile: issues). Wraps /gh-fix-issues and takes
  precedence over it inside the RedClaw repo.
  TRIGGER when the operator wants to start fixing open GitHub issues
  in the RedClaw repo: says "fix issues" / "work the issues" / "process the
  issue backlog", invokes /rc-gh-fix-issues, or names this skill.
argument-hint: "Optional: scope — label, issue list, and/or group batches like (12, 15), (7); plus run details; default all open"
---

# /rc-gh-fix-issues: RedClaw Issue Processing (wrapper)

This skill is a thin wrapper: load the generic **`gh-fix-issues`** skill (by name, via the Skill tool) and run its workflow exactly as written, with the PROJECT PROFILE below as the profile its §0 requires. All rules, hard rules, contracts, and section numbers are the generic skill's; nothing here overrides them. Forward the invocation arguments (scope, review-policy/cap overrides) to it unchanged.

**Issue policy** is not redefined here. It lives in the RedClaw repo at **`docs/github-issues.md`**. Read that file at run start before triaging or mutating issues. The Profile: issues block below is a short operational summary only; when it and `docs/github-issues.md` diverge, **`docs/github-issues.md` wins**.

**Relay rule (restated from the generic §0):** every subagent prompt that carries relayed generic section text (§2A, §2B, §3) MUST also carry the FULL profile block below — a "Profile:" pointer without the block silently strips the project rules.

---

## RedClaw Project Profile

### Profile: identity
- Project: RedClaw. Main branch: `master`. Worktree root: `/home/username/redclaw-worktrees` (matches the global sibling convention).

### Profile: worktree setup
- Web UI work: `cd <worktree>/redclaw-web-ui && bun install` (no `node_modules` otherwise).
- Rust work: the build needs both gitignored `redclaw-web-ui/dist/` (`redclaw-web` `rust_embed`) and `redclaw-web-ui/dist-plugins/` (several crates `include_str!` its `*/index.html`). Run `(cd redclaw-web-ui && bun install && bun run build)` in the worktree, or, when the branch does not touch the web UI, copy both folders from the main checkout. No other placeholders are needed; never create `redclaw/plugins/*`. See `docs/testing.md` "Fresh Worktree Setup".
- For integration tests that hit the DB, point the fastembed cache at the shared host cache (symlink) if the path is needed.

### Profile: understanding
- `docs/ARCHITECTURE.md` is the source of truth for product design — exhaust it before treating a design question as open.
- **`docs/github-issues.md`** is the source of truth for GitHub issue workflow: Ready definition, label meanings, approval signals, filing, and agent mutation rules. Read it at run start before inventing label or triage policy. When this profile and `docs/github-issues.md` diverge, **`docs/github-issues.md` wins**.

### Profile: issues
- **Contract:** **`docs/github-issues.md`**. Do not invent parallel label rules. Read it at run start; relay its Ready/approval rules to the triage and driver subagents (inline the relevant bullets, or require them to read the file).
- **Ready** (fix only these unless the operator overrides): open + `approved` + not `needs-info`.
  - Default list when no issue number / label / group batch is given: Ready only
    (`gh issue list --state open --label approved --search '-label:needs-info'`).
  - A named issue or group-batch id still must be Ready unless the operator explicitly overrides.
- **`needs-info`:** blocked handoff (same as generic skill); strip on close.
- **`known-open`:** parking lot when filing deferred / unapproved follow-up work. Remove when applying `approved`. Do not leave both `known-open` and `approved` on the same issue.
- **Approval:** trusted write-access body/comment/label per `docs/github-issues.md`. If approval is only in body/comment, normalize by adding `approved` and clearing `known-open` / `deferred` / `idea`. The `auto-fix` bar (file time, or unblock retrofit) is the only agent path to `approved` without a trusted signal (see Follow-ups).
- **Follow-ups:** file per the generic skill's follow-up classification (its §2 step 7 and the §2A "Auto-fix bar (default)" block, which owns the authoritative bar text). This repo uses that default bar without override; `docs/github-issues.md` points to it.

### Profile: code conventions
- Tabs; terse comments.

### Profile: tests
- Web: `bun test`, tests in `tests/` (outside `src/`).
- Rust: integration tests under `tests/`.

### Profile: verify gates
- Web: `bun run lint` (0), `bunx tsc -b` (0), `bun run test` (pass), `bun run build` (0).
- Rust: `cargo build -p <crate>` (zero warnings; warnings are blockers), then run the touched tests against an ISOLATED stack (Profile: isolation).

### Profile: commit
- The `.fastembed_cache` symlink created during setup must stay OUT of the commit — stage only the source and test files you changed.

### Profile: isolation
- Live instances to avoid: containers matching `redclaw-test-*` or `redclaw-*`; default DB ports Postgres `55550` / Qdrant gRPC `55551`, plus their web ports.
- Your own isolated stack: DIFFERENT ports (e.g. `55560`/`55561`).

### Profile: build discipline
- One `cargo` invocation at a time. A full-suite SIGTERM (signal 15) is contention, not a regression; re-run that test in isolation first.

### Profile: review panel
One panel for both second opinions and adversarial reviews (the generic §2B panel uses this same roster from cycle 1 — no separate all-Grok screen):

- **Panel** (three independent runs): **claude** (Claude Opus, effort `high`), **codex** (GPT Astra, effort `low`), and **codex** (GPT Sol, effort `high`). Resolve each name to a concrete `--model` id via `/drive-external-agent`.
- **Second opinions** — one independent pass on a question, disposition, or proposed approach: dispatch the panel once.
- **Adversarial reviews** — whenever the review loop runs at all (non-trivial issues): dispatch the same panel every cycle. MINIMUM two cycles — an empty fix-list on cycle 1 does NOT exit the loop; the earliest clean exit is an empty fix-list on cycle 2 or later. The simple/complex cycle caps (3/5) still apply on top.
- **Stalled-loop unblocker** — if the loop stalls past three cycles (fix-list not shrinking, or the same findings resurfacing), the driver runs ONE extra cycle with a single reviewer instead of the panel: **claude** (Claude Fable, effort `low`), briefed on the stall (the recurring findings, what was tried) and asked to adjudicate a way forward. Its verdict is the tie-breaker: exit clean if it clears the disputed findings, `blocked` if it upholds a serious one. This round is EXEMPT from the cycle caps and runs at most once per review loop.
- **Unresolved divergence at the cap** — if the caps are exhausted (including any Fable round) and reviewers still significantly diverge on the remaining findings, the divergence itself is SERIOUS regardless of the findings' class: return `blocked: unresolved review divergence`, do NOT commit. Disagreement that survives a tie-breaker means the change's correctness is genuinely uncertain — it goes to the operator, never merges quietly. The issue comment must give each disputed finding and each reviewer's position; since main may not read review findings, the driver writes that summary to `<scratch>/issue-N/divergence.md` and returns the path with its `blocked` line, and main posts it verbatim (`gh issue comment N --body-file <path>`). UNDISPUTED trivial-class leftovers at the cap still follow the generic rule.
