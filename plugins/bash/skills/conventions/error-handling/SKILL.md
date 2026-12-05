---
name: error-handling
description: Use when checking a Bash command's failure, using set -e or pipefail, capturing exit statuses, cleaning up temporary files or replacing a file.
---

# Bash error handling

Owns failure checks, exit statuses, shell error options, cleanup and replacing files.

[domain-design](../domain-design/SKILL.md) owns which status a command exits with.

## Failures

- Check every command whose failure matters, with `|| return`, `|| exit` or `if`.
- Write those checks even under `set -e`: it is off inside any function or compound command run as an `if`, `while` or `until` condition, in an `&&` or `||` list before its last command, or after `!`.
- Read `$?` in the command straight after the one it reports, or at the start of that `if`'s `else` branch. In `if ! cmd`, `$?` is the negated status.
- Assign a command substitution apart from `local`, `export`, `readonly` and `declare`: `local out; out=$(cmd) || return`.
- Set `pipefail`, or read `"${PIPESTATUS[@]}"` straight after the pipeline, wherever an earlier stage's failure matters. Under `pipefail`, a stage killed by SIGPIPE when a later one such as `head` exits early fails the pipeline with 141.
- Check a process substitution's status with `wait "$!"` after its output is read.

## Cleanup and files

- Create temporary files and directories with `mktemp`, check that it succeeded, then remove them in an `EXIT` trap whose action is single-quoted or a function.
- Write a command's output to a file other than any the command or its pipeline reads. Replace a file by writing a temporary file beside it with `mktemp -- "$file.XXXXXX"`, checking it, setting the mode the file needs, then moving it over the original with `mv`.

```bash
work_dir=$(mktemp -d) || exit
trap 'rm -rf -- "$work_dir"' EXIT

copy_report() {
  local source=$1 destination=$2
  if cp -- "$source" "$destination"; then
    return 0
  else
    local status=$?
    printf 'Could not copy %s\n' "$source" >&2
    return "$status"
  fi
}
```

## Check

Check that each command whose failure matters is checked without relying on `set -e`, no `local`, `export`, `readonly` or `declare` masks a substitution, temporary files are removed by a trap, and replaced files go through a temporary file and `mv`.
