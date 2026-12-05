---
name: domain-design
description: Use when designing a Bash command's arguments, options, output streams or exit statuses, or deciding whether a task belongs in Bash at all.
---

# Bash domain design

Owns a command's interface, its arguments, streams and exit statuses, and which work Bash takes on.

- Write a command's data to stdout, and every diagnostic, prompt and progress message to stderr.
- Exit 0 on success and 2 on a usage error. Give each other outcome a caller handles differently its own status between 1 and 125, and document it in the usage text.
- Check the argument count before reading a positional parameter. On a wrong count or unknown option, print the usage to stderr and exit 2; for `--help`, print it to stdout and exit 0.
- Parse short options with `getopts`, and treat `--` as the end of options.
- Keep Bash to running commands and joining their streams. Write the work in a language with structured data when it needs nested records, floating-point numbers, NUL bytes in values or binary data, or edits JSON, YAML or XML beyond what a command such as `jq` does.

```bash
usage='Usage: report [-v] INPUT'
if [[ ${1-} == --help ]]; then
  printf '%s\n' "$usage"
  exit 0
fi
if (($# != 1)); then
  printf '%s\n' "$usage" >&2
  exit 2
fi
```

## Check

Check that stdout carries only data, every status is documented and distinct for each outcome a caller acts on, usage errors exit 2, and no structured-data work is written in Bash.
