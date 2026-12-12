# Rustim ports

Unofficial ports of well-known Rust crates to
[Rustim](https://github.com/sandboxws/rustim), a new spelling for Rust that
compiles to plain Rust source and hands it to rustc.

Each port shows the same crate, with the same tests and the same public
API, written in Rustim. They are not the official crates, and their authors
have not reviewed them: for real use, depend on the originals on crates.io.

## The ports

| Port | Upstream | Version | License | Upstream tests | Code lines, Rust → Rustim |
|---|---|---|---|---|---|
| [strsim](strsim/PORT.md) | [rapidfuzz/strsim-rs](https://github.com/rapidfuzz/strsim-rs) | 0.11.1 | MIT | 107 of 107 pass | 1,108 → 729 (−34%) |
| [heck](heck/PORT.md) | [withoutboats/heck](https://github.com/withoutboats/heck) | 0.5.0 | MIT or Apache-2.0 | 127 of 127 pass | 510 → 380 (−25%) |

Each port's `PORT.md` gives its upstream commit, the checks and their
results, and a piece of the code in both spellings. Both ports were
translated with `rim` 1.0.0. `rim` itself, built with both of them in
place of the crates.io originals, passes its own test suite.

## How a port is made

Each port is one directory that mirrors its upstream repository at the
commit the crates.io release was published from. Its history in this repo
comes in three steps, so each one can be read as a diff:

1. **Upstream, as it is.** The Rust source of the release, unchanged.
2. **`rim import`.** Rustim's importer rewrites every item and checks it by
   translating it back and comparing it with the original Rust. An item
   that does not come back the same stays as Rust in a `rust` block.
3. **Polish.** Rewrites into idiomatic Rustim, with no change in behavior.

Every port must pass these checks:

- the upstream test suite passes with `rim test`, unit, integration and
  documentation tests included;
- `rim clippy --all-targets` finds nothing that upstream's own source does
  not, under the same Rust;
- `rim fmt --check` passes;
- the Rust that `rim eject` writes has the same public API as upstream;
- benchmarks, where upstream has them, are within noise of upstream's.

## Licenses

Each port keeps the license of its upstream, in its own directory, with
the original copyright notices. The files of a port were translated from
upstream's Rust to Rustim; the port's README says from which commit.
