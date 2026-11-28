# playwright-ai-eval-starter (MIT Open-Source Starter)

A minimal, zero-dependency Python CI runner for property-based AI feature evaluations (`schema`, `PII redaction`, `guardrail refusals`, and `Block / Warn / Track` release exit codes).

Designed to sit beside deterministic Playwright UI tests (where LLM calls are mocked via `page.route()` so browser suites never flake).

## Quick Start

```bash
python3 run_evals_ci.py --out-json eval-report.json
python3 -m unittest test_eval_starter.py -v
```

## Want the Full Production Stack?
- **Free 1-Page Release Gate Checklist (PDF):** https://rohanniggam.gumroad.com/l/release-gate-lite
- **Full Multi-Stack Kit** (Playwright TS/React, Python, Java + `storageState` auth + sharded GitHub Actions + `CLAUDE.md`/Cursor QA agent rules + Enterprise Security Kit): https://rohanniggam.com/kits

Built by **Rohann Niggam** (`rohanniggam.com` · `aarohii.com`).
