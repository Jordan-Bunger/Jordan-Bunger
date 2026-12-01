# Hi, I'm Jordan Bunger

**Data & AI Engineer** building production streaming pipelines, cloud data platforms, and interactive 3D web experiences.

After spending my career scaling enterprise data pipelines and analytics products in healthcare, I'm focused on hands-on **Data, AI, and Software Engineering** in tech and games — open to **Remote** or **US Relocation** *(priority: Seattle, Bay Area, Pittsburgh)*.

---

### Featured Project: [Interactive 3D Portfolio & Live Clickstream Pipeline](https://github.com/Jordan-Bunger/portfolio-site)

**Live Site:** [jordanbunger.info](https://jordanbunger.info)

A Three.js portfolio backed by a real, scale-to-zero event streaming pipeline:
* **Ingestion & Streaming:** Browser navigation events hit a rate-limited **FastAPI** producer on **Cloud Run**, publishing keyed messages (`session_id`) to a 3-partition **Confluent Cloud (Kafka)** topic.
* **Dual-Sink Processing:** A scheduled **Cloud Run Job** (`confluent-kafka` + **Cloud Scheduler**) fans events out to **Firestore** (hot path powering live 3D particle arcs via `onSnapshot`) and **BigQuery** (cold path for analytical SQL).
* **SQL Showcase:** Sessionization, transition funnels, and rolling metrics in [`backend/sql/analytics_queries.sql`](https://github.com/Jordan-Bunger/portfolio-site/blob/main/backend/sql/analytics_queries.sql).

---

### Core Stack

* **Data & Streaming:** Python, SQL, Confluent Cloud (Kafka), FastAPI, Pydantic, BigQuery, Firestore, Distributed ETL
* **Cloud & Infra:** Google Cloud (Cloud Run, Cloud Scheduler, IAM/ADC, Artifact Registry), Docker, GitHub Actions CI/CD
* **Creative Tech & 3D:** Three.js, JavaScript / React, WebGPU (WGSL), Blender (`bpy`), ReportLab / PyMuPDF

---

### Currently Building
* Adding an **agentic AI guide & BigQuery telemetry analyst** (tool-calling + validated Text-to-SQL) to `jordanbunger.info`
* Interactive visualization tools for combinatorial topology and $T_0$ hypergraphs
* Nonlinear, playable PDF game engines and procedural 3D environments

---

### Connect
* **Portfolio:** [jordanbunger.info](https://jordanbunger.info)
* **LinkedIn:** [linkedin.com/in/jordan-bunger](https://www.linkedin.com/in/jordan-bunger)
* **Email:** [jordanbunger@gmail.com](mailto:jordanbunger@gmail.com)
