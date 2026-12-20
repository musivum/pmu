# Changelog

What each version of the crate changes, and what a user must do to
move to it. Versions follow SemVer: before 1.0 a change that breaks
users raises the second number, and any other change the third.

## 0.1.0

The first version on crates.io.

### Added

- `Counters`: four counts of the calling thread in user space, retired
  instructions, cycles, retired branches and mispredicted retired
  branches; with kperf on macOS, on Apple silicon and on Intel, and
  with `perf_event_open` on Linux, on x86-64 and on AArch64.
  `Counters::read` and `Counters::measure` give a `Reading`.
- `Reading`, its four counts, and `Reading::since`, the difference of
  two readings; `Serialize` and `Deserialize` with the feature `serde`.
- `Error` and `ErrorKind`: the cause of a failure, and what to do
  about it.
- `cpu_number`: the CPU the calling thread runs on, where the system
  tells it.
