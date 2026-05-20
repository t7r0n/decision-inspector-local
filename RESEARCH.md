# Research And Plan Review

Project: `Decision Inspector`

## Refined Thesis

AI decisioning needs causal and policy evidence for why a customer received a message, channel, offer, or suppression.

The implementation is intentionally local and synthetic, but the test harness is shaped around the real operating question: can the proposed artifact create evidence a founder, CTO, or product leader would immediately recognize as useful?

## Local Evidence Basis

- Synthetic decision and exposure logs.
- Deterministic policy-version and candidate-arm fixtures.
- Local counterfactual uplift and holdout-integrity reports.

## Plan Excerpt Used

## The Gap

Trust, not algorithm novelty, is what makes or breaks AI decisioning adoption. A contextual-bandit or reinforcement-learning policy can make billions of decisions over warehouse-resident features, but the causal interpretation of one send decision is often opaque to marketers and data scientists. The missing artifact is a way to pull up a single decision, inspect the feature vector, candidate arm, expected reward, exploration-versus-exploitation state, policy version, and replay the same exposure stream against a candidate policy before changing it.

## The Project — `Decision Inspector`

> Open the warehouse-native lens on every AI Decisioning decision: pick a single (user, timestamp) and see the feature vector, the policy, the candidate arms, the reward estimate, and replay the same input under a candidate policy -- in your warehouse, with your governance.

1. **What it is.** A local decision mart, thin dashboard, and replay engine. The UI lets marketers and data scientists pivot on `(audience, channel, day_of_week, segment) -> decision distribution`, drill to a single decision, inspect the exact feature vector, candidate arms, policy version, and propensity for each arm. The replay engine takes a candidate policy and runs it offline against the same exposure stream to produce counterfactual-lift estimates.
2. **Why it solves the gap.** It presents the shared observability surface marketers and data scientists both need before they trust automated lifecycle decisions.
3. **The "wow" moment.** A marketer at PetSmart asks *"why did AID send the loyalty SMS to dog-owners and not cat-owners last Tuesday?"* — they open Decision Inspector, type the user IDs into the URL, and see: candidate arms had reward estimates (0.21, 0.18, 0.32, 0.29); the chosen arm was sampled with exploration ε=0.05; a candidate policy (the marketer's "what if I weighted recency more?") would have flipped 3,412 of 18,200 decisions and the *counterfactual* IPS lift estimate is +1.7% revenue (95% CI [-0.2%, +3.6%]). That is the screenshot the CMO sees.

## Prototype Plan (the shippable demo)

**Surface a user invokes:**

```bash
decision-inspector build-mart --warehouse-export ./fixtures/decisions.parquet
decision-inspector ui
decision-inspector replay \
  --policy candidate.yaml \
  --since '7 days ago' \
  --estimator doubly_robust
```

**Five representative inputs (built into the demo):**

1. *"Show me yesterday's decisions for our top 1% LTV customers."* — pivot view.
2. *"Drill into one decision — `decision_id=d_4f2a…`."* — the feature-vector + arms screen.
3. *"What if I weight recency 2× more?"* — load `candidate_recency_x2.yaml`, see counterfactual lift.
4. *"Why did the system pick channel = SMS over Email here?"* — propensity breakdown.
5. *"Alert me when arm-distribution drifts."* — wire the KS detector to a #marketing-alerts Slack channel.

**Expected output / screen:** the single-decision detail view as the hero screenshot. A counterfactual-lift bar chart with CI. A drift-detector chart over the last 14 days.

**What we measure (to prove it works):**
- p95 decision-mart refresh on 10M decisions: < 3 minutes on a small analytical warehouse.
- p95 single-decision view load: < 400ms after mart is materialised.
- IPS/DR estimator agreement vs ground truth on a held-out online experiment: within ±0.5% absolute lift.
- Slack drift alert latency from policy change to alert: < 15 minutes.


## Build Acceptance Criteria

- Deterministic local fixtures.
- Domain-specific metrics and failure modes.
- Passing unit tests.
- Passing CLI verifier.
- Static dashboard generated locally.
- Benchmark output under the project `outputs/` folder.
- Public-safe README: no founder emails, no private outreach text, no credentials.
