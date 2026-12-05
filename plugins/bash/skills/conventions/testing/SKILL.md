---
name: testing
description: Use when writing or reviewing tests of Bash scripts or libraries, Bats tests, their fixtures or command stubs.
---

# Bash testing

Owns how Bash behaviour is tested, with Bats or the repository's existing harness.

- Test with Bats unless the repository already tests its shell code another way. Put one `.bats` file per command or library in `tests/`.
- Check every `run`'s status, with `run -N`, `run !` or `[ "$status" -eq N ]`. Call `bats_require_minimum_version 1.5.0` before using `run -N`, `run !` or `--separate-stderr`.
- Assert a failure with `run !` or `run -N`, instead of a bare `! cmd`.
- Assert stdout and stderr apart with `run --separate-stderr`, through `$output` and `$stderr`.
- Call a function directly, without `run`, when the test checks variables it sets.
- Run a pipeline with `run bats_pipe cmd \| other_cmd`.
- Write files only under `$BATS_TEST_TMPDIR`. Make an external command fail by putting a stub script ahead of it on `PATH`.
- Cover arguments with spaces, empty strings, glob characters and leading dashes, missing files, the failure of each command that matters, and the status, stderr and files left after each failure.

```bats
bats_require_minimum_version 1.5.0

@test "report keeps an argument with spaces as one file" {
  printf 'x\n' >"$BATS_TEST_TMPDIR/quarter one.txt"
  run -0 --separate-stderr ./bin/report "$BATS_TEST_TMPDIR/quarter one.txt"
  [ "$output" = "$BATS_TEST_TMPDIR/quarter one.txt" ]
  [ -z "$stderr" ]
}
```

## Check

Check that every `run` has its status asserted, failures are asserted through `run`, tests write only under `$BATS_TEST_TMPDIR`, and the cases include spaces, empty values, globs, leading dashes and failure paths.
