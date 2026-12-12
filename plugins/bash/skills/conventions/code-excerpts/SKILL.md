---
name: code-excerpts
description: Use when quoting shell code in a review, explanation, chat reply, pull request, issue or other written text.
---

# Shell code excerpts

Owns how shell scripts are quoted in an explanation.

Quote each file verbatim in its own `bash` block (`sh` for a POSIX script) at the top level of the answer, not inside a list item, under a line naming the file and starting line. Replace the shebang, the `set` line and other lines the point doesn't need with `...`. Show a command and its output in a `console` block with a `$ ` prompt.

`bin/deploy:14`

````bash
...
deploy() {
  local target=$1
  rsync -a -- "$build_dir/" "$target"
  ...
}
````

## Check

Check that each excerpt names its file and line and is verbatim.
