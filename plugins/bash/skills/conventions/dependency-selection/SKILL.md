---
name: dependency-selection
description: Use when writing or reviewing shell that calls an external command, parses JSON or other structured data, downloads a tool, or relies on GNU or BSD behaviour.
---

# Bash dependency selection

Owns which external commands a script relies on and how it consumes them. [Domain design](../domain-design/SKILL.md) owns when a task has outgrown the shell.

- Rely on Bash builtins and POSIX utilities first. Name every other command a script needs in its usage text, and check for them at the start of `main`:

  ```bash
  for cmd in jq curl; do
    command -v "$cmd" >/dev/null || die "requires $cmd"
  done
  ```

- Find a command with `command -v`, never `which`.
- Use only options POSIX defines, or declare the script GNU-only in its usage text and run it only where GNU tools are installed. `sed -i`, `date -d`, `readlink -f`, `grep -P` and `stat -c` differ on macOS and BSD.
- Parse JSON with `jq` and YAML with `yq`, never with `grep`, `sed` or `awk`. Build JSON with `jq -n --arg`, never by string interpolation.
- Call `curl` with `--fail --silent --show-error --location`, and pass a secret through a file or stdin, never an argument that `ps` shows.
- Pin a tool a script downloads to an exact version and verify its checksum before running it. Never pipe a download into a shell.

## Check

Check that every non-POSIX command is named and checked up front, structured data goes through `jq` or `yq`, and each download is pinned and verified.
