# Funnel Diagram — Commute Pods

## User Journey Funnel (Mermaid)

```mermaid
graph TD
    A["🌐 App Open / Landing Page<br/>Est: 1,000 users"] --> B["📝 Sign Up<br/>550 users (55%)"]
    B --> C["✉️ Email Verification<br/>358 users (65%)"]
    C --> D["🔍 Pod Discovery<br/>250 users (70%)"]
    D --> E["📩 Join Request Sent<br/>180 users (72%)"]
    E --> F["✅ Pod Membership<br/>140 users (78%)"]
    F --> G["🚗 First Ride Completed<br/>115 users (82%)"]
    
    B -.-> B1["⚠️ DROP-OFF #1<br/>35% lost at verification<br/>Root cause: Friction + Trust"]
    F -.-> F1["⚠️ DROP-OFF #2<br/>18% never take first ride<br/>Root cause: Anxiety + Timing"]
    
    style A fill:#4A90D9,stroke:#333,color:#fff
    style B fill:#5BA0E0,stroke:#333,color:#fff
    style C fill:#F5A623,stroke:#333,color:#fff
    style D fill:#7EC8E3,stroke:#333,color:#fff
    style E fill:#82C9A5,stroke:#333,color:#fff
    style F fill:#A8D86E,stroke:#333,color:#fff
    style G fill:#50C878,stroke:#333,color:#fff
    style B1 fill:#E74C3C,stroke:#333,color:#fff
    style F1 fill:#E74C3C,stroke:#333,color:#fff
```

## Post-Intervention Funnel (Mermaid)

```mermaid
graph TD
    A["🌐 App Open<br/>1,000 users"] --> B["📝 Sign Up<br/>550 (55%)"]
    B --> C["✉️ Verified<br/>429 (78%) ⬆️ +71"]
    C --> D["🔍 Pod Found<br/>300 (70%)"]
    D --> E["📩 Join Sent<br/>216 (72%)"]
    E --> F["✅ Accepted<br/>168 (78%)"]
    F --> G["🚗 First Ride<br/>155 (92%) ⬆️ +40"]
    
    C -.-> C1["✅ Fixed: Auto-OTP<br/>+ Trust Modal<br/>+ LinkedIn Fallback"]
    G -.-> G1["✅ Fixed: 24h Rule<br/>+ Pre-ride Intro<br/>+ Precision Pin"]
    
    style A fill:#4A90D9,stroke:#333,color:#fff
    style B fill:#5BA0E0,stroke:#333,color:#fff
    style C fill:#50C878,stroke:#333,color:#fff
    style D fill:#7EC8E3,stroke:#333,color:#fff
    style E fill:#82C9A5,stroke:#333,color:#fff
    style F fill:#A8D86E,stroke:#333,color:#fff
    style G fill:#50C878,stroke:#333,color:#fff
    style C1 fill:#27AE60,stroke:#333,color:#fff
    style G1 fill:#27AE60,stroke:#333,color:#fff
```

## Marketplace Dynamics (Mermaid)

```mermaid
graph LR
    subgraph "Virtuous Cycle"
        A["Seed Drivers"] --> B["Pods Created"]
        B --> C["Riders Find Matches"]
        C --> D["Rides Completed"]
        D --> E["Drivers See Value"]
        E --> F["More Pods"]
        F --> G["More Riders Attracted"]
        G --> D
    end
    
    subgraph "Death Spiral (Avoid)"
        X["Few Drivers"] --> Y["Few Pods"]
        Y --> Z["No Matches"]
        Z --> W["Riders Leave"]
        W --> X
    end
    
    style A fill:#27AE60,stroke:#333,color:#fff
    style B fill:#2ECC71,stroke:#333,color:#fff
    style C fill:#3498DB,stroke:#333,color:#fff
    style D fill:#2980B9,stroke:#333,color:#fff
    style E fill:#27AE60,stroke:#333,color:#fff
    style F fill:#2ECC71,stroke:#333,color:#fff
    style G fill:#3498DB,stroke:#333,color:#fff
    style X fill:#E74C3C,stroke:#333,color:#fff
    style Y fill:#C0392B,stroke:#333,color:#fff
    style Z fill:#E74C3C,stroke:#333,color:#fff
    style W fill:#C0392B,stroke:#333,color:#fff
```
