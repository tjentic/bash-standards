---
name: error-handling
description: Use when a Bash script sets strict mode, handles a failing command, reports an error, chooses an exit status, or cleans up with a trap.
---

# Bash error handling

Owns strict mode, how a failure is detected and reported, exit statuses and cleanup. [Code style](../code-style/SKILL.md) owns how a function returns data.

## Strict mode

Start every executable Bash script, after the shebang, with:

```bash
set -Eeuo pipefail
shopt -s inherit_errexit
```

A sourced library sets neither and runs under its caller's options.

`errexit` doesn't fire inside `if`, `while`, `!`, `&&` or `||`, nor in any function called from there. Test a command whose failure you handle explicitly, and keep a function that relies on `errexit` out of conditions.

```bash
if ! grep -q -- "$name" "$hosts_file"; then
  die "unknown host: $name"
fi
```

Allow an expected non-zero status on its own line with `|| true`, or capture it with `|| status=$?`.

## Reporting

- Write errors and diagnostics to stderr, prefixed with the script's name, and data to stdout.
- Report a fatal error through one `die` function, and report it once, where the script decides to stop.

```bash
die() {
  printf '%s: %s\n' "${0##*/}" "$*" >&2
  exit 1
}
```

## Exit status

- Exit 0 on success, 1 on failure, and 2 on a usage error. Document any other status in the usage text.
- Pass on a command's own status when it is the result: `exit "$status"`.
- Read `$?` on the line straight after the command, or not at all.

## Cleanup

- Create a temporary file or directory with `mktemp` and set its removal in an `EXIT` trap on the next line. Never build a temporary path from `$$` or a fixed name.

  ```bash
  work_dir=$(mktemp -d)
  trap 'rm -rf -- "$work_dir"' EXIT
  ```

- Keep one `EXIT` trap per script, calling a `cleanup` function when there is more than one thing to undo, and make it safe to run when setup stopped half way.
- For a diagnostic on an unexpected failure, add an `ERR` trap that prints `$BASH_COMMAND`, `$LINENO` and the status; `set -E` makes functions inherit it.

## Check

Check that each executable script sets strict mode, every handled failure is tested explicitly, errors go to stderr once, and every temporary path is created with `mktemp` and removed by an `EXIT` trap.
