# Tokenify

**Scan. Wait. Consult.** A smarter queue for everyday clinics.

![Version](https://img.shields.io/badge/Release-v0.11.0_RC-087D78) ![Checkpoint](https://img.shields.io/badge/CP10.2-Locally_validated-087D78) ![Pilot](https://img.shields.io/badge/Status-Pre--pilot-B7791F) ![Source](https://img.shields.io/badge/Source-Proprietary-475569)

**Founder and developer:** [Nihal Arfain Ahmed](https://github.com/Nihal786007) · Mysuru, India  
**Development update:** 27 December 2026 · **Documentation-only showcase**

## From a clinic problem to a software system

I noticed a recurring problem at local clinics in Mysuru: patients waiting without a clear indication of whose turn was next, and arguments about arrival order. I wanted to explore a solution using devices people already carry instead of dedicated token hardware. Tokenify started as a small interface prototype and grew into a full-stack, multi-tenant queue management system.

I directed the product requirements, development iterations, validation and recovery work with AI-assisted engineering tools. The goal is not simply an attractive interface: it is a reliable, understandable system that protects clinic boundaries and maintains correct queue state even when users act at the same time.

## The experience

![Synthetic local doctor queue, with identity information masked](assets/cp10-2/doctor-desktop.png)

| Patient | Doctor | Receptionist |
|---|---|---|
| Scan clinic QR and enter verification PIN; receive and track a session token | Manage consultations, priorities and sessions | Register patients and cancel waiting tokens |
| View own token and queue progress without an account | View clinic history and rotate registration PIN | View shared live queue without clinical or administrative controls |
| English, Kannada or Hindi | Individual authenticated clinic membership | Individual authenticated clinic membership |

Clinic owners additionally configure their clinic, invite staff, assign roles, remove access and review staff activity. Patients without smartphones may ask staff for a token. Tokenify is not an electronic medical record or diagnostic system.

## What's new in CP10.2

- Individual owner, doctor and receptionist roles, with server-enforced permissions.
- Owner-only staff management, expiring email-bound invitation codes, role updates and revocation.
- Shared queue operations, last-owner protection and staff accountability.
- Retained self-service onboarding, email verification/password recovery design, local Windows launcher, patient QR/PIN workflow and multilingual patient interface.

![Owner staff management, synthetic local validation with identities masked](assets/cp10-2/staff-management-1366.png)

| Receptionist queue | Mobile staff management | Patient — English |
|:---:|:---:|:---:|
| <img src="assets/cp10-2/receptionist-390.png" width="245" alt="Receptionist queue without consultation controls"> | <img src="assets/cp10-2/staff-management-390.png" width="245" alt="Mobile staff management"> | <img src="assets/cp10-2/patient-mobile.png" width="245" alt="Patient current token"> |

[View all 12 reviewed screenshots, including onboarding and three patient languages](assets/cp10-2/README.md). All are genuine selected local/synthetic validation captures, including the hosted-mode browser harness, not evidence of a live CP10.2 deployment. Identity fields have been masked and image metadata stripped.

## Engineering architecture

```mermaid
flowchart LR
  P["Patient browser"] --> R["Restricted API"]
  S["Owner / doctor / receptionist"] --> A["Authentication"]
  A --> R
  R --> M["Membership and role checks"]
  M --> T["Private PostgreSQL"]
  R -->|"Validated patient registration"| T
  T --> Q["Transactional queue and sessions"]
  T --> I["Staff invitations and audit"]
  Q --> E["Clinic-scoped change hints"]
  E -->|"Refetch / polling fallback"| S
  R -->|"Minimal patient snapshot"| P
```

React · TypeScript · Vite · Node.js · Express · PostgreSQL · Supabase Auth, RPC and Realtime. Local and hosted configurations share database design; local test authentication is not production authentication. See [architecture](ARCHITECTURE.md) and [security](SECURITY.md).

## Engineering challenges

| Challenge | Engineering response |
|---|---|
| Token allocation under concurrency | Transactional clinic-scoped locking, unique constraints, server-side numbering |
| Duplicate/retried requests | Browser-specific token recovery, request IDs, revision checks and authoritative refetch |
| Tenant and role isolation | Explicit restricted API privileges, private schema, RLS and fresh membership checks |
| Secure account lifecycle | Supabase Auth, PKCE, verified-email invitation acceptance and account-bound password setup |
| Multi-staff operations | Role-scoped mutations, atomic invitation acceptance, last-owner guard and audit timestamps |
| Cross-device synchronization | Realtime event hints and polling fallback; stale/offline mutation protection |
| Windows reliability | Corrected version check, embedded database workflow and regression validation |
| Recovery | Frozen checkpoint archives and recovery verification reported by the developer; restore testing remains a release gate for hosted operations |

## Validation evidence

| Scope | Outcome |
|---|---|
| CP10.2 automated regression (Windows closure report) | **161/161 passed**, 0 failures, 0 regression skips |
| CP10.2 consolidated results file | **16/16 categories passed** |
| Build configurations | **4/4 passed** (local, hosted onboarding on/off, standalone) |
| Windows BAT launcher | Passed separately per closure report; consolidated runner checked version and PostgreSQL preflight only |
| Manual Windows staff workflow | Owner login, receptionist acceptance, shared queue, cancellation, consultation advance, promotion, revocation and owner continuity reported passed |
| Screenshots | 34 generated per closure; 12 supplied and reviewed for showcase |
| CP10.1 | 13/13 final validation categories and 4/4 builds reported; synthetic recovery-project authentication and smartphone checks |
| CP9 | 38/38 retained functional tests; 25/25 later regression; hosted audit 19/19 developer-reported |

These are synthetic tests, not clinical use or independently rerun results of this publication review. The hosted-mode browser suite uses a test harness; it is not a hosted CP10.2 authentication or database test. Earlier hosted batches totalled 85 successes after one retry, with no duplicate numbers observed; this does not establish maximum throughput. See [test evidence and limitations](TEST_REPORT.md).

## Development journey

| Checkpoint | Outcome |
|---|---|
| CP1–CP2 | Interface and deterministic queue engine |
| CP3–CP4 | Persistent shared queue, authentication and tenant isolation |
| CP5–CP6 | QR / PIN, duplicate prevention, sessions and history |
| CP7–CP8 | Responsive design, languages, security and reliability |
| CP9 — v0.9.0 | Windows hotfix and cloud-integration release candidate |
| CP10.1 — v0.10.0 | Self-service clinic onboarding and repaired invitation/authentication flow |
| CP10.2 — v0.11.0 | Multi-staff role management; locally validated release candidate |

**Next (not started):** CP10.3 patient experience and QR workflow, only after approval. Production readiness, controlled hosted CP10.2 validation, privacy/retention review and a consented pilot remain separate gates. No clinic adoption, commercial revenue, latency SLA or clinical readiness is claimed.

## Explore

[Product brief](PRODUCT_BRIEF.md) · [Architecture](ARCHITECTURE.md) · [Staff permissions](STAFF_PERMISSIONS.md) · [Security](SECURITY.md) · [Testing](TEST_REPORT.md) · [Project status](PROJECT_STATUS.md) · [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md)

## Ownership

© 2026 Nihal Arfain Ahmed. All rights reserved. This repository contains public portfolio documentation and sanitized screenshots only. Tokenify is proprietary; application source, migrations, operational credentials, private infrastructure and raw evidence are not included. No open-source license or permission to redistribute the application is granted.
