# 🎓 EmpowerED API — Institutional OBE & ABET Analytics Middleware (`CHED - OAS`)

> 🏛️ **OFFICIAL COURSE & PROJECT IDENTIFICATION:**  
> **Course & Section:** `MANACQ 413 — IS Strategy Management & Acquisition (BSIS 4C)`  
> **CHED System Code & Title:** `OAS — Outcomes Assessment & Accreditation System (EmpowerED API v2.0)`  
> **Proponent / Lead Developer:** `John Tyrone Pagunsan Coronel` ([`@TheUnshackled1`](https://github.com/TheUnshackled1))  
> **Instructor / Collaborator:** `Prof. Jose Leo G. Redoblo` ([`@ZeroJuantoo`](https://github.com/ZeroJuantoo))  
> **System Status:** `100% Working Full-Stack Web Application & REST API Middleware (23/23 Automated Tests Passing)`

> **A full-stack Outcomes-Based Education (OBE) & ABET Accreditation Analytics Middleware built with Django 6.0 and Django REST Framework for the Technological Institute of the Philippines (T.I.P.). Designed for direct Canvas LMS LTI 1.3 rubric ingestion, dynamic I/E/R course outcome mapping, 6-axis student competency radar analytics, RA 10173 SHA-256 encrypted DPA audit logging, dual-mode Microsoft/Outlook OAuth 2.0 & expiring session security, and automated T.I.P. Black & Gold ABET Self-Study Report (SSR) PDF compilation.**

🌐 **Local Portal:** [http://127.0.0.1:8000/login/](http://127.0.0.1:8000/login/)

📄 **Quick File Links:**
[![Master Defense PDF](https://img.shields.io/badge/🎤_Master_Defense_Guide-EmpowerED__Master__Defense__and__System__Guide.pdf-f59e0b?style=flat-square)](EmpowerED_Master_Defense_and_System_Guide.pdf)
[![CHED Proposal Status 1](https://img.shields.io/badge/📖_CHED_Status_1-CHED__PROPOSAL__STATUS__1.md-dc2626?style=flat-square)](documents/CHED_PROPOSAL_STATUS_1.md)
[![CHED Evidence PDF 1](https://img.shields.io/badge/📄_Status_1_PDF-CHED__Proposal__Status__1__OAS__Evidence.pdf-f59e0b?style=flat-square)](documents/CHED_Proposal_Status_1_OAS_Evidence.pdf)
[![CHED Proposal Status 2](https://img.shields.io/badge/📖_CHED_Status_2-CHED__PROPOSAL__STATUS__2.md-10b981?style=flat-square)](documents/CHED_PROPOSAL_STATUS_2.md)
[![CHED Evidence PDF 2](https://img.shields.io/badge/📄_Status_2_PDF-CHED__Proposal__Status__2__OAS__Full__Modules__Evidence.pdf-0ea5e9?style=flat-square)](documents/CHED_Proposal_Status_2_OAS_Full_Modules_Evidence.pdf)
[![CHED Status 3 Tech Stack](https://img.shields.io/badge/📖_CHED_Status_3-CHED__STATUS__3__TECH__STACK__JUSTIFICATION.md-8b5cf6?style=flat-square)](documents/CHED_STATUS_3_TECH_STACK_JUSTIFICATION.md)
[![CHED Status 3 PDF](https://img.shields.io/badge/📄_Status_3_PDF-CHED__Status__3__OAS__Tech__Stack__Justification.pdf-ec4899?style=flat-square)](documents/CHED_Status_3_OAS_Tech_Stack_Justification.pdf)
[![CHED Status 4 Integration](https://img.shields.io/badge/📖_CHED_Status_4-CHED__STATUS__4__INTEGRATION__STRATEGY.md-14b8a6?style=flat-square)](documents/CHED_STATUS_4_INTEGRATION_STRATEGY.md)
[![CHED Status 4 OAS PDF](https://img.shields.io/badge/📄_Status_4_PDF-CHED__Status__4__Integration__Strategy.pdf-16a34a?style=flat-square)](documents/CHED%20Status%204%20-%20Integration%20Strategy%20.pdf)
[![CHED Status 5 Security](https://img.shields.io/badge/🔒_CHED_Status_5-CHED__STATUS__5__SECURITY__AND__COMPLIANCE.md-ef4444?style=flat-square)](documents/CHED_STATUS_5_SECURITY_AND_COMPLIANCE.md)
[![CHED Status 5 PDF](https://img.shields.io/badge/📄_Status_5_PDF-CHED__Status__5__OAS__Security__Compliance.pdf-f97316?style=flat-square)](documents/CHED_Status_5_OAS_Security_Compliance.pdf)
[![CHED Status 6 NFRs](https://img.shields.io/badge/🚀_CHED_Status_6-CHED__STATUS__6__NON__FUNCTIONAL__REQUIREMENTS.md-0284c7?style=flat-square)](documents/CHED_STATUS_6_NON_FUNCTIONAL_REQUIREMENTS.md)
[![CHED Status 6 PDF](https://img.shields.io/badge/📄_Status_6_PDF-oas.pdf-16a34a?style=flat-square)](documents/oas.pdf)
[![CHED Status 7 Dependencies](https://img.shields.io/badge/🔌_CHED_Status_7-CHED__STATUS__7__TECHNICAL__DEPENDENCIES.md-7c3aed?style=flat-square)](documents/CHED_STATUS_7_TECHNICAL_DEPENDENCIES.md)
[![CHED Status 7 PDF](https://img.shields.io/badge/📄_Status_7_PDF-OAS.pdf-15803d?style=flat-square)](OAS.pdf)
[![Project Settings](https://img.shields.io/badge/🔧_Settings-settings.py-2563eb?style=flat-square)](empowered_project/settings.py)
[![Data Models](https://img.shields.io/badge/📦_ORM_Models-models.py-6366f1?style=flat-square)](analytics/models.py)
[![Analytics Engine & PDF](https://img.shields.io/badge/📊_Services-services.py-0891b2?style=flat-square)](analytics/services.py)
[![API & Template Views](https://img.shields.io/badge/🔌_Views-views.py-16a34a?style=flat-square)](analytics/views.py)
[![DRF Serializers](https://img.shields.io/badge/🧩_Serializers-serializers.py-8b5cf6?style=flat-square)](analytics/serializers.py)
[![URL Routing](https://img.shields.io/badge/🔗_URL_Routing-urls.py-059669?style=flat-square)](analytics/urls.py)
[![Automated Tests](https://img.shields.io/badge/🧪_Testing-tests.py-0284c7?style=flat-square)](analytics/tests.py)
[![Environment Template](https://img.shields.io/badge/🔐_Env_Config-.env.example-9333ea?style=flat-square)](.env.example)
[![Manage CLI](https://img.shields.io/badge/🐍_Django_CLI-manage.py-0d9488?style=flat-square)](manage.py)
[![Contributing Guidelines](https://img.shields.io/badge/🤝_Contributing-CONTRIBUTING.md-9333ea?style=flat-square)](CONTRIBUTING.md)
[![Code of Conduct](https://img.shields.io/badge/📜_Code_of_Conduct-CODE__OF__CONDUCT.md-0d9488?style=flat-square)](CODE_OF_CONDUCT.md)
[![Security Policy](https://img.shields.io/badge/🔒_Security_Policy-SECURITY.md-dc2626?style=flat-square)](SECURITY.md)
[![MIT License](https://img.shields.io/badge/⚖_License-LICENSE-16a34a?style=flat-square)](LICENSE)
[![Requirements](https://img.shields.io/badge/📋_Dependencies-requirements.txt-d97706?style=flat-square)](requirements.txt)

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-6.0-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/Django_REST_Framework-3.16-A30000?logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![SQLite](https://img.shields.io/badge/SQLite-Local%20Dev-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17%20Ready-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Microsoft OAuth](https://img.shields.io/badge/Microsoft_OAuth_2.0-Entra%20ID%20%7C%20Outlook-0078D4)](#)
[![fpdf2](https://img.shields.io/badge/fpdf2-2.8%20SSR%20PDF-f59e0b?logo=adobeacrobatreader&logoColor=white)](https://py-pdf.github.io/fpdf2/)
[![RA 10173](https://img.shields.io/badge/DPA_Compliance-RA%2010173%20SHA256-10b981?logo=letsencrypt&logoColor=white)](#-configuration--security)
[![Tests](https://img.shields.io/badge/Django_Tests-23_Passing-16a34a?logo=pytest&logoColor=white)](analytics/tests.py)
[![License](https://img.shields.io/badge/License-MIT-22c55e?logo=opensourceinitiative&logoColor=white)](LICENSE)

---

## 📋 Table of Contents

### 📌 System Overview & Core Guides
- 🔍 [Overview](#-overview)
- 🎯 [Objectives](#-objectives)
- ✨ [Core Features](#-core-features)
- 🏗️ [System Architecture](#-system-architecture)
- 🖥️ [Web Application Output Preview](#-web-application-output-preview)
- 🛠️ [Tech Stack](#-tech-stack)
- 🚀 [Setup & Installation](#-setup--installation)
- 🔗 [URL & API Endpoints](#-url--api-endpoints)
- 🛡️ [Configuration & Security](#-configuration--security)
- 📁 [Project Structure](#-project-structure)
- 🧑💻 [About](#-about)
- 📄 [License](#-license)

### 📄 Submission & Proof Documents
- 🎤 [Master Oral Defense & System Guide PDF (`EmpowerED_Master_Defense_and_System_Guide.pdf`)](EmpowerED_Master_Defense_and_System_Guide.pdf)
- 🏛️ [CHED Proposal Status 1 — OAS Development Evidence Report (`documents/CHED_PROPOSAL_STATUS_1.md`)](documents/CHED_PROPOSAL_STATUS_1.md)
- 📄 [CHED Proposal Status 1 — Compiled PDF Portfolio (`documents/CHED_Proposal_Status_1_OAS_Evidence.pdf`)](documents/CHED_Proposal_Status_1_OAS_Evidence.pdf)
- 🏛️ [CHED Proposal Status 2 — OAS Full System Modules Report (`documents/CHED_PROPOSAL_STATUS_2.md`)](documents/CHED_PROPOSAL_STATUS_2.md)
- 📄 [CHED Proposal Status 2 — Full System Modules PDF Portfolio (`documents/CHED_Proposal_Status_2_OAS_Full_Modules_Evidence.pdf`)](documents/CHED_Proposal_Status_2_OAS_Full_Modules_Evidence.pdf)
- 🏛️ [CHED Status 3 — Tech Stack Justification Report (`documents/CHED_STATUS_3_TECH_STACK_JUSTIFICATION.md`)](documents/CHED_STATUS_3_TECH_STACK_JUSTIFICATION.md)
- 📄 [CHED Status 3 — Tech Stack Justification PDF (`documents/CHED_Status_3_OAS_Tech_Stack_Justification.pdf`)](documents/CHED_Status_3_OAS_Tech_Stack_Justification.pdf)
- 🏛️ [CHED Status 4 — System Integration Strategy Report (`documents/CHED_STATUS_4_INTEGRATION_STRATEGY.md`)](documents/CHED_STATUS_4_INTEGRATION_STRATEGY.md)
- 📄 [CHED Status 4 — Official Letterhead Integration Strategy PDF (`documents/CHED Status 4 - Integration Strategy .pdf`)](documents/CHED%20Status%204%20-%20Integration%20Strategy%20.pdf)
- 🛡️ [CHED Status 5 — Security & Compliance Report (`documents/CHED_STATUS_5_SECURITY_AND_COMPLIANCE.md`)](documents/CHED_STATUS_5_SECURITY_AND_COMPLIANCE.md)
- 📄 [CHED Status 5 — Official Letterhead Security & Compliance PDF (`documents/CHED_Status_5_OAS_Security_Compliance.pdf`)](documents/CHED_Status_5_OAS_Security_Compliance.pdf)
- ⚡ [CHED Status 6 — Non-Functional Requirements (NFRs) Report (`documents/CHED_STATUS_6_NON_FUNCTIONAL_REQUIREMENTS.md`)](documents/CHED_STATUS_6_NON_FUNCTIONAL_REQUIREMENTS.md)
- 📄 [CHED Status 6 — Official Letterhead NFRs PDF (`documents/oas.pdf`)](documents/oas.pdf)
- 🔌 [CHED Status 7 — Technical Dependencies & Bottleneck Mitigation Report (`documents/CHED_STATUS_7_TECHNICAL_DEPENDENCIES.md`)](documents/CHED_STATUS_7_TECHNICAL_DEPENDENCIES.md)
- 📄 [CHED Status 7 — Official Letterhead Technical Dependencies PDF (`OAS.pdf` / `documents/CHED_Status_7_OAS_Technical_Dependencies.pdf`)](OAS.pdf)
- 📸 [Web Application Output Screenshots (`documents/screenshots/`)](documents/screenshots/)
- ⚙️ [Django Project & Session Configuration (`empowered_project/settings.py`)](empowered_project/settings.py)
- 🗄️ [Database Schema & RA 10173 Hash Generator (`analytics/models.py`)](analytics/models.py)
- 📊 [OBE KPI Engine, Seed Data & FPDF2 Compiler (`analytics/services.py`)](analytics/services.py)
- 🔌 [REST API v2 Middleware & Protected Views (`analytics/views.py`)](analytics/views.py)
- 🧩 [DRF Request/Response Serializers (`analytics/serializers.py`)](analytics/serializers.py)
- 🔗 [Multi-Page & API v2 URL Dispatcher (`analytics/urls.py`)](analytics/urls.py)
- 🧪 [23-Test Automated Verification Suite (`analytics/tests.py`)](analytics/tests.py)
- 🔐 [Environment Variable Template (`.env.example`)](.env.example)
- 📦 [Python Package Dependencies (`requirements.txt`)](requirements.txt)
- 🤝 [Developer Contribution Guidelines (`CONTRIBUTING.md`)](CONTRIBUTING.md)
- 📜 [Contributor Code of Conduct (`CODE_OF_CONDUCT.md`)](CODE_OF_CONDUCT.md)
- 🛡️ [Security Policy & Vulnerability Reporting (`SECURITY.md`)](SECURITY.md)
- ⚖️ [MIT License File (`LICENSE`)](LICENSE)

---

## 🔍 Overview

Compiling Outcomes-Based Education (OBE) attainment metrics and ABET Self-Study Reports (SSR) across engineering programs using manual spreadsheets is slow, fragmented, and error-prone. **EmpowerED API** is a full-stack Django 6.0 & REST API middleware platform built for the **Technological Institute of the Philippines (T.I.P.)** that automates the entire accreditation analytics pipeline from Canvas LMS to executive decision dashboards.

The system provides four core workflows:

1. **Direct Canvas LMS LTI 1.3 Ingestion & ETL Pipeline** — Receives real-time rubric evaluation payloads from Canvas LMS over a bearer-authenticated REST webhook, measures packet latency and throughput, and maps scores directly into the EmpowerED Student Information System (SIS).
2. **Curriculum OBE Course Mapping Matrix & 6-Axis Competency Radar** — Enables Deans and Quality Assurance (QA) officers to interactively cycle Introductory (`I`), Enabling (`E`), and Reinforcing (`R`) Student Outcome (`SO1`–`SO4`) mappings across Computer Engineering courses (`CPE 311`–`CPE 616`) while tracking 6-axis student competency attainment against an 80% benchmark.
3. **RA 10173 Data Privacy Act SHA-256 Tokenization & Audit Ledger** — Anonymizes all incoming student identification numbers using irreversible SHA-256 cryptographic hashing prior to database persistence and records an immutable SHA-256 audit trail for every `SYNC`, `WRITE`, `EXPORT`, and `AUTH` operation.
4. **Automated ABET SSR PDF Export & Institutional Session Security** — Compiles a downloadable and printable T.I.P. Black & Gold ABET & CHED OBE Self-Study Report (SSR) sealed with a live RA 10173 audit hash, protected by institutional login and dual-mode Microsoft/Outlook OAuth 2.0, 15-minute expiring session cookies with automatic inactivity logout, and 3-tier Role-Based Access Control (RBAC).

The result: zero manual Excel uploads, real-time accreditation visibility, and verifiable data privacy compliance wrapped in a centered, dark glassmorphic executive interface.

---

## 🎯 Objectives

| Goal | Description |
|---|---|
| 🔄 **Automate LTI 1.3 Sync** | Eliminate manual spreadsheet consolidation via direct Canvas LMS LTI 1.3 webhook ingestion. |
| 📊 **Real-Time Executive KPIs** | Provide Deans & QA teams with live ABET Accreditation, CHED OBE Status, Matrix Coverage, and Curriculum Deficit gauges. |
| 🧩 **Dynamic I/E/R Mapping** | Allow authorized users to interactively map and persist `I` / `E` / `R` Student Outcome proficiencies per course. |
| 🛡️ **Enforce RA 10173 Privacy** | Anonymize student numbers via SHA-256 tokenization and log tamper-evident SHA-256 payload digests in the DPA ledger. |
| 📄 **One-Click ABET SSR Export** | Generate server-compiled PDF reports (`fpdf2`) and T.I.P. Black & Gold sealed printable Self-Study Reports from persistent Criterion 1–7 checklists. |
| 🔐 **OAuth, Session & RBAC Governance** | Protect all modules with `@tip.edu.ph` login + Microsoft/Outlook OAuth 2.0, 15-minute sliding session cookie expiry, automatic idle logout, and L1–L3 RBAC clearance enforcement. |

---

## ✨ Core Features

### 📊 Administrative Analytics Dashboard (`/dashboard/`)
- **Executive Donut Gauges** — Real-time SVG ring gauges displaying **ABET Accreditation (%)** and **CHED OBE Status (%)**.
- **Live KPI Cards** — Dynamic calculation of **Matrix Coverage (%)** and **Curriculum Deficit (%)** with term-over-term delta indicators.
- **Cohort Ingestion Banner** — Tracks active College of IT student cohort records and live LTI 1.3 batch counts with zero manual Excel uploads required.
- **Centered Workspace Layout** — Vertically and horizontally centered panel card and typography across all viewports.

### 🔄 Live API Middleware Sync Pipeline (`/pipeline/`)
- **Canvas LMS → EmpowerED SIS Flow** — Visualizes the live REST LTI 1.3 rubric stream and database synchronization status.
- **Latency & Throughput Telemetry** — Tracks average API latency (`ms`) over a dynamic SVG area/line sparkline and packet throughput (`k pkt/s`).
- **Live Payload Terminal** — Displays real-time OAuth 2.0 handshake, rubric GET stream, SO1–SO4 ETL mapping, and SHA-256 anonymization status.
- **Manual & Global Sync Trigger** — One-click ETL sync test button in both the pipeline header and global topbar.

### 🧩 Course Outcome Mapping Matrix (`/matrix/`) & Competency Radar (`/competency/`)
- **Interactive I/E/R Matrix** — Click any course-outcome badge (`CPE 311` through `CPE 616` across `SO1`–`SO4`) to cycle `I` → `E` → `R` → `—` (unmapped) with instant database persistence and KPI recalculation.
- **6-Axis SVG Competency Radar** — Plots `Knowledge`, `Problem Solving`, `Design`, `Communication`, `Ethics`, and `Teamwork` against 80% target attainment white markers.
- **5-Domain Attainment Progress Bars** — Tracks aggregated student performance across Knowledge, Technical Skills, Professional Values & Ethics, Capstone Readiness, and Internship Hours Compliance.

### 🛡️ DPA Encrypted Audit Logs (`/audit-logs/`) & ABET PDF Export (`/abet-export/`)
- **RA 10173 Audit Table** — Displays local timestamp (`Asia/Manila`), truncated SHA-256 payload digest (`a3f9c2…7e41b8`), middleware action badge (`SYNC · Canvas`, `WRITE · SO Map`, `EXPORT · PDF`, `AUTH · OAuth`, `AUTH · RBAC`), and DPA verification status.
- **Persistent ABET Criteria 1–7 Checklist** — Database-backed verification checkboxes (`Students`, `Program Educational Objectives`, `Student Outcomes`, `Continuous Improvement`, `Curriculum`, `Faculty`, `Facilities`) that directly update SSR Readiness and ABET Accreditation KPIs.
- **T.I.P. Black & Gold PDF Compiler & Sealed Print View** — Downloads a formatted A4 PDF report (`TIP_EmpowerED_ABET_SSR_v2.pdf`) or opens a cryptographically sealed T.I.P. Black & Gold browser print preview (`/abet-report/print/?seal=<hash>`).

### 🔐 Institutional & Microsoft OAuth Login (`/login/`), Expiring Sessions & Config (`/api-config/`)
- **Institutional Sign-In & Microsoft/Outlook OAuth 2.0** — Validates `@tip.edu.ph` credentials or signs in with Microsoft Entra ID / personal Outlook (`@outlook.com`, `@hotmail.com`, `@live.com`, `@tip.edu.ph`), issues a per-login OAuth 2.0 token (`tip_oauth_...`), and includes an interactive eye icon password visibility toggle.
- **15-Minute Expiring Session Cookie & Auto-Logout** — Enforces a 900-second sliding inactivity timeout (`empowered_sessionid`) both server-side and client-side, automatically displaying a **Session Expired** modal and logging out when idle.
- **Non-Blocking Bottom-Right Alert Modals** — Centralized DRY toast/alert modals (`#system-alert-modal`) anchored in the bottom-right corner with contextual icons and variants (`error`, `warn`, `ok`, `info`).
- **RBAC Clearance & API Secret Key Rotation** — Switch between `Level 1 · Read`, `Level 2 · Write`, and `Level 3 · Admin` clearance levels, toggle operational alerts, and rotate the live `tip_live_...` webhook bearer key.

---

## 🏗️ System Architecture

### Overall LTI 1.3 ETL & Analytics Flow

```mermaid
flowchart LR
    A["Canvas LMS<br/>(LTI 1.3 Rubric JSON)"] -->|"POST /api/v2/hooks/canvas-sync/<br/>Bearer API Key"| B["EmpowerED API Middleware<br/>(DRF Serializer & Auth)"]
    B -->|"SHA-256 Student ID<br/>Anonymization (RA 10173)"| C[("SQLite / PostgreSQL<br/>EmpowerED SIS DB")]
    B -->|"SHA-256 Payload Digest"| D[("DPAAuditLog &<br/>SyncTelemetryLog")]
    C --> E["Analytics Service Engine<br/>(KPIs, Matrix, 6-Axis Radar)"]
    D --> E
    E --> F["Executive Web Panels<br/>(Panels 02–08 & Overview)"]
    E --> G["FPDF2 SSR Compiler<br/>(Sealed ABET PDF Report)"]
```

### Session Authentication, Auto-Logout & RBAC Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Unauthenticated: Visit Protected Route (/dashboard/, etc.)
    Unauthenticated --> LoginScreen: 302 Redirect to /login/?next=...
    LoginScreen --> LoginScreen: Invalid Credentials (401 Access Denied Modal)
    LoginScreen --> AuthenticatedSession: POST /api/v2/auth/session-login/ or Microsoft OAuth 2.0
    AuthenticatedSession --> ActiveWorkspace: Issue OAuth Token + Set 15m Session Cookie (900s)
    ActiveWorkspace --> ActiveWorkspace: User Activity Resets 15m Sliding Timer
    ActiveWorkspace --> RBACCheck: Modify Matrix / ABET / API Config
    RBACCheck --> ActiveWorkspace: Allowed (L2 Write / L3 Admin) + Write DPA Audit Hash
    RBACCheck --> ActiveWorkspace: Blocked (403 Clearance Warning Modal)
    ActiveWorkspace --> Unauthenticated: 15m Inactivity Timeout or Click Logout (/logout/)
```

### 🖥️ Web Application Output Preview

| 01. Institutional Login & Microsoft OAuth | 02. Administrative Analytics Dashboard | 03. Live LTI 1.3 API Sync Pipeline | 04. Curriculum I/E/R Course Matrix |
| :---: | :---: | :---: | :---: |
| ![Login Screen](documents/screenshots/01_login_oauth_screen.png) | ![Analytics Dashboard](documents/screenshots/02_analytics_dashboard.png) | ![API Sync Pipeline](documents/screenshots/03_api_sync_pipeline.png) | ![Course Matrix](documents/screenshots/04_course_outcome_matrix.png) |

| 05. 6-Axis Student Competency Radar | 06. RA 10173 DPA Encrypted Audit Logs | 07. ABET SSR PDF Export Portal | 08. T.I.P. Printable ABET SSR Dossier |
| :---: | :---: | :---: | :---: |
| ![Competency Radar](documents/screenshots/05_competency_radar.png) | ![DPA Audit Logs](documents/screenshots/06_dpa_audit_logs.png) | ![ABET PDF Export](documents/screenshots/07_abet_pdf_export.png) | ![Printable ABET SSR](documents/screenshots/08_tip_oas_print_preview.png) |

---

## 🛠️ Tech Stack

| Layer / Feature | Technology & Tools | Description |
|---|---|---|
| **Web Framework** | Django 6.0 (WSGI / ASGI) | Full-stack Python web framework with ORM, template inheritance (`base.html`), and sliding session engine |
| **REST API Middleware** | Django REST Framework (DRF) 3.16+ | 11 RESTful API v2 endpoints, payload serializers (`serializers.py`), and JSON / Browsable API renderers |
| **Core Language** | Python 3.12+ | Backend OBE analytics engine (`services.py`), SHA-256 tokenization, and automated baseline seeding |
| **Database (Local Dev)** | SQLite 3 (`db.sqlite3`) | Zero-config relational database with automatic post-migrate baseline seeding (`ensure_seed_data()`) |
| **Database (Production)** | PostgreSQL 17 (`dj-database-url` 3.1 & `psycopg[binary]` 3.3) | Production connection pooling (`conn_max_age=600`) scaling from 3,000 to 500,000+ student cohort records |
| **Authentication & SSO** | Microsoft Entra ID (OAuth 2.0) & Institutional Auth | Dual-mode Microsoft/Outlook OAuth 2.0 (`/auth/microsoft/login/`) + `@tip.edu.ph` session guard & 15m sliding cookie |
| **PDF & Letterhead Engine** | `fpdf2` 2.8+ & `@media print` CSS | In-memory A4 ABET Self-Study Report PDF compiler and T.I.P. Black & Gold printable OAS dossier (`/abet-report/print/`) |
| **Frontend UI & Styling** | Modular Dark Glassmorphic CSS3 (11 Stylesheets) | Centered responsive workspace, 4 CSS breakpoint tiers (`1100px`, `860px`, `520px`, `@media print`), and bottom-right modals |
| **Data Visualization** | Native Inline Vector SVGs | Zero-dependency `<svg>` donut rings, 6-axis student competency radar chart, and live latency area sparkline |
| **Frontend Logic** | Vanilla ES6+ JavaScript (10 Modular Scripts) | Per-panel scripts (`base.js`, `panel1_login.js`–`panel8_config.js`), LTI 1.3 webhook simulator & 15m idle auto-logout |
| **Privacy & Cryptography** | Python `hashlib` (SHA-256) & `secrets` | Republic Act No. 10173 student number anonymization, tamper-evident DPA audit ledger hashes & timing-safe Bearer auth |
| **Automated Testing** | Django `TestCase` & DRF `APIClient` (23 Tests) | 23 automated unit & integration tests covering OAuth/SSO, 15m session expiry, RBAC L1–L3, webhook ETL, matrix & PDF export |
| **Environment Config** | `python-dotenv` 1.2+ | `.env` configuration loader for Django secrets, Microsoft Entra OAuth credentials, session timeouts, and database URLs |

---

## 🚀 Setup & Installation

> Detailed step-by-step guide for setting up and running **EmpowerED API** on **Windows** with **Python 3.12+**.

### ✅ Prerequisites

| Tool | Minimum Version | Download |
|---|---|---|
| **Python** | 3.12+ | [python.org/downloads](https://www.python.org/downloads/) |
| **pip** | Latest | Bundled with Python |
| **Git** | Any | [git-scm.com/download/win](https://git-scm.com/download/win) |

---

### 1. Clone the Repository

```powershell
git clone https://github.com/TheUnshackled1/empowered-analytics-v2.git
cd Tip-API
```

---

### 2. Set Up a Virtual Environment

```powershell
# Create the virtual environment
python -m venv env

# Activate it (PowerShell)
.\env\Scripts\Activate

# Or activate it (Command Prompt)
env\Scripts\activate.bat
```

---

### 3. Install Dependencies

```powershell
pip install -r requirements.txt
```

This installs:
- **Django >= 6.0, < 6.1** (Core web framework & session engine)
- **djangorestframework >= 3.16, < 4.0** (REST API v2 middleware)
- **dj-database-url >= 3.1 & psycopg[binary] >= 3.3** (Database configuration & PostgreSQL driver)
- **python-dotenv >= 1.2** (Environment variable management)
- **fpdf2 >= 2.8** (Server-side ABET SSR PDF report compiler)

---

### 4. Configure Environment Variables (Optional)

By default, the project runs out-of-the-box with SQLite (`db.sqlite3`). To customize settings, copy `.env.example` to `.env`:

```powershell
Copy-Item .env.example .env
```

---

### 5. Run Database Migrations

```powershell
python manage.py migrate
```

> **Note:** Initial T.I.P. Computer Engineering courses (`CPE 311`–`CPE 616`), SO1–SO4 outcome mappings, anonymized competency records, telemetry logs, ABET Criteria 1–7, and institutional accounts are **automatically seeded** on first request or post-migrate.

---

### 6. Start the Development Server

```powershell
python manage.py runserver
```

Open your browser and navigate to `http://127.0.0.1:8000/login/`.

#### 🔑 Default Seeded Institutional & Microsoft OAuth Credentials

| Role | Account / Email | Password / Auth Method | Default Clearance |
|---|---|---|---|
| **College Dean** | `dean.cit@tip.edu.ph` | `TIP@EmpowerED2026` (or Microsoft OAuth) | Level 2 · Write (Switchable L1–L3 in System Config) |
| **Institutional User** | `student.id@tip.edu.ph` | `TIP@EmpowerED2026` | Level 2 · Write |
| **Personal Outlook OAuth** | `jtcoronel@outlook.com` | Click **Sign in with Microsoft or Outlook** | Level 2 · Write |

---

### 7. Run the Automated Test Suite

```powershell
python manage.py test analytics --verbosity 2
```

All **23 automated unit & integration tests** validate auto-seeding, authentication guards, Microsoft/Outlook OAuth 2.0 login, 15-minute session expiration, RBAC enforcement, SHA-256 student anonymization, matrix persistence, ABET checklist synchronization, T.I.P. Black & Gold print dossier rendering, and PDF generation.

---

## 🔗 URL & API Endpoints

| Category | Endpoint | Method | Route Name | Description |
|---|---|---|---|---|
| **Auth Portal** | `/login/` | `GET` | `panel1-login` | Institutional Login Screen with password visibility toggle & Microsoft/Outlook OAuth |
| **Auth Portal** | `/logout/` | `GET` | `empowered-logout` | Flush active EmpowerED session and redirect to `/login/` |
| **Microsoft OAuth** | `/auth/microsoft/login/` | `GET` | `microsoft-oauth-login` | Redirect to Microsoft Entra ID `/consumers` OAuth 2.0 authorize endpoint |
| **Microsoft OAuth** | `/auth/microsoft/callback/` | `GET` | `microsoft-oauth-callback` | Exchange Entra authorization code, verify ID token & establish 15m session |
| **Navigation** | `/` | `GET` | `home` | Root route — renders Administrative Analytics Dashboard (auth required) |
| **Navigation** | `/dashboard/` | `GET` | `panel2-dashboard` | Administrative Analytics Dashboard (ABET/CHED gauges, Matrix Coverage & Deficit) |
| **Navigation** | `/pipeline/` | `GET` | `panel3-pipeline` | Live API Middleware Sync Pipeline (Canvas LTI 1.3 stream, latency & throughput) |
| **Navigation** | `/matrix/` | `GET` | `panel4-matrix` | Curriculum Outcomes-Based Course Mapping Matrix (`I` / `E` / `R` interactive table) |
| **Navigation** | `/competency/` | `GET` | `panel5-competency` | Student Competency 6-Axis Radar Chart & 5-domain attainment progress bars |
| **Navigation** | `/audit-logs/` | `GET` | `panel6-audit` | RA 10173 DPA Encrypted Audit Log Table (SHA-256 payload hashes & actions) |
| **Navigation** | `/abet-export/` | `GET` | `panel7-abet` | ABET Self-Study Report (SSR) Checklist & PDF Export Portal |
| **Navigation** | `/api-config/` | `GET` | `panel8-config` | Middleware System Alerts, API Secret Key Rotation & RBAC Clearance Config |
| **Navigation** | `/overview/` | `GET` | `overview-board` | 8-Panel Master Overview Board (unified multi-panel executive command center) |
| **Printable SSR** | `/abet-report/print/` | `GET` | `abet-report-print` | T.I.P. Black & Gold Printable ABET & CHED OBE Self-Study Report (`?seal=<sha256_hash>`) |
| **Auth API v2** | `/api/v2/auth/session-login/` | `POST` | `session-login` | Verify institutional email + password, issue OAuth token & start 15m session |
| **Auth API v2** | `/api/v2/auth/microsoft-oauth/` | `POST` | `microsoft-outlook-oauth` | Authenticate `@outlook.com` / `@tip.edu.ph` via Microsoft OAuth 2.0 & audit `AUTH · OAuth` |
| **Auth API v2** | `/api/v2/auth/sso/` | `POST` | `institutional-sso` | Simulated T.I.P. Microsoft OAuth 2.0 + 2FA verification & audit logging |
| **Webhook API v2** | `/api/v2/hooks/canvas-sync/` | `POST` | `canvas-sync-webhook` | Ingest Canvas LTI 1.3 rubric JSON, SHA-256 anonymize student ID & log telemetry |
| **State API v2** | `/api/v2/dashboard/state/` | `GET` | `dashboard-state` | Aggregate live KPIs, competencies, 6-axis radar, matrix, audits & RBAC state |
| **Matrix API v2** | `/api/v2/matrix/mapping/` | `PATCH` | `course-matrix-mapping` | Persist `I` / `E` / `R` / `-` course outcome mapping (requires RBAC Level >= 2) |
| **ABET API v2** | `/api/v2/abet/criteria/` | `PATCH` | `abet-criteria` | Lock/unlock ABET Criterion 1–7 & recalculate KPIs (requires RBAC Level >= 2) |
| **Report API v2** | `/api/v2/reports/abet-ssr/` | `POST` | `abet-ssr-export` | Compile & stream downloadable `TIP_EmpowerED_ABET_SSR_v2.pdf` binary + DPA audit |
| **Report API v2** | `/api/v2/reports/abet-print-seal/` | `POST` | `abet-print-seal` | Record an `EXPORT · Print` SHA-256 audit seal prior to opening print preview |
| **Config API v2** | `/api/v2/config/rotate-key/` | `POST` | `rotate-api-key` | Rotate live `tip_live_...` API secret key (requires RBAC Level 3 · Admin) |
| **Config API v2** | `/api/v2/config/settings/` | `PATCH` | `middleware-config-settings` | Update active RBAC clearance level (1–3) and performance alert switches |
| **Admin** | `/admin/` | `GET/POST` | `admin:index` | Django built-in Admin portal for inspecting models and audit records |

---

## 🛡️ Configuration & Security

| Setting / Feature | Default | Configuration / Recommendation |
|---|---|---|
| `DEBUG` | `True` | Controlled via `DJANGO_DEBUG` in `.env`. Set to `False` in production. |
| `SECRET_KEY` | Environment / Fallback | Loaded via `os.getenv('DJANGO_SECRET_KEY', ...)`. Override in production `.env`. |
| `ALLOWED_HOSTS` | `127.0.0.1,localhost,testserver,*` | Controlled via `DJANGO_ALLOWED_HOSTS`. Restrict to institutional domain in production. |
| `DATABASES` | SQLite3 (`db.sqlite3`) | Automatically switches to PostgreSQL when `DATABASE_URL` is set in `.env`. |
| `SESSION_COOKIE_NAME` | `empowered_sessionid` | Dedicated institutional session cookie identifier. |
| `SESSION_COOKIE_AGE` | `900` (15 Minutes) | Sliding 15-minute inactivity timeout (`DJANGO_SESSION_COOKIE_AGE`) with server & client auto-logout. |
| `SESSION_SAVE_EVERY_REQUEST` | `True` | Refreshes the 15-minute session expiration window on every active request. |
| `SESSION_EXPIRE_AT_BROWSER_CLOSE` | `True` | Automatically invalidates the session cookie when the user closes the browser. |
| `SESSION_COOKIE_HTTPONLY` | `True` | Blocks client-side scripts from reading the raw session cookie. |
| `RA 10173 Anonymization` | `SHA-256` | Student IDs in Canvas webhooks are hashed via `hashlib.sha256` before persistence. |
| `RBAC Enforcement` | Levels `1` / `2` / `3` | Level 1 (Read-Only), Level 2 (Matrix, ABET & Alert Write), Level 3 (Admin API Key Rotation). |
| `Webhook Bearer Auth` | `secrets.compare_digest` | Constant-time comparison of `Authorization: Bearer <key>` or `X-API-Key` against `MiddlewareConfig`. |

---

## 📁 Project Structure

```text
📦 Tip-API/
├── 📂 documents/                  📑 CHED Status 1–6 Deliverables, PDFs & Web App Screenshots
│   ├── 📂 screenshots/            🖥️ Desktop Web Application Output Screenshots (1440px)
│   │   ├── 📸 01_login_oauth_screen.png
│   │   ├── 📸 02_analytics_dashboard.png
│   │   ├── 📸 03_api_sync_pipeline.png
│   │   ├── 📸 04_course_outcome_matrix.png
│   │   ├── 📸 05_competency_radar.png
│   │   ├── 📸 06_dpa_audit_logs.png
│   │   ├── 📸 07_abet_pdf_export.png
│   │   ├── 📸 08_tip_oas_print_preview.png
│   │   └── 📸 09_github_collaborator_zerojuantoo.png
│   ├── 📖 CHED_PROPOSAL_STATUS_1.md
│   ├── 📕 CHED_Proposal_Status_1_OAS_Evidence.pdf
│   ├── 📖 CHED_PROPOSAL_STATUS_2.md
│   ├── 📕 CHED_Proposal_Status_2_OAS_Full_Modules_Evidence.pdf
│   ├── 📖 CHED_STATUS_3_TECH_STACK_JUSTIFICATION.md
│   ├── 📕 CHED_Status_3_OAS_Tech_Stack_Justification.pdf
│   ├── 📖 CHED_STATUS_4_INTEGRATION_STRATEGY.md
│   ├── 📕 CHED Status 4 - Integration Strategy .pdf
│   ├── 📖 CHED_STATUS_5_SECURITY_AND_COMPLIANCE.md
│   ├── 📕 CHED_Status_5_OAS_Security_Compliance.pdf
│   ├── 📖 CHED_STATUS_6_NON_FUNCTIONAL_REQUIREMENTS.md
│   ├── 📕 oas.pdf                 # CHED Status 6 Non-Functional Requirements (NFRs) Report PDF
│   ├── 📖 CHED_STATUS_7_TECHNICAL_DEPENDENCIES.md
│   └── 📕 CHED_Status_7_OAS_Technical_Dependencies.pdf
├── 📂 docs/                       📐 Draw.io Security Architecture Diagrams
│   ├── 📐 security_architecture.drawio.svg # 4-Layer Security & RA 10173 Defense SVG diagram
│   └── 📐 security_architecture.drawio     # Editable Draw.io source for security architecture
├── 📂 empowered_project/          ⚙️ Django project configuration package
│   ├── 🐍 __init__.py             # Package initializer
│   ├── 🐍 settings.py             # Project settings, DB config & 15m expiring session cookies
│   ├── 🐍 urls.py                 # Root URL router (/admin/ + analytics.urls)
│   ├── 🐍 wsgi.py                 # WSGI production entry point
│   └── 🐍 asgi.py                 # ASGI asynchronous entry point
├── 📂 analytics/                  📊 Main EmpowerED Analytics & Middleware app
│   ├── 📂 migrations/             🗄️ Database schema migrations
│   │   ├── 🐍 0001_initial.py     # Initial models (InstitutionalUser, Course, DPAAuditLog, etc.)
│   │   └── 🐍 0002_abetcriterion.py # Persistent ABETCriterion checklist model
│   ├── 📂 templates/              🎨 Server-rendered HTML templates (centered workspace layout)
│   │   ├── 🌐 base.html           # Master app shell (topbar, sidebar nav, loader, alert modal)
│   │   ├── 🌐 overview_board.html # 8-Panel Master Overview Board
│   │   ├── 🌐 panel1_login.html   # Institutional & Microsoft/Outlook OAuth Login Screen
│   │   ├── 🌐 panel2_dashboard.html # Administrative Analytics Dashboard
│   │   ├── 🌐 panel3_pipeline.html  # Live API Middleware Sync Pipeline
│   │   ├── 🌐 panel4_matrix.html    # Curriculum OBE Course Mapping Matrix
│   │   ├── 🌐 panel5_competency.html# Student Competency Radar Chart & Progress
│   │   ├── 🌐 panel6_audit.html     # DPA Encrypted Audit Log Table
│   │   ├── 🌐 panel7_abet.html      # ABET Self-Study Report PDF Export Portal
│   │   ├── 🌐 panel8_config.html    # Middleware System Alerts & API Config
│   │   └── 🌐 abet_report_print.html# T.I.P. Black & Gold Printable ABET & CHED OBE Self-Study Report
│   ├── 📂 static/                 🎨 Modular frontend static assets
│   │   ├── 📂 css/                🎨 Dedicated per-template stylesheets
│   │   │   ├── 🎨 base.css        # Core theme variables, centered layout, sidebar & modal styles
│   │   │   ├── 🎨 overview_board.css
│   │   │   ├── 🎨 panel1_login.css
│   │   │   ├── 🎨 panel2_dashboard.css
│   │   │   ├── 🎨 panel3_pipeline.css
│   │   │   ├── 🎨 panel4_matrix.css
│   │   │   ├── 🎨 panel5_competency.css
│   │   │   ├── 🎨 panel6_audit.css
│   │   │   ├── 🎨 panel7_abet.css
│   │   │   ├── 🎨 panel8_config.css
│   │   │   └── 🎨 abet_report_print.css
│   │   └── 📂 javascript/         📜 Dedicated per-template frontend scripts
│   │       ├── 📜 base.js         # Alert modal engine, page loader, global sync & 15m idle auto-logout
│   │       ├── 📜 overview_board.js
│   │       ├── 📜 panel1_login.js
│   │       ├── 📜 panel2_dashboard.js
│   │       ├── 📜 panel3_pipeline.js
│   │       ├── 📜 panel4_matrix.js
│   │       ├── 📜 panel5_competency.js
│   │       ├── 📜 panel6_audit.js
│   │       ├── 📜 panel7_abet.js
│   │       └── 📜 panel8_config.js
│   ├── 🐍 admin.py                # Django Admin model registrations
│   ├── 🐍 apps.py                 # AppConfig & post-migrate auto-seeding hook
│   ├── 🐍 models.py               # 8 ORM models (User, Course, Mapping, Competency, Audit, ABET, Config)
│   ├── 🐍 serializers.py          # 8 DRF serializers for API payload validation
│   ├── 🐍 services.py             # Seed engine, KPI & radar calculator, and FPDF2 SSR compiler
│   ├── 🐍 urls.py                 # Multi-page & REST API v2 route definitions
│   ├── 🐍 views.py                # Auth guard, template views & 11 REST API v2 / OAuth views
│   └── 🐍 tests.py                # 23 automated unit & API integration tests
├── 🎤 EmpowerED_Master_Defense_and_System_Guide.pdf # 6-Page Master Oral Defense & Live Demo Guide
├── 🗄️ db.sqlite3                  # Local SQLite database (auto-seeded)
├── 🔐 .env.example                # Environment configuration template
├── 🙈 .gitignore                  # Git ignore rules
├── 🐍 manage.py                   # Django management CLI
├── 📦 requirements.txt            # Python package dependencies
├── 🤝 CONTRIBUTING.md             # Developer contribution guidelines & PR workflow
├── 📜 CODE_OF_CONDUCT.md          # Contributor Code of Conduct (Contributor Covenant v2.1)
├── 🛡️ SECURITY.md                 # Security policy, RA 10173 safeguards & vulnerability reporting
├── 📄 LICENSE                     # MIT License
└── 📄 README.md                   # System documentation
```

---

## 🧑💻 About

### The Project

**EmpowerED API** was developed for the **Technological Institute of the Philippines (T.I.P.)** as an institutional Outcomes-Based Education (OBE) and ABET Accreditation Analytics Middleware. It bridges **Canvas LMS** and the **EmpowerED Student Information System (SIS)** via LTI 1.3 REST webhooks — replacing manual spreadsheet consolidation with real-time executive KPIs, interactive curriculum mapping, automated T.I.P. Black & Gold ABET Self-Study Report (SSR) compilation, and strict compliance with **Republic Act No. 10173 (Data Privacy Act of 2012)**.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```text
MIT License

Copyright (c) 2026 John Tyrone Pagunsan Coronel (TheUnshackled1) — https://github.com/TheUnshackled1

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```
