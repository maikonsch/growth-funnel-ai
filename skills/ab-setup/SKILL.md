---
name: ab-setup
description: Structure an A/B test — define control, variant, success metric, and required sample size
argument-hint: "optional: describe what you're testing"
---

# A/B Setup Skill

Structures a rigorous A/B test so you know what you're measuring, how long to run it, and what "winning" means before you start. Prevents the most common A/B testing mistakes: stopping too early, testing too many things at once, and using the wrong metric.

## Quick Start

- `/funnel:ab-setup` — interactive setup based on the last analysis
- `/funnel:ab-setup "hero headline vs. PAS variant"` — setup for a specific test

---

## Workflow

### Step 0: Get the context

If there's a recent `/funnel:analyze` output in this session, use it as context. If there's a recent `/funnel:copy-variants` output, use the variants as the test candidates.

If starting fresh, ask:
1. What are you testing? (Control vs. which variant)
2. What page or ad?
3. What conversion event counts as a win? (Purchase, lead form submit, button click, scroll depth)
4. What's your current monthly traffic to this page, or weekly ad spend?

### Step 1: Define the test

Output:

```
## A/B Test Setup

### What you're testing
- **Control (A):** [current version — what it says/shows]
- **Variant (B):** [the change — be specific about exactly what's different]
- **One change only:** [confirm only one variable is different. If more than one thing changed, this is not an A/B test — it's a multivariate test, and you need more traffic to run it cleanly]

### The hypothesis
"If we change [X] to [Y], then [metric] will improve because [reason from the data]."

[Write the hypothesis. It must be falsifiable — it must be possible to prove it wrong.]
```

### Step 2: Define the success metric

The primary metric must be:
- **Directly linked to revenue** where possible (purchases > leads > clicks)
- **Measurable** in Meta Ads Manager or Clarity without manual counting
- **One metric** — if you're watching 6 metrics, you'll find significance on one by chance

```
### Success metric
- **Primary:** [metric name] — this is the only metric that determines the winner
- **Secondary (watch, don't decide):** [1-2 supporting metrics for context]
- **Guardrail:** [metric that must NOT get worse — e.g., CPM, page load time]
```

### Step 3: Calculate sample size

Use this formula for a 95% confidence level, 80% statistical power:

Minimum sample per variant = `16 × σ² / δ²`

Where:
- σ = current conversion rate (expressed as a proportion, e.g. 0.02 for 2%)
- δ = minimum detectable effect (the smallest improvement that would be worth acting on)

For practical use, present the table:

```
### Required sample size

Current conversion rate: [X]%
Minimum detectable effect you care about: [Y]% relative improvement

| Detectable improvement | Minimum visitors per variant | At [traffic/week], runs for |
|---|---|---|
| 10% relative (e.g. 2% → 2.2%) | [N] | [weeks] |
| 20% relative (e.g. 2% → 2.4%) | [N] | [weeks] |
| 50% relative (e.g. 2% → 3%) | [N] | [weeks] |

Recommendation: run for at least [X weeks] before reading results.
```

If the user's traffic is too low to reach significance in a reasonable timeframe (more than 8 weeks), flag it:
> "With [X] weekly visitors, this test would take [Y] weeks to reach 95% confidence for a 20% improvement. Consider: (1) running on a higher-traffic page first, (2) increasing ad spend to accelerate, or (3) accepting a lower confidence threshold (90%) which requires [Z] weeks instead."

### Step 4: Define the test duration and decision rules

```
### Test timeline
- **Start date:** [today]
- **Minimum run time:** [X weeks] — do NOT read results before this date even if one variant looks like it's winning
- **Maximum run time:** [start + 8 weeks] — if no significance by then, the effect is probably too small to matter
- **Decision date:** [specific date]

### Decision rules
- ✓ Declare B the winner if: primary metric improves by ≥[Y]% with ≥95% confidence
- ✓ Declare A the winner if: primary metric does not improve or gets worse
- ✗ Do NOT stop early because one variant "looks like it's winning" in the first week
- ✗ Do NOT add a third variant mid-test — it invalidates the results
- ✗ Do NOT change the primary metric after the test starts
```

### Step 5: Tracking setup reminder

```
### Before you launch — checklist
□ Control and variant URLs are different (or split traffic is configured)
□ Conversion event is firing correctly in Meta Events Manager / Clarity
□ UTM parameters distinguish A vs. B traffic: ?utm_variant=control | ?utm_variant=b
□ Both variants are live and loading correctly
□ Someone has calendar reminder set for decision date
```
