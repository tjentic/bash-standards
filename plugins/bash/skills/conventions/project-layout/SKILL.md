---
name: project-layout
description: Use when creating or moving a Bash executable, sourced library or test, or deciding what a sourced file may change in its caller.
---

# Bash project layout

Owns where Bash executables, libraries and tests live, and what an executable and a sourced library each own.

[naming](../naming/SKILL.md) owns file names.

- Put executables in `bin/`, sourced libraries in `lib/<library>/` and tests in `tests/`. In a mixed-language repository, put them under the component that owns the Bash code. Keep a repository's existing layout.
- Keep a script in one file until a second caller needs its functions.
- Start an executable with `#!/usr/bin/env bash`, mark it executable, and run it directly or with `bash`.
- Give a sourced library no shebang and no execute bit, and start it with `# shellcheck shell=bash`.
- Set shell options, traps, the working directory and `exit` only in an executable. A sourced library defines functions and variables, and leaves with `return`.
- Find a library from its executable's own path through `BASH_SOURCE[0]`, and check the directory change before sourcing.

```text
bin/report
lib/report/output.bash
tests/report.bats
```

```bash
#!/usr/bin/env bash
script_dir=$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd -P) || exit
source "$script_dir/../lib/report/output.bash" || exit
```

## Check

Check that executables, libraries and tests sit in their folders, each executable has the Bash shebang, and no sourced library sets options, traps or the working directory or calls `exit`.
