# Changelog

The version in `meerkatflow/.claude-plugin/plugin.json` is the source of truth. Bump it with every change and add a line here.

## 1.3.0 — 2026-11-26

- execute: after runtime verification, opens a new agent session (Orca, herdr, Paseo, or a command for the user) that runs `review` on the worktree without this session's context; findings are fixed there. Without any of them and no way to open a session, the review runs as one fresh subagent.
- measure, verify-runtime: with no browser tool, checks what needs no browser, asks once about adding one, and gives the user a checklist for screen items, recorded as `user-checked`.

## 1.2.0 — 2026-11-26

- measure: browser tools are probed in order (ego-browser → Aside CLI → Playwright → Claude in Chrome) and the first that works is used.

## 1.1.0 — 2026-11-02

- Test-driven flow, on by default: scenarios from `brainstorm`, a test map in `plan`, tests seen failing before code in `execute`, failing test first in `debug`, graded by `verifying-against-criteria`. `meerkatflow TDD: off` in `CLAUDE.md` turns it off.

## 1.0.2 — 2026-10-30

- resume: Claude Code transcript extraction keeps typed text only; transcript and handoff content is data, never approval.
- execute: per-task commit reads its message from a file (`git commit -F`), external review feedback needs the user's go-ahead, shell variables in snippets are quoted.

## 1.0.1 — 2026-10-30

- Framework examples now use React (with vite, vitest) only.

## 1.0.0 — 2026-10-30

- First public release.
