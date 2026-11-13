---
name: rc-dictate-issues
description: |
  RedClaw wrapper around the generic /gh-dictate-issues intake: the operator
  dictates one or more problems; the agent researches all of them, groups
  them into GitHub issues, reviews each group (questions, pushback, optional
  second-opinion panel), and files each as `approved` under the RedClaw
  issue policy in docs/github-issues.md. Does not implement fixes.
  Wraps /gh-dictate-issues and takes precedence over it inside the RedClaw
  repo. TRIGGER when working in the RedClaw repo and the operator wants to
  dictate, capture, or file issues: says "dictate issues", "file this
  issue", "I am seeing this bug", invokes /rc-dictate-issues, or names this
  skill. Do not trigger for /rc-gh-fix-issues (implement) or
  /gh-unblock-issues (backlog authorize).
argument-hint: "Optional: first dictated issue; otherwise wait for dictation"
---

# /rc-dictate-issues: RedClaw Issue Dictation (wrapper)

This skill is a thin wrapper: load the generic **`gh-dictate-issues`** skill (by name, via the Skill tool) and run its loop exactly as written, with the PROJECT PROFILE below as the profile its §0 requires. All rules and steps are the generic skill's; nothing here overrides them. Every profile field is supplied, so skip the generic search and the baseline offer. Still print the resolved profile once before intake.

**Issue policy** is not redefined here. It lives in the RedClaw repo at **`docs/github-issues.md`**. Read that file at run start. When this wrapper and that file diverge, **`docs/github-issues.md` wins**.

Stop if this checkout is not RedClaw (`docs/github-issues.md` missing).

---

## RedClaw Project Profile

### Profile: issue policy
- `docs/github-issues.md`. Gate: **present** (Ready = open + `approved` + not `needs-info`). Labels come only from that file.

### Profile: understanding
- `docs/ARCHITECTURE.md` first; then `docs/design-decisions.md` and the rest of `docs/`. Exhaust them before treating a design question as open.

### Profile: isolation
- Do not touch live containers matching `redclaw-*` / `redclaw-test-*` or their ports (Postgres `55550`, Qdrant gRPC `55551`, and their web ports). Live repro only on an instance the operator names, or a throwaway you stand up and tear down on different ports.

### Profile: review panel
- Same roster as `rc-gh-fix-issues` (Profile: review panel, second opinions): **claude** (Claude Opus), **codex** (GPT Astra), **grok** (Grok), each at effort `high`, one independent pass each, in parallel, via `/drive-external-agent` Mode B, scoped read (no writes). Resolve model ids there; do not pin versions here.
