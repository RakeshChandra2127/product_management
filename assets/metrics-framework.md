# Metrics Framework — Commute Pods

## Metric Definitions & Measurement Guide

### North Star Metric

| Metric | Weekly Active Pod Rides (WAPR) |
|---|---|
| **Definition** | Total number of completed rides within active Pods per week |
| **Formula** | COUNT(rides WHERE status = 'completed' AND ride.pod.status = 'active') per calendar week |
| **Data Source** | Rides table, aggregated weekly |
| **Granularity** | Weekly (Mon–Sun), with daily sub-cuts |
| **Target** | 500 WAPR by Month 3 post-launch |
| **Owner** | Product Lead |

### Secondary Metrics

| Metric | Pod Liquidity Rate | W4 Rider Retention | Schedule Adherence |
|---|---|---|---|
| **Definition** | % of Pods with ≥2 members within 7 days | % riders active in Week 4 | % scheduled rides completed |
| **Formula** | (Pods≥2 / Total Pods) × 100 | (W4 active / W0 joined) × 100 | (Completed / Scheduled) × 100 |
| **Target** | 40% → 65% | 30% | 75% → 85% |
| **Alert** | < 30% | < 20% | < 70% |

### Input Metrics

| Category | Metric | Definition |
|---|---|---|
| **Acquisition** | Verified sign-ups/week | New users completing email verification |
| **Activation** | Time to first ride | Hours from verification to first completed ride |
| **Engagement** | Rides per user per week | Average rides completed per active user |
| **Retention** | Pod churn rate | % of Pod members who leave or go inactive in 30 days |
| **Revenue** | Revenue per ride | Average fare split collected per completed ride |
| **Referral** | Viral coefficient | Avg invites sent per user × invite conversion rate |

### Anti-Metrics (What We Don't Optimize)

| Anti-Metric | Why We Ignore It |
|---|---|
| Total app downloads | Vanity metric; doesn't indicate activation |
| Total Pods created | Many may be empty; quality > quantity |
| Revenue per ride (pre-PMF) | Premature optimization before product-market fit |
| Time spent in app | We want minimal friction, not engagement maximization |

### Cohort Analysis Dimensions

| Dimension | Segments | Purpose |
|---|---|---|
| Organization | Infosys, Flipkart, Cisco, Other | Compare adoption by company |
| Role type | Rider vs Driver | Understand supply/demand health |
| Corridor | HSR→ORR, Koramangala→ORR, BTM→ORR | Identify strongest corridors |
| Pod type | Org-restricted vs Open | Validate trust thesis |
| Pod size | 2-person vs 3-person vs 4-person | Find optimal size |
| Acquisition channel | Organic, Referral, QR, LinkedIn | Optimize growth spend |
