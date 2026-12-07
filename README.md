# Megamp Battery Warranty Claims Dashboard

[Live Demo](<YOUR_GITHUB_PAGES_URL>)

A standalone warranty-claims dashboard prepared for the **Megamp Industries Software Technical Assessment**. The browser demo uses React 18 and hardcoded sample data; the companion proposal outlines a production React, Spring Boot, and PostgreSQL architecture.

## Deliverables & repository structure

```text
MegAmp/
├── index.html    # Standalone React dashboard and 15 sample claims
├── proposal.pdf  # One-page production architecture proposal
├── notes.txt     # Future enhancements and AI tools disclosure
├── README.md     # Project overview and run instructions
└── .dist/        # Empty workspace folder; no application files
```

`.git/` repository metadata is omitted from the project tree.

## Dashboard features

Implemented in [`index.html`](./index.html):

- 15 realistic sample battery warranty claims across four statuses.
- Five live KPI cards (total, new, inspection, approved, rejected) that also act as status filters.
- Case-insensitive, real-time search by claim number or serial number, with status filters, reset controls, and an empty state.
- Workflow actions: **New → Inspection → Approved or Rejected**. Final states are closed to further transitions.
- Immediate table and KPI updates, accessible status badges, confirmation toasts, and a **Reset Demo Data** control.
- Responsive layout with a claims table showing claim ID, serial, model, city, date, status, and available action.

The dashboard is a frontend demo: it does not connect to a backend or persist changes after the page is reloaded.

## Proposed production architecture

The one-page [`proposal.pdf`](./proposal.pdf) describes a React SPA communicating over HTTPS with a **Spring Boot 3 REST API** secured by Spring Security, JWT, and role-based access control (RBAC), backed by **PostgreSQL 16**.

The data model covers `users`, `batteries`, `warranty_claims`, and `claim_audit_logs`, with relational constraints, a claim-status enum, and indexes for claim and serial lookups. The proposal recommends S3 + CloudFront for the frontend, App Runner or ECS Fargate for the API, and Amazon RDS for PostgreSQL.

Roles and responsibilities:

- **SUPPORT:** View, search, and filter claims; register new claims. Cannot approve or reject.
- **TECHNICIAN:** View assigned or new claims, move claims from New to Inspection, and record diagnostic notes.
- **MANAGER:** Review all claims and audit history; approve or reject claims in Inspection.
- **ADMIN:** Manage staff accounts and roles; import battery serial records.

## Run locally

No installation, build step, or backend is required. Open `index.html` directly in a modern browser (double-click it), or serve the project folder with any static file server, for example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`. React, ReactDOM, Babel Standalone, and Tailwind CSS are loaded from CDNs, so an internet connection is needed when opening the dashboard.

## Future enhancements & AI attribution

[`notes.txt`](./notes.txt) records possible next steps: Spring Boot/JWT integration, claim creation and warranty checks, inspection evidence uploads, an audit-history drawer, pagination and CSV export, and customer notifications.

Copilot SDK in VS Code (LLM coding assistant) assisted with the React component scaffold, sample claim records, and architecture proposal draft. As noted in `notes.txt`, the workflow, transitions, schema, roles, and deliverables were reviewed and manually verified.
