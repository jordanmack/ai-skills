---
name: rc-ui-qa
description: |
  Autonomously QA the RedClaw Web UI end to end on a throwaway isolated
  instance: provision it with redclawctl, exercise every section and feature
  (including boundary and invalid-data cases), hold long multi-character
  conversations, verify outbound request bodies reflect the configured settings
  and feature toggles, capture desktop / tablet / mobile screenshots, evaluate them
  with Grok vision, and file one GitHub issue per finding.
  TRIGGER only when the operator wants a complete UI/UX test of a RedClaw
  instance: says "full UI/UX test", "full Web UI test", "QA every feature/section",
  or "full QA pass", or invokes /rc-ui-qa. Do not trigger for partial,
  single-section, or single-feature checks.
---

# Autonomous RedClaw Web UI QA Run

Provision a throwaway, isolated RedClaw instance, exhaustively exercise its Web UI, and file a GitHub issue for each real finding.

Run under Autonomous Mode (see the `autonomous` skill): orchestrate via subagents, keep moving without stopping to ask, and batch any open questions into one end-of-run report.

## 1. Safety And Isolation (Non-Negotiable)

- Stand up your own isolated instance with its own containers and ports, and tear down only what you started. Anything else already running on the host is off limits: never touch, reuse, or stop it.
- Pick ports and container names that cannot collide with anything running. Never `docker kill` or `killall`; manage only containers you created.
- No em dashes in anything written for humans.

## 2. Browser And Interaction (Non-Negotiable)

The browser drives this entire run, not just screenshots: onboarding, every feature interaction, request-body checks, and screenshot capture all go through it.

- Use PinchTab as the browser for the whole run. Do not use Playwright unless the operator explicitly re-authorizes it.
- Drive the UI like a real user: prefer clicks, focus, keyboard typing, key presses, scrolling, and visible controls. Do not use synthetic DOM mutation or scripted event dispatch for behavior checks, because it can bypass or misrepresent framework state, validation, analytics, and accessibility.
- If a PinchTab helper such as `fill` does not update the UI, retry with real focus plus keyboard events, and verify the visible state before proceeding.

## 3. Provision The Isolated Instance

1. Build RedClaw in release before running `redclawctl`: the frontend (`bun run build` in `redclaw-web-ui`) and the backend (`cargo build --release` in `redclaw`). Or pass `--build-in-docker` to compile inside Docker instead.
2. `redclawctl new <name> --dir <parent> --postgres-port <free> --qdrant-port <free>` auto-picks a free web port and fails loud if a database port is taken. The instance folder is `<parent>/<name>` (`<instance>` below). Keep `<parent>` in the project root under a clearly labeled test-environment folder so the throwaway is never mistaken for anything real.
3. `cd <instance> && docker compose up -d --build`, then `docker compose logs -f`. The startup logs print the first-time login URL and setup token; onboard via `?setup=<token>`.

## 4. Provider Configuration

These are defaults; use whatever base URL or model the operator specifies instead.

- Base URL `http://dockerhost:18321/v1` (the omni gateway, OpenAI-compatible; containers reach it as `dockerhost`, not `localhost`). Keyless; no API key needed.
- Model `grok`. For other available models, query `GET http://dockerhost:18321/v1/models`.

## 5. Exhaustive Feature Pass

Test every section and feature, not just the happy path.

- Walk every screen and exercise every control, filter, pager, drawer, setting, and form.
- Watch the browser console throughout and treat any JavaScript error as a finding.
- Boundary- and invalid-data-test each input (empty, over-length, wrong type, malformed id, duplicate name, special characters, out-of-range). The UI must reject them cleanly, never crash or silently accept.
- Create three agents as recognizable pop-culture characters chosen at random, answering the creation questions in detail so each has a distinctive personality.
- Drive a chat past 10 messages with each agent, including HAL, to stress streaming, pagination, history backfill, and context handling. Use realistic conversations with each agent, responding to their messages realistically.
- Attempt to complete all actions through the UI as a user would. Avoid using the API directly during testing, except for verifying things out of scope for the current test.

## 6. Verify Request Bodies Reflect Settings

While conversations are live, change any setting or toggle that should affect how an agent builds its LLM calls, then confirm the effect lands in the real outbound request body, not just the UI.

- Cross-check both the in-app LLM Logs and the provider gateway's request logs on the host.
- A setting that does not visibly change the request body is a finding.
- Review the LLM Logs in their entirety for abnormalities; treat any as a finding.

## 7. Responsive Screenshots

- Authenticate headlessly by injecting the session bearer (and `redclaw-has-onboarded`) into `localStorage`, reusing the authed session without re-onboarding.
- Capture each major screen at desktop 1440, tablet 768, and mobile 375 into `<instance>/screenshots/`, naming each by screen and width.

## 8. Evaluate Screenshots With Grok Vision

- Default to Grok 4.5 for grading unless the operator names a different model, in which case use that.
- Flag overcrowding, crammed text, too little breathing room, under- or over-used space, broken reflow, clipping, and anything that hurts the experience.
- Grok vision overstates and hallucinates; verify every reported problem against the live UI before filing.

## 9. File An Issue Per Finding

For each verified problem, open a focused `gh issue create`: clear title, repro steps, the resolution it appears at, expected versus actual, and an `Estimated scope:` line (`small` or `regular`, plus a one-line reason) when you can estimate it confidently; the scope line is a packaging hint only, never a gate or a label. If a screenshot already taken in this run documents the finding, attach it; do not capture one just for the issue. One finding per issue.

## 10. Teardown And Report

- After uploading any issue-referenced screenshots (so deletion cannot orphan them), tear the instance down and delete it: `docker compose down`, then `rm -rf <instance>`. Leave everything else on the host untouched.
- Give one batched end-of-run report: instance and ports used, sections covered, request-body evidence, screenshots captured, issues filed (numbers), anything skipped, and open questions.
- This is a long run: keep a durable resume note in memory (provider config, ports, instance path, sections done, issues filed) and re-verify volatile claims (container and instance state, open issues) on resume.
