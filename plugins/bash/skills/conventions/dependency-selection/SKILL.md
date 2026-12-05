---
name: dependency-selection
description: Use when a Bash script needs an external command, a sourced library or a parser for structured data, or when reading configuration.
---

# Bash dependency selection

Owns which external commands and sourced code a Bash script depends on.

[toolchain](../toolchain/SKILL.md) owns the Bash version, and [domain-design](../domain-design/SKILL.md) owns when to leave Bash.

- Parse structured data with a command built for it, such as `jq` for JSON.
- Use only an external command's POSIX options, unless the README names the GNU or BSD variant the script requires.
- Check each required external command once at startup with `command -v`, and exit with a message naming any that is missing.
- Source only code in the repository or at a fixed, versioned path. Read configuration as data, with `read` or a parser, instead of sourcing it.

```bash
for command_name in jq curl; do
  if ! command -v "$command_name" >/dev/null; then
    printf 'report needs %s\n' "$command_name" >&2
    exit 1
  fi
done
```

## Check

Check that structured data goes through a parser, every required command is checked at startup, non-POSIX options are declared, and nothing outside the repository or a fixed path is sourced.
