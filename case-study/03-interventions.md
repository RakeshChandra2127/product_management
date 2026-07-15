# Section 3: Product Interventions — What Actually Happens in the App

## The Intervention Philosophy

Most retention systems do one thing: **throw a discount at the wall and hope it sticks.**

This is lazy, expensive, and counterproductive. It trains users that the path to a cheaper subscription is to *threaten to leave*. Over time, it erodes willingness-to-pay across the entire subscriber base.

Predictive Interventions takes a fundamentally different approach:

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  PRINCIPLE: The right intervention for the right reason      │
│             at the right moment.                             │
│                                                              │
│  ├─ A user who is BORED needs re-engagement, not a discount  │
│  ├─ A user who is FRUSTRATED needs help, not a streak offer  │
│  ├─ A user who is PRICE-SENSITIVE needs a value reminder     │
│  │   before the billing date, not after                      │
│  └─ A user who lost a STREAK needs emotional recovery,       │
│      not a generic "come back!" push                         │
│                                                              │
│  The intervention must FEEL like the app cares about the     │
│  user, NOT like the app is trying to prevent a cancellation. │
│                                                              │
│  If the user can tell they're being "retained," we've failed.│
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Intervention 1: "The Motivation Reboot" (For: Motivation Slump)

### Trigger Conditions

```
Churn Reason: MOTIVATION_SLUMP
Risk Score: ≥ 61
Signals:
├─ session_freq_ratio < 0.5 (usage halved)
├─ core_action_ratio < 0.4 (stopped completing lessons)
└─ days_since_last_session ≥ 5
```

### The Problem We're Solving

This user isn't angry. They're not price-sensitive. They've simply... drifted. The app stopped being a habit. The daily trigger broke, and nothing replaced it.

This is the most common churn reason (~40% of all churn) and the most recoverable — because the user doesn't have a grievance. They just need a reason to come back.

### The Intervention (Multi-Touch, 3-Day Sequence)

```
DAY 1: THE PROGRESS MIRROR (In-App + Push)
══════════════════════════════════════════

Push notification (7:30 PM, their usual learning time):
"You've learned 847 words in Spanish. That's more than 92%
 of learners. Your next milestone: 1,000 words 🎯"

If they open the app, they see a PERSONALIZED progress card:

┌────────────────────────────────────────────────────┐
│                                                    │
│  📊 Your Spanish Journey So Far                    │
│                                                    │
│  ████████████████████░░░░  847 / 1,000 words       │
│                                                    │
│  You're in the top 8% of Spanish learners.         │
│                                                    │
│  🏆 Achievements unlocked:                         │
│  ├─ 🔥 30-Day Streak (3 times!)                    │
│  ├─ 📖 Restaurant Vocabulary: Mastered             │
│  └─ ✈️ Travel Phrases: 82% complete                │
│                                                    │
│  Next milestone: 1,000 words                       │
│  Estimated time: 12 more lessons (~6 days)         │
│                                                    │
│  [Resume Learning →]                               │
│                                                    │
└────────────────────────────────────────────────────┘

WHY THIS WORKS:
├─ Sunk cost reactivation: "I've already invested this much"
├─ Social proof: "Top 8%" creates aspirational identity
├─ Proximity to milestone: "Only 153 words to go" is
│  actionable and achievable
└─ No mention of subscription. No discount. No guilt.
   Pure value reflection.
```

```
DAY 2: THE FRESH START (Push + In-App Surface)
══════════════════════════════════════════════

Push (if Day 1 didn't convert):
"🆕 New lesson type unlocked: Spanish Stories.
 Try a 5-min story about a café in Barcelona."

If they open the app, they're routed DIRECTLY to a new
content type they haven't tried:

┌────────────────────────────────────────────────────┐
│                                                    │
│  ✨ Something new for you                          │
│                                                    │
│  Based on your level, we think you'd enjoy:        │
│                                                    │
│  📖 Spanish Stories                                │
│  Short, interactive stories at your level.         │
│  No pressure. Just fun.                            │
│                                                    │
│  🎧 Podcast Mode (Premium)                         │
│  Listen to Spanish conversations during your       │
│  commute. You haven't tried this yet!              │
│                                                    │
│  [Try Stories (5 min) →]                           │
│                                                    │
└────────────────────────────────────────────────────┘

WHY THIS WORKS:
├─ Novelty effect: New content types break the monotony
│  that caused disengagement
├─ Low commitment framing: "5 min" and "No pressure"
│  reduce the activation energy
├─ Feature discovery: Premium users who haven't tried
│  key features are chronically underserved
└─ Reframes the app from "homework" to "entertainment"
```

```
DAY 3: THE SOCIAL NUDGE (Push only — last touch)
═══════════════════════════════════════════════

Push (if Days 1-2 didn't convert):
"Your friend Arjun just completed 5 lessons this week.
 Send him a high-five? 🙌"

Or (if no friends on platform):
"43,000 people practiced Spanish today. Join them for
 a quick 3-minute review?"

WHY THIS WORKS:
├─ Social proof is the most powerful behavioral nudge
│  for habit re-formation
├─ The friend reference creates a personal connection
│  (not a faceless statistic)
└─ This is the final touch. If it doesn't work,
   we back off to avoid notification fatigue.
```

### Success Metric for This Intervention

| Metric | Definition | Target |
|---|---|---|
| **Re-engagement rate** | % of intervened users who complete ≥1 core action within 7 days of Day 1 | 25% |
| **14-day retention** | % of intervened users who are still subscribed 14 days later | 75% (vs ~55% baseline for high-risk users) |

---

## Intervention 2: "The Value Reframe" (For: Price-Sensitive Users)

### Trigger Conditions

```
Churn Reason: PRICE_SENSITIVE
Risk Score: ≥ 61
Signals:
├─ days_until_next_billing ≤ 7 (approaching renewal)
├─ previous_churn_attempts ≥ 1 (has considered cancelling before)
└─ promotional_origin = TRUE (originally acquired via discount)
```

### The Problem We're Solving

This user is doing the mental math: *"Is this app worth $7.99/month?"* They're approaching their billing date, they've thought about cancelling before, and they're evaluating value vs. cost.

**The wrong response:** Offer a discount. This confirms their suspicion that the product is overpriced and trains price-anchoring behavior.

**The right response:** Make the value undeniable *before* they reach the cancel button.

### The Intervention (Single-Touch, Pre-Billing)

```
5 DAYS BEFORE BILLING: THE VALUE RECEIPT
═══════════════════════════════════════

Delivered as: In-app card (next time they open the app)
              + Email (for users who haven't opened in 3+ days)

┌────────────────────────────────────────────────────┐
│                                                    │
│  📋 Your Monthly Learning Receipt                  │
│                                                    │
│  This month with Duolingo Super:                   │
│                                                    │
│  📚 42 lessons completed                           │
│  🗣️ 14 speaking exercises                          │
│  📖 3 stories finished                             │
│  🧠 127 new words learned                          │
│  ⏱️ 8.5 hours of learning time                     │
│                                                    │
│  ─────────────────────────────────────             │
│                                                    │
│  💰 Value breakdown:                               │
│  ├─ Cost: $7.99/month                              │
│  ├─ Per lesson: $0.19                              │
│  ├─ Per hour of learning: $0.94                    │
│  └─ Equivalent tutor cost: ~$840/month             │
│      (at $25/hour × 8.5 hours × 4 weeks)          │
│                                                    │
│  You're getting premium language education          │
│  for less than a coffee per week. ☕               │
│                                                    │
│  [Continue Learning →]                             │
│                                                    │
└────────────────────────────────────────────────────┘

WHY THIS WORKS:
├─ Anchoring effect: "$0.94/hour" reframes $7.99/month
│  from "subscription cost" to "incredible bargain"
├─ Tutor comparison: Makes the abstract concrete
│  ("You'd pay $840 for this with a human tutor")
├─ Personalized: Uses THEIR actual data, not generic stats
├─ Timing: 5 days before billing = before the "should I
│  cancel?" thought crystallizes
└─ No discount offered. We're reframing value, not
   cutting price. This protects ARPU long-term.
```

### The Escalation Path (If They Still Hit Cancel)

```
IF the user opens the cancellation flow AFTER seeing the
Value Receipt, we know the value argument wasn't enough.

NOW (and only now) we offer a step-down:

┌────────────────────────────────────────────────────┐
│                                                    │
│  Before you go...                                  │
│                                                    │
│  We get it — life changes. Instead of cancelling,  │
│  would you like to:                                │
│                                                    │
│  [Pause for 1 month (free)] ← DEFAULT OPTION       │
│  [Switch to annual ($4.99/mo, save 37%)]            │
│  [I still want to cancel]                           │
│                                                    │
└────────────────────────────────────────────────────┘

WHY "PAUSE" IS THE DEFAULT:
├─ Users who pause retain at 3x the rate of users
│  who cancel and are later win-backed
├─ It removes the "all or nothing" framing
├─ It preserves the user's data, streak history,
│  and progress — making return frictionless
└─ It buys us 30 days to re-engage them through
   the Motivation Reboot intervention
```

### Success Metric for This Intervention

| Metric | Definition | Target |
|---|---|---|
| **Cancel page reach rate** | % of intervened users who still navigate to cancellation | < 35% (vs ~60% baseline) |
| **Pause adoption rate** | % of cancel-page users who choose "Pause" | 30% |
| **Post-pause return rate** | % of paused users who resume subscription | 55% |

---

## Intervention 3: "The Streak Resurrector" (For: Streak Grief)

### Trigger Conditions

```
Churn Reason: STREAK_GRIEF
Risk Score: ≥ 61
Signals:
├─ streak_just_broken = TRUE
├─ broken_streak_length ≥ 14 days (meaningful streak)
├─ streak_recovery_attempts = 0 (hasn't tried to restart)
└─ days_since_last_session ≥ 3 (disengaging post-loss)
```

### The Problem We're Solving

This is the most emotionally charged churn scenario. The user didn't gradually drift — they experienced a **loss event**. Their 47-day streak is gone. The daily ritual that gave them identity ("I'm someone who practices Spanish every day") has been shattered.

The psychological response is predictable: **grief → rationalization → quit.**

> *"I lost my streak. Starting over from 0 feels pointless. I was only doing it for the streak anyway. Maybe I don't need this app."*

### The Intervention (Emotionally Calibrated, Immediate)

```
WITHIN 24 HOURS OF STREAK BREAK: THE STREAK SAFETY NET
═══════════════════════════════════════════════════════

Push notification (morning after streak breaks):
"Your 47-day streak paused, but your progress didn't.
 You still know 847 Spanish words. Open to see your options."

In-app experience (if they open):

┌────────────────────────────────────────────────────┐
│                                                    │
│  😔 We know losing a streak hurts.                 │
│                                                    │
│  But here's what a streak can't take away:         │
│                                                    │
│  ✅ 847 words learned                              │
│  ✅ 42 skills mastered                             │
│  ✅ Level B1 (Intermediate) — still yours          │
│  ✅ 3 stories completed                            │
│                                                    │
│  Your streak was a measure of consistency.          │
│  Your SKILLS are a measure of progress.             │
│  The skills don't reset. 💪                        │
│                                                    │
│  ─────────────────────────────────────             │
│                                                    │
│  Choose your restart:                              │
│                                                    │
│  🔄 [Restore my streak — use 1 Streak Repair]      │
│     (You have 2 free repairs as a Super member)     │
│                                                    │
│  🆕 [Start a fresh streak — new goal, same skills]  │
│     (Set a new target: 7 / 14 / 30 days)           │
│                                                    │
│  ⏸️ [Take a break — I'll come back later]           │
│                                                    │
└────────────────────────────────────────────────────┘

WHY THIS WORKS:
├─ Emotional validation: "We know it hurts" — acknowledges
│  the feeling instead of ignoring it
├─ Reframes the narrative: Separates STREAK (consistency
│  metric) from PROGRESS (skill metric). "Your skills
│  don't reset" is the critical mental shift.
├─ Streak Repair offer: Gives them an immediate way to
│  undo the loss (this feature already exists in Duolingo
│  Super — we're just surfacing it at the right moment)
├─ Fresh Start option: For users who don't want to "repair"
│  a broken streak, the option to set a NEW, smaller goal
│  (7 days instead of 47) reduces the intimidation factor
└─ No pressure: "Take a break" option respects autonomy
   and paradoxically increases trust
```

```
IF USER DOESN'T OPEN WITHIN 48 HOURS:
═════════════════════════════════════

Day 3 push (final attempt):
"Your streak repair is about to expire.
 Tap to restore your 47-day streak before midnight."

Urgency + loss aversion = highest-converting push in
the retention toolkit.

Historical benchmark: Streak repair pushes convert
at 18–22% (vs 3–5% for generic re-engagement pushes).
```

### Success Metric for This Intervention

| Metric | Definition | Target |
|---|---|---|
| **Streak repair usage rate** | % of intervened users who use Streak Repair | 35% |
| **Fresh start rate** | % who choose "Start fresh" instead | 20% |
| **7-day post-intervention activity** | % who are active 7 days after streak break | 55% (vs ~25% baseline) |
| **14-day retention** | % still subscribed after 14 days | 70% (vs ~32% baseline for streak-loss users) |

---

## Intervention Summary Matrix

```
┌───────────────────┬─────────────────┬──────────────────┬─────────────────┐
│ Intervention      │ Target Segment  │ Core Mechanism   │ What We DON'T   │
│                   │                 │                  │ Do              │
├───────────────────┼─────────────────┼──────────────────┼─────────────────┤
│ Motivation Reboot │ Motivation      │ Progress mirror  │ No discount     │
│ (3-day sequence)  │ Slump (40%      │ + novel content  │ No guilt        │
│                   │ of churn)       │ + social nudge   │ No urgency      │
├───────────────────┼─────────────────┼──────────────────┼─────────────────┤
│ Value Reframe     │ Price-Sensitive │ Personalized     │ No discount     │
│ (single-touch     │ (25% of churn)  │ value receipt    │ (until cancel   │
│ pre-billing)      │                 │ + pause option   │ page is reached)│
├───────────────────┼─────────────────┼──────────────────┼─────────────────┤
│ Streak            │ Streak Grief    │ Emotional        │ No minimizing   │
│ Resurrector       │ (20% of churn)  │ validation +     │ the loss        │
│ (immediate)       │                 │ repair/restart   │ No "just start  │
│                   │                 │ options          │ over!" tone     │
├───────────────────┼─────────────────┼──────────────────┼─────────────────┤
│ (No intervention) │ Notification    │ Back off.        │ No more pushes  │
│                   │ Fatigue (15%)   │ Reduce push      │ This user needs │
│                   │                 │ frequency. Wait  │ SPACE, not more │
│                   │                 │ for organic       │ contact.        │
│                   │                 │ return signal.   │                 │
└───────────────────┴─────────────────┴──────────────────┴─────────────────┘
```

### The Notification Fatigue Non-Intervention

This deserves special mention. For users whose top churn signal is **push_disabled** or **push_open_decay_ratio < 0.2**, the correct intervention is **no intervention.**

```
ANTI-PATTERN: User is ignoring all pushes → Send MORE pushes
REALITY: This accelerates churn. Every ignored push
         reinforces the user's decision to disengage.

CORRECT RESPONSE:
├─ Reduce push frequency to 1x/week (from daily)
├─ Switch to EMAIL-only communication
├─ Wait for an organic return signal (user opens app
│  on their own)
├─ When they DO return, surface a "Welcome back" card
│  (not a "Where have you been?" guilt card)
└─ This is the hardest thing for a PM to do: NOTHING.
   But sometimes the best retention strategy is
   giving the user space to miss the product.
```

---

## Expected Impact (Combined Interventions)

```
CHURN REDUCTION MODEL:
═══════════════════════

Total monthly churners (baseline): 494,000 (6.5% × 7.6M)

Intervention coverage:
├─ Motivation Slump: 40% of churners = 197,600
│  × 61% flagged as High Risk = 120,536 intervened
│  × 20% saved by intervention = 24,107 retained
│
├─ Price Sensitive: 25% of churners = 123,500
│  × 61% flagged = 75,335 intervened
│  × 25% saved = 18,834 retained
│
├─ Streak Grief: 20% of churners = 98,800
│  × 61% flagged = 60,268 intervened
│  × 38% saved = 22,902 retained
│
├─ Notification Fatigue: 15% of churners = 74,100
│  × Non-intervention (reduce pushes) = ~5% passive save
│  = 3,705 retained
│
└─ TOTAL RETAINED: ~69,548 users/month
   CHURN REDUCTION: 69,548 / 494,000 = 14.1% relative reduction
   
   Conservative estimate (accounting for model errors,
   intervention fatigue, seasonal effects): 5–8% relative
   churn reduction.

   At 5% reduction → $38.6M incremental ARR (see Section 1)
   At 8% reduction → $61.8M incremental ARR
```

---

*← [Previous: Data Strategy](02-data-strategy.md) | [Next: A/B Experiment Design →](04-ab-experiment.md)*
