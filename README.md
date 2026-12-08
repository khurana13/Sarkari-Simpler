# Sarkari Simpler 🏛️✨

<p align="center">
  <img src="frontend/assets/hero-gov-friendly.jpg" alt="Sarkari Simpler Banner" width="100%" style="border-radius: 12px;" />
  <br>
  <sub><em>The home page photo is chosen to show different stages of life from childhood to old age — this states <strong>Sarkari Simpler is for Everyone!!</strong></em></sub>
</p>

<p align="center">
  <strong>"A Simpler India for a Brighter Tomorrow"</strong><br>
  <em>A Centralised Government Scheme Information & Deterministic Eligibility System bridging the gap between Indian citizens and public welfare.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active%20%7C%20Hardened-brightgreen?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Tests-79%2F79%20Passing%20(100%25)-success?style=for-the-badge" alt="Tests" />
  <img src="https://img.shields.io/badge/Eligibility-Three--Valued%20Deterministic-blue?style=for-the-badge" alt="Eligibility" />
  <img src="https://img.shields.io/badge/Security-SSRF%20%26%20Timing--Safe-orange?style=for-the-badge" alt="Security" />
  <img src="https://img.shields.io/badge/Languages-16%20Indian%20Languages-FF9933?style=for-the-badge" alt="Languages" />
</p>

---

## 🌟 Overview

**Sarkari Simpler** is a reliable, secure, explainable, and testable web application designed to help every Indian citizen discover, evaluate eligibility for, and navigate to verified government welfare schemes in their native language.

Combining a **Three-Valued Deterministic Eligibility Engine (`PASS`, `FAIL`, `UNKNOWN`)**, a **Hardened SSRF-Protected Official URL Verifier**, **Grounded AI Assistance**, and a **responsive glassmorphism interface**, Sarkari Simpler translates bureaucratic complexity into instant, transparent guidance.

---

## 🏗️ Functional Architecture

```mermaid
flowchart TD
    User(["Citizen / Admin - Browser"]) -->|"SPA UI (16 Languages)"| Frontend["Frontend (frontend/index.html, app.js)"]

    subgraph API_Layer ["API Layer (mock-server.js)"]
        SearchAPI["/api/schemes & /api/search"]
        EligAPI["/api/eligibility (Wizard & Evaluation)"]
        ChatAPI["/api/chat (Grounded AI Assistant)"]
        AuthAPI["/api/auth (PBKDF2 + HMAC-SHA256)"]
        AdminAPI["/api/admin (Scheme CRUD & Audits)"]
    end

    subgraph Core_Engines ["Deterministic & Security Engines"]
        EligEngine["Three-Valued Eligibility (eligibility.js)"]
        URLVerifier["SSRF-Safe URL Verifier (verifier.js)"]
        RAG["Grounded RAG Pipeline (rag-assistant.js)"]
        Ingestor["Scheme Ingestor & Scheduler (ingestor.js)"]
    end

    subgraph Data_Layer ["Local Persistence"]
        DB[("File-Backed Store (data/db.json)")]
        Seeds[("Seed Schemes & Docs (data/seed-schemes.json)")]
    end

    Frontend -->|GET/POST| SearchAPI & EligAPI & ChatAPI & AuthAPI & AdminAPI
    SearchAPI & EligAPI --> EligEngine
    ChatAPI --> RAG --> EligEngine
    AdminAPI --> URLVerifier & Ingestor
    EligEngine & AuthAPI & AdminAPI <--> DB
    Seeds --> DB
```

---

## ⚠️ Important Developer Guidelines

> [!IMPORTANT]
> **Three-Valued Deterministic Eligibility (`PASS`, `FAIL`, `UNKNOWN`)**
> `eligibility.js` never substitutes arbitrary defaults for missing user profile fields. Failed mandatory criteria strictly prevent high relevance scores from overriding ineligibility.

> [!CAUTION]
> **SSRF-Protected Official URL Verification**
> All scheme application links are validated by `verifier.js` against 15+ private/loopback/link-local IPv4 & IPv6 ranges, DNS rebinding, and unsafe redirects before being marked verified.

> [!WARNING]
> **Grounded AI Boundary**
> `rag-assistant.js` follows `Query → Retrieval → Structured Deterministic Evaluation → Grounded Output`. The AI layer is strictly bounded and cannot override deterministic eligibility results.

---

## 🚀 How to Run Locally

### 1. Configure Environment Variables
Copy `.env.example` to `.env` and fill in any optional AI/API keys:
```bash
cp .env.example .env
```

### 2. Start the Application (Backend + Frontend)
```bash
npm start
```
- **Backend API**: `mock-server.js`
- **Frontend UI**: `frontend/`

### 3. Run the Test Suite
```bash
npm test
```

---

## Key Features

### Currently Implemented & Tested

| Feature | Status | Description |
| :--- | :--- | :--- |
| **Deterministic Eligibility Engine** | **Verified (29 Tests)** | Strict Three-Valued Logic (`PASS`, `FAIL`, `UNKNOWN`). Zero arbitrary default substitutions. Handles legitimate zero values (`age: 0`, `income: 0`), inclusive/exclusive boundaries, and tracks missing requirements. |
| **"Find Schemes for Me"** | **Verified** | Ranked candidate recommendations with hard gating (failed mandatory criteria strictly prevent high scores from overriding ineligibility) and transparent explanations. |
| **Official URL Verifier** | **Verified (8 Tests)** | Multi-layer link validator with SSRF protection against 15+ private/loopback/link-local IP targets (IPv4 & IPv6), DNS rebinding mitigation, and redirect revalidation. |
| **Grounded AI Assistant** | **Verified** | Strict pipeline: `Query → Retrieval → Structured Deterministic Evaluation → Grounded Output / Factual Fallback`. AI is bounded and cannot override deterministic results. |
| **Persistent Structured DB** | **Verified** | File-backed database (`data/db.json`) that preserves citizen accounts, saved schemes, and admin edits across restarts without destructive overwriting. |
| **Authentication & RBAC** | **Verified (20 Tests)** | PBKDF2 password hashing with SHA-512 + HMAC-SHA256 token signing. Timing-safe equality (`crypto.timingSafeEqual`). Ephemeral key in dev; production fail-safe. |
| **Citizen Bookmarks** | **Verified** | Toggle-save schemes isolated per citizen session and persisted in the database. |
| **Admin Operations** | **Verified** | Protected administrative endpoints for adding schemes (with duplicate ID rejection), manual link verification sweeps, and audit log inspection. |
| **Accessible Frontend** | **Verified** | Visual three-valued status badges, next-step recommendations, required document chips, multilingual translation (16 Indian languages), and voice input. |
| **Reproducible Research Benchmark**| **Verified (5 Personas)**| Deterministic evaluation benchmark measuring accuracy (100%), unresolved condition tracking, and execution latency (~26ms). |

### Separate / Future Components

| Feature | Status | Notes |
| :--- | :--- | :--- |
| **Cloudflare Worker** | **Separate Component** | `worker/` contains TypeScript edge worker code with Cloudflare Workers AI and Vectorize. Separate edge deployment target; not connected to the local Node.js runtime. |
| **Python Vector Ingestion** | **Separate Component** | `data-ingestion/ingest.py` pushes scheme embeddings to Cloudflare Vectorize. Requires Cloudflare credentials. |
| **Distributed Clustering** | **Proposed** | Migration to PostgreSQL or SQLite when horizontal multi-process clustering is needed. |

---

## Technology Stack

### Frontend Client
* **HTML5** — Semantic SPA markup with accessible controls
* **CSS3** — Custom design system: dark glassmorphism, responsive grid, font scaling (`A-`, `A`, `A+`)
* **Vanilla JavaScript (ES6+)** — Zero external frameworks, responsive DOM updates, Web Speech API
* **Google Translate Element** — Multilingual support across 16 Indian languages

### Backend Services
* **Node.js** — Native HTTP server (`mock-server.js` on port `8787`) using standard libraries (`http`, `https`, `crypto`, `dns`, `fs`, `path`, `net`)
* **Zero External npm Dependencies** — Completely self-contained core backend
* **Persistent JSON Store** — `data/db.json` serving as the relational single source of truth

### Deterministic Engine & Security
* **Three-Valued Logic Engine** — `eligibility.js`
* **Anti-SSRF & DNS Security Shield** — `verifier.js`
* **PBKDF2 & HMAC Cryptographic Security** — `auth.js`

---

## Project Structure

```
sarkari-simpler/
├── frontend/                        # Static frontend (SPA)
│   ├── index.html                   # Main dashboard UI
│   ├── app.js                       # Frontend logic & dynamic rendering
│   ├── styles.css                   # Design tokens, badges, and layout
│   └── assets/                      # Hero graphics & background media
│
├── data/                            # Persistent data layer
│   ├── seed-schemes.json            # Verified catalog of 66 government schemes
│   ├── seed-documents.json          # Standard government document definitions
│   └── db.json                      # Persisted database (survives restarts)
│
├── tests/                           # Complete Automated Test Suite (79 Tests)
│   ├── test_eligibility.js          # 29 tests: 3-valued logic, boundary checks, zero values
│   ├── test_verifier.js             # 8 tests: SSRF protection, IP blocking, redirect checks
│   ├── test_auth_security.js        # 20 tests: PBKDF2, HMAC timing safety, persistence
│   ├── test_evaluation_personas.js  # 5 personas: reproducible evaluation benchmark & latency
│   └── test_api.js                  # 17 tests: REST API integration & admin RBAC
│
├── mock-server.js                   # Main backend REST server (Port 8787)
├── db.js                            # Non-destructive database engine
├── eligibility.js                   # Deterministic eligibility & recommendation engine
├── verifier.js                      # Hardened anti-SSRF official URL verifier
├── ingestor.js                      # Scheme ingestion & duplicate detection engine
├── scheduler.js                     # Background verification scheduler (12h cycle)
├── auth.js                          # PBKDF2 hashing, HMAC tokens, timing-safe checks
├── start.js                         # Process launcher (backend + frontend)
├── package.json                     # Project scripts and test suites
│
├── .env.example                     # Environment template (placeholders only)
├── .gitignore                       # Comprehensive secret and temp file exclusion
├── SYSTEM-REPORT.md                 # System architecture and evaluation report
└── README.md                        # Documentation
```

---

## Installation & Setup

### Prerequisites
* **Node.js** v18 or higher (tested on Node.js v24.15.0)
* **npm**

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/sarkari-simpler.git
cd sarkari-simpler
```

### 2. Configure environment variables
```bash
cp .env.example .env
```
Edit `.env` to supply optional API keys:
```env
# Optional AI keys (the platform operates smoothly with factual fallback when absent)
GEMINI_API_KEY=your_gemini_api_key_here
OPENAI_API_KEY=your_openai_api_key_here

# Secret for token signing (mandatory in production environments)
JWT_SECRET=your_custom_jwt_secret_here

# Node environment ('production' enforces mandatory JWT_SECRET)
NODE_ENV=development
```

---

## Running the Application

### 1. Launch the platform (Backend + Frontend)
```bash
npm start
# or: node start.js
```

### Access URLs:
* **Citizen Dashboard:** [http://localhost:8000](http://localhost:8000)
* **API Health Check:** [http://localhost:8787/health](http://localhost:8787/health)
* **Schemes Directory:** [http://localhost:8787/api/schemes](http://localhost:8787/api/schemes)

### Default Administrator Credentials:
* **Email:** `admin@sarkarisimpler.gov.in`
* **Password:** `admin123`

---

## Running Automated Tests

The test suite contains **79 automated tests** with 100% pass rate:

```bash
# Run all 5 test suites sequentially
npm test
```

### Run individual test suites:
```bash
npm run test:eligibility   # 29 tests: Three-valued logic & boundary values
npm run test:verifier      # 8 tests: URL security, SSRF & redirect defense
npm run test:security      # 20 tests: PBKDF2 hashing, timing safety & persistence
npm run test:evaluation    # 5 personas: Reproducible evaluation & latency metrics
npm run test:api           # 17 tests: End-to-end REST API integration
```

---

## REST API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Service health, version, and database statistics |
| `GET` | `/api/stats` | Live scheme, category, and verification counts |
| `GET` | `/api/schemes` | List schemes (filters: `category`, `state`, `ministry`, `search`) |
| `GET` | `/api/schemes/:id` | Full scheme record and required documents (supports aliases) |
| `POST` | `/api/eligibility/check` | Structured three-valued eligibility check (`scheme_id`, `profile`) |
| `POST` | `/api/recommendations` | Ranked scheme recommendations for citizen profile |
| `GET` | `/api/schemes/:id/verify-url` | Live URL security audit and trust score |
| `GET` | `/api/schemes/:id/apply` | Safe redirection endpoint with anti-phishing interstitial |
| `POST` | `/api/schemes/compare` | Side-by-side comparison of multiple schemes |
| `GET` | `/api/documents` | Official document directory and issuance guidelines |
| `POST` | `/api/query` | Conversational assistant grounded in scheme facts |
| `POST` | `/api/auth/register` | Citizen account registration (validates email & password) |
| `POST` | `/api/auth/login` | Citizen login returning cryptographically signed token |
| `GET` | `/api/auth/me` | Authenticated session profile (`Bearer <token>`) |
| `POST` | `/api/schemes/:id/save` | Toggle save/bookmark scheme for current user |
| `GET` | `/api/user/saved-schemes` | Retrieve user's bookmarked schemes |
| `POST` | `/api/admin/schemes` | Add scheme with duplicate validation (admin only) |
| `GET` | `/api/admin/verification-logs`| View security verification logs (admin only) |

---

## Security Notes

1. **SSRF Protection:** External URL checks validate DNS records against private, link-local, loopback, and carrier-grade NAT IP blocks. Redirect chains are revalidated at every hop.
2. **Credential Rotation Notice:** Any real API keys present on developer machines or past untracked files must be rotated immediately.
3. **Secret Isolation:** `.gitignore` excludes all `.env*` files while preserving `.env.example`.
4. **Deterministic Authority:** The AI model is strictly constrained to query interpretation and explanation; it can never override deterministic eligibility rules.

---

## License & Acknowledgements

Built as a high-integrity civic-tech platform demonstrating deterministic eligibility reasoning, accessible multilingual UX, and zero-dependency security architecture.
