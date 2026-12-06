<div align="center">

<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="./assets/hero-dark-mobile.svg">
  <source media="(max-width: 640px)" srcset="./assets/hero-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <img src="./assets/hero-light.svg" width="100%" alt="Profile banner for Sarish R V — Product Solution Engineer at Juspay, Business Reliability Engineering, Bengaluru, India. Tagline: I trace payment anomalies from the first signal to a confirmed resolution. Topic chips: Payments, Reliability, Data. Illustrative transaction trace showing six payment states: initiated (request accepted), authenticated (customer authenticated), authorised (issuer approved), captured (funds captured), settled (settlement received), reconciled (records match).">
</picture>

<a href="https://www.linkedin.com/in/sarishrv/"><picture><source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="./assets/btn-linkedin-dark-mobile.svg"><source media="(max-width: 640px)" srcset="./assets/btn-linkedin-light-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-linkedin-dark.svg"><img src="./assets/btn-linkedin-light.svg" height="44" alt="LinkedIn profile link button for Sarish R V (linkedin.com/in/sarishrv)"></picture></a> <a href="https://github.com/rvsarish"><picture><source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="./assets/btn-github-dark-mobile.svg"><source media="(max-width: 640px)" srcset="./assets/btn-github-light-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-github-dark.svg"><img src="./assets/btn-github-light.svg" height="44" alt="GitHub profile link button for Sarish R V (github.com/rvsarish)"></picture></a> <a href="https://leetcode.com/u/sarishrv/"><picture><source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="./assets/btn-leetcode-dark-mobile.svg"><source media="(max-width: 640px)" srcset="./assets/btn-leetcode-light-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-leetcode-dark.svg"><img src="./assets/btn-leetcode-light.svg" height="44" alt="LeetCode profile link button for Sarish R V (leetcode.com/u/sarishrv)"></picture></a>

</div>

## 👋 About me

I’m a **Product Solution Engineer at Juspay** in **Business Reliability Engineering**. I investigate merchant payment anomalies, reconstruct transaction behaviour, and coordinate resolution with payment partners and engineering teams. My full-stack background helps me follow a problem across APIs, services and data stores.

## 💳 Payment lifecycle

<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="./assets/lifecycle-dark-mobile.svg">
  <source media="(max-width: 640px)" srcset="./assets/lifecycle-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/lifecycle-dark.svg">
  <img src="./assets/lifecycle-light.svg" width="100%" alt="Payment lifecycle diagram with six numbered stages: 1 Initiate — order and payment request; 2 Authenticate — 3DS, OTP or UPI PIN; 3 Authorise — issuer approves or declines; 4 Capture — merchant captures the funds (cards); 5 Settle — settled to merchant bank account; 6 Reconcile — records matched across systems.">
</picture>

<details>
<summary><b>What can go wrong at each stage, and what to check</b></summary>
<br>

| Stage | Typical symptom | First checks |
|:--|:--|:--|
| **Initiate** | Duplicate or rejected requests | Idempotency key, request validation, merchant configuration |
| **Authenticate** | Drop-offs, OTP or PIN timeouts | Redirect and callback flow, method or issuer concentration |
| **Authorise** | Success-rate dip, rise in declines | Response codes, gateway and issuer split, routing changes |
| **Capture** | Authorised but never captured | Capture mode, expiry window, capture API responses |
| **Settle** | Delayed or short settlement | Settlement reports, fees, refunds, cut-off timing |
| **Reconcile** | Status mismatch between systems | Webhook delivery, status API, ledger and settlement records |

*This is a general card-style view. Stages differ by payment method.*

</details>

<details>
<summary><b>Transaction state map</b></summary>
<br>

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Created
    Created --> Authenticating
    Authenticating --> Authorised: approved
    Authenticating --> Pending: no final response
    Authenticating --> Failed: declined
    Pending --> Authorised: confirmed success
    Pending --> Failed: confirmed failure
    Authorised --> Captured
    Authorised --> Voided
    Captured --> Settled
    Captured --> Refunded
    Settled --> Reconciled
```

A pending transaction is not a failed one. Its final state should come from a verified webhook or status check.

</details>

## 🛡️ Payment reliability

<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="./assets/capabilities-dark-mobile.svg">
  <source media="(max-width: 640px)" srcset="./assets/capabilities-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/capabilities-dark.svg">
  <img src="./assets/capabilities-light.svg" width="100%" alt="Payment reliability workflow with four numbered cards: 01 Detect — spot success-rate shifts and volume anomalies across payment methods and dependencies; 02 Investigate — reconstruct transaction states from identifiers, timestamps and system evidence; 03 Coordinate — bring in payment partners and engineering owners and communicate impact clearly; 04 Automate — build Python and BigQuery workflows that extract and organise transaction evidence.">
</picture>

**Concepts I look through:** `Orchestration` `Routing` `Idempotency` `Webhooks` `Retries` `Settlement` `Reconciliation`

## 🔎 How I investigate

<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="./assets/playbook-dark-mobile.svg">
  <source media="(max-width: 640px)" srcset="./assets/playbook-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/playbook-dark.svg">
  <img src="./assets/playbook-light.svg" width="100%" alt="Investigation playbook with four numbered steps: 01 Frame — set the expected lifecycle behaviour, then scope affected stages, methods and dependencies; 02 Reconstruct — correlate events across system boundaries, keeping observations apart from hypotheses; 03 Test — look for evidence against the leading theory and narrow it to a responsible boundary; 04 Close — engage the right owner, confirm the outcome and record the follow-up work.">
</picture>

## 🛠️ Technical toolkit

<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="./assets/toolkit-dark-mobile.svg">
  <source media="(max-width: 640px)" srcset="./assets/toolkit-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/toolkit-dark.svg">
  <img src="./assets/toolkit-light.svg" width="100%" alt="Technical toolkit in three groups. Reliability and data: Python, BigQuery, PostgreSQL, MongoDB, MySQL, incident triage, transaction analysis. Application engineering: JavaScript, Node.js, Express, React, Angular, Ionic, REST APIs, JWT. Cloud and delivery: AWS, Azure, Google Cloud, Git, GitHub, Postman.">
</picture>

## 🗓️ Experience

<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="./assets/journey-dark-mobile.svg">
  <source media="(max-width: 640px)" srcset="./assets/journey-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/journey-dark.svg">
  <img src="./assets/journey-light.svg" width="100%" alt="Experience timeline with five entries: Jul 2025 – Present, Product Solution Engineer at Juspay, Business Reliability Engineering, Bengaluru; Jan – Jun 2025, Product Solution Engineer Intern at Juspay, payment incident investigation and transaction analysis; Oct 2024 – Jan 2025, Full-stack Developer Intern at Ticket Buddy, MERN, backend services, UI, AWS and Google Cloud; Jun – Jul 2024, Full-stack Developer at Tecnonauts Technology Services, React, Node.js, PostgreSQL, Azure; 2023 – 2024, earlier programs and roles at PwC Cloud & Digital Launchpad, Shocals, NinjaBytes, TechnoHacks.">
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
  <img src="https://leetcard.jacoblin.cool/sarishrv?font=Inter&amp;animation=false&amp;theme=light" width="500" alt="Live LeetCode statistics card for sarishrv: total problems solved shown as a ring counter, with Easy, Medium and Hard difficulty breakdowns and ranking. Values update live from LeetCode; open the profile for current numbers.">
</picture>
</a>

## 🤝 Let’s connect

<a href="https://www.linkedin.com/in/sarishrv/"><picture><source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="./assets/btn-linkedin-dark-mobile.svg"><source media="(max-width: 640px)" srcset="./assets/btn-linkedin-light-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-linkedin-dark.svg"><img src="./assets/btn-linkedin-light.svg" height="44" alt="LinkedIn profile link button for Sarish R V (linkedin.com/in/sarishrv)"></picture></a> <a href="https://github.com/rvsarish"><picture><source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="./assets/btn-github-dark-mobile.svg"><source media="(max-width: 640px)" srcset="./assets/btn-github-light-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-github-dark.svg"><img src="./assets/btn-github-light.svg" height="44" alt="GitHub profile link button for Sarish R V (github.com/rvsarish)"></picture></a> <a href="https://leetcode.com/u/sarishrv/"><picture><source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="./assets/btn-leetcode-dark-mobile.svg"><source media="(max-width: 640px)" srcset="./assets/btn-leetcode-light-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-leetcode-dark.svg"><img src="./assets/btn-leetcode-light.svg" height="44" alt="LeetCode profile link button for Sarish R V (leetcode.com/u/sarishrv)"></picture></a>

</div>
