---
name: domain-design
description: Use when deciding whether a task belongs in a shell script, designing a script's interface of arguments, environment, streams and exit status, or modelling its data.
---

# Bash domain design

Owns what a shell script is for, its interface and how it holds data. [Error handling](../error-handling/SKILL.md) owns exit statuses, and [dependency selection](../dependency-selection/SKILL.md) owns the commands it calls.

## What belongs in a script

- Write a script to run and connect other programs: build, release, install, CI steps and thin wrappers.
- Write it in the project's language instead when it needs records or nested data, floating-point arithmetic, concurrency beyond background jobs, error recovery across many steps, or grows past a few hundred lines. Move a script that crosses that line rather than extending it.

## Interface

- Treat arguments, the environment variables it reads, stdin, stdout, stderr and the exit status as the script's whole contract, and describe each in its `--help` text.
- Take input from arguments, with an environment variable for a setting that applies across calls, such as a token or an endpoint.
- Print results on stdout in a form the next command can read: one item per line, or JSON through `jq`. Send progress and diagnostics to stderr.
- Make a script that changes state safe to run again: check before creating, and replace a file by writing a temporary file beside it and renaming it into place.
- Offer `--dry-run` on a script that deletes, deploys or publishes.

## Data

- Hold a list in an indexed array and a lookup in an associative array (`declare -A`), never a delimited string.
- Keep values whole: pass each as its own argument, never split or rejoin them on spaces.

## Check

Check that the task needs no data structure the shell lacks, the `--help` text states every input, output and exit status, and a rerun after a partial run is safe.
