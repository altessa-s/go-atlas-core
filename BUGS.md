# Known issues and deferred work

Findings left open after a stage's review rounds, to be fixed later. Each entry: id, severity, location,
scenario and the suggested fix.

## Platform-dependent tests

### B-001 — Landlock subprocess test fails on Linux arm64

- Severity: low for CI (runners are amd64), medium if the package must be supported on arm64 servers.
- Location: `runtime/landlock` (`TestApply_RestrictsAccessInSubprocess` and its subprocess helper).
- Scenario: on Linux arm64 (Debian bookworm, 2026-11-29) the child fails with
  `landlock: ruleset setup failed: add read rule "/lib64": no such file or directory`: the read allowlist of
  the subprocess names `/lib64`, which does not exist on that platform.
- Open question: should `Apply` skip or reject a configured path that does not exist? Today a missing path
  fails the whole ruleset; an operator configuration written for amd64 would fail the same way on arm64.
- Suggested fix: build the test allowlist from the paths that exist (the integration test in the same package
  already does), and decide the product behaviour for missing paths separately - if it stays an error, say so
  in the documentation of `WithReadPaths`.

### B-002 — Seccomp subprocess tests cannot run under amd64 emulation

- Severity: low (test environment only).
- Location: `runtime/seccomp` (`TestBlockDangerousSyscalls_*`).
- Scenario: under amd64 emulation on an arm64 host the filter installation fails with
  `seccomp(SET_MODE_FILTER): invalid argument`, so the package cannot be verified locally in the CI
  architecture on Apple silicon.
- Suggested fix: detect the emulated environment and skip with a clear message, so a local run in the CI
  architecture reports a skip instead of a failure.
