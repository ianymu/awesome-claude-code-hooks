# Awesome Claude Code Hooks

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0](https://img.shields.io/badge/License-CC0-blue.svg)](LICENSE)

> A curated list of `.claude/hooks/*` for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — workflow guards, audit trails, cost trackers, secret scanners, and verification patterns that catch real bugs.

Hooks fire at lifecycle events (`PreToolUse`, `PostToolUse`, `Stop`, `SubagentStop`, `Notification`) and exit non-zero (`exit 2`) with stderr to communicate back to the model. They're the most leveraged way to fix Claude Code workflow bugs.

## Contents

- [Stop hooks](#stop-hooks)
- [PreToolUse hooks](#pretooluse-hooks)
- [PostToolUse hooks](#posttooluse-hooks)
- [Notification hooks](#notification-hooks)
- [Hook collections (multi-hook packs)](#hook-collections)
- [Tools & references](#tools--references)

---

## Stop hooks

Fire when Claude tries to end a turn. Use exit 2 to block + stderr to instruct the model.

- **[verify-before-stop](https://github.com/ianymu/claude-verify-before-stop)** — Blocks Stop when files changed but no `VERIFIED` log entry exists from the last 5 min. Catches "lies of completion". MIT, ~50 lines bash. _(`gold-tier`)_

## PreToolUse hooks

Fire before every tool call. Block secrets, enforce plan-first, scan diffs.

- **[claude-seatbelt](https://github.com/ScrapeUnblocker/claude-seatbelt)** — Prompts before a Bash/PowerShell command irreversibly wipes a database (`DROP`/`TRUNCATE`/`DELETE`-without-`WHERE`, Mongo drop, Redis `FLUSHALL`, migration teardown), so `--dangerously-skip-permissions` mode can't nuke your data. Fails open; filesystem/infra guards opt-in via `.seatbelt.json`. No external calls. Zero deps (Node stdlib); repo also ships a git pre-commit secret scanner. MIT, ~2 files. _(PreToolUse)_

## PostToolUse hooks

Fire after every tool call. Auto-format, track progress, log activity.

_Submit yours via PR._

## Notification hooks

Fire on Claude Code UI events.

_Submit yours via PR._

## Hook collections

Multi-hook packs covering multiple lifecycle events:

- **[Claude Code Productivity Hook Pack](https://landing-ianymu.vercel.app)** — 6 hooks: verify-before-stop (gold) + cost-tracker + block-secrets + force-progress-update + pre-compact-diary + enforce-autoplan. $19 lightning / $49 regular. _(commercial)_

## Tools & references

- **[Hook Generator](https://landing-ianymu.vercel.app/hook-generator/)** — Customize a verify-before-stop hook for your stack (test command, build command, TTL).
- **[Settings.json Checker](https://landing-ianymu.vercel.app/settings-checker/)** — Audit your `.claude/settings.json` for missing guards.
- **[Claude Code Hooks Cheat Sheet (Gist)](https://gist.github.com/ianymu/1eb7238b2bac24dc9fdb3784a13c0a26)** — Full Stop/PreToolUse/PostToolUse contract + the 8-block cap gotcha.
- **[Lies of Completion: 4 detection patterns](https://github.com/ianymu/claude-verify-before-stop/issues/2)** — Discussion of pattern variants and trade-offs.

## How to contribute

PRs welcome. Each entry must:

1. Link to a real, working hook on a public repo (MIT/Apache/CC0 preferred).
2. Include a one-sentence description of what failure mode it catches.
3. Specify which lifecycle event(s) it fires on.
4. Note any external dependencies or security caveats.

Avoid:

- Promotional listings without a free open-source component.
- Hooks that make network calls without disclosure.
- Hooks that require disabling Claude Code's `--permission` flags.

## License

[CC0](LICENSE) for the list itself. Each hook listed retains its own license.

Maintained by [Ian Mu](https://github.com/ianymu).
