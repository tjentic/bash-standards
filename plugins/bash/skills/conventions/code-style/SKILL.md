---
name: code-style
description: Use when writing or reviewing Bash syntax, quoting, expansions, argument lists, reading input, printing output or ShellCheck suppressions.
---

# Bash code style

Owns syntax, quoting, expansions, argument lists, reading input, printing output, layout and lint suppressions.

[naming](../naming/SKILL.md) owns names, and [toolchain](../toolchain/SKILL.md) owns how shfmt and ShellCheck run.

## Layout and lint

- Leave all layout to shfmt.
- Suppress a ShellCheck finding on the narrowest command, with its code and a reason: `# shellcheck disable=SC2034 # read by the sourcing script`.

## Expansions and arguments

- Double-quote every expansion that holds data: `"$file"`, `"$(cmd)"`. Pass a list on with `"$@"` or `"${items[@]}"`.
- Build a command whose arguments vary as an array and run it as `"${cmd[@]}"`, instead of a string passed to `eval`, `bash -c` or an unquoted expansion.
- Use `$(...)` for command substitution, `[[ ... ]]` for tests and `(( ... ))` for arithmetic.
- In `[[ ]]`, quote the right side of `==`, `!=` and `=~` to match it literally; leave it unquoted only for an intended pattern.
- Check that input matches `^[0-9]+$` before using it in arithmetic or as an array index, and read it as `$((10#$n))` when it may have leading zeros.
- Declare each variable a function uses with `local`.

```bash
args=(--output "$output_dir")
if ((verbose)); then
  args+=(--verbose)
fi
report "${args[@]}" -- "${files[@]}"
```

## Input and output

- Print data with `printf '%s\n' "$value"`, not `echo`. Keep the format string a literal and pass data as arguments.
- Pass `--` before operands that can start with `-`, to every command that accepts it.
- Read lines with `while IFS= read -r line`.
- List files with a glob or `find` rather than `ls` output. Pass filenames between commands NUL-delimited: `find ... -print0` read with `read -r -d ''` or `mapfile -d ''`.

```bash
while IFS= read -r -d '' file; do
  printf '%s\n' "$file"
done < <(find "$dir" -name '*.txt' -print0)
```

## Check

Check that every data expansion is quoted, varying arguments are arrays, no command is built as a string, input reads use `IFS= read -r`, filenames travel NUL-delimited and each suppression names its code and reason.
