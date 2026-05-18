# Decision Inspector Local

Offline AI-decisioning policy and uplift inspector for lifecycle marketing agents.

This is a local-first, synthetic-data prototype inspired by a company-specific project plan for **Hightouch**. It is built to demonstrate the engineering shape of `Decision Inspector` without private data, credentials, external APIs, or hosted services.

## Why it matters

AI decisioning needs causal and policy evidence for why a customer received a message, channel, offer, or suppression.

## What it does

- Generates deterministic synthetic `customer decision` scenarios.
- Scores each scenario against domain-specific quality gates.
- Produces evidence-backed findings for realistic failure modes.
- Writes a static dashboard, JSON reports, benchmark output, and a portable demo pack.
- Exposes a JSONL tool loop for local agent integration.

## Metrics

- `uplift_consistency`
- `frequency_policy`
- `holdout_integrity`
- `explanation_completeness`

## Failure modes

- `over_messaging`
- `holdout_contamination`
- `negative_uplift`
- `channel_policy_violation`

## Quickstart

```bash
uv sync --extra dev
uv run decision-inspector init-demo --force
uv run decision-inspector run-suite
uv run decision-inspector verify
uv run decision-inspector dashboard
uv run decision-inspector benchmark --iterations 100
uv run decision-inspector export-demo-pack
```

## Expected outputs

- `data/scenarios.json`
- `outputs/summary.json`
- `outputs/reports.json`
- `outputs/evidence_pack.md`
- `outputs/dashboard.html`
- `outputs/benchmark.json`
- `outputs/demo-pack.zip`

## Validation

```bash
uv run ruff check .
uv run pytest -q
uv run decision-inspector run-suite
uv run decision-inspector verify
uv run decision-inspector benchmark --iterations 100
```

## Demo hook

A per-customer decision receipt decomposes uplift, fatigue, holdout, and policy constraints before send.
