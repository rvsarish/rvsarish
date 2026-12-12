<h1 align="center">Sarish R V</h1>

<p align="center"><b>Product Solution Engineer</b> · Juspay · Business Reliability Engineering · Bengaluru, India</p>

<p align="center"><i>I trace payment anomalies from the first signal to a confirmed resolution.</i></p>

<p align="center">
<a href="https://www.linkedin.com/in/sarishrv/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn — sarishrv"></a>&nbsp;
<a href="https://leetcode.com/u/sarishrv/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode — sarishrv"></a>
</p>

## 👋 About me

I'm a **Product Solution Engineer at Juspay** in **Business Reliability Engineering**. I investigate merchant payment anomalies, reconstruct transaction behaviour, and coordinate resolution with payment partners and engineering teams. My full-stack background helps me follow a problem across APIs, services and data stores.

## 🗓️ Experience

```mermaid
timeline
    title From full-stack to payments reliability
    2023 - 2024 : Early roles — PwC Cloud & Digital Launchpad, Shocals, NinjaBytes, TechnoHacks
    Jun - Jul 2024 : Full-stack Developer, Tecnonauts : React, Node.js, PostgreSQL, Azure
    Oct 2024 - Jan 2025 : Full-stack Intern, Ticket Buddy : MERN, backend services, AWS, Google Cloud
    Jan - Jun 2025 : PSE Intern, Juspay : payment incident investigation, transaction analysis
    Jul 2025 - Present : Product Solution Engineer, Juspay : Business Reliability Engineering, Bengaluru
```

## 🎓 Education and credentials

**B.Tech, Information Technology** · St. Joseph's College of Engineering · 2021–2025

`GitHub Foundations` `Microsoft Azure Fundamentals (AZ-900)` `IBM Full Stack Software Developer` `Google Cloud Computing Foundations · NPTEL Top 5%` `Cisco Networking Basics`

## 🛠️ Technical toolkit

**Reliability and data**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Incident Triage](https://img.shields.io/badge/Incident_Triage-CRITICAL?style=flat-square&color=555)
![Transaction Analysis](https://img.shields.io/badge/Transaction_Analysis-ANALYTICS?style=flat-square&color=555)

**Application engineering**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Ionic](https://img.shields.io/badge/Ionic-3880FF?style=flat-square&logo=ionic&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-API?style=flat-square&color=555)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

**Cloud and delivery**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

## 💳 Payment lifecycle

```mermaid
flowchart LR
    S1["1 · Initiate<br/>order + payment request"] --> S2["2 · Authenticate<br/>3DS · OTP · UPI PIN"]
    S2 --> S3["3 · Authorise<br/>issuer approves or declines"]
    S3 --> S4["4 · Capture<br/>merchant captures funds"]
    S4 --> S5["5 · Settle<br/>to merchant bank account"]
    S5 --> S6["6 · Reconcile<br/>records matched across systems"]
    S3 -. "no final response" .-> P["Pending<br/>verify via webhook / status check"]
    S3 -. "declined" .-> F["Failed"]
    S3 -. "approved" .-> S4
```

*Stages differ by payment method.*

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

## 🧩 Problem solving

**652 problems solved on LeetCode** (315 Easy · 289 Medium · 48 Hard) — practicing the analysis and edge-case thinking that reliability work needs.

<div align="center">

<a href="https://leetcode.com/u/sarishrv/">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://leetcard.jacoblin.cool/sarishrv?font=Inter&amp;animation=false&amp;theme=dark">
  <img src="https://leetcard.jacoblin.cool/sarishrv?font=Inter&amp;animation=false&amp;theme=light" width="420" alt="Live LeetCode statistics card for sarishrv: total problems solved shown as a ring counter, with Easy, Medium and Hard difficulty breakdowns and ranking. Values update live from LeetCode; open the profile for current numbers.">
</picture>
</a>

</div>

## 🤝 Let's connect

<div align="center">

<a href="https://www.linkedin.com/in/sarishrv/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn — Sarish R V"></a>&nbsp;
<a href="https://leetcode.com/u/sarishrv/"><img src="https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode profile — Sarish R V"></a>

</div>
