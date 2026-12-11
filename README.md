# couchbase-agent-skills

Skills for coding agents (Claude Code) that build with Couchbase Lite tooling.

| Skill | What it does |
|---|---|
| [edge-agent](skills/edge-agent/SKILL.md) | Designs and scaffolds an edge agent on nushell and [nu_plugin_cblite](https://github.com/couchbaselabs/nu_plugin_cblite): sense, remember, decide (queries and a small model), act, coordinate (watch, sync). Interviews you, starts from a runnable template and the closest example, and checks the result against the pitfalls found while building the plugin's examples. |

## Install

Copy a skill folder into your project or your user skills:

```powershell
Copy-Item -Recurse skills/edge-agent .claude/skills/edge-agent    # this project
Copy-Item -Recurse skills/edge-agent ~/.claude/skills/edge-agent  # every project
```

Or install the repository as a Claude Code plugin (it has a `.claude-plugin/plugin.json`).

## Compatibility

The skill describes commands and behaviour as of nu_plugin_cblite commit `cb010d9` and nushell 0.117,
on Windows. The commands, flags and pitfalls it lists can change with the plugin; when they do, this
repository needs an update. The template mirrors `examples/12-agent-template` in the plugin repository,
where it is run and kept working.

## Not verified

The skill has not been exercised with a coding agent end to end, and its frontmatter has not been
checked by a skill loader. The template has been run against the plugin with a simulated sensor only.
