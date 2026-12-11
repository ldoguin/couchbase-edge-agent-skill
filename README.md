# couchbase-agent-skills

Skills for coding agents (Claude Code) that build with Couchbase Lite tooling.

| Skill | What it does |
|---|---|
| [edge-agent](skills/edge-agent/SKILL.md) | Designs and scaffolds an edge agent on nushell and [nu_plugin_cblite](https://github.com/couchbaselabs/nu_plugin_cblite): sense, remember, decide (queries and a small model), act, coordinate (watch, sync). Interviews you, starts from a runnable template and the closest example, and checks the result against the pitfalls found while building the plugin's examples. |

| [tauri-edge-app](skills/tauri-edge-app/SKILL.md) | Designs and scaffolds the on-device app side with Tauri 2, React/TypeScript, [tauri-plugin-cblite](https://github.com/ldoguin/tauri-plugin-cblite) and [tauri-plugin-litert](https://github.com/ldoguin/tauri-plugin-litert): offline capture, local search and RAG, an on-device model or LLM, sync to Sync Gateway or peers. Starts from the reference app [tauri-cblite-litert](https://github.com/ldoguin/tauri-cblite-litert) and the A2A/ANP peer-to-peer agent mesh in [tauri-cblite-litert-anp](https://github.com/ldoguin/tauri-cblite-litert-anp). |

Together: the edge-agent skill builds the headless side (nushell scripts on gateways and servers), the tauri-edge-app skill the screen and capture side, and they sync with each other.

## Install

Copy a skill folder into your project or your user skills:

```powershell
Copy-Item -Recurse skills/* .claude/skills/    # this project
Copy-Item -Recurse skills/* ~/.claude/skills/   # every project
```

Or install the repository as a Claude Code plugin (it has a `.claude-plugin/plugin.json`).

## Compatibility

The edge-agent skill describes commands and behaviour as of nu_plugin_cblite commit `cb010d9` and nushell 0.117,
on Windows. The tauri-edge-app skill describes tauri-plugin-cblite `7107116`, tauri-plugin-litert `a4e6184`, tauri-cblite-litert `0981997` and tauri-cblite-litert-anp `a703eb9`. The commands, flags and pitfalls it lists can change with the plugin; when they do, this
repository needs an update. The template mirrors `examples/12-agent-template` in the plugin repository,
where it is run and kept working.

## Not verified

Neither skill has been exercised with a coding agent end to end, and their frontmatter has not been
checked by a skill loader. The tauri-edge-app skill was written from the repositories' READMEs and a read of the reference app: the Tauri apps were not built or run while writing it. The template has been run against the plugin with a simulated sensor only.
