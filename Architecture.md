# 🧠 System Architecture & 3-Stage Pipeline

Most AI code reviewers send every Pull Request diff directly to an LLM—adding latency, burning API credits, and generating noisy comments on harmless commits. **Prahari AI** uses a **Deterministic-First, Surgical LLM Fallback** pipeline:

| Stage | Module | Engine / Stack | Speed | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **1. Blast-Radius Graph** | `ast_graph.py` | Python `ast` + `NetworkX` | `< 20 ms` | Builds a directed function call graph and traces upstream callers affected by the PR diff. |
| **2. ML Risk Scoring** | `risk_engine.py` | `LightGBM` + `SHAP` | `< 30 ms` | Scores regression probability (`0–100%`) using Git churn, historical bug density, and graph centrality. |
| **3. Surgical Test Agent** | `nim_agent.py` | `NVIDIA NIM` | Conditional (`≥ 70%`) | Stays asleep on low-risk PRs (`0` tokens spent); wakes up on high-risk PRs to generate `pytest` edge cases. |

---

## 🔍 Stage-by-Stage Breakdown

### 1. Static AST Call-Graph Engine (`ast_graph.py`)
* Parses Python source files into Abstract Syntax Trees (AST) without executing untrusted PR code.
* Maps `caller -> callee` edges across modules into a `NetworkX` directed graph.
* When a function is modified in a Pull Request, Prahari AI traverses upstream edges to compute the exact **Blast Radius** (every function and module that transitively depends on the changed code).

### 2. Classical ML Risk Scorer (`risk_engine.py`)
* Mines repository commit history (`git log`) to extract structural and historical risk signals:
  * **Upstream Blast Radius Count** (number of dependent functions)
  * **Historical File Churn & Fix Density** (how often the modified files needed bug-fix commits)
  * **Diff Size & Cyclomatic Complexity**
* Outputs a calibrated **Regression Risk Score (`0–100%`)** paired with **SHAP feature attributions** so developers see *why* a PR was flagged in plain English.

### 3. Surgical NVIDIA NIM Fallback (`nim_agent.py`)
* **Below 70% Risk (`LOW` / `MODERATE`):** Prahari AI posts the deterministic blast-radius and SHAP summary immediately with **zero LLM API calls**.
* **At or Above 70% Risk (`HIGH`):** Prahari AI passes the modified functions and their impacted upstream callers to **NVIDIA NIM** to synthesize targeted, runnable `pytest` edge-case tests tailored to the exact blast radius.

---

## 🖥️ Local Mission Control Dashboard (`app.py`)
Alongside the GitHub Composite Action (`action.yml`), Prahari AI includes a local **FastAPI** web interface (`http://127.0.0.1:8000`) for interactive pre-PR blast-radius exploration, visual call-graph inspection, and one-click `pytest` generation.