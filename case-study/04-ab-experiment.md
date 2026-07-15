# Section 4: Rigorous A/B Experiment Design

## Why We Can't Just Ship and Measure

There's a temptation in PM to skip rigorous experimentation:

> *"The model predicts churn, we intervene, fewer people churn. Ship it. What's to test?"*

This is dangerously naive. Without a controlled experiment, we can't distinguish between:

1. **The intervention actually worked** — users were going to churn, and we saved them.
2. **The model identified users who were temporarily disengaged but would have returned anyway** — we wasted effort on people who didn't need saving.
3. **The intervention CAUSED harm** — by reminding users of their subscription, we prompted cancellations that wouldn't have otherwise happened (the "reminder effect").

Scenario 3 is not theoretical. Multiple companies (including one well-documented case at a major streaming service) have found that their "retention" interventions **increased churn** because they reminded passive users that they were still paying.

A rigorous A/B test is non-negotiable.

---

## Experiment Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                   EXPERIMENT DESIGN                           │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Population: All premium subscribers scored ≥ 61             │
│              (High Risk + Critical) by the model             │
│                                                              │
│  Estimated population size: ~760,000 users/month             │
│  (10% of 7.6M subscribers)                                   │
│                                                              │
│  Randomization unit: USER (not session)                      │
│  Why user-level: Interventions operate across multiple       │
│  sessions and days. Session-level randomization would        │
│  create inconsistent experiences.                            │
│                                                              │
│  Duration: 8 weeks (2 full billing cycles)                   │
│  Why 8 weeks: We need at least 2 billing renewals to         │
│  measure true retention, not just short-term engagement.     │
│                                                              │
│  Stratification variables:                                   │
│  ├─ Risk score bucket (61–80 vs 81–100)                      │
│  ├─ Churn reason (Motivation vs Price vs Streak vs Notif)    │
│  ├─ Subscription type (Monthly vs Annual)                    │
│  └─ Subscription age (< 3 months vs 3–12 vs 12+)            │
│                                                              │
│  This ensures balanced representation across segments.       │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## The Three Groups

### Group A: Treatment (Predictive Interventions)

```
┌──────────────────────────────────────────────────────────────┐
│  GROUP A: TREATMENT                                          │
│  Allocation: 40% of eligible population (~304,000 users)     │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  What happens:                                               │
│  ├─ Model scores user as High Risk (≥ 61)                    │
│  ├─ Churn reason is classified                               │
│  ├─ Appropriate intervention is triggered:                   │
│  │   ├─ Motivation Slump → Motivation Reboot (3-day)         │
│  │   ├─ Price Sensitive → Value Reframe (pre-billing)        │
│  │   ├─ Streak Grief → Streak Resurrector (immediate)        │
│  │   └─ Notification Fatigue → Reduced push frequency        │
│  └─ All standard app experiences remain unchanged            │
│                                                              │
│  Tracking:                                                   │
│  ├─ Intervention delivered (timestamp, type)                 │
│  ├─ Intervention opened/engaged (yes/no)                     │
│  ├─ Post-intervention behavior (sessions, core actions)      │
│  ├─ Subscription status at Day 14, Day 28, Day 56            │
│  └─ Revenue per user (total billing in 8-week window)        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Group B: Placebo Control

```
┌──────────────────────────────────────────────────────────────┐
│  GROUP B: PLACEBO CONTROL                                    │
│  Allocation: 40% of eligible population (~304,000 users)     │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  What happens:                                               │
│  ├─ Model scores user as High Risk (≥ 61)                    │
│  ├─ Churn reason is classified (logged, not acted on)        │
│  ├─ User receives a NEUTRAL engagement touchpoint:           │
│  │   ├─ Generic "Tip of the Day" push notification           │
│  │   ├─ Standard content recommendation (not personalized    │
│  │   │   to churn reason)                                    │
│  │   └─ No value receipt, no streak repair offer,            │
│  │       no progress mirror                                  │
│  └─ This controls for the ATTENTION EFFECT                   │
│                                                              │
│  Why we need a placebo (not just "no contact"):              │
│  ├─ Any notification increases engagement somewhat           │
│  ├─ If Treatment beats a true control, we can't tell if      │
│  │   the CONTENT mattered or just the CONTACT mattered       │
│  ├─ Placebo lets us isolate: "Did the SPECIFIC intervention  │
│  │   work, or would ANY touchpoint have worked?"             │
│  └─ This is the difference between good science and          │
│      confirmation bias.                                      │
│                                                              │
│  Tracking: Same as Group A.                                  │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Group C: True Control (Holdout)

```
┌──────────────────────────────────────────────────────────────┐
│  GROUP C: TRUE CONTROL (HOLDOUT)                             │
│  Allocation: 20% of eligible population (~152,000 users)     │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  What happens:                                               │
│  ├─ Model scores user as High Risk (≥ 61)                    │
│  ├─ Score and reason are LOGGED but NEVER acted on           │
│  ├─ User receives NO additional touchpoints beyond           │
│  │   the standard app experience                             │
│  ├─ Standard notifications continue at normal cadence        │
│  └─ This is the TRUE baseline — what happens when we         │
│      do NOTHING for at-risk users.                           │
│                                                              │
│  Why only 20%:                                               │
│  ├─ Ethical consideration: We're intentionally NOT helping   │
│  │   users we KNOW are at risk. This should be minimized.    │
│  ├─ 20% gives us sufficient statistical power               │
│  │   (N ≈ 152,000 — more than enough for significance)      │
│  └─ We'll use this group to measure BOTH:                    │
│      ├─ Treatment vs Control (does intervention help?)       │
│      └─ Placebo vs Control (does any contact help?)          │
│                                                              │
│  Tracking: Same as Groups A and B.                           │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Why Three Groups, Not Two

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  TWO-GROUP DESIGN (Treatment vs Control):                    │
│  Can answer: "Did the intervention reduce churn?"            │
│  Cannot answer: "Was it the SPECIFIC intervention, or        │
│                  just ANY contact that reduced churn?"        │
│                                                              │
│  THREE-GROUP DESIGN (Treatment vs Placebo vs Control):       │
│  Can answer ALL of:                                          │
│  ├─ Treatment vs Control: "Does intervention reduce churn?"  │
│  ├─ Treatment vs Placebo: "Does the SPECIFIC intervention    │
│  │   work better than generic contact?"                      │
│  ├─ Placebo vs Control: "Does ANY contact help, even         │
│  │   non-personalized?"                                      │
│  └─ This tells us WHERE the value is:                        │
│      ├─ If Treatment > Placebo > Control:                    │
│      │   Both contact AND personalization matter.            │
│      ├─ If Treatment > Placebo ≈ Control:                    │
│      │   Only the specific intervention matters.             │
│      ├─ If Treatment ≈ Placebo > Control:                    │
│      │   Any contact works; personalization is wasted.       │
│      └─ If Treatment ≈ Placebo ≈ Control:                    │
│          Nothing works. Back to the drawing board.            │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Metrics Framework

### Primary Metric

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  ⭐ PRIMARY METRIC: 56-Day Retention Rate                   │
│                                                              │
│  Definition: % of users in each group who are still          │
│  active premium subscribers 56 days (8 weeks) after          │
│  being scored as High Risk.                                  │
│                                                              │
│  Why 56 days (not 14 or 28):                                 │
│  ├─ 14 days: Too short. Many users are on monthly billing.   │
│  │   A user might not churn until the NEXT billing cycle.    │
│  ├─ 28 days: Captures 1 billing cycle, but doesn't show     │
│  │   if the intervention just DELAYED churn by 1 month.      │
│  ├─ 56 days: Captures 2 full billing cycles. If a user      │
│  │   is still paying after 2 renewals, the intervention      │
│  │   had a durable effect.                                   │
│  └─ Beyond 56 days: Diminishing returns on attribution.      │
│      Too many confounding factors enter the picture.         │
│                                                              │
│  Expected values:                                            │
│  ├─ Group C (Control): ~48% 56-day retention                 │
│  ├─ Group B (Placebo): ~51% 56-day retention                 │
│  └─ Group A (Treatment): ~55% 56-day retention               │
│                                                              │
│  Minimum Detectable Effect (MDE): 2 percentage points        │
│  At N = 152,000 (smallest group), α = 0.05, power = 0.80:   │
│  MDE ≈ 0.5 percentage points. We have massive power.         │
│                                                              │
│  Statistical test: Two-proportion Z-test with Bonferroni     │
│  correction for multiple comparisons (3 pairwise tests).     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Secondary Metrics

| Metric | Definition | Purpose |
|---|---|---|
| **14-Day Retention** | % still subscribed at Day 14 | Early signal; fast feedback for iteration |
| **Re-engagement Rate** | % who complete ≥1 core action within 7 days of intervention | Measures behavioral impact (not just billing) |
| **Revenue Per User (56-day)** | Total revenue collected per user in 8-week window | Captures revenue impact including plan changes |
| **Intervention Engagement Rate** | % of Treatment users who opened/interacted with the intervention | Measures intervention deliverability |
| **Sessions Per Week (post-intervention)** | Average weekly sessions in 4 weeks after scoring | Measures sustained behavioral change |
| **Net Promoter Score (NPS) delta** | NPS change for intervened vs non-intervened users | Measures whether interventions improve or harm sentiment |

### 🚨 Guardrail Metrics (Critical)

```
┌──────────────────────────────────────────────────────────────┐
│                    GUARDRAIL METRICS                          │
│                                                              │
│  These metrics MUST NOT degrade. If any guardrail trips,     │
│  the experiment is PAUSED and investigated immediately.      │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  GUARDRAIL 1: ACCELERATED CHURN (The Reminder Effect)        │
│  ──────────────────────────────────────────────────          │
│  Metric: 7-day churn rate for Treatment vs Control           │
│  Threshold: If Treatment 7-day churn > Control 7-day         │
│             churn by ≥ 1 percentage point                    │
│  Action: PAUSE experiment. Investigate whether interventions │
│          are REMINDING users to cancel.                       │
│                                                              │
│  Why this matters:                                           │
│  A push that says "You've learned 847 words!" might make     │
│  a disengaged user think: "Wait, I'm still paying for this?" │
│  and go cancel. The intervention must NEVER surface the      │
│  subscription or billing in a way that triggers this.        │
│                                                              │
│  GUARDRAIL 2: DISCOUNT ABUSE / REVENUE DILUTION              │
│  ──────────────────────────────────────────────────          │
│  Metric: Average revenue per retained user                   │
│  Threshold: If Treatment ARPU < Control ARPU by ≥ 5%        │
│  Action: Review if interventions are over-indexing on         │
│          discounts/downgrades as a retention mechanism.       │
│                                                              │
│  Why this matters:                                           │
│  If we retain more users but at lower price points           │
│  (via pause → resume at promo rate, or downgrade to          │
│  lower tier), the net revenue impact could be negative.      │
│  We need PROFITABLE retention, not just headcount.           │
│                                                              │
│  GUARDRAIL 3: NOTIFICATION FATIGUE SPILLOVER                 │
│  ──────────────────────────────────────────────────          │
│  Metric: Push notification opt-out rate (Treatment vs        │
│          Control)                                            │
│  Threshold: If Treatment push opt-out rate > Control by      │
│             ≥ 0.5 percentage points                          │
│  Action: Reduce intervention touchpoint frequency.           │
│                                                              │
│  Why this matters:                                           │
│  If our interventions cause more users to DISABLE pushes,    │
│  we've traded a short-term retention win for a long-term     │
│  re-engagement channel loss. This is a net negative.         │
│                                                              │
│  GUARDRAIL 4: SUPPORT TICKET VOLUME                          │
│  ──────────────────────────────────────────────────          │
│  Metric: Support tickets per 1,000 users (Treatment vs       │
│          Control)                                            │
│  Threshold: If Treatment tickets/1K > Control by ≥ 20%      │
│  Action: Investigate whether interventions are confusing      │
│          users or creating negative experiences.              │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Sample Size & Power Analysis

```
POWER CALCULATION:
═════════════════

Inputs:
├─ Baseline 56-day retention (Control): 48%
├─ Minimum Detectable Effect: 2 percentage points (48% → 50%)
├─ Significance level (α): 0.05
├─ Power (1 - β): 0.80
├─ Number of comparisons: 3 (Bonferroni: α_adj = 0.05/3 = 0.0167)
└─ Test: Two-sided two-proportion Z-test

Required sample per group (with Bonferroni):
└─ N ≈ 14,200 per group

Our actual group sizes:
├─ Group A (Treatment): ~304,000  ← 21x oversized
├─ Group B (Placebo):   ~304,000  ← 21x oversized
└─ Group C (Control):   ~152,000  ← 10x oversized

We have MASSIVE statistical power. This means:
├─ We can detect effects as small as 0.5 percentage points
├─ We can do granular sub-group analysis by churn reason
│  (each sub-group has N > 30,000)
├─ We can end the experiment EARLY if results are clear
│  (using sequential testing / always-valid confidence intervals)
└─ We will NOT have a "not enough data" problem.
```

---

## Experiment Timeline

```
WEEK -2 to 0: PRE-EXPERIMENT
├─ Implement randomization and logging
├─ Validate that all three groups have balanced demographics
├─ Dry-run: Score all users, log groups, but deliver NO interventions
├─ Verify tracking fires correctly for all events
└─ QA all intervention surfaces (push, in-app, email)

WEEK 1: SOFT LAUNCH
├─ Enable interventions for Treatment group (Group A)
├─ Enable placebo touchpoints for Placebo group (Group B)
├─ Control group (Group C) receives standard experience
├─ Monitor guardrail metrics DAILY
├─ 🚨 If any guardrail trips → pause and investigate
└─ Check: Are interventions actually being delivered? 
   (Deliverability > 95% target)

WEEK 2–4: OBSERVATION PERIOD
├─ Continue monitoring all metrics
├─ First 14-day retention data available (end of Week 3)
├─ Interim analysis: Is Treatment trending better than Control?
├─ Do NOT make changes to interventions during this period
│  (resist the urge to "optimize" mid-experiment)
└─ Sub-group analysis begins (by churn reason, by risk score bucket)

WEEK 5–6: MIDPOINT REVIEW
├─ 28-day retention data available
├─ Formal midpoint review with Data Science + PM + Leadership
├─ Decision point:
│  ├─ If Treatment clearly winning (p < 0.01): Consider early stop
│  ├─ If Treatment clearly losing: STOP. Investigate.
│  └─ If inconclusive: Continue to Week 8
└─ Prepare preliminary impact analysis

WEEK 7–8: CONCLUSION
├─ 56-day retention data for first cohort
├─ Full statistical analysis
├─ Final report with causal impact estimates
└─ Ship/no-ship decision
```

---

## Decision Framework: What Do the Results Mean?

```
┌───────────────────────────────────────────────────────────────────┐
│                    RESULT INTERPRETATION                          │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  RESULT 1: A > B > C (Treatment beats Placebo beats Control)     │
│  ├─ Interpretation: Personalized interventions work AND contact   │
│  │   itself helps. The specific intervention adds value beyond    │
│  │   generic touchpoints.                                        │
│  ├─ Action: SHIP Treatment interventions at 100%.                │
│  └─ Expected: This is the best-case scenario.                    │
│                                                                   │
│  RESULT 2: A > B ≈ C (Treatment beats both, Placebo ≈ Control)  │
│  ├─ Interpretation: Only the specific, personalized intervention │
│  │   works. Generic contact doesn't help.                        │
│  ├─ Action: SHIP Treatment. Don't waste resources on generic     │
│  │   touchpoints for at-risk users.                              │
│  └─ Note: This validates the personalization thesis.             │
│                                                                   │
│  RESULT 3: A ≈ B > C (Treatment ≈ Placebo, both beat Control)   │
│  ├─ Interpretation: Any contact helps, but personalization       │
│  │   doesn't add value over generic touchpoints.                 │
│  ├─ Action: SHIP generic re-engagement (cheaper to maintain).    │
│  │   Deprioritize the ML model + personalization effort.         │
│  └─ Honest take: The ML model was overkill. Simple nudges work.  │
│                                                                   │
│  RESULT 4: A ≈ B ≈ C (No difference between any groups)         │
│  ├─ Interpretation: Nothing works. At-risk users can't be        │
│  │   saved with in-app interventions.                            │
│  ├─ Action: DON'T SHIP. Investigate whether churn is driven by  │
│  │   factors outside the app (competitive switching, life events)│
│  └─ Pivot: Explore offline interventions (email, customer        │
│      success calls for high-value users).                        │
│                                                                   │
│  RESULT 5: A < C (Treatment is WORSE than Control)               │
│  ├─ Interpretation: THE REMINDER EFFECT. Interventions are       │
│  │   causing churn.                                               │
│  ├─ Action: KILL immediately. Audit all intervention copy for    │
│  │   subscription/billing references.                            │
│  └─ This is why the guardrail metrics exist — they should catch  │
│      this before Week 8.                                         │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
```

---

*← [Previous: Product Interventions](03-interventions.md) | [Next: Phased Rollout & Edge Cases →](05-rollout.md)*
