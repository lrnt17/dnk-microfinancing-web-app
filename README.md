# DNK Microfinancing Web App

[![CI Pipeline](https://github.com/<YOUR-USERNAME>/dnk-microfinancing-web-app/actions/workflows/ci.yml/badge.svg)](https://github.com/<YOUR-USERNAME>/dnk-microfinancing-web-app/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Status: In Development](https://img.shields.io/badge/Status-In%20Development-yellow)

> An enterprise-grade microfinancing platform built on .NET 8, React, and Microsoft Azure — developed as a portfolio project demonstrating full-stack and DevOps engineering skills.

---

## 📋 Project Overview

The DNK Microfinancing Web App simulates a real-world microfinance institution (MFI) system supporting:

- Borrower profile management
- Loan application & approval workflow
- Repayment schedule generation and tracking
- Admin dashboard with reporting
- Email notifications for key loan events

This project is built to **production-grade standards** and deployed as a **live demo environment** on Azure free-tier services.

---

## 🏗️ Technology Stack

| Layer | Technology |
|---|---|
| **Backend API** | ASP.NET Core 8 (Clean Architecture) |
| **Frontend** | React 18 + TypeScript |
| **Database** | Azure SQL Database (Serverless) |
| **Authentication** | ASP.NET Core Identity + JWT Bearer |
| **Background Jobs** | Azure Functions (Consumption Plan) |
| **Email** | SendGrid (Free Tier) |
| **CI/CD** | GitHub Actions |
| **Infrastructure** | Azure Bicep (IaC) |
| **Monitoring** | Azure Application Insights + Serilog |
| **Code Quality** | SonarCloud |

---

## 🚀 Getting Started (Local Development)

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js 20+](https://nodejs.org/)
- [Visual Studio 2022](https://visualstudio.microsoft.com/) (Community or higher)
- [SQL Server Express / LocalDB](https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/sql-server-express-localdb)
- [Git](https://git-scm.com/)

### Clone & Run

```bash
# Clone the repository
git clone https://github.com/laurentancheta/dnk-microfinancing-web-app.git
cd dnk-microfinancing-web-app

# Restore .NET dependencies
cd src/MicroFinance.API
dotnet restore

# Apply database migrations
dotnet ef database update

# Run the API
dotnet run
```

```bash
# Run the React frontend (separate terminal)
cd frontend
npm install
npm run dev
```

> ⚠️ You will need to create a local `appsettings.Development.json` with your LocalDB connection string. See `appsettings.json` for the required keys. Never commit this file — it is in `.gitignore`.

---

## 📁 Repository Structure

```
dnk-microfinancing-web-app/
├── .github/
│   ├── workflows/          # GitHub Actions CI/CD pipelines
│   │   ├── ci.yml          # Build + test on every PR
│   │   └── cd-staging.yml  # Deploy to Staging on merge to develop
│   ├── CODEOWNERS
│   └── pull_request_template.md
├── src/
│   ├── MicroFinance.Domain/          # Entities, Value Objects, Domain Events
│   ├── MicroFinance.Application/     # CQRS, DTOs, Interfaces, Validators
│   ├── MicroFinance.Infrastructure/  # EF Core, Repositories, Email, Azure
│   └── MicroFinance.API/             # Controllers, Middleware, JWT Auth
├── frontend/                         # React 18 + TypeScript SPA
├── tests/
│   ├── MicroFinance.Tests.Unit/      # xUnit + Moq unit tests
│   └── MicroFinance.Tests.Integration/ # Integration tests (TestContainers)
├── infra/
│   └── bicep/                        # Azure Bicep IaC templates
├── docs/
│   └── phase1/                       # SRS, ADRs, architecture docs
└── ops/
    └── runbooks/                     # Incident response runbooks
```

---

## 🌿 Branching Strategy (GitFlow)

| Branch | Purpose |
|---|---|
| `main` | Production-ready code only. Protected. Tagged on every release. |
| `develop` | Integration branch. Auto-deploys to Staging on merge. |
| `feature/FR-XXX-short-desc` | One branch per feature. Merges to `develop` via PR. |
| `release/vX.X.X` | Release preparation. Bug fixes only. |
| `hotfix/short-desc` | Critical production fixes. Merges to `main` + `develop`. |

---

## ⚙️ CI/CD Pipeline

| Workflow | Trigger | Actions |
|---|---|---|
| `ci.yml` | PR to any branch | Build → Test → SonarCloud scan |
| `cd-staging.yml` | Merge to `develop` | Deploy to Azure Staging |
| `cd-production.yml` | Release tag created | Deploy to Azure Production |

---

## 📦 Phase Roadmap

- [x] **Phase 1** — Planning & Requirements (SRS, Branching, Sprint Setup)
- [ ] **Phase 2** — System Design & Architecture (ERD, ADRs, API Contracts)
- [ ] **Phase 3** — Core Development (Auth, Borrowers, Loans)
- [ ] **Phase 4** — Repayments & Notifications
- [ ] **Phase 5** — Admin Dashboard & Reporting
- [ ] **Phase 6** — Testing, CI/CD to Production, Monitoring

---

## 📄 Documentation

- [Phase 1 SRS](/docs/phase1/SRS-v1.0.docx)
- Architecture Decision Records: `/docs/architecture/`
- API Specification: `/docs/api/`

---

## ⚠️ Disclaimer

This application is a **portfolio demo project**. It does **not** process real financial transactions. All borrower data is fictional seed data. Not intended for use in a real financial institution without proper regulatory compliance.

---

## 👤 Author

**Project Owner / Lead Developer**  
DevOps Engineering Portfolio Project — 2026
