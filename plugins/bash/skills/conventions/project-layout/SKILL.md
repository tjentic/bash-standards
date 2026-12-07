---
name: project-layout
description: Use when creating a shell script or a repository of scripts, deciding where a command, library or test lives, or ordering the parts of a script.
---

# Bash project layout

Owns where scripts, libraries and tests live and how one script is ordered. [Naming](../naming/SKILL.md) owns file names, and [testing](../testing/SKILL.md) owns what the tests contain.

## Repository

```text
bin/<command>        executable commands, mode 100755 in Git
lib/<subject>.sh     libraries the commands source, not executable
tests/<command>.bats tests, one file per command or library
```

- Keep a single script beside the code it serves, such as `scripts/<command>` in a project in another language, with its tests in that project's `tests/`.
- Record the executable bit in Git, which a checkout on Windows doesn't set: `git update-index --chmod=+x bin/<command>`.

## One script

Order a script as shebang, strict mode, constants, functions, then a call to `main` on the last line, so nothing runs before the whole file is read and a test can source it without running it.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
shopt -s inherit_errexit

SCRIPT_DIR=$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)
readonly SCRIPT_DIR
# shellcheck source=../lib/log.sh
source "$SCRIPT_DIR/../lib/log.sh"

main() {
  ...
}

if [[ ${BASH_SOURCE[0]} == "$0" ]]; then
  main "$@"
fi
```

- Find files relative to `SCRIPT_DIR`, never the caller's working directory.
- Parse arguments in `main` with a `while (( $# ))` loop over a `case`, or `getopts` when every option is short. Answer `-h` and `--help` with the usage on stdout and status 0, and an unknown option with the usage on stderr and status 2.
- Start a library with `# shellcheck shell=bash` instead of a shebang, and give it only function definitions and constants.

## Check

Check that every command is executable in Git, every library only defines, and every script ends by calling `main` behind the `BASH_SOURCE` guard.
