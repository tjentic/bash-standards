---
name: naming
description: Use when naming or renaming a Bash function, variable, constant, executable or sourced library.
---

# Bash naming

Owns how Bash functions, variables, constants and files are named.

- Name functions and unexported variables in `snake_case`: `write_report`, `output_dir`.
- Use `UPPER_CASE` only for exported environment variables and `readonly` constants.
- Choose names that reassign no Bash or environment variable (`PATH`, `HOME`, `IFS`, `PWD`, `RANDOM`, `SECONDS`).
- Prefix every function and global variable a sourced library defines with the library's name: `report_write` and `report_columns` in the `report` library.
- Name an executable for the command a user types, with no extension: `bin/report`. Name a sourced library `<responsibility>.bash`.

```bash
readonly REPORT_VERSION=2
export REPORT_HOME

report_write() {
  local line_count=$1
  printf '%s\n' "$line_count"
}
```

## Check

Check that functions and locals are `snake_case`, uppercase names are exported or `readonly`, no Bash or environment name is reassigned, and each library function and global carries the library's prefix.
