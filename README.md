# rust-systematic-debugging

A portable AI agent skill (`SKILL.md`) for systematic Rust runtime debugging and bug diagnosis. It enforces a **reproduce → isolate → diagnose → fix & verify** loop so coding agents reproduce and isolate the root cause with evidence before editing production code.

## When to use this skill

Use this skill when Rust code already compiles but misbehaves at runtime, including:

- **Panics and crashes:** overflow, unwrap, index, or assertion panics diagnosed with `RUST_BACKTRACE=1` / `RUST_BACKTRACE=full` and debug vs `--release` checks.
- **Failing or flaky `cargo test` runs:** deterministic regression reproductions, shared-state interference, ordering bugs, and timing-sensitive failures.
- **Logic regressions:** narrowing down regressions with `git bisect`, `cargo bisect-rustc`, or feature-flag isolation.
- **Async hangs and deadlocks:** blocking inside async tasks, holding locks across `.await`, task starvation, and `tokio-console` diagnostics.
- **Suspected `unsafe` or UB issues:** targeted checks with `miri` and sanitizers where applicable.

For compile-time, borrow-checker, lifetime, or trait-bound errors, use a compiler-fix workflow instead.

## What's inside

| Path | Purpose |
| --- | --- |
| [`SKILL.md`](SKILL.md) | Core agent workflow, reproduction gates, hypothesis rules, and verification reporting |
| [`references/rust-debugging-playbook.md`](references/rust-debugging-playbook.md) | Rust-specific debugging playbooks (panics, flaky tests, async hangs, `git bisect`, `miri`) |
| [`fixtures/verify.sh`](fixtures/verify.sh) | Verification runner checking expected failing repros separately from passing fixes |
| [`fixtures/README.md`](fixtures/README.md) | Individual fixture crates, manual commands, and expected outputs |
| [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | Read-only CI (`contents: read`) validating `SKILL.md` frontmatter and running `fixtures/verify.sh` |

## Quick install

Clone or copy this repository as `rust-systematic-debugging` into your coding agent's skills directory (keeping `SKILL.md`, `references/`, and `fixtures/` together):

```sh
# Generic / shared agents directory
git clone https://github.com/Innerdialogue/rust-systematic-debugging.git .agents/skills/rust-systematic-debugging

# Claude Code
git clone https://github.com/Innerdialogue/rust-systematic-debugging.git .claude/skills/rust-systematic-debugging

# Cursor
git clone https://github.com/Innerdialogue/rust-systematic-debugging.git .cursor/skills/rust-systematic-debugging
```

Or point your agent directly at [`SKILL.md`](SKILL.md) and describe the Rust runtime bug.

## Repository layout

```
rust-systematic-debugging/
├── SKILL.md                                # the skill instructions
├── references/
│   └── rust-debugging-playbook.md          # detailed debugging playbook
├── fixtures/                               # Rust fixture crates, verify.sh, pasted-input example
│   ├── README.md
│   ├── verify.sh
│   ├── a-panic-overflow/                   # failing/ and fixed/ crates
│   ├── b-logic-regression/                 # failing/ and fixed/ crates
│   └── c-pasted-no-tool/                   # manual/agent output check
├── .github/
│   └── workflows/
│       └── ci.yml                          # read-only CI: metadata check + fixtures/verify.sh
├── README.md
├── LICENSE
└── .gitignore
```

## Prerequisites

- A Rust toolchain with `cargo`, needed to run the fixture crates.
- A POSIX shell (`sh`) to run the fixture verification script.
- `git` is optional and only used by some debugging steps described in the skill.

The fixtures were tested with `rustc 1.85.1` / `cargo 1.85.1`.

## Running the fixture tests

From the repository root:

```sh
sh fixtures/verify.sh
```

The script runs `cargo test` in each fixture crate, checks the exit codes and expected messages, and removes build output afterwards. It builds each crate in its own temporary target directory, so it also works when `CARGO_TARGET_DIR` is set to a shared location.

The `failing/` crates are intentional reproductions: `cargo test` is expected to fail there (exit 101), and the script passes only if they fail exactly as designed. The matching `fixed/` crates are expected to pass (exit 0). Expected failures are therefore checked separately from passing fixes.

Individual fixture commands and their expected results are listed in [`fixtures/README.md`](fixtures/README.md).

The pasted-input fixture (`fixtures/c-pasted-no-tool/`) is a manual/agent output check and is not run by `verify.sh`. Flaky tests, async hangs and `unsafe`/Miri workflows are described in the skill but have no executable fixture yet.

## Continuous integration

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on pushes and pull requests to `main` with read-only repository permissions (`contents: read`). It checks that `SKILL.md` has valid frontmatter with non-empty `name` and `description` fields, prints the Rust toolchain versions, and runs `sh fixtures/verify.sh`.

## Tested Hosts

Cross-host assistant testing: **Not yet tested**.

The fixtures were verified locally with `rustc 1.85.1` / `cargo 1.85.1`. No assistant-level evaluation or A/B benchmark of the skill has been run.

## Licence

[MIT](LICENSE)
