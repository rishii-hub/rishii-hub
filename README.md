### Hi, I'm Rishi

Backend & Applied AI Engineer (B.Tech '28, OUTR Bhubaneswar) focused on **concurrency correctness, database-backed systems, and reliable AI tooling**.

- **Production work:** Contract Software Engineer at **Black Panther Fanworks** (Remote) — pre-execution database migration safety reviews, concurrent request-deduplication caching, and live platform fixes.
- **Currently building:** Containerized **FastAPI + Docker Hybrid RAG** pipelines with automated evaluation suites, alongside PyTorch and Transformer internals.
- **Open to:** Backend / SDE & Applied AI / Agent Infrastructure internships (2027).

[LinkedIn](https://linkedin.com/in/viveksheelr) · [LeetCode](https://leetcode.com/u/rishii-hub/) · [Email](mailto:rishii2526@gmail.com)

---

### Featured Systems

| Project | Stack | What It Solves |
| :--- | :--- | :--- |
| **[Distributed Task Queue Engine](https://github.com/rishii-hub/task-queue-engine)** | Java, Spring Boot, PostgreSQL | Prevents concurrent double-claims across parallel workers via `SELECT FOR UPDATE SKIP LOCKED` with crash-safe idempotent state transitions (`PENDING → RUNNING → DONE/FAILED`) under at-least-once delivery. |
| **[TerraQuest](https://github.com/rishii-hub/terraquest)** | Java 21, Spring Boot 3, PostGIS, Redis, Docker, R2 | Open-source geography platform with an offline panorama harvesting pipeline proxied through Cloudflare R2, PostGIS country-quota sampling, and Testcontainers PostgreSQL CI. |
| **[mcp-tripwire](https://github.com/rishii-hub/mcp-tripwire)** | Python, Model Context Protocol (MCP) | Transparent MCP proxy & safety-testing CI harness for AI agents. Auto-generates adversarial tool-call scenarios, classifies failures against the MAST taxonomy, and gates CI on prompt regressions (`54.5% → 18.2%` detected across 11 scenarios). |
| **[Crest](https://github.com/rishii-hub/crest)** ★ 47 | C#, .NET, WPF, GitHub Actions | Native, open-source Dynamic Island / MacBook notch for Windows 11 with zero telemetry — shipped across 13 releases (`v1.8.2`) with widgets, media controls, Spotlight search, and automated packaging. |
| **[Real-Time Lane Detection](https://github.com/rishii-hub/realtime-lane-detection)** ★ 23 | Python, OpenCV, FastAPI, React | Real-time lane boundary detection across webcam, video, and IP camera streams — rebuilt in v2 with a curve-following pipeline, FastAPI MJPEG streaming + telemetry backend, CLI, and React UI. |

---

### Core Stack

- **Languages:** Java, Python, SQL, C++, TypeScript, C#
- **Backend & Data:** Spring Boot 3, FastAPI, PostgreSQL, PostGIS, Redis, REST APIs, Row-Level Locking
- **AI & Vision:** Model Context Protocol (MCP), RAG & Hybrid Search, Agent Safety & Evals, PyTorch, OpenCV
- **Infra & Testing:** Docker, GitHub Actions, Testcontainers, JUnit 5, Linux, Cloudflare R2
