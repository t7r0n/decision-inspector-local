# Research And Plan Review

Company: Hightouch
Project: `Decision Inspector`

## Refined Thesis

AI decisioning needs causal and policy evidence for why a customer received a message, channel, offer, or suppression.

The implementation is intentionally local and synthetic, but the test harness is shaped around the real operating question: can the proposed artifact create evidence a founder, CTO, or product leader would immediately recognize as useful?

## Fresh Sources Checked

- https://hightouch.com/blog/what-is-ai-decisioning-what-does-hightouch-do
- https://hightouch.com/platform/ai-decisioning/us
- https://themartechsummit.com/wp-content/uploads/2025/10/AID-Industry-Whitepaper-hightouch.pdf

## Plan Excerpt Used

## The Gap

Tejas's own argument is that *trust* — not algorithms — is what makes or breaks AID adoption: *"Visibility builds trust… and trust is ultimately what drives adoption."* AID is a contextual-bandit/RL system making **billions** of decisions over warehouse-resident features. But the *causal interpretation* — *"why did AID just send Tarun the 20%-off SMS at 7:14pm on Tuesday?"* — is opaque to the marketers who own the campaign and the data scientists who own the segment. There is no Hightouch-shipped artifact that lets a marketer pull up a **single decision**, see the (feature-vector, candidate-arm, expected-reward, exploration-vs-exploitation, policy-version) tuple, and replay it against a candidate policy *before* changing it. The fact that Hightouch internalised `evalite` for LLMs is the tell — they understand evals for LLMs, but they have no equivalent surface for the *decisioning* engine. That gap is the highest-leverage thing to close: it is what marketers will ask for the moment AID makes a visibly weird decision in front of a CMO.

## The Project — `Decision Inspector` (`hightouchio/decision-inspector`)

> Open the dbt-shaped, warehouse-native lens on every AI Decisioning decision: pick a single (user, timestamp) and see the feature vector, the policy, the candidate arms, the reward estimate, and replay the same input under a candidate policy — in your warehouse, with your governance.

1. **What it is.** A dbt package + a thin React/Vite UI + a small Rust replay engine. The dbt package materialises a `aid_decisions` mart from the AID exposure & decision logs (which already land in the customer's warehouse per Hightouch's "Composable" thesis). The UI lets marketers and data scientists pivot on `(audience, channel, day_of_week, segment) → decision distribution`, drill to a single decision, see the *exact* feature vector AID used, the candidate arms, the policy version, and the propensity for each arm. The replay engine takes a candidate policy (a YAML or Python file) and runs it offline against the same exposure stream to produce **Counterfactual Lift** estimates with IPS / doubly-robust estimators.
2. **Why it solves the gap.** It maps 1:1 to Tejas's stated belief: *"visibility builds trust."* It uses the data Hightouch already lands in the warehouse, lives where dbt models already live, and presents the surface that marketers + data scientists *both* need. It is the missing observability artifact for the company's flagship AI product.
3. **The "wow" moment.** A marketer at PetSmart asks *"why did AID send the loyalty SMS to dog-owners and not cat-owners last Tuesday?"* — they open Decision Inspector, type the user IDs into the URL, and see: candidate arms had reward estimates (0.21, 0.18, 0.32, 0.29); the chosen arm was sampled with exploration ε=0.05; a candidate policy (the marketer's "what if I weighted recency more?") would have flipped 3,412 of 18,200 decisions and the *counterfactual* IPS lift estimate is +1.7% revenue (95% CI [-0.2%, +3.6%]). That is the screenshot the CMO sees.

## Prototype Plan (the shippable demo)

**Surface a user invokes:**

```yaml
# dbt_project.yml
packages:
  - package: hightouchio/decision_inspector
    version: 0.1.0
vars:
  aid_workspace_id: ws_petsmart
```

```bash
dbt run --select decision_inspector.*
npx decision-inspector ui            # → opens http://localhost:5173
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
- p95 dbt mart refresh on 10M decisions: < 3 minutes on Snowflake X-Small.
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
