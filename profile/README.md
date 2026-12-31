# Project Prometheus Framework (PPF)

**Project Prometheus Framework** is an open-source commons created by **FJ** for building **100% local, offline, CPU-friendly, model-agnostic AI systems**. The goal is simple: run practical, full-stack AI workflows on hardware you already own—without token fees, cloud lock-in, or data harvesting.

Everything in PPF runs locally over quantized **GGUF** models via `llama.cpp` and Python.

---

## Core Systems

| Repository | Role | Execution Style | Best For |
| :--- | :--- | :--- | :--- |
| [**`cats`**](https://github.com/Project-Prometheus-Framework/cats) | **Character AI Tutor System** | Interactive local web workspace (CPU-first) | Learning, curated tutor personas, document study, and shareable `.cats.json` tutor cartridges |
| [**`dogs`**](https://github.com/Project-Prometheus-Framework/dogs) | **Deterministic Operational & Generative System** | Headless, stateless CLI / REPL / Python engine (CPU or GPU) | Automated document processing, verified tool chaining, offline OCR, and structured file generation |

---

### C.A.T.S. — Interactive Tutor Harness
[**Explore `cats` →**](https://github.com/Project-Prometheus-Framework/cats)

* **Bounded Memory & Selective History RAG:** Runs inside a 4,096-token window with automatic eviction (`3,000 → ~1,500` tokens) and dual Q+A vector gating between active Context (`CTX`) and archived History (`HST`).
* **Shareable Tutor Cartridges (`.cats.json`):** Package a tutor's configuration, `<core_memory>`, and domain FAQs into a single portable file—including a bundled **Dogs Tutor** cartridge (`characters/dogs_tutor.cats.json`) to help you learn D.O.G.S. locally.
* **Tri-Path Plug-In Tools:**
  * `character_builder` *(Launch)* — Visual studio for building, validating, exporting, and importing tutors.
  * `system_ANALYSIS` *(Analysis)* — Workspace health scanner with baseline and delta tracking.
  * `knowledge_LIVE` *(Live)* — 3-way RAG study workspace for `.pdf`, `.docx`, `.txt`, `.md`, `.csv`, and `.json` documents.

---

### D.O.G.S. — Headless Execution Engine
[**Explore `dogs` →**](https://github.com/Project-Prometheus-Framework/dogs)

* **Dual Execution Modes:** Normalizes every task into a routing envelope (`SUBJECT`, `ATTACHMENTS`, `FIRST PARAGRAPH`) and executes either **Direct Model Inquiry** (zero-tool sliding window) or **Verified Tool-Chain Execution** (`Plan → Verify → Run → Reactive Flush`).
* **Five Built-In Tools:**
  * `read_attachment` — Digital-first reader with optional offline RapidOCR fallback for scans and images.
  * `register_db` & `retrieve_db` — Tri-collection ChromaDB ingestion (`knowledgeDB`, `templateDB`, `latexDB`) and routed retrieval (`qa`, RA-ICL `template`, and strict `latex`).
  * `summarize` — Context-safe iterative Map-Reduce summarization with native token budgeting.
  * `create_attachment` — Deferred export to `.pdf`, `.docx`, `.txt`, `.md`, or `.tex`.
* **Transport-Agnostic Core:** Run via interactive REPL, single-shot CLI (`--check`, `--chain`, `--json`), or embed directly in Python via `core.pipeline.process_task()`.

---

## Design Principles

* **Local & Offline by Default:** Zero mandatory external APIs—models, vector indexes, and documents stay on your machine.
* **Model-Agnostic (GGUF):** Bring your own compatible instruction-tuned chat and embedding `.gguf` weights (no weights bundled in repos).
* **CPU-Viable Engineering:** Explicit token budgets, bounded memory windows, and deterministic guards instead of brute-force cloud context windows.
* **Extensible Tooling:** Drop new Python tool modules into `tools/` to extend either system cleanly.

---

## Testing & Feedback (`v0.1.0-alpha`)

Both `cats` and `dogs` are currently in early open testing:

* **Bug reports & setup issues:** Open an issue in the relevant repository ([`cats/issues`](https://github.com/Project-Prometheus-Framework/cats/issues) or [`dogs/issues`](https://github.com/Project-Prometheus-Framework/dogs/issues)).
* **Hardware benchmarks, ideas & cartridges:** Join **Discussions** in [`cats`](https://github.com/Project-Prometheus-Framework/cats/discussions) or [`dogs`](https://github.com/Project-Prometheus-Framework/dogs/discussions).

---

## License & Brand Notice

* **Code & Documentation:** Licensed under the **Apache License 2.0** (see each repository's `LICENSE` and `NOTICE` files).
* **Trademarks:** *Project Prometheus Framework*, *C.A.T.S.*, *D.O.G.S.*, and official logos are reserved by FJ and are not covered by the Apache-2.0 grant (see `TRADEMARKS.md` in each repository).
