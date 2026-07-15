# 🧠 Predictive Interventions — Product Case Study

> **An ML-powered churn reduction engine for subscription apps, designed to predict at-risk users 14 days before cancellation and deliver personalized retention interventions.**

[![Status](https://img.shields.io/badge/Status-Case%20Study-blue)]()
[![Focus](https://img.shields.io/badge/Focus-Retention%20%2B%20ML%20Product-purple)]()
[![Context](https://img.shields.io/badge/Context-Duolingo--style%20App-green)]()

---

## 📌 Overview

This case study designs a complete ML-powered retention system for a consumer subscription app (modeled on Duolingo). The system predicts churn 14 days in advance, classifies the *reason* for churn, and triggers automated, personalized product interventions — without ever offering a discount proactively.

**Core Thesis:** A 5% relative reduction in monthly churn (6.5% → 6.175%) generates **$38.6M in incremental ARR** on a $728M base — a 38–77x return on the ~$500K–$1M system investment.

---

## 📂 Repository Structure

```
├── case-study/
│   ├── 01-business-case.md      # Subscription economics & financial model
│   ├── 02-data-strategy.md      # ML model definition & 5 leading indicators
│   ├── 03-interventions.md      # 3 personalized intervention designs
│   ├── 04-ab-experiment.md      # Rigorous 3-group A/B test design
│   └── 05-rollout.md           # Phased rollout & edge case analysis
└── README.md
```

---

## 🎯 Key Highlights

| Section | What It Proves |
|---|---|
| **Business Case** | Financial modeling; understanding of LTV, CAC, ARR, and why retention > acquisition |
| **Data Strategy** | Ability to define ML product requirements; feature engineering for behavioral prediction |
| **Interventions** | UX design thinking; personalization at scale; emotional intelligence in product design |
| **A/B Experiment** | Statistical rigor; 3-group design; guardrail metrics; understanding of causal inference |
| **Rollout & Edge Cases** | Operational maturity; risk management; system thinking at scale |

---

## 📊 The Model at a Glance

| Component | Detail |
|---|---|
| **Model type** | Gradient Boosted Trees (XGBoost/LightGBM) |
| **Features** | 25 behavioral features across 5 categories |
| **Output** | Churn Risk Score (0–100) + Churn Reason classification |
| **Prediction window** | 14 days |
| **Target AUC-ROC** | ≥ 0.82 |
| **Action threshold** | Score ≥ 61 triggers intervention |

### The 5 Leading Indicators

1. **Session Frequency Decay** — Is usage declining relative to personal baseline?
2. **Core Action Abandonment** — Are they still completing lessons, or just browsing?
3. **Streak Disruption Pattern** — Did they lose a long streak and not recover?
4. **Push Notification Decay** — Have they stopped responding to notifications?
5. **Subscription Lifecycle Position** — Are they near a billing date with prior cancel attempts?

---

## 💡 The 3 Interventions (No Discounts)

| Intervention | Target Segment | Core Mechanism |
|---|---|---|
| **Motivation Reboot** | Users who drifted away (40% of churn) | Progress mirror + novel content + social nudge |
| **Value Reframe** | Price-sensitive users near billing (25%) | Personalized "value receipt" ($0.94/hour vs $25/hour tutor) |
| **Streak Resurrector** | Users who lost a long streak (20%) | Emotional validation + streak repair/restart options |

**Key design principle:** If the user can tell they're being "retained," we've failed.

---

## 🧪 A/B Test Design

| Group | Allocation | Treatment |
|---|---|---|
| **Group A (Treatment)** | 40% | Personalized interventions |
| **Group B (Placebo)** | 40% | Generic touchpoints (controls for attention effect) |
| **Group C (Control)** | 20% | No intervention (true baseline) |

**Primary Metric:** 56-day retention rate (captures 2 billing cycles)

**4 Guardrail Metrics:** Accelerated churn detection, revenue dilution, notification fatigue, support ticket volume

---

## 🚀 Phased Rollout

| Phase | Duration | Coverage | Purpose |
|---|---|---|---|
| **Dark Launch** | Weeks 1–4 | 0% user impact | Validate model accuracy silently |
| **A/B Test** | Weeks 5–12 | 10% of subscribers | Prove causal impact on retention |
| **Graduated Rollout** | Weeks 13–18 | 25% → 50% → 75% | Scale with monitoring |
| **Full Rollout** | Week 19+ | 100% | Ship with 5% permanent holdout |

---

## 🔢 Key Numbers

| Metric | Value |
|---|---|
| Churn reduction target | 5% relative (6.5% → 6.175%) |
| ARR impact | +$38.6M/year |
| System investment | ~$500K–$1M |
| ROI | 38–77x |
| 3-year revenue impact | ~$115.8M cumulative |
| Rollout timeline | 18 weeks (Dark Launch → Full) |

---

## 📖 Read the Full Case Study

1. [Business Case & Subscription Economics](case-study/01-business-case.md)
2. [Data Strategy & ML Model Definition](case-study/02-data-strategy.md)
3. [Product Interventions (UX/UI)](case-study/03-interventions.md)
4. [A/B Experiment Design](case-study/04-ab-experiment.md)
5. [Phased Rollout & Edge Cases](case-study/05-rollout.md)

---

## 👤 Author

**Rakesh Chandra Behera** — Aspiring Product Manager  
*Built with analytical rigor, statistical discipline, and an obsession for retention economics.*

---

## 📜 License

This case study is shared for educational and portfolio purposes.
