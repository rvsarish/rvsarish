<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="./assets/v4/hero-dark-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/v4/hero-dark.svg">
  <source media="(max-width: 640px)" srcset="./assets/v4/hero-light-mobile.svg">
  <img src="./assets/v4/hero-light.svg" width="100%" alt="Sarish R V, Product Solution Engineer at Juspay, Business Reliability Engineering, Bengaluru">
</picture>

<a href="https://www.linkedin.com/in/sarishrv/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/v4/btn-linkedin-dark.svg"><img src="./assets/v4/btn-linkedin-light.svg" height="44" alt="LinkedIn"></picture></a>
<a href="https://github.com/rvsarish"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/v4/btn-github-dark.svg"><img src="./assets/v4/btn-github-light.svg" height="44" alt="GitHub"></picture></a>
<a href="https://leetcode.com/u/sarishrv/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/v4/btn-leetcode-dark.svg"><img src="./assets/v4/btn-leetcode-light.svg" height="44" alt="LeetCode"></picture></a>

</div>

## 👋 About me

I’m a **Product Solution Engineer at Juspay** in **Business Reliability Engineering**. I investigate merchant payment anomalies, reconstruct transaction behavior, and coordinate resolution with payment partners and engineering teams. My full-stack background helps me follow a problem across APIs, services and data stores.

## 💳 Payment lifecycle

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="./assets/v4/lifecycle-dark-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/v4/lifecycle-dark.svg">
  <source media="(max-width: 640px)" srcset="./assets/v4/lifecycle-light-mobile.svg">
  <img src="./assets/v4/lifecycle-light.svg" width="100%" alt="Payment lifecycle: initiate, authenticate, authorize, capture, settle, reconcile">
</picture>

<details>
<summary><b>What can go wrong at each stage, and what to check</b></summary>
<br>

| Stage | Typical symptom | First checks |
|:--|:--|:--|
| **Initiate** | Duplicate or rejected requests | Idempotency key, request validation, merchant configuration |
| **Authenticate** | Drop-offs, OTP or PIN timeouts | Redirect and callback flow, method or issuer concentration |
| **Authorize** | Success-rate dip, rise in declines | Response codes, gateway and issuer split, routing changes |
| **Capture** | Authorized but never captured | Capture mode, expiry window, capture API responses |
| **Settle** | Delayed or short payout | Settlement reports, fees, refunds, cut-off timing |
| **Reconcile** | Status mismatch between systems | Webhook delivery, status API, ledger and settlement records |

*This is a general card-style view. Stages differ by payment method.*

</details>

<details>
<summary><b>Transaction state map</b></summary>
<br>

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Created
    Created --> Authenticating
    Authenticating --> Authorized: approved
    Authenticating --> Pending: no final response
    Authenticating --> Failed: declined
    Pending --> Authorized: confirmed success
    Pending --> Failed: confirmed failure
    Authorized --> Captured
    Authorized --> Voided
    Captured --> Settled
    Captured --> Refunded
    Settled --> Reconciled
```

A pending transaction is not a failed one. Its final state should come from a verified webhook or status check.

</details>

## 🛡️ Payment reliability

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="./assets/v4/capabilities-dark-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/v4/capabilities-dark.svg">
  <source media="(max-width: 640px)" srcset="./assets/v4/capabilities-light-mobile.svg">
  <img src="./assets/v4/capabilities-light.svg" width="100%" alt="Detect anomalies, investigate transaction states, coordinate with partners and engineering, and automate evidence workflows">
</picture>

**Concepts I look through:** `Orchestration` `Routing` `Idempotency` `Webhooks` `Retries` `Settlement` `Reconciliation`

## 🔎 How I investigate

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="./assets/v4/playbook-dark-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/v4/playbook-dark.svg">
  <source media="(max-width: 640px)" srcset="./assets/v4/playbook-light-mobile.svg">
  <img src="./assets/v4/playbook-light.svg" width="100%" alt="Investigation playbook: frame the problem, reconstruct the evidence, test the explanation, drive closure">
</picture>

## 🛠️ Technical toolkit

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="./assets/v4/toolkit-dark-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/v4/toolkit-dark.svg">
  <source media="(max-width: 640px)" srcset="./assets/v4/toolkit-light-mobile.svg">
  <img src="./assets/v4/toolkit-light.svg" width="100%" alt="Reliability and data: Python, BigQuery, PostgreSQL, MongoDB, MySQL, incident triage, transaction analysis. Application engineering: JavaScript, Node.js, Express, React, Angular, Ionic, REST APIs, JWT. Cloud and delivery: AWS, Azure, Google Cloud, Git, GitHub, Postman.">
</picture>

## 🗓️ Experience

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="./assets/v4/journey-dark-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/v4/journey-dark.svg">
  <source media="(max-width: 640px)" srcset="./assets/v4/journey-light-mobile.svg">
  <img src="./assets/v4/journey-light.svg" width="100%" alt="Experience: Product Solution Engineer at Juspay since July 2025; intern at Juspay January to June 2025; Full-stack Developer Intern at Ticket Buddy; Full-stack Developer at Tecnonauts; earlier programs at PwC Cloud and Digital Launchpad, Shocals Enterprises, NinjaBytes and TechnoHacks EduTech">
</picture>

## 🎓 Education and credentials

**B.Tech, Information Technology** · St. Joseph’s College of Engineering · 2021–2025

`GitHub Foundations` `Microsoft Azure Fundamentals (AZ-900)` `IBM Full Stack Software Developer` `Google Cloud Computing Foundations · NPTEL Top 5%` `Cisco Networking Basics`

## 🧩 Problem solving

<div align="center">

**650+ problems solved on LeetCode**, practicing the analysis and edge-case thinking that reliability work needs.

<a href="https://leetcode.com/u/sarishrv/">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://leetcard.jacoblin.cool/sarishrv?font=Inter&amp;animation=false&amp;theme=dark">
  <img src="https://leetcard.jacoblin.cool/sarishrv?font=Inter&amp;animation=false&amp;theme=light" width="500" alt="Live LeetCode statistics for Sarish R V">
</picture>
</a>

## 🤝 Let’s connect

<a href="https://www.linkedin.com/in/sarishrv/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/v4/btn-linkedin-dark.svg"><img src="./assets/v4/btn-linkedin-light.svg" height="44" alt="LinkedIn"></picture></a>
<a href="https://github.com/rvsarish"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/v4/btn-github-dark.svg"><img src="./assets/v4/btn-github-light.svg" height="44" alt="GitHub"></picture></a>
<a href="https://leetcode.com/u/sarishrv/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/v4/btn-leetcode-dark.svg"><img src="./assets/v4/btn-leetcode-light.svg" height="44" alt="LeetCode"></picture></a>

</div>
