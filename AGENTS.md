# MemoryHub contributor instructions

MemoryHub is a shared memory service for teams. It collects raw Markdown from per-user agents, embeds it, and synthesizes per-user and cross-user summaries.

Start with [`docs/memoryhub-design.md`](docs/memoryhub-design.md) for the service design.

## Layout

The Cargo workspace contains the `memoryhub` service and the `memoryhub-mcp` server. See [`docs/mcp-server-design.md`](docs/mcp-server-design.md) for the MCP server design. Build and deployment assets live in `docker/`, and client integrations live in `plugins/`.

The `memoryhub` service uses the `acktor` actor framework on Tokio. `MemoryHub` (`memoryhub/src/supervisor.rs`) supervises the HTTP server, memory manager, and LLM service.

- `memoryhub/src/http/` — Axum REST, forwards to `MemoryManager`. Routes under `/v1/*`.
- `memoryhub/src/memory/` — `Storage`, `Indexer` (SQLite + sqlite-vec + FTS5), `Synthesizer`, plus per-request `FileOp` / `SearchOp`.
- `memoryhub/src/llm/` — `LlmService` with `Provider` trait (deepseek / openai / mock), `Embedder`, one `SynthesisTask` per target. Templates in `memoryhub/src/llm/prompts/`.

## Conventions

- Module style: `foo.rs` + `foo/` (no `mod.rs`).
- No `async_trait`; for dyn traits return `Pin<Box<dyn Future>>`.
- Supervisor handlers that await a child reply return `acktor::message::FutureMessageResult<M>`.
- Every `Handler::handle` starts with `debug_trace!("Handle command {:?}", msg);`.
- Logs: embed values in the prose, no `key=value` fields. Format errors with `e.report()` (`acktor::ErrorReport`).
- Timestamps: `chrono::Utc::now()`, not `SystemTime`.
- Memory paths (`memoryhub/src/memory/path.rs`): raw = `{username}/{agent_id}/{filename}` (`/`,`\` flattened to `_`); synthesized = `[{username}/]_synthesized/YYYY-MM-DD-NN.md`.
- `Cargo.toml`: deps sorted alphabetically, only used features.

## Commands

Run `cargo fmt` after editing any Rust file. Run the lint and test commands from the workspace root.

```sh
cargo clippy -- -D warnings
cargo test
```
