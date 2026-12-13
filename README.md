# Bash standards

Conventions for coding agents writing or reviewing Bash and POSIX shell scripts, published as the `bash` plugin for Claude Code and Codex.

## Using the conventions

Each convention lives in full in the skill that applies it, so invoking the skill loads the whole rule. Use the skills relevant to the change.

| Skill | What it covers |
| --- | --- |
| [`bash:code-excerpts`](plugins/bash/skills/conventions/code-excerpts/SKILL.md) | Quoting shell scripts in reviews and explanations |
| [`bash:code-style`](plugins/bash/skills/conventions/code-style/SKILL.md) | Quoting, `[[ ]]`, functions and `local`, arrays, reading input, globbing and shfmt |
| [`bash:dependency-selection`](plugins/bash/skills/conventions/dependency-selection/SKILL.md) | External commands, GNU and BSD differences, `jq`, `curl` and downloaded tools |
| [`bash:domain-design`](plugins/bash/skills/conventions/domain-design/SKILL.md) | What belongs in a script, its interface and its data |
| [`bash:error-handling`](plugins/bash/skills/conventions/error-handling/SKILL.md) | Strict mode, reporting failures, exit statuses, `mktemp` and traps |
| [`bash:naming`](plugins/bash/skills/conventions/naming/SKILL.md) | Script, library, function and variable names |
| [`bash:project-layout`](plugins/bash/skills/conventions/project-layout/SKILL.md) | `bin/`, `lib/`, `tests/` and the order of a script |
| [`bash:testing`](plugins/bash/skills/conventions/testing/SKILL.md) | bats, stubbing commands and isolating the filesystem |
| [`bash:toolchain`](plugins/bash/skills/conventions/toolchain/SKILL.md) | Bash or POSIX `sh`, shebangs, ShellCheck, shfmt and the CI gate |

### Load the conventions in an agent session

Every tjentic plugin is installed from one marketplace, `tommystandards/marketplace`, as `<name>@tjentic`, at the commit it pins. This repository publishes no marketplace of its own. Once `bash` is listed in the marketplace's [`plugins.toml`](https://github.com/tommystandards/marketplace/blob/main/plugins.toml), register the marketplace and install it in the intended checkout.

- **Claude Code.** Run `claude plugin marketplace add tommystandards/marketplace`, then `claude plugin install bash@tjentic --scope local`.
- **Codex.** Run `codex plugin marketplace add tommystandards/marketplace`, then `codex plugin add bash@tjentic`.

A project or client set up before 13 Dec 2026 names `tjentic/marketplace` or `tjentic/plugin-template`. Move it to the new home:

- **A project.** Run `repo-standards apply . --workflow` from plugin-template's current `main`. It rewrites the marketplace address in both clients' settings and a generated `repository-standards.yml` caller.
- **Claude Code.** Run `claude plugin marketplace remove tjentic`, then `claude plugin marketplace add tommystandards/marketplace`.
- **Codex.** Run `codex plugin marketplace remove tjentic`, then `codex plugin marketplace add tommystandards/marketplace`.

For an existing project, run `repo-standards apply . --select bash` from [plugin-template](https://github.com/tommystandards/plugin-template#set-up-a-repository) to select it in both clients' project settings.

This plugin ships no hooks. For a pull request or working change, use [the shared `dev:review` skill](https://github.com/tommystandards/dev-standards) to review the whole change against its adopted standards.

## Layout

The one plugin, `bash`, lives at `plugins/bash/` and keeps its skills in `skills/conventions/<name>/SKILL.md`. Both manifests, `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`, list that folder. [plugin-template](https://github.com/tommystandards/plugin-template#how-a-publisher-is-laid-out) documents the structure and checks it in CI.

## Contributing

Read [AGENTS.md](AGENTS.md). Follow the shared `dev:adopting-conventions` task when proposing a shared rule.
