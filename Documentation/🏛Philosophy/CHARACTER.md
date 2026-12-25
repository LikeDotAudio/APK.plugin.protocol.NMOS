# The character of PLUGIN.NMOS

← [Philosophy](INDEX.md) · [Wiki home](../README.md) · [Repo README](../../README.md)

## What it cares about

It cares that it says only what an announcement said. It cares that discovery and control stay apart.

## Its voice

On a missing authentication flag: "`?` preserves that distinction instead of asserting a security property" (`src/lib.rs:188`).

On the buffer size: "NOT 512, and the difference is a measured bug." (`src/unicast.rs:92`).

## Odd choices, and the scars behind them

- **A 4096-byte buffer.** Two registries and their records came to 717 bytes. A 512-byte buffer read them as a parse failure (`src/unicast.rs:92`).
- **A test server that speaks real DNS.** A parser tested on its own author's fixtures proves only that two functions agree (`src/unicast_tests.rs`, header).
- **Discovery is a fallback.** A bench that names a registry said which one it means.
- **A daemon that cannot start is said and retried.** The plugin does not exit (`src/lib.rs:339`).
- **A settled registry does not narrate itself.** Only changed leaves are said, and the full set is restated on the timer (`src/lib.rs:372`).
- **The library lives here, the client does not.** The unicast walk is used by the controller. The HTTP client stays out of this crate (PLAN-319.01).

*Part of APK.audio. MIT Licence.*
