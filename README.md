# Dmitry Mayorov — ML & Agentic Systems Engineer

I work at the intersection of **LLM Engineering** (pretraining data influence, agentic systems, hybrid memory, deterministic evals), **Mathematical Optimization** (M.Sc. in Computer Data Analysis & Assistant Lecturer at FAMCS BSU; B.Sc. Summa Cum Laude `9.05/10`), and **Formal Verification** (`Lean 4`, `TLA+`).

Previously ML Engineer Intern on the **YandexGPT Pretrain Quality Team**, where I built an **Influence Functions (EK-FAC)** pipeline using `kronfluence` on a distributed multi-GPU PyTorch setup for `~8B`-parameter LLMs, automated experiment orchestration in Yandex Nirvana, and built a web UI for token-level influence visualization. At **FAMCS BSU**, I teach Optimization Methods and Optimization in Machine Learning and built an automated 2-pass OCR/rubric grading pipeline evaluated on `452` real student submissions (`Exact Match 58.5% -> 80.5%`, `MAE 0.179 -> 0.048`, `3.3%` strict math false penalties).

---

### Selected Open-Source Systems

| Project | Focus | Technical Highlights |
| --- | --- | --- |
| **[`darkfactory`](https://github.com/MyDum-bsu/darkfactory)** | Verified Multi-Agent SDLC | Spec-to-PR multi-agent orchestrator with **TLA+ / TLC** state-machine verification, deterministic tests in isolated Docker containers, independent cross-model code review, and iterative rework until all checks pass. |
| **[`hilbert-agent`](https://github.com/MyDum-bsu/hilbert-agent)** | Sandboxed Telegram AI Agent & Memory | Personal and scientific Telegram AI agent integrated with Darkfactory and isolated via **Linux Landlock**, backed by hybrid memory over `139k+` documents (`SQLite FTS5 + RRF`, `Recall@5 0% -> 85.7%`, `80%` out-of-corpus abstention accuracy) and behavioral evals. |
| **[`autoresearcher`](https://github.com/MyDum-bsu/autoresearcher)** | Formal Math Research Agent | Autonomous research agent for optimization that proposes conjectures, filters false claims via counterexample search in `Z3` and `SymPy`, and proves remaining results formally in **Lean 4** (**154 proved theorems**, `0 sorry`). |

---

### Core Stack

- **LLM & Agents:** Agent Harnesses, RAG / Hybrid Search, Agent Memory, Evals
- **ML & Optimization:** PyTorch, HuggingFace, DDP, Z3, SymPy
- **Languages & Infra:** Python, TypeScript, SQL, Bash, Lean 4, TLA+, Docker, Linux, SQLite, GCP

### Contact

- **Location:** Minsk (Open to Remote & Relocation)
- **Email:** `mydum.bsu@gmail.com`
- **Telegram:** [`t.me/mydum`](https://t.me/mydum)
