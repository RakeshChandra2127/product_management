# Section 3: PRD Core — Product Requirements Document

## Feature Overview

**Feature Name:** Commute Pods  
**Product Area:** Carpooling / Shared Mobility  
**Target Launch Market:** Outer Ring Road corridor, Bangalore  
**Target User Segments:** IT/Tech employees commuting to ORR tech parks  
**MVP Scope:** Pod creation, joining, recurring ride scheduling, in-app cost splitting  

---

## Core User Flow

### Flow 1: Pod Creation (Driver-Initiated)

```
┌─────────────────────────────────────────────────────────────┐
│                    POD CREATION FLOW                         │
│                    (Driver: Amit)                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Step 1: VERIFY IDENTITY                                    │
│  ├─ Amit taps "Create a Pod"                                │
│  ├─ Enters corporate email: amit.k@flipkart.com             │
│  ├─ Receives OTP/magic link on corporate email              │
│  ├─ Verifies → Badge: "✓ Flipkart Verified"                │
│  └─ Time: ~90 seconds                                       │
│                                                             │
│  Step 2: DEFINE POD PARAMETERS                              │
│  ├─ Pod Name: "Koramangala → Flipkart Bellandur"            │
│  ├─ Route: Home pin → Office pin (auto-detected)            │
│  ├─ Schedule: Mon–Fri, Departure 8:30 AM                    │
│  ├─ Seats Available: 3                                      │
│  ├─ Pod Rules (driver sets):                                 │
│  │   ├─ ☐ Quiet Ride (minimal conversation)                 │
│  │   ├─ ☑ No Food/Drinks                                    │
│  │   ├─ ☐ Music OK                                          │
│  │   └─ ☐ Female-Only Pod                                   │
│  ├─ Visibility: "Flipkart employees only" (default)         │
│  │   OR "Open to all verified professionals"                 │
│  └─ Time: ~120 seconds                                      │
│                                                             │
│  Step 3: POD GOES LIVE                                      │
│  ├─ Pod appears in discovery feed for matching users          │
│  ├─ Amit gets shareable invite link                          │
│  │   (can share in Flipkart Slack/WhatsApp groups)           │
│  └─ Pod status: "Waiting for riders" (0/3 seats filled)     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Flow 2: Pod Joining (Rider-Initiated)

```
┌─────────────────────────────────────────────────────────────┐
│                    POD JOINING FLOW                          │
│                    (Rider: Priya)                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Step 1: DISCOVER PODS                                      │
│  ├─ Priya opens app → "Find a Pod" tab                      │
│  ├─ App auto-detects:                                       │
│  │   ├─ Her verified domain: @infosys.com                   │
│  │   ├─ Her home location (HSR Layout)                      │
│  │   └─ Her office location (Infosys Bellandur)             │
│  ├─ Shows matching Pods:                                    │
│  │   ├─ "HSR → Infosys Bellandur" (2/3 seats, Quiet Ride)  │
│  │   ├─ "BTM → ORR Tech Parks" (1/4 seats, Open)           │
│  │   └─ "Koramangala → Bellandur" (0/3 seats, New)         │
│  └─ Each Pod card shows:                                    │
│      ├─ Driver name + verified badge                        │
│      ├─ Company/org                                         │
│      ├─ Schedule (Mon–Fri, 8:20 AM)                         │
│      ├─ Route overlap % with her commute                    │
│      ├─ Estimated cost per ride (₹55)                       │
│      └─ Pod rules (Quiet Ride, No Food)                     │
│                                                             │
│  Step 2: REQUEST TO JOIN                                    │
│  ├─ Priya taps "Request to Join" on preferred Pod           │
│  ├─ If not yet verified:                                    │
│  │   └─ Prompted to verify @infosys.com email (90 sec)      │
│  ├─ If Pod is org-restricted:                               │
│  │   └─ Auto-check: Does her domain match? (Yes/No)        │
│  ├─ Driver (Amit) receives join request with:               │
│  │   ├─ Priya's name + verified org badge                   │
│  │   ├─ Her pickup location (deviation: +1.2 km, +4 min)   │
│  │   └─ Her schedule compatibility (Mon–Fri match)          │
│  └─ Driver approves/declines within 24 hours                │
│                                                             │
│  Step 3: POD ACTIVE                                         │
│  ├─ Priya is added to the Pod                               │
│  ├─ Sees Pod dashboard:                                     │
│  │   ├─ Tomorrow's ride: Confirmed ✓                        │
│  │   ├─ Pod members (3 people + driver)                     │
│  │   ├─ This week's rides: 4/5 completed                    │
│  │   └─ Monthly savings estimate: ₹8,400                    │
│  ├─ Recurring rides auto-scheduled (no daily booking)        │
│  └─ Can "Skip" a day with 12-hour advance notice            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Flow 3: The Daily Ride (Steady State)

```
┌─────────────────────────────────────────────────────────────┐
│                    DAILY RIDE FLOW                           │
│                    (Steady State)                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  7:30 AM  │ Push notification: "Your Pod ride is in 50 min" │
│           │ Priya sees: Driver Amit, ETA 8:20 AM            │
│           │ Co-riders: Sneha (Infosys), Raj (Infosys)       │
│                                                             │
│  8:15 AM  │ Driver status auto-updates: "On the way"        │
│           │ Live location sharing begins (within Pod only)   │
│                                                             │
│  8:20 AM  │ Pickup at Priya's stop (pre-set location)       │
│           │ In-app confirmation: "Priya picked up ✓"        │
│                                                             │
│  8:22 AM  │ Next pickup: Sneha (+1.1 km, +3 min)           │
│                                                             │
│  9:05 AM  │ Drop-off at Infosys Bellandur campus            │
│           │ Auto-split: ₹55 each (fuel cost ÷ 3 riders)    │
│           │ Payment auto-deducted from wallet                │
│                                                             │
│  9:06 AM  │ Quick feedback (optional, 1 tap):               │
│           │ 👍 Great ride  |  👎 Issue  |  Skip             │
│                                                             │
│  END OF DAY: Reverse Pod ride available (5:30 PM return)    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Metrics Framework

### North Star Metric

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   ⭐ WEEKLY ACTIVE POD RIDES (WAPR)                        │
│                                                             │
│   Definition: Total number of completed rides within        │
│   active Pods per week.                                     │
│                                                             │
│   Why this metric:                                          │
│   ├─ Captures SUPPLY: A ride completed = a driver showed up │
│   ├─ Captures DEMAND: A ride completed = riders showed up   │
│   ├─ Captures RETENTION: Weekly = recurring behavior        │
│   ├─ Captures HEALTH: Active Pod = trust network working    │
│   └─ NOT vanity: Can't be gamed by one-time signups        │
│                                                             │
│   Target (Month 3 post-launch):                             │
│   └─ 500 WAPR (implies ~100 active Pods × 5 rides/week)    │
│                                                             │
│   Anti-metrics (what we explicitly DON'T optimize for):     │
│   ├─ Total app downloads (vanity)                           │
│   ├─ Total Pods created (many may be empty/inactive)        │
│   └─ Revenue per ride (premature at this stage)             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Secondary Marketplace Metrics

#### Metric 1: Pod Liquidity Rate

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   📊 POD LIQUIDITY RATE                                    │
│                                                             │
│   Definition: % of created Pods that reach ≥2 members       │
│   (driver + at least 1 rider) within 7 days of creation.    │
│                                                             │
│   Why it matters:                                           │
│   ├─ Measures marketplace health                            │
│   ├─ An empty Pod = a disappointed driver = churn           │
│   ├─ Low liquidity signals geographic or domain mismatch    │
│   └─ Directly actionable (can target marketing by route)    │
│                                                             │
│   Formula:                                                  │
│   Pods with ≥2 members (within 7 days)                      │
│   ─────────────────────────────────────  × 100              │
│   Total Pods created (in same period)                       │
│                                                             │
│   Target: 40% at launch → 65% by Month 3                   │
│                                                             │
│   Diagnostic cuts:                                          │
│   ├─ By org domain (Infosys Pods vs Flipkart Pods)          │
│   ├─ By corridor (ORR vs Whitefield vs Electronic City)     │
│   └─ By Pod type (org-restricted vs open)                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### Metric 2: Week-4 Rider Retention Rate

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   📊 WEEK-4 RIDER RETENTION RATE                           │
│                                                             │
│   Definition: % of riders who complete at least 1 Pod       │
│   ride in Week 4 after their first Pod ride.                │
│                                                             │
│   Why it matters:                                           │
│   ├─ Carpooling's #1 failure mode is retention collapse     │
│   ├─ Industry benchmark (generic carpooling): ~9% D30       │
│   ├─ If Pods can beat 25% W4, the trust thesis is validated │
│   └─ Leading indicator of habit formation                   │
│                                                             │
│   Formula:                                                  │
│   Riders active in Week 4                                   │
│   ────────────────────────── × 100                          │
│   Riders who joined in Week 0                               │
│                                                             │
│   Target: 30% W4 retention (3.3x industry benchmark)       │
│                                                             │
│   Cohort analysis:                                          │
│   ├─ By trust level (org-verified vs open Pod)              │
│   ├─ By persona (rider vs driver)                           │
│   └─ By Pod size (2-person vs 4-person)                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### Metric 3: Schedule Adherence Rate

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   📊 SCHEDULE ADHERENCE RATE                               │
│                                                             │
│   Definition: % of scheduled Pod rides that are completed   │
│   as planned (not skipped, cancelled, or no-showed).        │
│                                                             │
│   Why it matters:                                           │
│   ├─ Measures the "subscription" promise of Pods            │
│   ├─ Low adherence = coordination overhead is NOT solved    │
│   ├─ High adherence = habit formation is working            │
│   └─ Directly impacts driver retention (drivers hate       │
│       no-shows more than anything else)                     │
│                                                             │
│   Formula:                                                  │
│   Completed rides                                           │
│   ───────────────────────────────────── × 100               │
│   Total scheduled rides (in same period)                    │
│                                                             │
│   Target: 75% at launch → 85% by Month 3                   │
│                                                             │
│   Breakdown:                                                │
│   ├─ Skip rate (planned absence, 12h+ notice)              │
│   ├─ Cancel rate (<12h notice)                              │
│   ├─ No-show rate (no notice)                               │
│   └─ Driver-side vs rider-side cancellations                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Metrics Relationship Map

```
                    ┌─────────────────────┐
                    │   WEEKLY ACTIVE      │
                    │   POD RIDES (WAPR)   │
                    │   ⭐ North Star      │
                    └─────────┬───────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
              ▼               ▼               ▼
    ┌─────────────┐ ┌─────────────┐ ┌─────────────────┐
    │ Pod         │ │ W4 Rider    │ │ Schedule        │
    │ Liquidity   │ │ Retention   │ │ Adherence       │
    │ Rate        │ │ Rate        │ │ Rate            │
    │             │ │             │ │                 │
    │ "Can we     │ │ "Do they    │ │ "Does the       │
    │  fill Pods?"│ │  come back?"│ │  routine stick?"│
    └──────┬──────┘ └──────┬──────┘ └────────┬────────┘
           │               │                 │
           ▼               ▼                 ▼
    ┌─────────────┐ ┌─────────────┐ ┌─────────────────┐
    │ Input       │ │ Input       │ │ Input           │
    │ Metrics:    │ │ Metrics:    │ │ Metrics:        │
    │ - Pods      │ │ - Ride      │ │ - Skip rate     │
    │   created   │ │   satisfaction│ │ - Cancel rate   │
    │ - Join      │ │ - Pod NPS   │ │ - No-show rate  │
    │   requests  │ │ - Churn     │ │ - On-time %     │
    │ - Approval  │ │   reasons   │ │                 │
    │   rate      │ │             │ │                 │
    └─────────────┘ └─────────────┘ └─────────────────┘
```

---

## MVP Feature Scope (v1.0)

### In Scope ✅

| Feature | Priority | Rationale |
|---|---|---|
| Corporate email verification | P0 | Core trust mechanism; non-negotiable |
| Pod creation with route + schedule | P0 | Core product loop |
| Pod discovery (route-matched) | P0 | Without discovery, no liquidity |
| Join request + driver approval | P0 | Trust gatekeeping |
| Recurring ride auto-scheduling | P0 | Key differentiator from per-ride booking |
| In-app cost splitting | P0 | Removes money awkwardness |
| Push notifications (ride reminders) | P1 | Drives schedule adherence |
| Pod rules (quiet ride, no food) | P1 | Social norm-setting for retention |
| Skip ride (with advance notice) | P1 | Flexibility without breaking commitment |
| Pod invite link (shareable) | P1 | Organic growth channel |

### Out of Scope (v1.0) ❌

| Feature | Why Deferred |
|---|---|
| In-app chat within Pod | Adds moderation complexity; WhatsApp exists |
| Driver-rider matching algorithm | v1 is manual (Pod-based); algo matching is v2 |
| Payment processing (real money) | v1 uses wallet/UPI settle-up prompt; in-app payments need compliance |
| Rating system | Intentionally excluded — trust is identity-based, not rating-based |
| Gamification / rewards | Premature optimization; focus on core loop first |
| Multi-city launch | Prove the model in one corridor first |

---

## Technical Requirements (High-Level)

| Component | Requirement |
|---|---|
| **Email Verification** | OTP/magic-link to corporate email; verify domain against allow-list of known companies |
| **Route Matching** | Google Maps API (or Mapbox) for route overlap calculation; threshold: ≥70% route overlap |
| **Scheduling Engine** | Cron-based recurring ride creation; conflict detection for overlapping Pods |
| **Notification System** | FCM (Firebase Cloud Messaging) for ride reminders, join requests, schedule changes |
| **Cost Calculation** | Fuel cost model: (Distance × ₹8/km) ÷ (Number of riders); auto-adjust if rider skips |
| **Data Storage** | Pod metadata, ride history, user verification status; PostgreSQL + Redis for real-time state |

---

## Success Criteria (3-Month Post-Launch)

| Metric | Target | What It Validates |
|---|---|---|
| Weekly Active Pod Rides | 500 | Product-market fit signal |
| Pod Liquidity Rate | 65% | Marketplace is healthy |
| W4 Rider Retention | 30% | Trust thesis works (3.3x industry) |
| Schedule Adherence | 85% | Habit formation is real |
| NPS (Pod members) | ≥50 | Users love it, not just tolerate it |

---

*← [Previous: User Personas](02-user-personas.md) | [Next: Growth Experiment →](04-growth-experiment.md)*
