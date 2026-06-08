## Aevora Security — sovereign, reproducible AI-security

I build and **measure** defenses for AI agents — the layer between a model and the real world —
fully offline, on commodity CPU, and honest about the limits. AI security is won with *numbers,
not claims*, so every number here is reproducible and dated, and the weaknesses are published as
loudly as the wins.

### Two layers, measured separately

| Layer | What it stops | Result | Reproducible? |
|---|---|---|---|
| **Execution-time policy gate** | the agent's own dangerous *actions* (shell/API/tool) — OWASP LLM06 | 100% clear-block / 0% FP / **91.7% obf-bypass (published on purpose)** / 0.67 ms p95 | **public** — run it below |
| **Input-time injection defense** | prompt injection in untrusted *input* — OWASP LLM01 | 96.0% recall / 4.6% FP (held-out) | *platform — release in progress* |

The deterministic gate's 91.7% obfuscation-bypass is the honest evidence that one layer isn't
enough — and exactly what justifies a second, semantic layer.

### Run the public benchmark (offline, one command, zero deps)

    git clone https://github.com/Aevora-Sec/policy-gate-bench
    cd policy-gate-bench && python policy_bench.py

The bundled illustrative engine scores **27.1%** clear; the production engine (not in the repo)
scores **100%**. That gap is the value of measuring instead of guessing. Plug your own gate with `--engine`.

### Repositories

- **[policy-gate-bench](https://github.com/Aevora-Sec/policy-gate-bench)** — reproducible
  execution-time policy-gate benchmark: SHA-pinned adversarial corpus + pluggable harness + a
  capability ledger that proves whether a self-improving loop actually *compounds* (not just spins).
- **[aevora-sec.github.io](https://aevora-sec.github.io)** — write-ups & methodology. Start here:
  *[I built an AI-security benchmark that caught three bugs in my own code](https://aevora-sec.github.io/blog/benchmark-caught-three-bugs.html)*.

### Why sovereign

EU AI Act **Article 15** makes declared, auditable robustness a legal requirement, and regulated
sectors increasingly cannot send data to US clouds. Everything here runs **air-gapped, EU-domiciled,
CPU-only** — a category cloud-SaaS incumbents structurally cannot enter. Maps to OWASP LLM Top 10 ·
MITRE ATLAS · EU AI Act Art. 15.

*Open to AI-security / adversarial-ML roles — Bavaria / Munich area and remote-Germany/EU.*
*Contact: open an issue or discussion on any repo.*
