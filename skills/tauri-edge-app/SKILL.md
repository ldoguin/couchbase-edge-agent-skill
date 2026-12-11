---
name: tauri-edge-app
description: Design and scaffold the on-device app side of an edge system with Tauri 2, React/TypeScript, tauri-plugin-cblite (Couchbase Lite: documents, N1QL, blobs, live change events, replication) and tauri-plugin-litert (on-device LiteRT models: embeddings, inference, streaming LLM generation). Use when the user wants a desktop or Android app that works offline, captures data (photos, forms, notes), runs a local model or LLM, searches a local knowledge base (RAG), syncs with Sync Gateway or peers, or acts as the screen for nushell edge agents built with nu_plugin_cbl.
---

# Building an offline-first app on the Tauri + Couchbase Lite + LiteRT stack

This is the **screen and capture** side of an edge system. It pairs with the **edge-agent** skill, which is
the **headless** side (nushell scripts on gateways and servers). Both use the same Couchbase Lite engine and
the same replication protocol, so they meet through a Sync Gateway, or peer to peer.

| Layer | Technology | Role |
|---|---|---|
| UI | React + TypeScript on Tauri 2 | screens, capture (camera, forms, files), chat |
| Storage | `tauri-plugin-cblite` | documents, N1QL, blobs, live change events, replication |
| On-device ML | `tauri-plugin-litert` | `.tflite` inference and embeddings; `.litertlm` LLMs with streaming generation |
| Web fallback | an OpenAI-compatible API | only when running in a browser (no native plugins) |

Platforms: Linux, macOS, Windows and Android (iOS planned for the cblite plugin). The web build has no Couchbase
Lite: the reference app uses a localStorage backend with the same API surface.

Reference implementations, in order of usefulness:

1. `ldoguin/tauri-cblite-litert`: an offline RAG chatbot and many field demos (field inspection with photos, clinical notes, crop disease, retail, photo library, a sync panel). Read `src/lib/db.ts` (storage layer, both backends), `rag.ts` (chunk, embed, cosine retrieval, prompt), `llm.ts` (LiteRT-LM streaming plus web fallback), `hooks/useChat.ts` (the pipeline) and `src-tauri/capabilities/`.
2. `ldoguin/tauri-cblite-litert-anp` (folders `a2a/` and `anp/`): agents on Couchbase Lite whose transport is peer-to-peer replication, with A2A 1.0 and the Agent Network Protocol, a Tauri desktop app, and a headless node.
3. `ldoguin/tauri-plugin-cblite` and `ldoguin/tauri-plugin-litert`: the plugins' READMEs are the API reference.

## Workflow

1. **Interview** (ask only what is missing): who uses it and on what device; what is captured (text, photos as blobs, voice); what runs on the device (embeddings, classifier, LLM, which model files and sizes); what must work offline and for how long; what syncs, to where (Sync Gateway, other devices, nowhere); what is sensitive (encryption, field encryption, retention).
2. **Model the data first.** One collection per kind of document, named `scope.collection` (the reference app uses `_default.conversations`, `.messages`, `.knowledge`, `.config`, `.inspections`...). Facts (messages, readings, inspections) are one document each with a unique id; avoid shared counters. Put binary data in blobs (`saveBlob`) and store the digest in the document.
3. **Start from the reference app**, not from an empty Tauri template, if the use case is chat, RAG, or capture plus a model. Copy the storage layer (`db.ts`) and keep its two-backend shape so the UI never knows which one is active.
4. **Wire the two plugins** (below), then the pipeline, then sync.
5. **Run it** (`pnpm tauri dev`) and show real behaviour. Report what was run and what was not (Android, GPU, a real Sync Gateway, a real model).

## Wiring

**Rust side** (`src-tauri/Cargo.toml`, `lib.rs`): add `tauri-plugin-cblite` (feature `native-cbl`; add `enterprise` for AES-256 database encryption, field-level encryption and ONNX predictive models, desktop only) and `tauri-plugin-litert`; register `tauri_plugin_cblite::init()` and `tauri_plugin_litert::init()`. The reference app pins both by git revision: pin yours too. Check the plugins' real repository URLs before you write them into Cargo.toml (the cblite README's snippet has a typo in the repository name).

**Permissions** (`src-tauri/capabilities/default.json`): `cblite:default` and `litert:default`, or the individual `cblite:allow-*` / `litert:allow-*` permissions. A forgotten permission shows up as a rejected `invoke`.

**TypeScript** (`tauri-plugin-cblite`, `tauri-plugin-litert-api`):

- Database: `openDatabase(path, name, encryptionPassword?, ["_default.notes", ...])` (creates the collections and registers change listeners), `closeDatabase()`.
- Documents: `getDocument(collection, id)` (null if absent), `saveDocument(collection, id, body, encryptedFields?)` (it MERGES into an existing document).
- Queries: `executeQuery("N1QL", "SELECT ... FROM _default.notes WHERE type = $type", {type: "x"})` or `"JSON"`.
- Blobs: `saveBlob(base64, contentType)` returns a digest; `getBlobData(digest)` returns base64.
- Live updates: `onCollectionChanged(handler)` and `onReplicationStatus(handler)` return an unsubscribe function: call it on unmount.
- Replication: `startReplication(url, collection, "push" | "pull" | "both", {username, password} | {sessionId, cookieName?})`, `stopReplication()`. Status activity: Stopped, Offline, Connecting, Idle, Busy.
- LiteRT: `loadModel({modelId, modelPath, accelerator: "cpu" | "gpu" | "npu"})`, `createEmbedding({modelId, input})`, `runInference({modelId, inputs})`; LLMs with `loadLmModel`, `generate`, `generateStream` (tokens arrive as `litert-lm://chunk` events).

## The offline RAG pipeline (the reference pattern)

query -> embed (`.tflite` through LiteRT) -> cosine similarity over `knowledge` chunks stored in Couchbase Lite -> top-K chunks into the prompt -> LLM (`.litertlm`, streaming) -> the answer and the RAG source ids saved in `messages`. Chunks are about 400 characters with overlap, each stored with its embedding vector.

Things to get right: the tokenizer must match the embedding model's vocabulary (the reference app's whitespace tokenizer is a placeholder); retrieval is done in app code over the stored vectors, not by a database vector index; the embedder in the reference app takes int32 inputs.

## Sync, and meeting the nushell agents

- **Through Sync Gateway:** call `startReplication` per collection (or let a sync panel do it). A nushell agent on a gateway points `cbl replication watch` at the same endpoint and the same collections. Agree on collection names and document shape first; documents are JSON, so keep types simple.
- **Peer to peer:** the a2a/anp mesh uses a Couchbase Lite URL endpoint listener and replicators between peers, with no Sync Gateway. Their design rule is worth copying: every document has ONE writer (an inbox written by the origin, a task written by the owner), so peers never create conflicting revisions.
- **Same rule for app and agent:** the app writes requests and captured facts; the agent writes decisions and results; neither edits the other's documents. A task board then needs no conflict resolver. If you must share a document, decide the winner deterministically (see the edge-agent skill).

## Pitfalls

- The web build has no native plugins: guard with `isTauri()` and keep a fallback backend, or the UI breaks in the browser. The LiteRT web runtime needs cross-origin isolation headers (`Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Embedder-Policy: require-corp`).
- `saveDocument` merges: to remove a field you must handle it explicitly.
- Models are large: the app must handle a missing model file, download progress and the accelerator that is not available (GPU needs the matching manifest entries on Android).
- A single process owns a Couchbase Lite database. In the Tauri app the plugin owns it; code that needs the handle (the A2A hub) borrows a clone of the plugin's open database rather than opening the file again.
- On macOS the LiteRT-LM dylib is downloaded by the build: a stale cache gives `dyld: Library not loaded: @rpath/libLiteRtLmC.dylib`.
- On Windows the Couchbase Lite DLL (`cblite.dll`) must sit next to the executable for headless nodes.
- Vectors go stale when the embedding model changes. Store the model id (or URL) with the vectors, detect a change, and offer to re-embed everything (the reference app has a Re-embed All action).
- Streaming generation is event-based: unsubscribe from the chunk events when the component unmounts, and handle cancellation.
- Sensitive data: use the database encryption password and field-level encryption (enterprise feature), and decide retention (documents can expire).

## Not verified here

This skill was written from the repositories' READMEs and a read of the reference app's structure. The apps were not built or run while writing it. When using it, run `pnpm install` and `pnpm tauri dev` yourself and say what worked.
