<h1 align="center">Vivek Sheel Rishi</h1>

<p align="center">
  <b>Backend &amp; Applied AI Engineer</b><br/>
  Concurrency-safe backends · Database-backed systems · Reliable AI tooling
</p>

<p align="center">
  <a href="https://rishi.itsfolio.tech/">Portfolio</a> ·
  <a href="https://linkedin.com/in/viveksheelr">LinkedIn</a> ·
  <a href="https://leetcode.com/u/rishii-hub/">LeetCode</a> ·
  <a href="mailto:rishii2526@gmail.com">Email</a>
</p>

---

I build systems where correctness is the feature: Java/Spring and Python/FastAPI backends that hold up under concurrency, PostgreSQL data layers with idempotent state transitions, and deterministic CI gates that stop AI agents and ML models from regressing silently.

My favourite bugs are the quiet ones — a SQL clause that gets dropped instead of rejected, a boolean that coerces to `1.0`, a lock that lets two workers claim the same job. I find them, write the failing test, and fix them at the validation layer.

**Currently:** B.Tech ECE at Odisha University of Technology and Research (2028), previously Contract Software Engineer at Black Panther Fanworks, and open to **Backend/SDE and Applied AI/Agent Infrastructure internships for 2027**.

### What I work on

- **Backend systems** — Spring Boot, FastAPI, PostgreSQL/PostGIS, Redis; row-level locking, idempotent state machines, migration safety
- **Reliable AI tooling** — MCP agent safety testing, ONNX model CI gates, RAG evaluation, deterministic replay and regression detection
- **Real-time vision & native apps** — OpenCV pipelines at ~52 FPS on CPU, and a native .NET/WPF desktop app shipped to real users

---

### Open Source Contributions

| Project | Contribution | Status |
| :--- | :--- | :--- |
| [traceroot-ai/traceroot](https://github.com/traceroot-ai/traceroot) | Reject SQL `SAMPLE` clauses that the query rewriter silently dropped, turning a 10% sample into a full scan or an HTTP 500 ([#4488](https://github.com/traceroot-ai/traceroot/pull/4488)) | ✅ Merged |
| [traceroot-ai/traceroot](https://github.com/traceroot-ai/traceroot) | Stop widget filters coercing JSON booleans to numbers and accepting string-encoded `NaN`/`Infinity` on numeric fields ([#4490](https://github.com/traceroot-ai/traceroot/pull/4490)) | ✅ Merged |
| [checkstyle/checkstyle](https://github.com/checkstyle/checkstyle) | Regression coverage and test modernization for XPath checks ([#23802](https://github.com/checkstyle/checkstyle/pull/23802)) | ✅ Merged |
| [apache/fory](https://github.com/apache/fory) | Java serialization correctness: `ZoneOffset` preservation and circular-reference copying | 🔄 In review |
| [oscal-compass/compliance-trestle](https://github.com/oscal-compass/compliance-trestle) | Model file-extension handling and mypy fixes | 🔄 In review |

---

### Featured Projects

#### [Crest](https://github.com/rishii-hub/crest) — Dynamic Island for Windows
`C#` `.NET 8` `WPF` `GitHub Actions`

Native, open-source Dynamic Island / MacBook notch for Windows 11 — no Electron, no account, no telemetry. Live activities for media, timers, Bluetooth, privacy indicators, and clipboard, with a Live Activity API for custom automations. Shipped through automated releases to **v1.8.2** and adopted by users beyond my own machine.

#### [mcp-tripwire](https://github.com/rishii-hub/mcp-tripwire) — Safety CI for AI Agents
`Python 3.12` `MCP` `pytest` `GitHub Actions`

A transparent MCP proxy that records, mocks, and deterministically replays agent tool calls, so irreversible actions like `delete_repository` can be tested without ever executing them. It classifies tool risk, auto-generates adversarial scenarios, and fails CI on regression — catching a safety-score drop from **54.5% to 18.2%** caused by a single system-prompt edit.

#### [model-budget-ci](https://github.com/rishii-hub/model-budget-ci) — ONNX Model CI Gate
`Python 3.12` `ONNX Runtime` `GitHub Actions` `CodeQL`

A CLI and GitHub Marketplace Action that gates ONNX pull requests on file size, CPU p50/p95 latency, peak memory, and output drift. Benchmarked INT8 quantization at **−72.6% size and −30.9% p50 latency** at 0.97 cosine similarity, backed by **69 cross-platform tests** and hash-locked installs.

#### [TerraQuest](https://github.com/rishii-hub/terraquest) — Open-Source Geography Game
`Java 21` `Spring Boot 3` `PostGIS` `Redis` `Docker` `Cloudflare R2`

A GeoGuessr alternative built on OpenStreetMap and Mapillary. An offline panorama-harvesting pipeline proxied through R2 removes third-party API latency and cost from live gameplay, while a country-quota sampler over a PostGIS-indexed table keeps rounds regionally balanced. Classic Mode shipped end-to-end under Testcontainers CI.

#### [LaneVision](https://github.com/rishii-hub/realtime-lane-detection) — Real-Time Lane Detection
`Python` `OpenCV` `FastAPI` `React` `TypeScript`

A curve-following lane-detection pipeline — colour/Sobel thresholding, bird's-eye warp, sliding-window search, polynomial fitting with temporal smoothing — streaming MJPEG video and JSON telemetry to a React dashboard. Sustains **~52 FPS on CPU** with full lane lock across a 1,734-frame test clip.

---

### Experience

**Contract Software Engineer, Black Panther Fanworks** (Remote, 2026)
Stopped a misconfigured live database migration before rollout, built an async request-deduplicating session cache that collapsed repeated per-hover fetches into one request per session, and shipped responsive layouts across an inline-style codebase.

---

### Stack

**Languages** — Java · Python · SQL · TypeScript · C# · C++
**Backend & Data** — Spring Boot 3 · FastAPI · PostgreSQL · PostGIS · Redis · REST APIs
**AI & Vision** — MCP · Agent safety & evals · ONNX Runtime · RAG & hybrid search · OpenCV · PyTorch
**Infra & Testing** — Docker · GitHub Actions · Testcontainers · JUnit 5 · pytest · Linux · Cloudflare R2

---

<p align="center">
  <i>Building something where a silent failure would be expensive? I'd love to talk.</i><br/>
  <a href="mailto:rishii2526@gmail.com">rishii2526@gmail.com</a> · Bhubaneswar, India
</p>
