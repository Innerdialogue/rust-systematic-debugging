# rust-systematic-debugging

A portable AI agent skill for systematic Rust runtime debugging and bug diagnosis. It covers panics, failing or flaky tests, logic regressions, async hangs and `unsafe`/Miri workflows, and enforces a reproduce → isolate → diagnose → fix & verify loop: the root cause is reproduced and isolated with evidence before any fix is proposed.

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

## Usage

1. Make the skill available to your coding agent by pointing the agent at this repository's `SKILL.md`, or by cloning or copying this repository as `rust-systematic-debugging` inside your agent's skills directory.
2. Keep `references/` and `fixtures/` alongside `SKILL.md`, because `SKILL.md` links to files in both folders.
3. Describe the Rust runtime problem. `SKILL.md` lists when this skill applies and when another skill should be used instead (for example, compiler or borrow-checker errors).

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
