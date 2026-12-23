# SigmaOS-timer2

> Timer scheduler v2 for SigmaOS

Second-generation timer/cron-like scheduler — a rewrite of
`SigmaOS-timer` with the same `sigmaos-timer` CLI surface.

## Details

- **Kind:** binary (`sigmaos-timer`)
- **Language:** Rust
- **Maturity:** Implemented — `cargo test`; `test.sh` lifecycle checks
- **License:** GPL-3.0-or-later

## Build & Test

```sh
cargo build --release
cargo test
test.sh
```

## Usage

```sh
sigmaos-timer <add|list|remove|run> [name|schedule] [command]
sigmaos-timer path
```

State persists under `$XDG_STATE_HOME/sigmaos/`.

> This repo shares the `sigmaos-timer` binary name with `SigmaOS-timer` —
> they cannot both be installed. `SigmaOS-timer` is v1; this is v2. The
> fleet registry (`COMPONENTS.toml` in SigmaOS-meta) tracks which is
> canonical — confirm there before installing or extending.

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-timer](https://github.com/AaryanSinghChauhan09/SigmaOS-timer) — v1
- [SigmaOS-cron](https://github.com/AaryanSinghChauhan09/SigmaOS-cron)
