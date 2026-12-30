# NetShell for Linux

NetShell is the controller-first shell of **Venus**, the Linux game console OS.
This repository holds the Linux version of NetShell. It matches the Windows
NetShell feature for feature.

Status: planning. No code yet. See [PLAN.md](PLAN.md).

## The one rule

Every feature of the Windows NetShell must work the same way on Linux. A
feature that uses a Windows part gets a Linux backend with the same input and
the same result. The screens (`src/`) and the feature code stay shared, so one
fix reaches both systems.

## Windows source (parity baseline)

- Repository: https://github.com/theskysanctum/netstar-launcher
- Branch: `nightly` (the current NetShell; `stable` is the older launcher)
- Checked against commit: `e05ca95` (2026-12-11)
- What it does: Electron and plain web files, SDL3 pad bridge, own bar in place
  of the taskbar, overlay launcher, on-screen keyboard, pointer from a pad,
  quick controls, parental controls, NetShell Connect and the sibling programs
  (Play, Store, Downloads, RGSX, Escapes).

## Plan

[PLAN.md](PLAN.md) holds the Venus plan:

- the base and the single Sway session for console and desktop,
- the platform layer that gives every Windows part a Linux backend,
- the full map from Windows modules to Linux modules,
- profiles: the shared registry, the startup picker and per-profile saves with
  Linux save links,
- the 1:1 parity checklist,
- how Sunset add-ons fit,
- the phases and their exit tests.

## License

MIT. See [LICENSE](LICENSE).
