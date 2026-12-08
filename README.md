<p align="center">
  <img src="./public/readme/animated-hero.svg" alt="CloudCost Guardian — Cloud Resource Usage and Cost Optimization Platform. Monitor usage. Detect waste. Optimize spend." width="100%">
</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-15-007BA7?style=flat-square&labelColor=050505&logo=nextdotjs&logoColor=F8FAFC">
  <img alt="React" src="https://img.shields.io/badge/React-19-00A6D6?style=flat-square&labelColor=050505&logo=react&logoColor=F8FAFC">
  <img alt="Go" src="https://img.shields.io/badge/Go-1.23-007BA7?style=flat-square&labelColor=050505&logo=go&logoColor=F8FAFC">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Compose-8B5CF6?style=flat-square&labelColor=050505&logo=docker&logoColor=F8FAFC">
  <a href="https://frontend-seven-eta-22.vercel.app/dashboard"><img alt="Vercel" src="https://img.shields.io/badge/Vercel-Live-FF2D75?style=flat-square&labelColor=050505&logo=vercel&logoColor=F8FAFC"></a>
</p>

<h3 align="center">A DevOps and FinOps platform that turns cloud telemetry, idle resources and budget thresholds into actionable cost optimization.</h3>

<p align="center">
  <a href="https://frontend-seven-eta-22.vercel.app/"><b>https://frontend-seven-eta-22.vercel.app/</b></a>
</p>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-the-solution">The solution</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-finops-optimization-engine">FinOps Optimization Engine</a> ·
  <a href="#-workflow">Workflow</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-local-setup--usage">Setup</a> ·
  <a href="https://frontend-seven-eta-22.vercel.app/">Live App</a>
</p>

---

## ◆ The problem

Engineering teams provision compute, storage, and database resources rapidly across cloud accounts, yet visibility into utilization and recurring spend lags behind.

The real challenge is not collecting billing numbers. It is answering three operational questions in one place:

**Which resources are idle? Where is spend drifting? What rightsizing action cuts waste safely?**

---

## ◆ The solution

CloudCost Guardian unifies containerized service delivery, telemetry ingestion, and cost governance into one cohesive engineering platform:

- Cloud account inventory across compute, storage, and database resources
- CPU, memory, storage, and network utilization analytics
- Idle resource detection for underutilized instances and unattached volumes
- Rightsizing recommendations with estimated savings visibility
- Budget threshold alerts and anomaly indicators
- Ingestion validation and data-quality provenance checks
- CSV inventory and optimization report exports

```text
Cloud Resource Telemetry
       ↓
Data Quality Validation
       ↓
Utilization & Cost Analytics
       ↓
Idle Resource Detection
       ↓
Rightsizing Recommendations
       ↓
Threshold Alerts & Reports
       ↺
```

Built with both a Next.js 15 App Router frontend (with integrated `/api/v1/*` routes) and an optional Go 1.23 Gin microservice backed by TimescaleDB and Redis.

---

## ◆ How it works

<p align="center">
  <b>Connect → Ingest → Validate → Analyze → Detect Idle → Rightsize → Export</b>
</p>

<table>
<tr>
<td width="33%" valign="top">

**Executive Dashboard**

Centralizes projected spend, resource health, active alerts, and potential savings in one operational view at `/dashboard`.

</td>
<td width="33%" valign="top">

**Resource Inventory**

Tracks cloud resources by provider classification, utilization level, health state, and monthly cost estimate at `/resources`.

</td>
<td width="33%" valign="top">

**Utilization Analytics**

Visualizes CPU, memory, storage, and network time-series trends via Recharts at `/analytics`.

</td>
</tr>
<tr>
<td valign="top">

**Idle Detection**

Flags underutilized compute instances and unattached storage volumes with recoverable spend estimates at `/idle`.

</td>
<td valign="top">

**Rightsizing Engine**

Generates concrete instance and capacity recommendations prioritized by estimated ROI at `/recommendations`.

</td>
<td valign="top">

**Data Quality & Export**

Validates telemetry schema provenance at `/data-quality`, monitors alerts at `/alerts`, and exports CSV reports at `/reports`.

</td>
</tr>
</table>

---

## ◆ FinOps Optimization Engine

CloudCost Guardian separates telemetry ingestion, analytical evaluation, and deployment automation into transparent, testable stages:

- Next.js 15 + React 19 frontend validated with TypeScript (`tsc --noEmit`), ESLint, and Vitest.
- Optional Go 1.23 (`gin-gonic/gin`, GORM, AWS/Azure/GCP cost SDKs) REST API in `backend/`.
- Multi-container local orchestration via `docker-compose.yml` (Frontend, Go API, TimescaleDB PostgreSQL 15, Redis 7).
- Automated GitHub Actions CI pipeline verifying checks on pushes and pull requests (`.github/workflows/ci.yml`).

```text
Telemetry Payload -> Schema Check (/api/v1/data-quality)
  -> Utilization Aggregation (/api/v1/metrics/utilization)
  -> Idle & Rightsizing Rules (/api/v1/recommendations)
  -> Alert Thresholds & CSV Export (/api/v1/export/csv)
```

<table>
<tr>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/telemetry-engine.svg" alt="Utilization & Idle Scanner" width="100%"></td>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/devops-pipeline.svg" alt="CI/CD & Container Stack" width="100%"></td>
</tr>
</table>

---

## ◆ Workflow

<p align="center">
  <img src="./public/readme/workflow.svg" alt="CloudCost Guardian Workflow" width="100%">
</p>

Every telemetry cycle validates input quality before surfacing idle detections, rightsizing actions, threshold alerts, and exportable reports.

---

## ◆ Why CloudCost Guardian

Most cloud dashboards only display raw billing totals after money is already spent.

CloudCost Guardian connects resource utilization, data-quality validation, idle detection, and rightsizing guidance inside a reproducible DevOps architecture.

**It does not just ask "How much did you spend?"**

**It asks "Which resources are wasted, and what action optimizes them next?"**

---

## ◆ Product

### Executive Dashboard & Analytics (`/dashboard`, `/analytics`)

Provides a unified view of cloud spend trajectories, utilization patterns, and active optimization opportunities.

### Resource Inventory & Idle Detection (`/resources`, `/idle`)

Catalogs cloud assets across providers and isolates underutilized compute or unattached volumes.

### Recommendations, Alerts & Reports (`/recommendations`, `/alerts`, `/reports`)

Delivers rightsizing guidance, threshold alert visibility, account management (`/accounts`), and downloadable CSV exports.

---

## ◆ Technology

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 15, React 19, TypeScript 5.7, Tailwind CSS |
| UI & Charts | Recharts, Lucide React, React Hook Form, Zod, Zustand, SWR |
| Backend API | Go 1.23 (Gin, GORM, Zerolog, JWT) + Next.js Route Handlers |
| Cloud SDKs | AWS SDK Go v2, Azure Cost Management SDK, Google Cloud Billing |
| Database & Cache | PostgreSQL / TimescaleDB (PG15), Redis 7 |
| DevOps & Testing | Docker, Docker Compose, GitHub Actions, Vitest, Railway, Vercel |

---

## ◆ Architecture

<p align="center">
  <img src="./public/readme/architecture.svg" alt="CloudCost Guardian System Architecture" width="100%">
</p>

- Environment variables managed via `.env.example` with JWT authentication middleware in `backend/internal/api/middleware/auth.go`.
- Docker Compose (`docker-compose.yml`) orchestrates `guardian-frontend`, `guardian-backend`, `guardian-postgres` (TimescaleDB), and `guardian-redis` with healthchecks.
- Automated frontend quality verification (`npm run type-check`, `npm test`, `npm run build`) alongside Go build/test targets in `Makefile`.

---

## ◆ Local Setup & Usage

```bash
git clone https://github.com/pothireddybhavyasri/cloudcost-guardian.git
cd cloudcost-guardian
cp .env.example .env
# Option A: Full containerized stack
docker compose up -d --build
# Option B: Frontend local development
cd frontend && npm install && npm run type-check && npm test && npm run dev
```

---

## ◆ Live product

[**https://frontend-seven-eta-22.vercel.app/**](https://frontend-seven-eta-22.vercel.app/)

## ◆ Source

[**https://github.com/pothireddybhavyasri/cloudcost-guardian**](https://github.com/pothireddybhavyasri/cloudcost-guardian)

---

## ◆ Built with purpose

> **Cloud teams do not need another static billing spreadsheet. They need one engineering platform that surfaces waste and guides optimization continuously.**

**One pipeline. One telemetry model. One FinOps control plane.**
