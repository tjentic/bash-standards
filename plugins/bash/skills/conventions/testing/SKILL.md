---
name: testing
description: Use when writing, reviewing, laying out or running bats tests for shell scripts, including stubbing commands and isolating the filesystem.
---

# Bash testing

Owns the test framework, what a test exercises and how it is isolated. [Project layout](../project-layout/SKILL.md) owns where tests live, and [toolchain](../toolchain/SKILL.md) owns how they run in CI.

## Framework

- Test with bats-core, one `tests/<command>.bats` per command or library, unless the repository has standardized on another framework.
- Run a command through `run` and assert its `$status` and `$output` (or `$stderr` with `run --separate-stderr`). Use bats-assert's `assert_success` and `assert_output` where the repository already loads it.

```bash
@test "rejects an unknown option with status 2" {
  run --separate-stderr "$BATS_TEST_DIRNAME/../bin/release-notes" --bogus
  (( status == 2 ))
  [[ $stderr == *"unknown option: --bogus"* ]]
}
```

- Test a function by sourcing its script in `setup`, which the `main` guard keeps from running, then calling the function.

## Isolation

- Write files only under `$BATS_TEST_TMPDIR`, and `cd` there in `setup` when the script works in the current directory.
- Replace an external command (`curl`, `git`, `aws`) with a stub script in a directory put first on `PATH` in `setup`, which records its arguments to a file and prints a fixed reply. Never reach the network or a real account from a test.
- Pass configuration through the environment variables the script reads, set per test.

## Cases

- Cover the usage error, each documented exit status, the happy path's stdout, and an input with spaces, a leading `-` and an empty value.
- Make a regression test fail for the defect before the fix, and name it for the behaviour, not the incident.

## Check

Run `bats tests/`, and check that no test touches the network or a path outside `$BATS_TEST_TMPDIR`, and that each exit status in the usage text has a case.
