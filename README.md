<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img src="./assets/banner-dark.svg" alt="NHSMhelpbot — Multilingual Academic Assistant & Resource Bot" width="100%" />
</picture>

<br />

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=flat-square&logo=python&logoColor=white)
![aiogram](https://img.shields.io/badge/aiogram-3.x-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0_Async-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Gemini AI](https://img.shields.io/badge/Google-Gemini_AI-4285F4?style=flat-square&logo=google&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white)
![Languages](https://img.shields.io/badge/i18n-AR_%7C_FR_%7C_EN-1a7f37?style=flat-square)
![Source](https://img.shields.io/badge/Source-Private_Production-6e7681?style=flat-square)

An asynchronous, trilingual (**Arabic · French · English**) Telegram academic assistant built for students at the **National Higher School of Mathematics (NHSM / ENSM)** in Sidi Abdellah, Algiers — covering cycles **CP1 through 3CS**.

</div>

> **Public Showcase Repository:** The production codebase and live database remain private to protect school resources and student data. This repository documents the system architecture, feature design, and engineering highlights.

---

## Core Capabilities

| Module | Highlights |
|---|---|
| **Trilingual Interface (`AR / FR / EN`)** | Real-time language switching with full localization parity across menus, alerts, and inline keyboards. |
| **Academic Catalog & Weekly TDs Hub** | Hierarchical CP1–3CS module browsing, sub-500 ms search & inline queries, plus timetable-driven **Google Drive** & **Classroom** sync with Gemini-powered smart file naming. |
| **Official GPA & Target Simulator** | Weighted NHSM semester average calculator (`0.40 × CC + 0.60 × Exam`), eliminatory grade alerts (`< 5.00/20`), and what-if target score planning. |
| **Grounded AI Q&A & Student Utilities** | Curated NHSM FAQ knowledge base paired with **Google Gemini** responses grounded in school regulations, plus live exam countdowns, timetables, and academic calendars. |
| **Moderation Queue & Support Desk** | Peer resource uploads with 1-click **Approve / Reject** moderation, cumulative cross-restart deduplication, and an anonymous student-to-admin `/reply` desk. |
| **RBAC Admin & Production Ops** | Role-based access control, rate-limited broadcasts (`20 msg/s`), `/health` keepalive & polling watchdog, cloud state sync, and Docker / Render / Railway deployments. |

---

## System Architecture

```mermaid
flowchart LR
    U["Telegram Users & Channels"] --> M["Middlewares<br/>i18n · Throttle · RBAC · Async DB"]
    M --> R["Modular aiogram 3 Routers<br/>Catalog · Weekly · GPA · Q&A · Admin"]
    R --> S1["Drive & Classroom Sync<br/>+ Gemini Smart Namer"]
    R --> S2["GPA Engine &<br/>Grounded Gemini AI"]
    R --> S3["Moderation Queue &<br/>Rate-Limited Broadcasts"]
    S1 & S2 & S3 --> DB[("SQLAlchemy 2.0 Async<br/>SQLite / PostgreSQL")]
```

---

## Engineering Highlights

- **Async Middleware Pipeline:** Custom `aiogram 3` middleware stack injecting scoped async DB sessions, per-user localization, anti-spam throttling, and user telemetry on every update.
- **Dual Async Storage & Zero-Downtime Persistence:** SQLAlchemy 2.0 async engine supporting both `aiosqlite` and `asyncpg` (PostgreSQL), paired with startup auto-seeding, `/health` keepalive probes, and cloud state synchronization across rolling deploys.
- **Security Hardening:** Completed a 3-phase security audit (static taint analysis, configuration defaults, and Telegram handler/callback/HTML-parse review) with all 17 findings remediated and non-root Docker execution.
- **Automated Verification & Documentation:** Backed by a **47-file `pytest` suite** (unit, boundary, and E2E flows) and a **15-chapter technical handbook** authored in Typst.

---

<details>
<summary><strong>Command Overview</strong></summary>

| Area | Commands |
|---|---|
| **Navigation & Preferences** | `/menu`, `/language`, `/profile`, `/help` |
| **Catalog & Weekly Sync** | `/resources`, `/search`, `/week`, `/channels` |
| **GPA & Utilities** | `/calc`, `/timetable`, `/utilities` |
| **AI & School Q&A** | `/ask`, `/ai`, `/faq` |
| **Community & Support** | `/contribute`, `/support`, `/feedback` |
| **Admin & Moderation (RBAC)** | `/admin`, `/mod`, `/announce`, `/sync_drive`, `/sync_classroom`, `/reply` |

</details>

---

<div align="center">

Built &amp; maintained by **[Hocine Boubekeur](https://github.com/hocineboubekeur)**

<a href="mailto:Hocineboubekeurr@gmail.com"><img src="https://img.shields.io/badge/Email-Hocineboubekeurr%40gmail.com-1f2328?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>&nbsp;&nbsp;<a href="https://www.linkedin.com/in/hocine-boubekeur-323804457/"><img src="https://img.shields.io/badge/LinkedIn-Hocine%20Boubekeur-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>

</div>
