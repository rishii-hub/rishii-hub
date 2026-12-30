### Hi, I'm Rishi

Backend & Applied AI engineer focused on **concurrency correctness, database-backed systems, and reliable AI tooling**. I like finding the silent failure modes — the race condition, the dropped SQL clause, the value that coerces when it shouldn't — and fixing them with tests.

- **Production work:** Contract Software Engineer at **Black Panther Fanworks** (Remote) — pre-execution database migration safety reviews, concurrent request-deduplication caching, and live platform fixes.
- **Open to:** Backend / SDE and Applied AI / Agent Infrastructure internships (2027).

[Portfolio](https://rishi.itsfolio.tech/) · [LinkedIn](https://linkedin.com/in/viveksheelr) · [LeetCode](https://leetcode.com/u/rishii-hub/) · [Email](mailto:rishii2526@gmail.com)

---

### Open Source Contributions

Recent merged work:

- **[traceroot-ai/traceroot](https://github.com/traceroot-ai/traceroot)** — rejected SQL `SAMPLE` clauses that were silently dropped by the query rewriter ([#4488](https://github.com/traceroot-ai/traceroot/pull/4488)), and stopped widget filters from coercing JSON booleans to numbers or accepting string-encoded `NaN`/`Infinity` on numeric fields ([#4490](https://github.com/traceroot-ai/traceroot/pull/4490)).
- **[checkstyle/checkstyle](https://github.com/checkstyle/checkstyle)** — regression test coverage and test modernization ([#23802](https://github.com/checkstyle/checkstyle/pull/23802)).

Currently contributing to [apache/fory](https://github.com/apache/fory) (Java serialization correctness) and [oscal-compass/compliance-trestle](https://github.com/oscal-compass/compliance-trestle).

---

### Featured Projects

- **[Crest](https://github.com/rishii-hub/crest)** — C#, .NET, WPF
  Native, open-source Dynamic Island / MacBook notch for Windows 11 with zero telemetry. Shipped across 13 releases with widgets, media controls, Spotlight search, and automated packaging.

- **[mcp-tripwire](https://github.com/rishii-hub/mcp-tripwire)** — Python, Model Context Protocol
  Safety-testing CI harness for AI agents using MCP servers. Discovers irreversible tools, generates adversarial tool-call scenarios, and fails the build on reliability regressions.

- **[model-budget-ci](https://github.com/rishii-hub/model-budget-ci)** — Python, ONNX, GitHub Actions
  CI gate for ONNX models: blocks pull requests if a model gets bigger, slower, uses more memory, or changes its output.

- **[Distributed Task Queue Engine](https://github.com/rishii-hub/task-queue-engine)** — Java, Spring Boot, PostgreSQL
  Prevents concurrent double-claims across parallel workers via `SELECT FOR UPDATE SKIP LOCKED`, with crash-safe idempotent state transitions (`PENDING → RUNNING → DONE/FAILED`) under at-least-once delivery.

- **[Real-Time Lane Detection](https://github.com/rishii-hub/realtime-lane-detection)** — Python, OpenCV, FastAPI, React
  Real-time lane boundary detection across webcam, video, and IP camera streams, with a curve-following pipeline, MJPEG streaming + telemetry backend, CLI, and React UI.

- **[TerraQuest](https://github.com/rishii-hub/terraquest)** — Java 21, Spring Boot 3, PostGIS, Redis, Docker
  Open-source geography game built on OpenStreetMap and Mapillary — a GeoGuessr alternative, with an offline panorama harvesting pipeline and Testcontainers PostgreSQL CI.

---

### Core Stack

- **Languages:** Java, Python, SQL, TypeScript, C#, C++
- **Backend & Data:** Spring Boot 3, FastAPI, PostgreSQL, PostGIS, Redis, REST APIs, row-level locking
- **AI & Vision:** MCP, RAG & hybrid search, agent safety & evals, PyTorch, OpenCV
- **Infra & Testing:** Docker, GitHub Actions, Testcontainers, JUnit 5, Linux, Cloudflare R2
