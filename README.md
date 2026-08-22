# Anmol Maniyar

**Software Engineer · AI Infrastructure · Data Engineering · Distributed Systems**

[Email](mailto:amaniyar000@gmail.com) · [LinkedIn](https://linkedin.com/in/anmol-maniyar) · [GitHub](https://github.com/Anmol-M-0)

---

I design and build production-grade software systems across AI infrastructure, data engineering, cloud platforms, and distributed backends. My work focuses on turning ML and data workloads into reliable, high-throughput software architectures: hybrid vector retrieval, analytical data platforms, constrained on-device inference, and resilient asynchronous services.

---

### Core Engineering Focus

| Domain | Architectural Focus | Primary Technologies |
| :--- | :--- | :--- |
| **AI Infrastructure** | Hybrid vector retrieval (SQL + ANN), Reciprocal Rank Fusion, multimodal embeddings, ONNX model serving, offline inference runtimes | ONNX Runtime, `sqlite-vec`, BGE, CLIP, PyTorch, Whisper, Gemma, Qwen |
| **Data Engineering** | Scalable ETL/ELT pipelines, analytical data warehousing, query plan optimization, partitioning, schema lineage, batch & stream processing | Snowflake, PostgreSQL, SQL, Redis, SQLite |
| **Distributed Systems** | High-throughput async microservices, connection pooling, caching strategies, containerized infrastructure, POSIX systems | Python 3.12, FastAPI, Rust, C++20, Docker, Nginx, Linux |
| **Cloud & Platform** | Cloud-native deployment, ML infrastructure, automated testing pipelines, reverse proxy routing | AWS (SageMaker, S3, EC2, Lambda), Microsoft Azure |

---

### Selected Systems & Engineering Projects

#### [Hybrid AI Vector Retrieval Engine](https://github.com/Anmol-M-0/chatgpt_suite)
*AI Infrastructure · Semantic Search · Vector Retrieval*

* **Architecture**: Local-first retrieval engine combining deterministic SQL filtering, BGE/CLIP multimodal embeddings, `sqlite-vec` Approximate Nearest Neighbor (ANN) search, Reciprocal Rank Fusion (RRF), and feature-aware candidate ranking.
* **Engineering Metrics**: $p95 < 45\text{ms}$ retrieval latency across $100\text{k}+$ vectors; $+35\%$ MRR relevance improvement over naive cosine similarity; zero external cloud embedding runtime dependency.

#### [Scalable Data Engineering & Warehouse Platform](https://github.com/Anmol-M-0/google-client)
*Data Engineering · Snowflake · Analytical SQL · ETL/ELT*

* **Architecture**: Cloud analytical platform orchestrating batch and streaming ingestion pipelines, incremental ETL/ELT transformations, analytical SQL with window functions and query optimization, and automated data quality checks.
* **Engineering Metrics**: $10\text{M}+$ events/day ingestion capacity, sub-second analytical query execution, effectively-once processing guarantees under burst workloads.

#### [PhoneAssist — On-Device ML & Speech Engine](https://github.com/Anmol-M-0/selenium-automation-suite)
*On-Device ML · Offline Speech Processing · Constrained Inference*

* **Architecture**: Local inference pipeline for speech recognition and language modeling under constrained compute and battery budgets, leveraging `Whisper` STT and quantized `Gemma`/`Qwen` LLMs.
* **Engineering Metrics**: $100\%$ offline execution, $14.2\text{ tok/s}$ local decode speed, $< 1.8\text{GB}$ peak RSS, $40\%$ reduction in background battery consumption.

#### [High-Throughput Microservices Platform](https://github.com/Anmol-M-0/google-client)
*Distributed Systems · Backend Infrastructure · Concurrency*

* **Architecture**: Production asynchronous microservice suite fronted by Nginx reverse proxy, PostgreSQL relational persistence, Redis caching layers, connection pooling, and structured logging.
* **Engineering Metrics**: $1,200+\text{ QPS}$ throughput, $99.9\%$ availability under stress testing, sub-$15\text{ms}$ p50 response latency.

---

### Technical Capabilities

* **Languages**: Python 3.12, SQL, Rust, C++20, Bash
* **AI & ML Infrastructure**: ONNX Runtime, `sqlite-vec`, PyTorch, Whisper, Gemma, Qwen, BGE, CLIP, Vector Search, RRF Ranking, Model Lineage
* **Data Engineering & Storage**: Snowflake, PostgreSQL, Advanced SQL (Window Functions, CTEs, Query Optimization, Partitioning), Redis, SQLite, Batch & Streaming ETL
* **Backend & Distributed Systems**: FastAPI, AsyncIO, REST APIs, WebSockets, Connection Pooling, Caching, Docker, Nginx, Linux Systems
* **Cloud Platforms**: Amazon Web Services (AWS), Microsoft Azure

---

### Verified Credentials & Certifications

* **AWS Certified Machine Learning – Specialty** — Amazon Web Services · [Verify Credential](https://www.credly.com/)
* **Data Engineering & Cloud Analytics** — Professional Certification · [Verify Credential](https://certly.io/)
* *Additional Verified Credentials* — [Verify Badge](https://certly.io/)

---

### Contact

* Email: [amaniyar000@gmail.com](mailto:amaniyar000@gmail.com)
* LinkedIn: [linkedin.com/in/anmol-maniyar](https://linkedin.com/in/anmol-maniyar)
* GitHub: [github.com/Anmol-M-0](https://github.com/Anmol-M-0)
