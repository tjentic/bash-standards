---
name: toolchain
description: Use when choosing the supported Bash version, configuring ShellCheck or shfmt, or running the Bash syntax, lint and format checks locally or in CI.
---

# Bash toolchain

Owns the supported Bash version, the ShellCheck and shfmt configuration and the check gate.

[testing](../testing/SKILL.md) owns the behaviour tests.

- Name the oldest Bash the project supports in its README, and use only features that version has.
- Configure shfmt in `.editorconfig`, and run it with no parser or printer flags.
- Configure ShellCheck in a root `.shellcheckrc` holding `source-path=SCRIPTDIR` and `external-sources=true`.
- Find the files to check with `shfmt -f`, which includes scripts with no extension by their shebang.
- Run `bash -n` on one file per invocation.
- Pass every step locally and in CI:

  ```bash
  mapfile -d '' -t files < <(shfmt -f=0 .)
  wait "$!" || exit
  for file in "${files[@]}"; do
    bash -n -- "$file" || exit
  done
  shellcheck -- "${files[@]}" || exit
  shfmt -d -- "${files[@]}"
  ```

## Check

Check that the gate covers every Bash file, including extensionless executables and sourced libraries, runs `bash -n` once per file, and passes ShellCheck and shfmt with their configuration files.
