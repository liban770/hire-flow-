# HireFlow — Talent Exchange & Modern Recruiting Platform

**HireFlow** is an enterprise-grade, full-stack recruitment and talent exchange platform designed to connect verified professionals with vetted corporate employers through transparent hiring pipelines, automated compliance verification, and tamper-evident activity auditing.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features & Modules](#key-features--modules)
- [System Architecture & Tech Stack](#system-architecture--tech-stack)
- [Database Schema (Microsoft SQL Server)](#database-schema-microsoft-sql-server)
- [API Endpoints](#api-endpoints)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Demo Accounts & Credentials](#demo-accounts--credentials)
- [Project Structure](#project-structure)

---

## Project Overview

Traditional recruitment workflows often suffer from unverified job listings, fragmented applicant tracking, manual compliance checks, and opaque communication between candidates and hiring teams.

**HireFlow** addresses these challenges by unifying the entire recruitment lifecycle into a single multi-role platform:
- **Job Seekers (Candidates)** can explore verified requisitions with transparent salary bands, apply with one click, inspect their resume dossier, and monitor real-time application progress.
- **Employers & Hiring Managers** can publish verified job requisitions, manage candidates across an interactive Kanban pipeline, schedule technical interviews, and issue formal compensation offers.
- **Platform Administrators** govern trust and safety through an account verification queue, corporate compliance document inspection, and a live tamper-evident security & activity audit ledger.

---

## Key Features & Modules

### 1. Role-Based Access & Verification Gate
- **Multi-Role Authentication**: Supports **Candidate**, **Employer (Company)**, and **Platform Admin** accounts.
- **Compliance & Approval Workflow**: Newly registered candidate or company accounts enter a `pending_approval` state until reviewed and verified by a Platform Administrator.
- **One-Click Demo Switcher**: Built-in role switcher on the authentication screen and navigation bar for testing all user perspectives effortlessly.

### 2. Candidate Experience (`FindJobsView` & `CandidatePortalView`)
- **Verified Job Marketplace**: Filterable by keyword, work mode (`Remote`, `Hybrid`, `Onsite`), department, and compensation floor.
- **Application Tracker**: Real-time visibility into application stages (`Applied`, `Screening`, `Technical`, `Offer`, `Hired`), interview schedules, and recruiter feedback.
- **Interactive Dossier & Offer Review**: Candidates can preview their verified resume profile and respond to formal employment offers.

### 3. Employer Recruiting Pipeline (`EmployerPipelineView`)
- **Interactive Kanban Board**: Move candidates across `Applied`, `Screening`, `Technical`, and `Offer` stages.
- **Requisition Publishing**: Create new verified job postings with structured compensation bands, work modes, and skill tags.
- **Interview Scheduling & Offer Issuance**: Dedicated modals to schedule technical assessments and generate formal offer letters.

### 4. Admin Governance & Audit Ledger (`AdminVerificationView` & `AdminActivityLog`)
- **Account Verification Queue**: Inspect pending candidate and corporate registrations, verify compliance dossiers, and grant **Tier-1 Gold Verified Seals**.
- **Tamper-Evident Activity Log**: Tracks user logins, account approvals, job postings, and security events with UTC timestamps, actor roles, IP addresses, and JSON metadata.

### 5. Hybrid Persistence (Microsoft SQL Server + LocalStorage Fallback)
- Connects to **Microsoft SQL Server (T-SQL)** via an Express backend pool.
- Automatically falls back to browser `localStorage` when running offline or without an active SQL Server connection, ensuring zero-downtime operation.

---

## System Architecture & Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Tailwind CSS v4, Lucide Icons, Motion |
| **Backend Runtime** | Node.js, Express 4, `tsx` |
| **Database** | Microsoft SQL Server (`mssql` driver) with automatic `localStorage` fallback |
| **Build Tooling** | Vite 8, ESBuild, TypeScript Compiler (`tsc`) |

---

## Database Schema (Microsoft SQL Server)

The complete T-SQL schema and seed script is located in [`schema.sql`](./schema.sql). It provisions the `HireFlowDB` database with the following tables and objects:

- **`[dbo].[Users]`**: Stores candidates, employers, and administrators along with verification status (`active`, `pending_approval`, `rejected`, `suspended`).
- **`[dbo].[Jobs]`**: Stores verified job requisitions, salary ranges, work modes, and JSON skill tags.
- **`[dbo].[ActivityLogs]`**: Immutable audit ledger recording `login`, `account_approval`, `job_posting`, `security_alert`, and `system_event` entries.
- **`[dbo].[Applications]`**: Tracks candidate applications, match scores, and Kanban pipeline stages.
- **`[dbo].[VerificationDocuments]`**: Stores corporate compliance and identity verification dossiers.
- **`[dbo].[sp_ApproveUser]`**: Transactional stored procedure that activates a user account, sets `Verified = 1`, and writes an audit log entry atomically.

---

## API Endpoints

The Express server (`server.ts`) exposes the following REST endpoints:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Checks Microsoft SQL Server connectivity and returns current mode (`mssql_live` or `local_storage`). |
| `GET` | `/api/users` | Retrieves all registered users ordered by creation date. |
| `POST` | `/api/users/register` | Registers a new candidate or corporate employer account. |
| `POST` | `/api/users/approve` | Executes `sp_ApproveUser` to verify a user and record an audit log entry. |
| `GET` | `/api/jobs` | Retrieves all job requisitions ordered by posted date. |
| `POST` | `/api/jobs` | Publishes a new verified job requisition. |
| `GET` | `/api/activity-logs` | Fetches the latest 100 audit log entries. |
| `POST` | `/api/activity-logs` | Appends a new tamper-evident activity log entry. |

---

## Getting Started

### Prerequisites
- **Node.js** (v20+ recommended)
- **npm** (v10+)
- *(Optional)* **Microsoft SQL Server 2017+** / Azure SQL Database (the app runs seamlessly in LocalStorage mode if SQL Server is not configured)

### Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment variables (optional for MSSQL):**
   Copy `.env.example` to `.env` and fill in your SQL Server connection details:
   ```bash
   cp .env.example .env
   ```

3. **Initialize Microsoft SQL Server database (optional):**
   Execute [`schema.sql`](./schema.sql) in SQL Server Management Studio (SSMS) or Azure Data Studio to create `HireFlowDB`, tables, stored procedures, and seed records.

4. **Start the development server:**
   ```bash
   npm run dev
   ```
   The application will start on `http://localhost:3000`.

### Available Scripts

- `npm run dev` — Starts the full-stack Express + Vite server on port 3000.
- `npm run build` — Builds the production frontend bundle into `dist/`.
- `npm start` — Runs the server using `tsx server.ts`.
- `npm run lint` — Runs TypeScript type checking (`tsc --noEmit`).

---

## Environment Configuration

Configure the following variables in `.env` (refer to [`.env.example`](./.env.example)):

```env
MSSQL_SERVER=localhost
MSSQL_PORT=1433
MSSQL_DATABASE=HireFlowDB
MSSQL_USER=sa
MSSQL_PASSWORD=your_strong_password
MSSQL_ENCRYPT=false
MSSQL_TRUST_SERVER_CERTIFICATE=true
```

---

## Demo Accounts & Credentials

You can sign in using any of the pre-configured accounts on the login page or via the quick-access demo buttons:

| Role | Name | Email | Password | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Platform Admin** | Marcus Vance | `admin.m_vance@hireflow.io` | `admin123` | Active & Verified |
| **Corporate Employer** | Alex Rivera (CloudScale Systems) | `alex.rivera@techcorp.io` | `password123` | Active & Verified |
| **Senior Candidate** | Clara Song | `clara.song@gmail.com` | `password123` | Active & Verified |
| **Pending Candidate** | Elena Rostova | `elena.rostova@quantumai.de` | `password123` | Pending Admin Approval |
| **Pending Company** | Apex Logistics Global Ltd | `compliance@apexlogistics.com` | `password123` | Pending Admin Approval |

---

## Project Structure

```text
├── .env.example                 # Environment variable template for MSSQL
├── index.html                   # HTML entry point
├── metadata.json                # Application metadata
├── package.json                 # Dependencies and scripts
├── schema.sql                   # Microsoft SQL Server (T-SQL) schema & seed script
├── server.ts                    # Express API server + Vite middleware
└── src/
    ├── App.tsx                  # Root application state, routing, and DB sync
    ├── index.css                # Tailwind CSS v4 theme tokens & typography utilities
    ├── main.tsx                 # React DOM entry point
    ├── types.ts                 # TypeScript interfaces and domain models
    ├── components/
    │   ├── ActivityLogComponent.tsx  # Filterable audit log table
    │   ├── AddCandidateModal.tsx     # Direct candidate addition modal
    │   ├── AdminActivityLog.tsx      # Admin audit log view
    │   ├── AdminVerificationView.tsx # Admin compliance & user approval center
    │   ├── ApplyModal.tsx            # Candidate job application modal
    │   ├── AuthPage.tsx              # Sign-in, registration & demo switcher
    │   ├── CandidatePortalView.tsx   # Candidate application tracker & profile
    │   ├── CompaniesView.tsx         # Verified employer directory
    │   ├── EmployerPipelineView.tsx  # Kanban candidate pipeline for employers
    │   ├── FindJobsView.tsx          # Job search & filtering marketplace
    │   ├── HireFlowLogo.tsx          # Brand logo component
    │   ├── Navbar.tsx                # Top navigation, notifications & DB status
    │   ├── OfferModal.tsx            # Compensation offer generator & review modal
    │   ├── PendingApprovalView.tsx   # Compliance holding screen for unverified users
    │   ├── PostJobModal.tsx          # Employer job requisition creation modal
    │   ├── ResumeModal.tsx           # Candidate verified dossier & CV viewer
    │   ├── ScheduleModal.tsx         # Technical interview scheduling modal
    │   └── Sidebar.tsx               # Contextual navigation sidebar
    ├── data/
    │   └── mockData.ts          # Initial seed data for offline/LocalStorage mode
    └── lib/
        ├── api.ts               # Client API helpers for server communication
        └── mssql.ts             # Microsoft SQL Server connection pool & query helper
```
