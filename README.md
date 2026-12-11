# Dmitry Mayorov

**Machine Learning & Agentic Systems Engineer**

I work on LLM engineering (pretraining data influence, hybrid agent memory, statistical evals), mathematical optimization (M.Sc. in Computer Data Analysis and Assistant Lecturer at FAMCS BSU; B.Sc. Summa Cum Laude `9.05/10`), and formal verification (`Lean 4`, `TLA+`).

Previously ML Engineer Intern on the **YandexGPT Pretrain Quality Team**, where I built an **Influence Functions (EK-FAC)** pipeline with `kronfluence` on multi-GPU PyTorch for `~8B` models, automated distributed runs in Yandex Nirvana, and built a web UI for token-level influence visualization. At **FAMCS BSU**, I teach Optimization Methods and Optimization in Machine Learning, authored a 4-volume illustrated textbook (`643` A4 pages, SymPy-verified), and run a 2-pass OCR/rubric grading system in production (`709` graded student submissions; `452`-submission benchmark: `Exact Match 58.5% -> 80.5%`, `MAE 0.179 -> 0.048`, `3.3%` false penalties).

---

### Selected Repositories

| Project | Focus | Technical Highlights |
| --- | --- | --- |
| **[`darkfactory`](https://github.com/MyDum-bsu/darkfactory)** | Verified Multi-Agent SDLC | Spec-to-PR multi-agent orchestrator (`v1.2.0`, `394` completed tasks across `8` repos): `6` **TLA+ / TLC** protocol specs, deterministic and mutation tests in isolated Docker (`181` test files), independent cross-model review, and automated rework until all checks pass. |
| **[`hilbert-agent`](https://github.com/MyDum-bsu/hilbert-agent)** | Sandboxed Telegram AI Agent & Memory | Telegram AI agent (`v0.5.16`) isolated with **Linux Landlock** and backed by hybrid memory over `178k+` documents (`110k+` `768d` vectors, `SQLite FTS5 + RRF + MMR`). Dev/Held-Out ablations (`N=160-180`, paired permutation tests): `Dup@5 12.5% -> 0%`, strict `MRR 60.7% -> 73.3%`, and `87.5%` win / `0%` loss (`95.3%` faithfulness, `0%` false-premise hallucinations) in blind dual-judge A/B evals. |
| **[`autoresearcher`](https://github.com/MyDum-bsu/autoresearcher)** | Formal Math Research Agent | Research AI agent for optimization that proposes conjectures, filters false claims via counterexample search in `Z3` and `SymPy`, and formalizes remaining results in **Lean 4** (`160` machine-checked declarations on `main`, `0 sorry`, standard axioms only). |
| **[`optimization-books`](https://github.com/MyDum-bsu/optimization-books)** | Illustrated Optimization Textbooks | 4-volume A4 textbook series for FAMCS BSU (`v2.0.0`, `643` pages, `50` vector SVGs, `12/12` SymPy-verified, MIT): theory textbook, problem workbook, 46 exam tickets with proofs, and quick guide. Live preview: [`mydum-bsu.github.io/optimization-books`](https://mydum-bsu.github.io/optimization-books/). |

---

### Core Stack

- **LLM & Agents:** Agent Harnesses, RAG / Hybrid Search, Reranking, Agent Memory, Evals
- **ML & Optimization:** PyTorch, HuggingFace, DDP, Z3, SymPy
- **Languages & Infra:** Python, TypeScript, SQL, Bash, Lean 4, TLA+, Docker, Linux, SQLite, GCP

### Contact

- **Location:** Minsk (Open to Remote & Relocation)
- **Email:** `mydum.bsu@gmail.com`
- **Telegram:** [`t.me/mydum`](https://t.me/mydum)
