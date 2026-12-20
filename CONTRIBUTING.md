# Contributing

The rules of work on `pmu`, for people and coding agents alike. They
are written here and nowhere else: [AGENTS.md](AGENTS.md), the file
coding agents load by themselves, only points to this one.

## Getting started

The crate builds with the toolchain that `rust-toolchain.toml` pins.
Any change beyond a small fix goes through
[OpenSpec](https://github.com/Fission-AI/OpenSpec): what the crate
promises is a spec, and a piece of work is a change with its proposal,
design and tasks. Install the CLI and let it write the skills of your
coding agent, once in every clone:

```sh
npm install -g @fission-ai/openspec@1.13.2
openspec init --tools claude,codex
```

`openspec/` is already here, so `init` only writes the skills, which
git ignores. CI checks the specs with the version of OpenSpec named in
[ci.yml](.github/workflows/ci.yml).

## Where the knowledge is

1. [README.md](README.md): what the crate counts, where, and how to
   set a machine up for it.
2. The crate's documentation, `cargo doc --open`: every public item,
   what it takes and gives, its errors and what to do about them.
3. `openspec/specs/pmu/`: `spec.md` says what the crate promises, and
   every scenario names the test that shows it. `design.md` says how
   the crate is built and why. `contract.md` holds the rules of its
   build. `public-api.txt` is the listing of its public API.
4. `openspec/changes/`: work in progress.
5. [openspec/roadmap.md](openspec/roadmap.md): work not done yet, and
   findings that wait for a decision.

The crate was made in Tessera's repository, a PostgreSQL extension
that runs parts of a query plan in batches, and git keeps that history
here: the commits of the crate's code, of its spec, and of the change
that made the spec. Commits before the one that made the manifest
stand alone build only in Tessera's workspace, and the hashes their
messages cite are Tessera's.

Where the spec and another text disagree, the spec is right. Where the
spec and the code or a test disagree, do not choose silently: see
"Stop and ask".

## Building and checking

Before pushing, run what CI runs on your machine:

```sh
cargo fmt --all -- --check
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo test --locked --all-features
cargo test --locked --release --all-features
RUSTDOCFLAGS="-D warnings" cargo doc --locked --all-features --no-deps
.github/scripts/check-specs.sh
```

On macOS the tests that count need root; without it they say why they
skip. CI runs the tests on Linux for x86-64 and AArch64 and on macOS,
Clippy and the public API on five targets, the latest stable Rust, and
an audit of the dependencies
([ci.yml](.github/workflows/ci.yml), [audit.yml](.github/workflows/audit.yml)).

## When work needs an OpenSpec change

A change (`/opsx:propose` in Claude Code, `$openspec-propose` in Codex)
is required when the public API or a promise of the spec changes, when
work on speed needs a measurement plan, or when the work is larger
than one pull request. Anything else is an ordinary pull request. The
maintainer approves twice: the proposal before any code, and the
outcome before the change is closed.

A finished change is not kept in the tree. The commit that closes it
runs `openspec archive <name>`, deletes the folder that makes under
`openspec/changes/archive/`, writes what was decided into
`design.md`, and puts what is left into the roadmap.

## Specs

- The spec names the public API of the crate and what it does on each
  system. The rules, the layouts and the limits of the API are written
  once, in the crate's documentation; a requirement says what is
  promised in a sentence or two and links to the item that holds the
  rest, ``[`Item`](../../../src/<file>.rs)``. The check fails when the
  file does not declare the item.
- Every scenario ends with the test that shows it:
  ``- **Verified by:** `path::text` ``, where the text occurs in the
  file, such as a test's name. `review only — <reason>` when no test
  can show it; `pending` only in an open change.
- A spec, a design and a contract are written for a reader who knows
  nothing about the crate, in simple English: short sentences, common
  words, one thought in a sentence, every term explained where it first
  appears. They are self-contained: they cite no change, no pull
  request and no date.

## Architecture contract

The spec says what the crate promises from outside. `contract.md`
holds the rules of its build that no test of its behavior shows, such
as staying free of any other project, or counting the same event on
every system. Each rule says what it protects and why, and ends with
how it is checked: a check in CI, a probe, an agent's review with a
procedure, or the maintainer's question.

`check-specs.sh` checks the contract with `check-contracts.sh`, and in
a pull request against the contract of its base: a rule keeps its
words, and its check its kind and its items, or grows. A pull request
that changes nothing but the contract and the design may change a
rule; CI warns of it, and the maintainer decides by the merge.

## Versions and releases

Versions follow [SemVer](https://semver.org), as Cargo reads every
version:

- Before 1.0, a change that breaks users raises the second number
  (0.1.0 to 0.2.0), and any other change the third.
- After 1.0, a break raises the first number, a new feature the second,
  and a fix the third.
- A higher least Rust version is not a break.
- 1.0 comes once users outside the project that made the crate rely on
  its API, and the maintainer decides to hold it.

`CHANGELOG.md` is kept by hand, in the sections Added, Changed, Fixed,
Deprecated and Breaking, with what a user must do to move. CI checks
that the manifest's version is enough for the changes of the public
API since the last version on crates.io: a break needs a new second
number before 1.0.

A release is a pull request of the version and the changelog. Once it
is merged and CI has passed on `main`, the maintainer tags the merged
commit and pushes the tag:

```sh
git tag -s v0.1.1 -m "pmu 0.1.1" && git push origin v0.1.1
```

[release.yml](.github/workflows/release.yml) checks that the tag names
the manifest's version and points to a commit of `main` on which CI
passed, and publishes the crate through crates.io's trusted
publishing, in the environment `release`; no token of crates.io is
kept. If CI has not passed yet, rerun the workflow once it has. Only
the repository's administrators may push, move or delete a tag `v*`,
and the environment admits only such tags. The trusted publisher on
crates.io names this repository, `release.yml` and `release`.

## Documents and commits

Everything in the repository is written in English. Markdown is
wrapped at 72 columns and never runs past 80; a code block, a link or a
path that cannot be broken may run longer.

- Work reaches `main` through a pull request: CI green, the
  maintainer's review, the maintainer's merge.
- A commit is one change that builds and passes the checks by itself.
- Its message says why the change is made and reads on its own, in
  lines of 72 characters; a `Validation:` paragraph lists the checks
  run, as commands. No attribution lines of tools or agents.
- The description of a pull request is an index of evidence: the tests
  that show the behavior, the checks of unsafe code, what the change
  did to the API and the contract, the risks left, and what the
  maintainer must decide.

## Stop and ask

An agent decides alone what the spec, the contract and these rules
settle. It stops and asks, with the evidence and the ways it weighed,
when a fix changes the public API or a rule of the contract, when ways
differ by a trade-off that no rule settles, when the spec, the design,
the code and a test disagree, and before anything that cannot be
undone: a publish, a tag, a deleted branch, rewritten history.
