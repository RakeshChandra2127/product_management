# Section 5: Phased Rollout & Edge Cases

## The Rollout Philosophy

Shipping an ML-powered retention system is not like shipping a UI feature. A bad button color costs you conversions. A bad churn intervention costs you subscribers — permanently.

The rollout must be designed to **maximize learning while minimizing blast radius.**

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  ROLLOUT PRINCIPLE:                                          │
│                                                              │
│  "Run the model before you run the interventions."           │
│                                                              │
│  Phase 1: Prove the model can PREDICT churn accurately.      │
│  Phase 2: Prove the interventions can REDUCE churn.          │
│  Phase 3: Prove it works at SCALE without side effects.      │
│  Phase 4: Ship to 100% and build the feedback loop.          │
│                                                              │
│  Each phase has explicit entry criteria, exit criteria,       │
│  and kill switches.                                          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Phase 1: Dark Launch (Weeks 1–4)

### What Happens

```
┌──────────────────────────────────────────────────────────────┐
│  PHASE 1: DARK LAUNCH ("Shadow Mode")                        │
│  Duration: 4 weeks                                           │
│  User impact: ZERO (invisible to all users)                  │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  The model runs in production, scoring all 7.6M premium      │
│  subscribers daily. Scores are logged but NO interventions    │
│  are triggered. No user sees anything different.             │
│                                                              │
│  Purpose:                                                    │
│  ├─ Validate prediction accuracy against real-world churn    │
│  ├─ Calibrate score thresholds (is ≥ 61 the right cutoff?)  │
│  ├─ Measure false positive / false negative rates            │
│  ├─ Identify infrastructure issues (latency, data gaps)      │
│  └─ Build confidence before touching any user experience     │
│                                                              │
│  What we measure:                                            │
│  ├─ AUC-ROC: Does the model discriminate churners from       │
│  │   non-churners? Target: ≥ 0.82                           │
│  ├─ Precision @ K: In the top 10% of risk scores, what       │
│  │   % actually churn? Target: ≥ 65%                        │
│  ├─ Calibration: If the model says "70% risk," do ~70% of   │
│  │   those users actually churn? Target: Within ±3% per      │
│  │   decile.                                                 │
│  ├─ Churn reason accuracy: Spot-check 200 users flagged by   │
│  │   each reason category. Do the reasons match observable   │
│  │   behavior?                                               │
│  └─ Infra health: Scoring completes within SLA (< 4 hours    │
│      for full batch)? Any data pipeline failures?            │
│                                                              │
│  Exit criteria (ALL must be met):                            │
│  ├─ AUC-ROC ≥ 0.80 (slightly relaxed from ideal)            │
│  ├─ Precision @ top 10% ≥ 0.60                              │
│  ├─ Calibration within ±5% per decile                        │
│  ├─ No critical infrastructure failures in 7+ days           │
│  └─ Data Science + PM sign-off                               │
│                                                              │
│  Kill criteria:                                              │
│  ├─ AUC-ROC < 0.70: Model is not meaningfully predictive.    │
│  │   → Go back to feature engineering.                       │
│  └─ Major data gaps (> 5% of users missing features):        │
│      → Fix pipeline before proceeding.                       │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Dark Launch Analysis Template

```
DARK LAUNCH WEEK 4 REPORT (Template):

MODEL PERFORMANCE:
├─ Users scored: 7,600,000
├─ Users flagged High Risk (≥ 61): 782,000 (10.3%)
├─ Users flagged Critical (≥ 81): 198,000 (2.6%)
│
├─ Of High Risk users, % who actually churned within 14 days:
│   └─ Target: ≥ 60%. Actual: [___]%
│
├─ Of Low Risk users (< 31), % who churned within 14 days:
│   └─ Target: ≤ 3%. Actual: [___]%
│
├─ Churn reason distribution:
│   ├─ Motivation Slump: [___]%
│   ├─ Price Sensitive: [___]%
│   ├─ Streak Grief: [___]%
│   ├─ Notification Fatigue: [___]%
│   └─ Feature Underutilizer: [___]%
│
└─ RECOMMENDATION: [PROCEED / ITERATE / KILL]
```

---

## Phase 2: Controlled A/B Experiment (Weeks 5–12)

### What Happens

```
┌──────────────────────────────────────────────────────────────┐
│  PHASE 2: CONTROLLED EXPERIMENT                              │
│  Duration: 8 weeks                                           │
│  User impact: ~760,000 users (High Risk population)          │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  This is the full A/B test described in Section 4:           │
│  ├─ Group A (40%): Treatment (personalized interventions)    │
│  ├─ Group B (40%): Placebo (generic touchpoints)             │
│  └─ Group C (20%): True control (no intervention)            │
│                                                              │
│  Entry criteria (from Phase 1):                              │
│  ├─ Model AUC ≥ 0.80                                        │
│  ├─ Precision ≥ 0.60                                         │
│  ├─ Infrastructure stable for 7+ days                        │
│  └─ PM + DS + Eng sign-off                                   │
│                                                              │
│  Exit criteria (to proceed to Phase 3):                      │
│  ├─ Treatment 56-day retention > Control by ≥ 2pp (p < 0.05)│
│  ├─ ALL guardrail metrics within thresholds                  │
│  ├─ No Reminder Effect detected (Treatment 7-day churn       │
│  │   ≤ Control 7-day churn)                                  │
│  ├─ Revenue per user: Treatment ≥ Control                    │
│  └─ Sub-group analysis shows no segment where Treatment      │
│      is WORSE than Control                                   │
│                                                              │
│  Kill criteria:                                              │
│  ├─ Any guardrail breach sustained for > 3 days              │
│  ├─ Treatment 56-day retention ≤ Control                     │
│  └─ Revenue dilution > 5%                                    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Phase 3: Graduated Rollout (Weeks 13–18)

### What Happens

```
┌──────────────────────────────────────────────────────────────┐
│  PHASE 3: GRADUATED ROLLOUT                                  │
│  Duration: 6 weeks                                           │
│  User impact: Expanding from experiment population to all    │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Week 13–14: 25% of all High Risk users receive interventions│
│  Week 15–16: 50% of all High Risk users                      │
│  Week 17–18: 75% of all High Risk users                      │
│                                                              │
│  At each stage:                                              │
│  ├─ Monitor all metrics (retention, revenue, guardrails)     │
│  ├─ Compare against the remaining holdout (non-treatment)    │
│  ├─ Watch for diminishing returns (do interventions work     │
│  │   as well at 50% as they did at 25%?)                    │
│  └─ Watch for market-level effects:                          │
│      ├─ Are we saturating the "save-able" population?       │
│      ├─ Are users sharing interventions (e.g., "tell them    │
│      │   you want to cancel and they give you a discount")   │
│      └─ Is there social contagion of retention behaviors?    │
│                                                              │
│  Why graduated (not 0% → 100%):                             │
│  ├─ Catches scale-dependent bugs (e.g., push queue overload) │
│  ├─ Reveals diminishing returns at higher coverage           │
│  ├─ Maintains a holdout for ongoing measurement              │
│  └─ Allows rollback at any stage without full blast radius   │
│                                                              │
│  Exit criteria (to proceed to Phase 4):                      │
│  ├─ Consistent positive results at 75% coverage              │
│  ├─ No degradation in metrics as coverage increased          │
│  ├─ Infrastructure handles 75% load without issues           │
│  └─ Leadership sign-off on full rollout                      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Phase 4: Full Rollout + Continuous Learning (Week 19+)

```
┌──────────────────────────────────────────────────────────────┐
│  PHASE 4: FULL ROLLOUT (100%)                                │
│  Duration: Ongoing (permanent feature)                       │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  All High Risk users receive personalized interventions.     │
│                                                              │
│  Ongoing operations:                                         │
│  ├─ Model retrain: Weekly (on rolling 90-day data)           │
│  ├─ Intervention A/B testing: Continuous (new intervention   │
│  │   variants tested against current best performer)         │
│  ├─ 5% permanent holdout: Always keep 5% of High Risk users  │
│  │   in a control group for ongoing measurement              │
│  ├─ Monthly model performance review:                        │
│  │   ├─ Has AUC degraded? (concept drift)                   │
│  │   ├─ Have churn reasons shifted? (behavioral change)      │
│  │   └─ Are interventions becoming less effective? (fatigue)  │
│  └─ Quarterly strategy review:                               │
│      ├─ Are we hitting the 5% churn reduction target?        │
│      ├─ What's the revenue impact to date?                   │
│      └─ What's the next iteration? (e.g., Medium Risk users) │
│                                                              │
│  FEEDBACK LOOP:                                              │
│  ├─ Every intervention outcome feeds back into the model     │
│  ├─ Model learns which interventions work for which users    │
│  ├─ Over time: Intervention selection becomes ML-driven      │
│  │   (not just rule-based)                                   │
│  └─ This is the long-term vision: a self-improving           │
│      retention system that gets smarter with every cycle.    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Rollout Timeline Summary

```
Week:  1───4   5──────12   13────18   19───────▶
       │       │           │          │
Phase: DARK    A/B TEST    GRADUATED  FULL
       LAUNCH  (3 groups)  ROLLOUT    ROLLOUT
       │       │           │          │
Users: 0%      10% (scored 25→50→75%  100%
       impact  population) of scored  of scored
       │       │           │          │
Risk:  ████    ████████    ████       ██
       None    Highest     Moderate   Low
              (interventions
               first touch users)
```

---

## Edge Case Analysis

### Edge Case 1: The False Positive Discount Trap

```
┌──────────────────────────────────────────────────────────────┐
│  EDGE CASE 1: FALSE POSITIVE — THE FREE MONEY PROBLEM        │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Scenario:                                                   │
│  The model flags User X with a risk score of 72.             │
│  User X receives the "Value Reframe" intervention.           │
│  When User X reaches the cancel page (which they navigate    │
│  to out of curiosity, not intent), they're offered a         │
│  "Pause for 1 month free" option.                            │
│                                                              │
│  THE PROBLEM:                                                │
│  User X was NEVER going to cancel. They were just browsing   │
│  account settings. But now they've been GIVEN a free month.  │
│                                                              │
│  ├─ Revenue lost: $7.99 (1 month free)                       │
│  ├─ Precedent set: User now knows "if I threaten to leave,   │
│  │   I get free stuff"                                       │
│  ├─ At scale: If 20% of High Risk flags are false positives  │
│  │   and 30% of those reach the cancel page and accept the   │
│  │   pause offer:                                            │
│  │   760,000 × 0.20 × 0.30 = 45,600 users getting free      │
│  │   months they didn't need                                 │
│  │   Revenue impact: 45,600 × $7.99 = $364,344/month wasted │
│  └─ Worse: Users may START doing this intentionally          │
│      (gaming the system for free months)                     │
│                                                              │
│  THE MITIGATION:                                             │
│                                                              │
│  1. NEVER offer monetary incentives proactively.             │
│     ├─ The Value Receipt and Motivation Reboot contain       │
│     │   NO discounts and NO free offers.                     │
│     ├─ The "Pause" option is only shown on the CANCEL PAGE   │
│     │   — a page the user actively navigated to.             │
│     └─ We're not giving away money. We're intercepting       │
│         at the decision point.                               │
│                                                              │
│  2. Require a SECOND confirmation signal before pause offer. │
│     ├─ User must click "Cancel Subscription" on the settings │
│     │   page (intent signal #1).                             │
│     ├─ User must select a cancellation reason on the next    │
│     │   screen (intent signal #2).                           │
│     ├─ ONLY THEN is the pause offer shown.                   │
│     └─ This filters out "just browsing" users and ensures    │
│         the offer reaches only genuine cancel-intenders.     │
│                                                              │
│  3. Rate-limit pause offers.                                 │
│     ├─ Maximum 1 free pause per user per 6 months.           │
│     ├─ If a user has already used a pause, the cancel page   │
│     │   shows only the annual plan downgrade option.         │
│     └─ This prevents gaming.                                 │
│                                                              │
│  4. Track False Positive Rate as an operational metric.      │
│     ├─ Monthly review: Of users scored ≥ 61, what % took     │
│     │   NO negative action (no cancel attempt, no pause,     │
│     │   no downgrade) within 14 days?                        │
│     ├─ If > 25%, the model threshold needs adjustment.       │
│     └─ This is a model tuning problem, not an intervention   │
│         problem.                                             │
│                                                              │
│  EXPECTED RESIDUAL IMPACT (after mitigations):               │
│  ├─ False positive discount leakage: < $50,000/month         │
│  ├─ Acceptable given $3.2M+/month in retained revenue        │
│  └─ ROI remains strongly positive (64x+)                     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Edge Case 2: The Intervention Fatigue Spiral

```
┌──────────────────────────────────────────────────────────────┐
│  EDGE CASE 2: INTERVENTION FATIGUE — THE BOY WHO CRIED CHURN│
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Scenario:                                                   │
│  User Y has a "spiky" usage pattern — they disengage for     │
│  5–7 days, then come back strongly for 2 weeks, then         │
│  disengage again. This is their NATURAL rhythm. They're not  │
│  churning. They're just... intermittent.                     │
│                                                              │
│  But the model sees each disengagement dip as a churn signal.│
│  User Y gets flagged as High Risk every 3 weeks.             │
│  Every 3 weeks, they receive an intervention.                │
│                                                              │
│  THE PROBLEM:                                                │
│  ├─ Month 1: User Y sees "Your Progress" card → "Neat!"     │
│  ├─ Month 2: User Y sees ANOTHER progress card → "OK..."    │
│  ├─ Month 3: User Y sees ANOTHER card → "This is annoying." │
│  ├─ Month 4: User Y turns off notifications → NOW they're   │
│  │   actually at higher churn risk, and we caused it.        │
│  └─ The intervention designed to RETAIN users is now         │
│      CAUSING the disengagement it was built to prevent.      │
│                                                              │
│  This is the "intervention fatigue spiral":                  │
│  Frequent false flags → Repeated interventions →             │
│  User annoyance → Notification opt-out →                     │
│  Lost re-engagement channel → Actual churn                   │
│                                                              │
│  THE MITIGATION:                                             │
│                                                              │
│  1. INTERVENTION COOLDOWN PERIOD                             │
│     ├─ After any intervention is delivered, the user enters  │
│     │   a 30-day cooldown window.                            │
│     ├─ During cooldown, the model still SCORES the user,     │
│     │   but NO intervention is triggered.                    │
│     ├─ The score is logged for monitoring, but the user is   │
│     │   left alone.                                          │
│     └─ This caps intervention frequency at max 1x/month.    │
│                                                              │
│  2. ESCALATION, NOT REPETITION                               │
│     ├─ If a user is flagged High Risk again within 60 days   │
│     │   of a previous intervention, they should NOT receive  │
│     │   the same intervention.                               │
│     ├─ Instead, rotate to a DIFFERENT intervention type      │
│     │   (e.g., Motivation Reboot → Value Reframe → Streak   │
│     │   Resurrector).                                        │
│     ├─ If all interventions have been exhausted, escalate    │
│     │   to a HUMAN touchpoint:                               │
│     │   ├─ For high-LTV users ($100+/year): Personal email   │
│     │   │   from a "Learning Coach" (customer success)       │
│     │   └─ For standard users: Survey asking "What can we    │
│     │       do better?" (turns retention into research)      │
│     └─ Maximum 3 automated interventions per user per        │
│         6-month window. After that: human or nothing.        │
│                                                              │
│  3. "SPIKY USER" BEHAVIORAL SEGMENT                          │
│     ├─ Add a feature to the model: usage_pattern_variance    │
│     │   (standard deviation of weekly sessions over 90 days) │
│     ├─ Users with high variance but stable subscription      │
│     │   tenure (> 6 months) are classified as "Spiky Users"  │
│     ├─ Spiky Users have their risk threshold RAISED to ≥ 75  │
│     │   (instead of ≥ 61) before intervention triggers       │
│     └─ This reduces false positives for naturally            │
│         intermittent users by ~40%                           │
│                                                              │
│  4. INTERVENTION RESPONSE TRACKING                           │
│     ├─ For every intervention delivered, track:              │
│     │   ├─ Did the user engage with it? (opened/clicked)     │
│     │   ├─ Did their behavior change within 7 days?          │
│     │   └─ Did they churn anyway within 14 days?             │
│     ├─ Build a per-user "intervention receptivity" score      │
│     │   over time.                                           │
│     ├─ Users with low receptivity (opened < 20% of           │
│     │   interventions) are excluded from future              │
│     │   interventions entirely.                              │
│     └─ This is the FEEDBACK LOOP that makes the system       │
│         smarter over time.                                   │
│                                                              │
│  EXPECTED IMPACT OF MITIGATIONS:                             │
│  ├─ Repeat-intervention rate drops from ~35% to < 10%        │
│  ├─ Notification opt-out rate (intervention-caused): < 0.5%  │
│  └─ Intervention effectiveness maintains > 80% of initial    │
│      performance over 6 months (vs ~50% without mitigations) │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Risk Registry

| Risk | Probability | Impact | Mitigation | Owner |
|---|---|---|---|---|
| Reminder Effect (interventions trigger cancellation) | Medium | Critical | Guardrail metric + 7-day churn monitoring | PM |
| False positive discount leakage | High | Medium | 2-step cancel confirmation + rate limiting | PM + Eng |
| Intervention fatigue | Medium | High | 30-day cooldown + escalation rotation | PM + DS |
| Model concept drift (accuracy degrades over time) | Medium | Medium | Weekly retrain + monthly AUC monitoring | DS |
| Data pipeline failure (missing features) | Low | High | Alerting + graceful degradation (default to no intervention) | Eng |
| Competitor copies the approach | Low | Low | Speed of iteration is the moat, not the idea | PM |
| Privacy/GDPR concerns about behavioral scoring | Low | High | Score is internal only; never shown to user; data retention policy compliance | Legal + PM |

---

## Long-Term Vision: The Self-Improving Retention Engine

```
VERSION 1 (This Case Study):
├─ Rule-based churn reason classification
├─ Fixed intervention mapping (reason → intervention)
├─ A/B tested with 3 intervention types
└─ Manual iteration cycle (PM reviews, DS retrains)

VERSION 2 (6 months post-launch):
├─ ML-based churn reason classification (trained on outcomes)
├─ Intervention selection via multi-armed bandit
│  (automatically routes users to the best-performing
│   intervention for their specific profile)
├─ 5+ intervention types (including new ones like
│  "Community Connection" and "Goal Reset")
└─ Semi-automated iteration (model proposes, PM approves)

VERSION 3 (12+ months post-launch):
├─ Real-time scoring (not daily batch)
├─ Proactive interventions for MEDIUM Risk users
│  (expand coverage beyond top 10%)
├─ Cross-channel orchestration (in-app + email + SMS)
├─ Predictive LTV integration (prioritize saving
│  high-LTV users over low-LTV users)
└─ Fully automated feedback loop with human oversight
```

---

## Summary: The Full System in One View

```
┌─────────┐     ┌──────────┐     ┌─────────────┐     ┌───────────┐
│ Behavioral│────▶│ ML Model  │────▶│ Churn Reason │────▶│ Intervention│
│ Data      │     │ (XGBoost) │     │ Classifier   │     │ Selector    │
│ (25       │     │           │     │ (SHAP-based) │     │             │
│ features) │     │ Score:    │     │              │     │ ┌─────────┐ │
│           │     │ 0-100     │     │ Motivation   │────▶│ │Motivation│ │
│           │     │           │     │ Price        │────▶│ │Reboot   │ │
│           │     │           │     │ Streak       │────▶│ │Value    │ │
│           │     │           │     │ Notification │────▶│ │Reframe  │ │
│           │     │           │     │ Feature      │────▶│ │Streak   │ │
│           │     │           │     │              │     │ │Resurrect│ │
│           │     │           │     │              │     │ └─────────┘ │
└─────────┘     └──────────┘     └─────────────┘     └──────┬────┘
                                                            │
                      ┌─────────────────────────────────────┘
                      ▼
               ┌──────────────┐     ┌───────────────┐
               │ Delivery     │────▶│ Outcome       │
               │ (Push/In-App/│     │ Tracking      │──┐
               │  Email)      │     │ (Retained?    │  │
               │              │     │  Engaged?     │  │
               │  Cooldown:   │     │  Revenue?)    │  │
               │  30 days     │     │               │  │
               └──────────────┘     └───────────────┘  │
                                                       │
                      ┌────────────────────────────────┘
                      ▼
               ┌──────────────┐
               │ FEEDBACK     │
               │ LOOP         │
               │ → Retrain    │
               │ → New features│
               │ → Better     │
               │   interventions│
               └──────────────┘
```

---

*← [Previous: A/B Experiment Design](04-ab-experiment.md) | [Back to README →](../README.md)*
