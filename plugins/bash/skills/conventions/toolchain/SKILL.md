---
name: toolchain
description: Use when choosing between Bash and POSIX sh, writing a shebang, configuring ShellCheck or shfmt, or setting up the lint and test gate for shell scripts.
---

# Bash toolchain

Owns the shell a script targets, its shebang, and the lint, format and test gate. [Code style](../code-style/SKILL.md) owns the code those tools check, and [testing](../testing/SKILL.md) owns the tests.

## Bash or POSIX sh

- Write Bash 4.4 or later by default.
- Write POSIX `sh` only for a target that may lack Bash, such as a container entrypoint on a busybox or Alpine image, an installer piped to `sh`, or an init hook. Use no Bash feature there: no `[[ ]]`, arrays, `local`, `$'...'` or `source`. Run it under `dash` as well as `bash`.
- Keep one shell per file; a Bash command may call a POSIX script, never source one written for the other.

## Shebang

- Start a Bash command with `#!/usr/bin/env bash`, so it finds the Bash on `PATH` (macOS's `/bin/bash` is 3.2).
- Start a POSIX script with `#!/bin/sh`.
- Run a script as a command, never as `bash script` or `sh script`, so its shebang decides the shell.

## Gate

ShellCheck is the gate: a script merges with no finding. Commit a `.shellcheckrc` at the repository root:

```text
external-sources=true
enable=check-extra-masked-returns,check-set-e-suppressed,deprecate-which,require-double-brackets
```

- Silence one finding with a directive on the line above it, naming the code and why it is safe: `# shellcheck disable=SC2016 # expanded by the remote shell`. Never disable a code for a whole file or in `.shellcheckrc`.
- Check formatting with `shfmt -i 2 -ci -bn -d`, which also runs a parse check.
- Run in CI, on Linux, over every shell file: `shfmt -i 2 -ci -bn -d`, `shellcheck`, then `bats tests/`. List the files with `shfmt -f .`, which finds extensionless scripts by their shebang.
- Pin ShellCheck, shfmt and bats to exact versions in CI.
- Commit shell files with LF line endings: `* text=auto eol=lf` in `.gitattributes`.

## Check

Run `shfmt -i 2 -ci -bn -d`, `shellcheck` and `bats tests/` with no findings or failures, and check that every shebang matches the features its script uses.
