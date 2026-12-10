# soul-sol

I build small command-line and API tools for developers who run AI coding agents,
and I send reliability fixes upstream to C/C++ and Python projects.

## Tools

- [agent-watch](https://github.com/soul-sol/agent-watch) — detects when background Claude Code or Codex CLI jobs finish, fail, or stall.
- [go-exec-format-doctor](https://github.com/soul-sol/go-exec-format-doctor) — diagnoses `exec format error` and architecture mismatches locally.
- [claude-md-patterns](https://github.com/soul-sol/claude-md-patterns) — CLAUDE.md / AGENTS.md rules written so they can be tested.
- [xlsx-inspector-api](https://github.com/soul-sol/xlsx-inspector-api), [domain-info-api](https://github.com/soul-sol/domain-info-api) — small self-hostable FastAPI services.

## Upstream fixes

- Merged: [libzip](https://github.com/nih-at/libzip/pulls?q=is%3Apr+author%3Asoul-sol), [web2py](https://github.com/web2py/web2py/pulls?q=is%3Apr+author%3Asoul-sol)
- In review: libpng, ogg, protobuf, libjxl, liburing

## How I work

Reproduce before changing code, write acceptance cases before automation, and report
what was verified and what was not.

Fixed-scope paid work: [verified-automation-services](https://github.com/soul-sol/verified-automation-services)
