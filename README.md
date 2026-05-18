# Decision Inspector Local

Offline AI-decisioning policy and uplift inspector for lifecycle marketing agents.

`Decision Inspector Local` is framed as an engineering instrument rather than a pitch deck: generate cases, break them, score them, and inspect the evidence.

## Why this exists

Offline AI-decisioning policy and uplift inspector for lifecycle marketing agents.

## System behavior

- Creates a clean/degraded `customer decision` corpus sized for local iteration: 200 cases.
- Uses `uplift_consistency`, `frequency_policy`, `holdout_integrity`, and `explanation_completeness` to explain why a run passed, failed, or needs inspection.
- Turns `over_messaging`, `holdout_contamination`, `negative_uplift`, and `channel_policy_violation` into executable cases with visible evidence trails.
- Carries the same `Decision Inspector` result through JSON, dashboard, benchmark, and demo-pack outputs.

## Runbook

```bash
uv sync --extra dev
uv run decision-inspector init-demo --force
uv run decision-inspector run-suite
uv run decision-inspector verify
uv run decision-inspector dashboard
uv run decision-inspector benchmark --iterations 100
uv run decision-inspector export-demo-pack
```

## Inspection points

- `data/scenarios.json`
- `outputs/summary.json`
- `outputs/reports.json`
- `outputs/evidence_pack.md`
- `outputs/dashboard.html`
- `outputs/benchmark.json`
- `outputs/demo-pack.zip`

## Verification

```bash
uv run ruff check .
uv run pytest -q
uv run decision-inspector run-suite
uv run decision-inspector verify
uv run decision-inspector benchmark --iterations 100
```

## Privacy model

`Decision Inspector Local` is built for local reproduction: deterministic inputs enter the run, deterministic evidence comes out, and private data stays outside the repo.
