# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **The `telegram` daemon must stay `requires: []`.** Tying it to `primary`'s `bos peers` readiness tore the bot down and re-paired it on every transient flap; `bos telegram` tolerates LND being unreachable on its own.
- **Set `BOS_DEFAULT_SAVED_NODE` in the `Dockerfile`, not in `main.ts`.** The daemon is given no environment; check which side sets a value before documenting or adding one.
