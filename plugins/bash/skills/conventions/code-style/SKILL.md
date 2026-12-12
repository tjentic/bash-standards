---
name: code-style
description: "Use when writing, editing or reviewing Bash, in a script or inline such as a CI run: step: quoting, tests, functions, arrays, reading input, globbing or formatting."
---

# Bash code style

Owns syntax, idioms and formatting. [Error handling](../error-handling/SKILL.md) owns `set`, traps and exit status, and [naming](../naming/SKILL.md) owns names.

## Formatting

Leave layout to `shfmt -i 2 -ci -bn`: two-space indents, indented `case` items, binary operators starting a continued line. Put `then` and `do` on the line of their `if`, `for` or `while`.

## Quoting

- Double-quote every expansion: `"$var"`, `"${array[@]}"`, `"$(command)"`. Leave one unquoted only where splitting or globbing is the point, and then use an array instead when you can.
- Single-quote literal text that contains `$`, `\` or `!`.
- Pass `--` before an argument that may start with `-`, such as a path or user input: `rm -- "$file"`, `grep -- "$pattern" "$file"`.
- Guard a path built from a variable that must not be empty: `rm -rf -- "${build_dir:?}/out"`.

## Tests and arithmetic

- Test with `[[ ]]` in Bash and `(( ))` for numbers. Use `[ ]` only in a POSIX `sh` script.
- Compare strings with `==` and `!=` inside `[[ ]]`, and quote the right side unless it is a pattern.
- Substitute commands with `$(...)`, never backticks.

## Functions and variables

- Declare a function as `name() {`, without the `function` keyword.
- Declare every variable a function sets with `local`. Declare and assign on separate lines when the value is a command substitution, so its exit status survives: `local out; out=$(git rev-parse HEAD)`.
- Mark a constant `readonly` where it is assigned.
- Return data on stdout and success or failure as the exit status. Set no global from a function except through a `declare -n` reference the caller names.

## Lists and commands

- Hold a list or a command line in an array, never a space-separated string, and never run a command built as a string with `eval`.

  ```bash
  args=(--archive --delete)
  if [[ $dry_run == true ]]; then args+=(--dry-run); fi
  rsync "${args[@]}" -- "$src/" "$dest"
  ```

- Read lines with `while IFS= read -r line; do ...; done < "$file"`, and command output into an array with `mapfile -t lines < <(command)`. Leave the global `IFS` alone; set it only for the one `read`.
- Iterate files with a glob under `shopt -s nullglob`, or `find ... -print0` read with `read -r -d ''`. Never parse `ls`.
- Print with `printf`, which handles a leading `-` and backslashes the same everywhere; use `echo` only for a fixed string.
- Write multi-line text with a heredoc, `<<'EOF'` when it must not expand.
- Use parameter expansion (`${path##*/}`, `${name%.txt}`, `${var:-default}`) over `basename`, `dirname`, `sed` or `cut` on a single value.

## Check

Run `shfmt -i 2 -ci -bn -d` and `shellcheck` with no findings, and check that every expansion is quoted or is an intended split, lists are arrays, and no function leaks a variable without `local`.
