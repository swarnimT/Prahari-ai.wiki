# ⚙️ Configuration, Inputs & FAQ

## 📥 Action Inputs (`action.yml`)

| Input | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `nvidia-api-key` | No | `""` | Your NVIDIA NIM API key (`nvapi-...`) stored in repository secrets (`${{ secrets.NVIDIA_API_KEY }}`). |
| `base-ref` | No | `${{ github.base_ref }}` | Target base branch for computing the Pull Request diff (e.g., `main`). |

---

## ❓ Frequently Asked Questions

### 1. Why is `fetch-depth: 50` recommended in `actions/checkout@v4`?
By default, `actions/checkout@v4` performs a shallow clone (`fetch-depth: 1`), which hides past commits. Setting `fetch-depth: 50` allows `risk_engine.py` to inspect recent Git history and calculate file churn and bug-fix frequency accurately.

### 2. What happens if I don't add `NVIDIA_API_KEY`?
Prahari AI still runs Stages 1 and 2 completely free and offline—computing the AST blast radius, LightGBM risk score, and SHAP drivers on every Pull Request. If a PR crosses `70%` risk without an API key configured, it falls back gracefully to deterministic test scaffolding without failing your CI workflow.

### 3. Why did the PR comment fail with a `403 Resource not accessible by integration` error?
Make sure your workflow file includes explicit write permission for Pull Request comments:
```yaml
permissions:
  contents: read
  pull-requests: write
```

### 4. Does Prahari AI work on non-Python files?
Currently, `ast_graph.py` analyzes Python (`.py`) Abstract Syntax Trees. PRs that only modify Markdown, CSS, or configuration files will safely report a `0` Python blast radius and low regression risk.