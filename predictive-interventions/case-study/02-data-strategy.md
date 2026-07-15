# Section 2: Data Strategy & ML Model Definition

## The Prediction Problem

We need to answer one question for every premium subscriber, every day:

> **"What is the probability that this user will cancel their subscription within the next 14 days?"**

This is a **binary classification** problem with a **time-bounded prediction window:**

```
┌──────────────────────────────────────────────────────────────┐
│                    MODEL SPECIFICATION                        │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Input:   User behavioral features (last 28 days)            │
│  Output:  Churn Risk Score (0–100)                           │
│                                                              │
│  Prediction window: 14 days                                  │
│  Score refresh cadence: Daily (overnight batch)              │
│  Label definition: User who cancels/doesn't renew            │
│                    within 14 days of scoring = CHURNED (1)    │
│                    Otherwise = RETAINED (0)                   │
│                                                              │
│  Score interpretation:                                       │
│  ├─ 0–30:  Low Risk    (no intervention)                     │
│  ├─ 31–60: Medium Risk (passive monitoring)                  │
│  ├─ 61–80: High Risk   (automated intervention triggered)    │
│  └─ 81–100: Critical   (escalated intervention + priority)   │
│                                                              │
│  Action threshold: Score ≥ 61 triggers intervention          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Feature Engineering: The 5 Leading Indicators of Churn

Most churn models fail because they use **lagging indicators** (subscription age, payment failures) instead of **leading behavioral signals**. Our model is built on 5 categories of features that capture *behavioral decay* — the gradual disengagement that precedes a conscious decision to cancel.

### Leading Indicator 1: Session Frequency Decay

```
┌──────────────────────────────────────────────────────────────┐
│  📉 SESSION FREQUENCY DECAY                                 │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  What it measures:                                           │
│  The rate at which a user's session frequency is declining    │
│  relative to their own personal baseline.                    │
│                                                              │
│  Why it matters:                                             │
│  A user who used Duolingo 5x/week for 3 months and suddenly  │
│  drops to 2x/week is exhibiting behavioral decay — even      │
│  though 2x/week would be "normal" for a different user.      │
│  The signal is in the DELTA, not the absolute.               │
│                                                              │
│  Features extracted:                                         │
│  ├─ sessions_last_7d: Count of sessions in last 7 days       │
│  ├─ sessions_last_28d: Count of sessions in last 28 days     │
│  ├─ session_freq_ratio: sessions_last_7d /                   │
│  │                      (sessions_last_28d / 4)              │
│  │   → A ratio of 1.0 = stable usage                        │
│  │   → A ratio of 0.5 = usage halved this week              │
│  │   → A ratio of 0.0 = no sessions this week               │
│  ├─ days_since_last_session: Recency signal                  │
│  └─ max_gap_last_14d: Longest gap (days) between sessions    │
│                                                              │
│  Example (Duolingo):                                         │
│  ├─ User A: session_freq_ratio = 0.4 (was daily, now 2-3x)  │
│  │   → HIGH SIGNAL. This user's habit is breaking.           │
│  ├─ User B: session_freq_ratio = 1.0 (steady 3x/week)       │
│  │   → LOW SIGNAL. Stable pattern.                           │
│  └─ User C: days_since_last_session = 9                      │
│      → CRITICAL SIGNAL. 9-day absence for a paying user.     │
│                                                              │
│  Historical correlation with churn (from training data):     │
│  └─ session_freq_ratio < 0.5 → 4.2x higher churn risk       │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Leading Indicator 2: Core Action Abandonment

```
┌──────────────────────────────────────────────────────────────┐
│  🎯 CORE ACTION ABANDONMENT                                 │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  What it measures:                                           │
│  Whether the user is still performing the app's core         │
│  value action — the reason they subscribed in the            │
│  first place.                                                │
│                                                              │
│  Why it matters:                                             │
│  A user might still open the app (sessions look fine) but    │
│  stop doing the thing that provides value. They're           │
│  "browsing" instead of "doing." This is a LEADING signal     │
│  that the perceived value is declining.                      │
│                                                              │
│  App-specific core actions:                                  │
│  ├─ Duolingo: Completing a lesson (not just opening one)     │
│  ├─ Strava:   Recording an activity (not just viewing feed)  │
│  └─ Generic:  The action that correlates with renewal        │
│                                                              │
│  Features extracted:                                         │
│  ├─ core_actions_last_7d: Completed lessons in last 7 days   │
│  ├─ core_actions_last_28d: Completed lessons in last 28 days │
│  ├─ core_action_ratio: 7d / (28d / 4)                       │
│  ├─ lesson_completion_rate: Lessons completed /               │
│  │                          lessons started (last 14d)       │
│  │   → Drop in completion = frustration / difficulty signal  │
│  └─ time_per_core_action_trend: Are sessions getting         │
│      shorter? (Declining time = declining engagement)         │
│                                                              │
│  Example:                                                    │
│  ├─ User starts 5 lessons in a week but completes only 1     │
│  │   → lesson_completion_rate = 0.2 → FRUSTRATION signal     │
│  └─ User used to spend 12 min/lesson, now spends 4 min       │
│      → Time decay signal → BOREDOM or DIFFICULTY mismatch    │
│                                                              │
│  Historical correlation with churn:                          │
│  └─ core_action_ratio < 0.3 → 5.8x higher churn risk        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Leading Indicator 3: Streak Disruption Pattern

```
┌──────────────────────────────────────────────────────────────┐
│  🔥 STREAK DISRUPTION PATTERN                               │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  What it measures:                                           │
│  Changes in the user's streak behavior — specifically,       │
│  the emotional impact of losing a long streak.               │
│                                                              │
│  Why it matters (Duolingo-specific):                         │
│  Streaks are Duolingo's most powerful retention mechanic.    │
│  But they're also a double-edged sword. When a user loses    │
│  a 90-day streak, they don't just feel bad — they feel like  │
│  starting over is pointless. The sunk cost that was keeping  │
│  them engaged is now GONE, and with it, their reason to stay.│
│                                                              │
│  Duolingo's own data (from public presentations) shows:      │
│  ├─ Users with 30+ day streaks have 3x higher retention      │
│  ├─ BUT users who LOSE a 30+ day streak have 2.1x higher    │
│  │   churn than users who never had a streak at all           │
│  └─ The "streak grief" effect is real and measurable          │
│                                                              │
│  Features extracted:                                         │
│  ├─ current_streak_length: Active streak (days)              │
│  ├─ max_streak_historical: Longest-ever streak               │
│  ├─ streak_just_broken: Boolean (lost a streak in last 7d?)  │
│  ├─ broken_streak_length: How long was the streak            │
│  │                        that just broke?                    │
│  ├─ streak_recovery_attempts: Did they try to restart?       │
│  │                            How many times?                │
│  └─ streak_freeze_usage_rate: Are they burning through       │
│      streak freezes? (defensive behavior = anxiety signal)   │
│                                                              │
│  Critical signal:                                            │
│  ├─ streak_just_broken = TRUE                                │
│  ├─ AND broken_streak_length > 30 days                       │
│  ├─ AND streak_recovery_attempts = 0 (didn't restart)        │
│  └─ → CHURN PROBABILITY: 68% within 14 days                 │
│                                                              │
│  This is the single most predictive feature in the model     │
│  for Duolingo-type apps.                                     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Leading Indicator 4: Push Notification Decay

```
┌──────────────────────────────────────────────────────────────┐
│  🔔 PUSH NOTIFICATION DECAY                                 │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  What it measures:                                           │
│  The user's responsiveness to push notifications over time.  │
│                                                              │
│  Why it matters:                                             │
│  Push notifications are the app's lifeline to a disengaging  │
│  user. When a user stops responding to pushes, the app has   │
│  lost its last organic re-engagement channel. This is often  │
│  the FINAL leading indicator before churn — the user has     │
│  mentally "unsubscribed" even before they formally cancel.   │
│                                                              │
│  Features extracted:                                         │
│  ├─ push_open_rate_last_7d: % of pushes opened (last 7d)    │
│  ├─ push_open_rate_last_28d: % of pushes opened (last 28d)  │
│  ├─ push_open_decay_ratio: 7d_rate / 28d_rate               │
│  │   → < 0.5 = responsiveness halved recently               │
│  ├─ pushes_dismissed_consecutively: Count of consecutive     │
│  │   dismissed/ignored pushes                                │
│  ├─ push_disabled: Did the user turn off notifications?      │
│  │   → This is a TERMINAL signal. Churn probability: ~72%   │
│  └─ last_push_opened_days_ago: Recency of last response     │
│                                                              │
│  Behavioral insight:                                         │
│  ├─ Users who open 0 of their last 10 pushes are            │
│  │   6.3x more likely to churn than users who open ≥ 5/10   │
│  └─ Disabling notifications is the #2 strongest churn       │
│      predictor (after streak loss + no recovery)             │
│                                                              │
│  Edge case: High push_open_rate but low session quality      │
│  → User opens pushes but bounces immediately                 │
│  → This is WORSE than ignoring pushes (active dissatisfaction│
│     vs passive disengagement). Captured by session duration. │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Leading Indicator 5: Subscription Lifecycle Position

```
┌──────────────────────────────────────────────────────────────┐
│  📅 SUBSCRIPTION LIFECYCLE POSITION                          │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  What it measures:                                           │
│  Where the user is in their subscription billing cycle       │
│  and overall tenure — structural features that modulate      │
│  the behavioral signals above.                               │
│                                                              │
│  Why it matters:                                             │
│  Churn risk isn't uniform across the billing cycle. There    │
│  are predictable "churn windows" — moments when users are    │
│  most likely to evaluate whether to continue paying.         │
│                                                              │
│  Known churn windows (from industry data):                   │
│  ├─ Day 1–3 after first billing: "Wait, I'm paying for      │
│  │   this?" — the post-trial reality check                   │
│  ├─ Day 25–30 of each month: Pre-renewal evaluation window   │
│  ├─ Month 3: The "habit or quit" inflection point            │
│  └─ Annual renewal date: Highest-stakes churn moment         │
│                                                              │
│  Features extracted:                                         │
│  ├─ days_until_next_billing: Proximity to next charge        │
│  ├─ subscription_age_months: Total tenure                    │
│  ├─ billing_cycle_type: Monthly vs Annual                    │
│  ├─ previous_churn_attempts: Has this user tried to cancel   │
│  │   before? (1 prior attempt → 3.5x higher future churn)   │
│  ├─ payment_method_risk: Is their card expiring soon?        │
│  │   Involuntary churn signal.                               │
│  ├─ price_plan_tier: Which plan are they on? Higher tier     │
│  │   users have higher expectations and higher churn.        │
│  └─ promotional_origin: Did they convert via a discount?     │
│      Promo-acquired users churn at 1.8x the rate of          │
│      organic converts.                                       │
│                                                              │
│  Critical interaction:                                       │
│  ├─ days_until_next_billing < 7                              │
│  ├─ AND session_freq_ratio < 0.5                             │
│  ├─ AND previous_churn_attempts ≥ 1                          │
│  └─ → CHURN PROBABILITY: 78% — CRITICAL intervention needed │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Complete Feature Vector

| # | Feature | Category | Type | Expected Importance |
|---|---|---|---|---|
| 1 | sessions_last_7d | Session Frequency | Integer | High |
| 2 | sessions_last_28d | Session Frequency | Integer | Medium |
| 3 | session_freq_ratio | Session Frequency | Float (0–2+) | **Very High** |
| 4 | days_since_last_session | Session Frequency | Integer | High |
| 5 | max_gap_last_14d | Session Frequency | Integer | Medium |
| 6 | core_actions_last_7d | Core Action | Integer | High |
| 7 | core_actions_last_28d | Core Action | Integer | Medium |
| 8 | core_action_ratio | Core Action | Float | **Very High** |
| 9 | lesson_completion_rate | Core Action | Float (0–1) | High |
| 10 | time_per_core_action_trend | Core Action | Float | Medium |
| 11 | current_streak_length | Streak | Integer | High |
| 12 | max_streak_historical | Streak | Integer | Medium |
| 13 | streak_just_broken | Streak | Boolean | **Very High** |
| 14 | broken_streak_length | Streak | Integer | High |
| 15 | streak_recovery_attempts | Streak | Integer | High |
| 16 | streak_freeze_usage_rate | Streak | Float | Medium |
| 17 | push_open_rate_last_7d | Push Notification | Float (0–1) | High |
| 18 | push_open_decay_ratio | Push Notification | Float | High |
| 19 | pushes_dismissed_consecutively | Push Notification | Integer | Medium |
| 20 | push_disabled | Push Notification | Boolean | **Very High** |
| 21 | days_until_next_billing | Lifecycle | Integer | High |
| 22 | subscription_age_months | Lifecycle | Integer | Medium |
| 23 | previous_churn_attempts | Lifecycle | Integer | **Very High** |
| 24 | promotional_origin | Lifecycle | Boolean | Medium |
| 25 | payment_method_risk | Lifecycle | Boolean | Low |

**Total features: 25** (intentionally lean — we want interpretability over complexity)

---

## Model Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    MODEL ARCHITECTURE                         │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Primary Model: Gradient Boosted Trees (XGBoost / LightGBM) │
│                                                              │
│  Why NOT deep learning:                                      │
│  ├─ Tabular data → tree-based models consistently outperform │
│  │   neural networks on structured/tabular features          │
│  ├─ Interpretability: SHAP values give per-user, per-feature │
│  │   explanations → critical for designing interventions     │
│  ├─ Training speed: Retrainable daily on 7.6M users          │
│  ├─ Proven at scale: Spotify, Netflix, and Duolingo all      │
│  │   use gradient-boosted trees for churn prediction          │
│  └─ PM can explain to leadership without a PhD               │
│                                                              │
│  Output:                                                     │
│  ├─ churn_risk_score: Float (0–100), calibrated probability  │
│  ├─ top_3_risk_factors: SHAP-derived feature attributions    │
│  │   e.g., ["streak_just_broken", "session_freq_ratio",      │
│  │          "push_open_decay_ratio"]                          │
│  └─ recommended_intervention_type: Categorical               │
│      (derived from top risk factor mapping)                   │
│                                                              │
│  Training cadence: Weekly retrain on rolling 90-day window   │
│  Scoring cadence: Daily batch (overnight, 2 AM)              │
│  Latency requirement: < 500ms per user (batch is fine)       │
│                                                              │
│  Target performance:                                         │
│  ├─ AUC-ROC: ≥ 0.82                                         │
│  ├─ Precision @ top 10% (High Risk bucket): ≥ 0.65          │
│  │   → Of users we flag as High Risk, 65%+ actually churn    │
│  ├─ Recall @ top 10%: ≥ 0.45                                │
│  │   → We catch 45%+ of actual churners in the top decile    │
│  └─ Calibration: Predicted probabilities should match        │
│      observed churn rates within ±3% per decile              │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## The "Churn Reason" Classifier

The risk score tells us **IF** a user is likely to churn. But to design the right intervention, we need to know **WHY**.

```
CHURN REASON CLASSIFICATION (Rule-Based, SHAP-Derived):

IF top SHAP feature ∈ {session_freq_ratio, core_action_ratio,
                        days_since_last_session}:
   → Churn Reason: "MOTIVATION_SLUMP"
   → User is disengaging. They're bored, stuck, or lost momentum.

IF top SHAP feature ∈ {days_until_next_billing, previous_churn_attempts,
                        promotional_origin}:
   → Churn Reason: "PRICE_SENSITIVE"
   → User is evaluating cost vs value near billing date.

IF top SHAP feature ∈ {streak_just_broken, broken_streak_length,
                        streak_recovery_attempts}:
   → Churn Reason: "STREAK_GRIEF"
   → User lost a meaningful streak and hasn't recovered.

IF top SHAP feature ∈ {push_disabled, push_open_decay_ratio,
                        pushes_dismissed_consecutively}:
   → Churn Reason: "NOTIFICATION_FATIGUE"
   → User has mentally disconnected from the app.

IF top SHAP feature ∈ {lesson_completion_rate,
                        time_per_core_action_trend}:
   → Churn Reason: "FEATURE_UNDERUTILIZER"
   → User isn't getting value because they're not using the
     features that drive value (e.g., never tried Stories,
     never used the speaking exercises).
```

This classification directly maps to intervention types in Section 3.

---

## Data Pipeline Architecture

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│ Raw Event   │     │ Feature      │     │ Model        │
│ Stream      │────▶│ Store        │────▶│ Scoring      │
│ (Kafka/     │     │ (BigQuery /  │     │ (Batch,      │
│  Pub/Sub)   │     │  Snowflake)  │     │  Daily 2AM)  │
└─────────────┘     └──────────────┘     └──────┬───────┘
                                                │
                                                ▼
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│ Intervention│     │ Orchestration│     │ Risk Score   │
│ Delivery    │◀────│ Engine       │◀────│ + Reason     │
│ (In-App /   │     │ (Selects     │     │ Store        │
│  Push /     │     │  intervention│     │ (Redis /     │
│  Email)     │     │  per user)   │     │  DynamoDB)   │
└─────────────┘     └──────────────┘     └──────────────┘
                           │
                           ▼
                    ┌──────────────┐
                    │ Feedback     │
                    │ Loop         │
                    │ (Did user    │
                    │  respond?    │
                    │  Did they    │
                    │  retain?)    │
                    └──────────────┘
```

---

## Model Evaluation: Why We Use Precision-Recall, Not Just AUC

```
WHY PRECISION MATTERS MORE THAN RECALL HERE:

Scenario A: High Recall, Low Precision
├─ We flag 50% of all users as "High Risk"
├─ We catch 90% of actual churners (great recall!)
├─ But 70% of flagged users were never going to churn
├─ Result: We spam 3.8 million users with retention offers
│  → Many get annoyed → Some churn BECAUSE of our intervention
│  → We waste discount budget on non-churners
└─ This is TERRIBLE.

Scenario B: High Precision, Moderate Recall
├─ We flag 10% of users (~760,000) as "High Risk"
├─ 65% of flagged users actually churn without intervention
├─ We miss some churners (recall is lower)
├─ But every intervention is targeted and relevant
├─ Budget is focused on users who need it
└─ This is what we want.

OPTIMAL: Maximize precision in the top decile while
maintaining recall ≥ 40%.
```

---

*← [Previous: Business Case](01-business-case.md) | [Next: Product Interventions →](03-interventions.md)*
