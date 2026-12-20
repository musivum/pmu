# Roadmap

The queue of work: what is not built yet, in the order it is taken. An
entry is one piece of future work. When it is taken up it becomes a
change (`openspec new change <name>`, the entry's name), and when the
change is closed the entry leaves this file; what the change leaves
undone comes back here as a new entry. What the crate promises is in
`openspec/specs/`.

## The queue

### pmu-on-x86-linux

The counters on x86-64 Linux and on two kinds of cores, on hardware.
Left by the close of `counters-on-x86-and-linux`, 2026-10-25, when the
crate was a part of Tessera.

- **What:** Run the tests with `PMU_REQUIRE=hardware` on an x86-64
  Linux machine with a PMU, Intel and AMD, and on a processor with two
  kinds of cores, an Intel of the 12th generation or later or an Arm
  board with big and little cores: bound to one kind with
  `PMU_REQUIRE=hardware`, and not bound with
  `PMU_EXPECT_ERROR=mixed-cores`. Correct what they show.
- **Why:** The cell perf × AVX2 is not sure to count on hardware: most
  of GitHub's x86-64 runners give no PMU, and a job cannot ask for one
  that does. The choice of the core PMU on two kinds of cores is tested
  only over written sysfs trees.
- **Known:** CI runs the same code of the group on software events on
  x86-64, and real counts on GitHub's Arm runner. An x86-64 runner with
  a PMU, of the image 20261018.96.1, came in 2 of 25 runs read on
  2026-11-04, and the tests that count passed on it. A Google Cloud C4
  machine gives a guest a PMU with `--performance-monitoring-unit`;
  Hyper-V gives one only on Intel and only when asked.
- **Depends on:** such a machine; nothing in code.
- **Capabilities:** pmu
- **Size:** small, unless the machine shows a fault.

### release-settings

The settings outside the repository that a release by tag needs. Left
by the move of the crate to this repository, 2026-12-20.

- **What:** On crates.io, the trusted publisher of the crate: the
  repository `musivum/pmu`, the workflow `release.yml`, the environment
  `release`. If wanted, a second owner of the crate: a team of the
  organization can publish and yank, but only a person who owns it can
  manage its owners and its trusted publisher.
- **Why:** Without the trusted publisher the job `publish` of
  `release.yml` gets no token and fails, before anything is published,
  so the next version cannot go out by tag.
- **Known:** 0.1.0 was published by hand. The environment `release`
  admits only tags `v*`, and only administrators may push such a tag.
- **Depends on:** the maintainer, who alone can sign in to crates.io
  as an owner of the crate.
- **Capabilities:** pmu
- **Size:** small.

## Not placed

Findings the maintainer has not decided on.

- **XNU lets a second process take the counters** (the close of
  `counters-on-x86-and-linux`, 2026-10-25). XNU's `cpc_task_set_owner`
  (xnu-12377.121.6) finds that another task holds the counters, sets
  `EACCES` and returns 0, so kpc never refuses a second process.
  Suggested: report it to Apple, or drop.
- **No mutant testing of the crate** (the close of
  `counters-on-x86-and-linux`, 2026-10-25). In Tessera the mutants
  workflow took the diff of `crates/` and left `tools/` out, so no
  mutant of `pmu` ran; this repository has no mutants workflow at all.
  Its hardware tests would skip on GitHub's Arm runner anyway, at
  `kernel.perf_event_paranoid` 4. Suggested: mutants of `core_pmu.rs`
  and of the decoding of a read, which need no PMU, or drop.
- **OpenSpec 1.14.3 fails the check of the specs** (found in Tessera,
  2026-10-25). It fails `check-specs.sh` on every spec, on its warning
  that a requirement runs past 500 characters; CI pins 1.13.2.
  Suggested: shorten the requirements before CI moves on, or stay on
  1.13.2.
- **A "Verified by" without a test passes the check** (found in the
  review of the move from Tessera, 2026-12-20; inherited from its
  check). A scenario that names only a file, `` `src/lib.rs` ``, or a
  path with an empty text after `::`, passes `check-specs.sh` without
  naming a test. Suggested: demand a text after `::` for a file of Rust,
  or drop.
- **The messages of errors are promised but not tested** (found in the
  review of the move, 2026-12-20). The spec's scenarios on errors
  promise what the message of a refusal says, the fix for Rosetta or for
  a refused user, but `tests/open.rs` checks only the kind of the error.
  Suggested: a test of each kind's message, or a scenario that promises
  the kind alone.
