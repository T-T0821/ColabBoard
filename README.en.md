<img src="crates/board-web/assets/brand/logo.svg" width="72" height="72" alt="Graboard logo">

# Graboard

[日本語](README.md) | **English**

> The product is called **Graboard** (グラボード in Japanese). The repository and crate names (`colabboard` / `board-*`) and the internal storage keys (`colabboard.*`) keep the old name so that existing data carries over.

A realtime collaborative whiteboard for the web, like Miro or FigJam.
Both the client and the server are written in **pure Rust**, and rendering is done on the GPU with wgpu (WebGPU / WebGL2).

![Two browsers open the same board; when one (B) adds a sticky note and a pen stroke, it appears on the other (A) immediately](docs/images/collab.gif)

The main documentation is written in Japanese ([README.md](README.md), [docs/](docs/)). This page is a concise English summary of the key sections.

## Highlights

| | |
| --- | --- |
| **All Rust, one language** | The browser client (WASM), the rendering engine, the sync server and the data model are all Rust. The data model (`board-core`) is shared as-is by client and server, so they never disagree on how to interpret a board. |
| **GPU rendering that stays fast as boards grow** | Each element is one 40-byte instance, and all elements are drawn with a single draw call. Off-screen and sub-pixel elements are culled on the GPU, block culling and a spatial index keep hit-testing near the viewport, and panning only uploads 96 bytes of camera data. Hit-testing takes about 1.5 µs even with one million elements. Numbers and how to reproduce them: [docs/benchmarks.md](docs/benchmarks.md). |
| **Crisp at any zoom level** | Rounded corners, borders, shadows, ellipses, stars and other shapes are computed with SDFs in the fragment shader. Text is also rendered on the GPU, with Japanese IME support. |
| **Conflict-free collaboration with CRDTs** | Boards are stored with [yrs](https://github.com/y-crdt/y-crdt) (a Yjs-compatible CRDT), so everyone converges to the same state. **Works offline**: boards are cached in IndexedDB and the app shell in a Service Worker, and changes merge automatically on reconnect. Undo/redo only undoes your own changes. |
| **Easy to self-host** | The server is a single binary that stores everything in one embedded database file ([redb](https://github.com/cberner/redb)). No external database or cloud service is needed, and the same server serves the built client. |
| **Ready for meetings** | Timer, dot voting, auto-arranging sticky notes, presenter mode (everyone follows your view), templates, mind maps, and AWS / Azure / Google Cloud architecture diagram parts. Optional AI features (summarizing and grouping sticky notes, generating diagrams from text) use Claude. |
| **Accounts and permissions** | Login, per-board member invitations (view / comment / edit), and permission-scoped share links. The server drops updates from users without edit permission. |
| **Works without WebGPU** | Falls back to WebGL2 automatically in browsers without WebGPU. |

## Features (summary)

- **Canvas and editing**: infinite canvas, sticky notes, shapes, text, connectors that follow the shapes they connect, pen / highlighter / eraser, frames, smart guides and snapping, copy & paste, grouping, alignment, locking.
- **Diagrams**: UML and ER parts and line ends, auto layout, import and export of Mermaid / PlantUML / draw.io, mind maps, cloud architecture diagrams, turning hand-drawn strokes into clean shapes, and on-device speech and handwriting recognition (Whisper running in the browser via candle).
- **Collaboration**: realtime editing with live cursors, server-side persistence, offline editing, board list and search, sharing and publishing to the web (with OGP preview images), iframe embedding, comments with mentions and due dates, email / push notifications, version history.
- **Meetings and workshops**: facilitation panel (timer, voting, presenter mode), slideshow of frames, 59 templates, private work areas, voice calls (WebRTC), direct peer-to-peer connection without a server, short video notes, AI meeting facilitator and live minutes.
- **Integrations**: Slack notifications, managing boards as diff-friendly files in a GitHub repository, REST API ([docs/api.md](docs/api.md)), CLI ([docs/cli.md](docs/cli.md)), WASM plugins ([docs/plugins.md](docs/plugins.md)).
- **Desktop app** (Windows / macOS / Linux, Tauri): includes the server, so it works fully offline on one PC, and can also connect to a team server ([docs/desktop.md](docs/desktop.md)).

The UI is available in Japanese and English. By default it follows the browser language (Japanese if it starts with `ja`, otherwise English), and it can be switched in the app.

## Getting started

Requirements: Rust 1.88 or later and [trunk](https://trunkrs.dev/).

```sh
rustup target add wasm32-unknown-unknown
cargo install trunk --locked

# 1. Build the web client
(cd crates/board-web && trunk build --release)
# 2. Start the sync server (it also serves the built client)
cargo run -p board-server --release
# → open http://localhost:8080
```

To try it without a server, `cd crates/board-web && trunk serve` opens a page that works within that tab (it goes offline automatically when no server is found).
While developing the client, keep the server running and use `trunk serve` (`/ws` and `/api` are proxied to the server).

A Dev Container configuration is included in [.devcontainer/](.devcontainer/) (Rust with the wasm32 target, rustfmt, clippy, trunk and Node.js).

**Demo**: every push to `main` publishes a serverless build to GitHub Pages ([.github/workflows/pages.yml](.github/workflows/pages.yml)). Editing, local storage, direct P2P connections and in-browser AI work there; features that need a server (login, board list, calls, Claude-based AI) do not.

**Cloud provider icons**: the official AWS, Azure and Google Cloud icons are not redistributable with the source code, so they are not in this repository. Run `tools/fetch-cloud-icons.sh` to download them into `crates/board-web/assets/cloud-icons/` before `trunk build`. Without them, diagram parts are drawn as colored shapes.

## Self-hosting

Full guide (Docker, systemd, reverse proxy, backups) in Japanese: [docs/self-hosting.md](docs/self-hosting.md).

```sh
docker compose up -d          # → http://localhost:8080 (data in the colabboard-data volume)
```

Pre-built images are published to GHCR on every `v*` tag (linux/amd64):

```sh
docker run -d -p 8080:8080 -v colabboard-data:/data ghcr.io/t-t0821/colabboard:latest
```

Without Docker, build a single binary with the client embedded, or download one for Linux (x86_64 / aarch64) from [GitHub Releases](https://github.com/T-T0821/ColabBoard/releases):

```sh
(cd crates/board-web && trunk build --release)
cargo build -p board-server --release --features embed
DATA_DIR=/var/lib/graboard PORT=8080 ./target/release/board-server
./target/release/board-server healthcheck   # health check (exit code reflects /healthz)
```

**When serving over HTTPS, put a reverse proxy in front (it must pass the `/ws` WebSocket) and always set `COOKIE_SECURE=1`** (and `TRUST_PROXY=1` behind the proxy). Rate limiting, account/board/connection limits and security headers such as CSP are built in; see the checklist in [docs/self-hosting.md](docs/self-hosting.md#公開前の守り).

Key environment variables (the full list is in [README.md](README.md#セルフホスト) and [docs/self-hosting.md](docs/self-hosting.md#環境変数)):

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `8080` | Listen port |
| `DATA_DIR` | `data` | Where `boards.redb` is stored. Empty disables persistence |
| `STATIC_DIR` | `crates/board-web/dist` | Client files to serve (not needed with the `embed` build) |
| `COOKIE_SECURE` | `0` | Set to `1` when serving over HTTPS (adds `Secure` to the login cookie and enables HSTS) |
| `TRUST_PROXY` | `0` | Set to `1` behind a reverse proxy (client IP from `X-Forwarded-For`, used for rate limiting) |
| `ANONYMOUS_BOARDS` | `1` | `0` disables boards that anyone can create and edit without logging in |
| `PUBLIC_URL` | – | Public URL, used for links in notifications |
| `ANTHROPIC_API_KEY` | – | Enables the AI features (Claude) for users with edit permission |
| `OIDC_ISSUER` / `OIDC_CLIENT_ID` / `OIDC_CLIENT_SECRET` / `OIDC_REDIRECT_URL` | – | OpenID Connect SSO |
| `BACKUP_LOCATION` | `DATA_DIR/backups` | Periodic backups (`file://` or `s3://`) |

## Architecture

| Crate | Role |
| --- | --- |
| `board-core` | Data model (shapes, strokes, boards; CRDT and undo with yrs), shared meeting state, camera math and editing operations. No rendering or networking dependencies |
| `board-render` | wgpu rendering engine (WGSL shaders, GPU text with glyphon / cosmic-text) |
| `board-web` | Browser client (WASM): canvas, input, HUD, WebSocket connection and cursors |
| `board-server` | Sync server (axum + tokio). Relays yrs updates per room and persists them to redb |
| `board-types` | JSON types for the REST API and plugins |
| `board-sdk` | Rust client for the REST API (`graboard-sdk`) |
| `board-plugin` | Crate for writing WASM plugins (`graboard-plugin`) |
| `board-export` | CPU (no GPU) rendering to PNG / PDF, shared by the CLI, server-side export and OGP images |
| `board-cli` | Command-line tool `graboard` |
| `board-files` | Heavy file processing (PDF, Excel, ...) in a separate wasm loaded on demand in Web Workers |
| `board-ai` | In-browser speech recognition (Whisper with candle) in a separate wasm |
| `board-bench` | Reproducible benchmarks |
| `board-desktop` | Desktop app (Tauri), in a separate workspace because it needs the OS WebView development libraries |

Sync uses a single binary WebSocket per client carrying yrs (Yjs-compatible) updates and cursor positions. On connect the server sends the whole board and the client sends back only what the server is missing; after that only diffs flow in both directions.

## Development

```sh
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo clippy -p board-web --target wasm32-unknown-unknown -- -D warnings
cargo test --workspace   # includes naga validation of the shaders
cargo deny check         # dependency licenses and advisories (cargo install cargo-deny --locked)
```

See [CONTRIBUTING.md](CONTRIBUTING.md) (in Japanese) for contribution guidelines. Please report security issues privately as described in [SECURITY.md](SECURITY.md).

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.

Some bundled data is under other licenses — notably the handwriting recognition samples `crates/board-core/src/handwriting/glyphs.bin`, derived from [KanjiVG](https://kanjivg.tagaini.net/) (© Ulrich Apel, CC BY-SA 3.0) and the Hershey fonts, and the bundled Noto Sans JP subset (SIL Open Font License 1.1). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for details.
