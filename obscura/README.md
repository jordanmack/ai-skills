# obscura skill

Agent skill for Obscura, a lightweight Rust headless browser with CLI, CDP, and MCP interfaces.

## Origin / attribution

**This skill was not written in this repository.**

It is a vendored copy of the official agent skill from the Obscura project:

- Repository: [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura)
- Upstream skill: [`skills/obscura/SKILL.md`](https://github.com/h4ckf0r0day/obscura/blob/main/skills/obscura/SKILL.md)
- Homepage: https://www.obscura.sh/

Upstream base: the `skills/obscura` tree at the release tag that matches the
installed CLI (`obscura --version`). Sync from a release tag, because `main` can
document unreleased behavior. `git log -- obscura` shows the last sync.

The upstream project is Apache-2.0 licensed ([LICENSE](https://github.com/h4ckf0r0day/obscura/blob/main/LICENSE)).

## May be modified here

This copy **may differ** from upstream in the future. Treat it as a local fork
for this skills repo. When in doubt, compare against the upstream skill at the
matching release tag.

## Install (this repo)

From the repo root:

```bash
./install.sh obscura claude
./install.sh obscura grok
./install.sh obscura codex
```

## CLI prerequisite

The skill drives the `obscura` binary. Install it separately from the
[releases page](https://github.com/h4ckf0r0day/obscura/releases). Keep
`obscura-worker` in the same directory, because `obscura scrape` needs it.
