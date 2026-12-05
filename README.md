# Bash standards

Bash conventions for coding agents, loaded in repositories with Bash scripts. They are published as the `bash` plugin for Claude Code and Codex.

## Using the conventions

Each convention lives in full in the skill that applies it, so invoking the skill loads the whole rule. Use the skills relevant to the change.

| Skill | What it covers |
| --- | --- |
| [`bash:code-style`](plugins/bash/skills/conventions/code-style/SKILL.md) | Quoting, arrays instead of command strings, tests and arithmetic, reading input, printing output and ShellCheck suppressions |
| [`bash:naming`](plugins/bash/skills/conventions/naming/SKILL.md) | Function, variable, constant, executable and library names, and library prefixes |
| [`bash:project-layout`](plugins/bash/skills/conventions/project-layout/SKILL.md) | Where executables, libraries and tests live, shebangs, and what a sourced library may change |
| [`bash:domain-design`](plugins/bash/skills/conventions/domain-design/SKILL.md) | A command's arguments, streams and exit statuses, and when to write the work in another language |
| [`bash:error-handling`](plugins/bash/skills/conventions/error-handling/SKILL.md) | Failure checks, `set -e` and `pipefail` limits, masked statuses, temporary files and replacing files |
| [`bash:testing`](plugins/bash/skills/conventions/testing/SKILL.md) | Bats, `run` and its status, stream assertions, stubs and the cases each test covers |
| [`bash:toolchain`](plugins/bash/skills/conventions/toolchain/SKILL.md) | The supported Bash version, ShellCheck and shfmt configuration, and the check gate |
| [`bash:dependency-selection`](plugins/bash/skills/conventions/dependency-selection/SKILL.md) | External commands, parsers for structured data, sourced code and configuration |

### Load the conventions in an agent session

Every plugin from this publisher is installed from the `tjentic/marketplace` marketplace as `<name>@tjentic`, at the commit it pins. The `bash` entry in the marketplace is still to be added; until then, `bash@tjentic` doesn't resolve.

Once it is listed, register the marketplace and install `bash` in the intended checkout.

- **Claude Code.** Run `claude plugin marketplace add tjentic/marketplace`, then `claude plugin install bash@tjentic --scope local`.
- **Codex.** Run `codex plugin marketplace add tjentic/marketplace`, then `codex plugin add bash@tjentic`.

## Layout

The one plugin, `bash`, lives at `plugins/bash/` and keeps its skills in `skills/conventions/<name>/SKILL.md`. Both manifests, `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`, list that folder. [plugin-template](https://github.com/tjentic/plugin-template#how-a-publisher-is-laid-out) documents the structure and checks it in CI.

## Contributing

Read [AGENTS.md](AGENTS.md).
