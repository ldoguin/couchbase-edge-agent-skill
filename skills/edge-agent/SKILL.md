---
name: edge-agent
description: Design and scaffold an edge agent that runs on nushell with nu_plugin_cbl (Couchbase Lite): it senses data (CLI output, sensors, files, MQTT dumps), decides with queries and a small ONNX/LiteRT model, acts by writing tasks or alerts, reacts with cbl watch, and optionally syncs with other sites or Sync Gateway. Use when the user wants an agent, gateway, buffer or monitor that runs offline on an edge box, a build server, a warehouse or a laptop, or asks how to coordinate several such agents over a local network.
---

# Building an edge agent with nu_plugin_cbl

An edge agent here is a nushell script plus a Couchbase Lite database. It follows one loop:

**sense -> remember -> decide -> act -> coordinate**

- **sense**: read what comes in (a spool file of JSON lines, `kubectl`/`gh`/`syft` output, a CSV, a scanner export) and write it with ONE `cbl doc import` per batch.
- **remember**: everything lives in the local database (documents, FTS, vector index, expiry, encryption).
- **decide**: a N1QL aggregate plus an ONNX/LiteRT model (`PREDICTION()` in the query, or `cbl prediction run`), or plain rules. An LLM can replace the rules, the loop stays the same.
- **act**: write a task, request or alert as a document; print; call another CLI.
- **coordinate**: `cbl watch` wakes the agent on changes; replication shares a board with other sites.

Read `why.md` and `examples/README.md` in the plugin repo (github.com/couchbaselabs/nu_plugin_cblite) first if you have not. The examples are the reference implementations: 07 (buffer + batch + model + alert), 08 (watch), 09 (windowed comparison), 10 (live dashboard over SSE), 11 (several sites, LAN only, conflict resolver).

## Workflow

1. **Interview the user** (ask only what is missing):
   - What does the agent sense, how often, in what format? Where does it come from (file, pipe, broker, API)?
   - What decision or alert is wanted? Is a model needed, or are rules enough? If a model: ONNX or `.tflite`, what inputs?
   - One site or several? If several: how do they reach each other (LAN, VPN, Sync Gateway, never)? Who may write what?
   - Constraints: offline for how long, volume per second, retention, encryption, who reads the alerts.
2. **Pick the pattern** from the table below, then copy `template/agent.nu` (single site, runs as is) and the closest example, and adapt. Do not write the agent from scratch.
3. **Run it for real** with simulated input before declaring it done. Show the output. Never claim a result you have not run.
4. **Check the pitfalls list** below against the code.
5. **Report** what was run, what was simulated (a spool file standing in for a broker, a rule standing in for an LLM), and what was not tested (real network, real broker, real volume).

| Need | Pattern | Start from |
|---|---|---|
| Buffer a stream, batch-write, score, alert | spool file + `cbl doc import` + aggregate + model + `cbl watch` | example 07 |
| "Is this normal for this source?" | two windows (usual vs recent) and a ratio as model input | example 09 |
| React to change, no polling | `cbl watch` (collection or `--query`), `--heartbeat` when output may be abandoned | example 08 |
| A live page or API fed by data | http-nu + `cbl watch --query | to sse` | example 10 |
| Several sites coordinating | per-site DB + TLS listener + `cbl replication watch` + a board of task documents + conflict closure | example 11 |
| Memory / retrieval for an LLM agent | documents + vector index + FTS | examples 03, 05 |

## When the user also needs a screen or a phone

The agent here is headless. If people must capture photos or forms, read results on a phone, or chat with a local model, that is an app: use the **tauri-edge-app** skill (Tauri 2 + tauri-plugin-cblite + tauri-plugin-litert). Both sides use Couchbase Lite and the same replication, so the app and the agent meet through a Sync Gateway or peer to peer. Agree early on collection names and document shapes, and give every document ONE writer (the app writes captured facts and requests, the agent writes decisions and results), which removes most conflicts.

## Setup (build, register)

- Build `cargo build --release --features enterprise` (add `litert` for `.tflite`). Listeners, `replication-db`, embedders and `prediction run` are enterprise only. Vector search also needs the Couchbase Lite Vector Search extension (`CBLITE_VECTOR_SEARCH_PATH`).
- Nushell must be the version the plugin was built for (0.117 at the time of writing). `plugin add` the binary, keep its `libs/` folder next to it.
- Create one database per site with `cbm-env register cbl <name> <dir>` and select it with `cbm-env use cbl <name>`. Pass `-s <scope> -c <collection>` explicitly in scripts.

## Design rules that keep agents correct

- **Batch writes.** One `cbl doc import` for a batch is a single transaction (measured 17k to 46k docs/s against about 2k/s one call at a time). Give readings a time to live in a separate pass.
- **Model facts as separate documents, not as a counter.** Stock moves, readings, shipments: one document each with a unique id. Merging then needs no resolver. Put only decisions (claims, status) on shared documents.
- **Make coordination idempotent.** A request has a deterministic id (`req-<sku>-<site>`), so asking twice is a no-op. Claim in one pass, act on a claim in a LATER pass, after a sync has said who won.
- **Resolve conflicts on purpose.** `cbl replication watch --conflict-resolver {|c| ...}` takes a closure over `{id, local, remote, ...}` returning `"local"`, `"remote"`, `"delete"` or a merged record. Make the rule deterministic and the same on every site (larger surplus, then name). Sync twice (or all sites twice) so the winner reaches everyone.
- **Secure listeners.** `cbl listener start-bg <port> <scope.coll,...> --name <db> --db-path <dir> --tls --tls-cn <host> --tls-cert-out <pem> --username u --password p`. Clients pin the certificate with `--pinned-cert` (`replication watch` supports it since the fix in example 11's commit). An open listener (no TLS, no password) is open to the whole network.
- **Keep the agent's "reasoning" honest.** If rules stand in for an LLM or a model, say so in the comments and the report.

## Pitfalls found while building the examples

- Nushell stops an idle plugin after 10 seconds, and registered models and loaded embedders go with it. Register the model again before each use (`try { cbl prediction register ... | ignore }`) or disable `plugin_gc` for `cbl`.
- `cbl query` returns a list of records, but ONE row comes back as a record, and no row as the string `No results`. Normalise with a `rows` helper before `where`/`each`.
- Whole numbers are stored as integers, so N1QL divides them as integers. Multiply by `1.0` for a ratio.
- An alias equal to a field name breaks the query (`AVG(kw) AS kw` fails: "no such column"). Name aliases differently, and do not name a collection like a field you select (`FROM plant.risk` with a `risk` field gave nested rows).
- `PREDICTION()` whose inputs are `AVG(CASE ...)` hung a query on Couchbase Lite 4.1.3. Use one aggregate query per window and `cbl prediction run`. Windowed averages written as `AVG(CASE WHEN ... END)` also count the other rows as 0.
- `cbl doc exist` returns text, not a boolean. Use `try { cbl doc get ... | ignore; true } catch { false }`.
- `cbl replication both` has no closure resolver or wait; use `cbl replication watch <url> <collections> -d both ...` (it blocks until the one-shot sync ends).
- A record spread that repeats a key fails in nushell. Use `merge`.
- One process owns a database file. Do not open the same folder from two processes; share through sync, or serve through one process (http-nu).
- `cbl watch` ends only when its output stream is dropped, and nushell tells the plugin only when it writes. Give long-lived watchers `--heartbeat <duration>` so abandoned ones stop.
- http-nu needs 0.19 or later (it embeds nushell 0.117, same as the plugin). Background `job spawn` output can interleave with the main output.
- Never kill every `nu` or `nu_plugin_cbl` process: stop only the ones you started.

## Verifying

- Run the script from a clean data folder and look at the output. For multi-site agents show each site's view after sync (they must agree).
- A repeatable check belongs in a nu test next to the example (see `tests/cblite_integration_test.nu`: `test_telemetry`, `test_secure_listener`).
- Say plainly which parts were simulated.

## Files in this skill

- `template/agent.nu` (a copy of `examples/12-agent-template/agent.nu` in the plugin repo): a runnable single-site agent (spool, batch import, aggregate + model, board, live-query alert, optional peers). Copy it and replace the marked parts.
