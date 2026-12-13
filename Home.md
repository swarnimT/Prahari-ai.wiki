# 🛡️ Welcome to the Prahari AI Wiki

**Prahari AI** (`v1.0.0`) is a deterministic-first Pull Request blast-radius predictor and regression risk guardian for Python repositories. It prevents breaking merges *before* production without wasting LLM tokens on routine commits.

---

## 🧭 Navigation
* **[System Architecture & Scoring Pipeline](Architecture)** — How AST call graphs (`NetworkX`), `LightGBM + SHAP`, and `NVIDIA NIM` work together.
* **[Configuration, Secrets & FAQ](Configuration-and-FAQ)** — Workflow options, `fetch-depth` rules, offline fallback behavior, and troubleshooting.

---

## ⚡ 15-Second Quickstart
Add `.github/workflows/prahari.yml` to any Python repository (no need to copy Prahari AI's source files):

```yaml
name: Prahari AI PR Guardian
on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write

jobs:
  blast-radius-check:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository with history
        uses: actions/checkout@v4
        with:
          fetch-depth: 50

      - name: Run Prahari AI Blast-Radius & Risk Scan
        uses: swarnimT/Prahari-ai@v1.0.0
        with:
          nvidia-api-key: \${{ secrets.NVIDIA_API_KEY }}