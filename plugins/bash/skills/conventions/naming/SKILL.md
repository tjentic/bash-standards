---
name: naming
description: Use when naming or renaming a shell script, a sourced library, a function, a variable or an environment variable.
---

# Bash naming

Owns the names of script files, functions and variables. [Project layout](../project-layout/SKILL.md) owns where files live.

## Files

- Name a command in kebab-case without an extension: `bin/release-notes`. It runs as a command, so callers never see its language.
- Name a sourced library for its subject with a `.sh` extension: `lib/log.sh`. A POSIX script run by `sh` keeps `.sh` too.

## Functions

- Name a function in `snake_case` with a verb for what it does: `fetch_release`, `print_usage`.
- Prefix a library's public functions with the library's name and `::`, so a caller can tell where each comes from: `log::info` in `lib/log.sh`.
- Start a helper that only its own file calls with `_`: `_log_format`.

## Variables

- Name a local or script variable in lowercase `snake_case`, which keeps it clear of the shell's and environment's uppercase names such as `PATH`, `HOME`, `IFS`, `USER` and `RANDOM`.
- Name an exported environment variable, and a `readonly` constant set at the top of a script, in `UPPER_SNAKE_CASE`. Prefix an environment variable the script reads with the tool's name: `RELEASE_NOTES_TOKEN`.
- Name a boolean for what is true, holding `true` or `false`: `dry_run=false`.
- Name an array in the plural: `files`, `hosts`.

## Check

Check that commands are kebab-case without an extension, libraries are `.sh`, functions are verbs in `snake_case` with a library prefix where public, and only exported or constant names are uppercase.
