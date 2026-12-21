# Tokenify

**Scan. Register. Track. Your turn, without the confusion.**

![Release candidate](https://img.shields.io/badge/Release-0.9.0_RC-087D78) ![Checkpoint](https://img.shields.io/badge/CP9-Verification_in_progress-B7791F) ![Source](https://img.shields.io/badge/Source-Proprietary-475569)

A smartphone-first clinic queue management system designed for small and medium-sized clinics in India.

**Founder and developer:** Nihal Arfain Ahmed · [GitHub](https://github.com/Nihal786007)  
**Latest development update:** 21 December 2026 · **Planned pilot:** Mysuru, Karnataka, India

## Why Tokenify?

Waiting at a local clinic can mean crowded reception areas, uncertainty about whose turn is next, and disputes over arrival order. Paper tokens and dedicated electronic equipment can add work or cost. Tokenify explores an alternative using existing smartphones, a clinic QR code and a shared consultation queue. The goals are transparent turns, less manual coordination and accessible patient communication; clinical and commercial impact is not yet measured.

## How it works

| Patient | Doctor |
|---|---|
| Scan the clinic QR code; enter the verification PIN | Sign in and select an authorized clinic |
| Receive a unique session token; recover it in the same browser | Open a morning or evening session; add patients manually |
| See own token, current consultation and queue progress | Call, recall, complete, mark absent, prioritize or cancel |
| Track progress in English, Kannada or Hindi | Pause/resume, close session, review history, manage QR and PIN |

The patient portal requires no patient account. The doctor interface is currently primarily English; clinic language preferences and translation groundwork exist. Queues, sessions, numbering and permissions are isolated per clinic. The application is not a medical record system.

## Interface

The following are **local CP9 test screenshots with synthetic clinic and doctor labels**, not live clinic data or proof of hosted testing.

![Doctor dashboard with current consultation and queue](assets/doctor-desktop.png)

| English | Kannada | Hindi |
|:---:|:---:|:---:|
| <img src="assets/patient-mobile.png" width="235" alt="Patient portal in English"> | <img src="assets/patient-kn.png" width="235" alt="Patient portal in Kannada"> | <img src="assets/patient-hi.png" width="235" alt="Patient portal in Hindi"> |

## Engineering architecture

```mermaid
flowchart LR
  P["Patient smartphone / QR"] --> W["React patient portal"]
  D["Doctor browser"] --> V["React doctor dashboard"]
  V --> A["Supabase Auth"]
  A --> V
  W -->|"Anonymous RPC; PIN and browser credential"| R["Restricted database API"]
  V -->|"Authenticated RPC; JWT"| R
  R -->|"Membership checks / validated commands"| T["Private PostgreSQL schema"]
  T --> Q["Clinic-specific queue, session and audit history"]
  T --> E["Staff-only event hints"]
  E -->|"Realtime + fallback polling"| V
  R -->|"Minimal snapshot; visible polling"| W
  R -->|"Authorized snapshot"| V
```

**Frontend:** React, TypeScript, Vite, Tailwind CSS, Lucide React, QRCode.  
**Local backend:** Node.js, Express, embedded PostgreSQL (shared SQL migrations).  
**Hosted path:** Supabase PostgreSQL, Auth, restricted RPC, Realtime; Netlify hosting reported by the developer. Hosted deployment access settings and end-to-end release readiness remain under review.

## Engineering challenges and results

| Challenge | Approach | Evidence / limitation |
|---|---|---|
| Duplicate tokens under concurrency | Transactional clinic-level locking, unique constraints and server allocation | 100 concurrent local registrations; no duplicate numbers reported in retained test logs |
| Multi-clinic security | Authenticated staff membership checks, private tables, RLS and narrowly granted RPCs | Local authorization tests; hosted bidirectional checks reported blocked |
| Retry safety | High-entropy browser credential, hashed storage and same-session recovery; doctor request IDs and revisions | Local lost-response scenarios passed; hosted same-browser recovery reported |
| Cross-device updates | Staff Realtime event hints plus polling; patient visible-tab polling | Hosted phone-to-phone updates reported; automatic reconnect still to be verified |
| Offline behavior | Disable mutations on disconnected/stale data; refetch authoritative state | Local regressions and hosted offline blocking reported; interrupted hosted registration pending |
| Persistence | Explicit consultation sessions, terminal transitions, audit history | Local restart, session/history tests; hosted synthetic records reconciled |
| Local-to-cloud and Windows | Shared migrations; hosted/local transport separation; launcher version-check hotfix | Local regression logs and developer's Windows Node 24 confirmation |
| Accessibility | Responsive layouts, localized patient copy and keyboard/reflow checks | EN/KN/HI manual testing reported; local automated scans, not accessibility certification |

## Validation highlights

| Evidence | Outcome |
|---|---|
| Retained local CP9 regression | 38/38 functional tests (14 queue, 11 database, 11 browser, 1 restart, 1 standalone) |
| Later launcher regression | 25/25 Node/database tests |
| Hosted configuration audit (developer-reported) | 19/19 |
| Hosted registration batches (developer-reported) | 10 + 25 + 50; 85 successes after one retry; zero duplicates observed |
| Hosted isolation and mobile tests (developer-reported) | Two synthetic clinics; cross-clinic reads and guarded modifications blocked, smartphone QR and cross-phone synchronization observed |

These are synthetic tests, not real patients, customer adoption or a measured maximum throughput. Hosted observations have not been independently rerun during this documentation update. See [TEST_REPORT.md](TEST_REPORT.md) for provenance and qualifications.

## Development timeline

| Checkpoint | Scope | Status |
|---|---|---|
| CP1–CP2 | Interface prototype and queue engine | Completed locally |
| CP3–CP4 | Shared database, synchronization, authentication, clinic isolation | Local verified; hosted isolation reported |
| CP5–CP6 | QR / PIN registration, anti-duplication, sessions and history | Implemented and locally tested |
| CP7–CP8 | Responsive UX, patient languages, security, reliability | Implemented; local verification |
| CP9 | Windows compatibility, cloud integration and production preparation | Final verification in progress |
| CP10 | Controlled clinic pilot | Planned |

**Next:** finish hosted PIN rotation, reconnect/retry validation, production auth and database review, privacy/retention, backup/recovery and monitoring. Public access requires explicit approval. No clinical-use readiness or commercial release is claimed.

## Case study

Tokenify is a cloud-connected clinic queue management project inspired by local Indian clinics. It combines QR-based registration, near-real-time consultation tracking, secure multi-clinic architecture and multilingual patient access. Its development involved frontend engineering, PostgreSQL design, concurrency control, authentication, security testing and cloud deployment. Synthetic multi-clinic tests inform the next step: a controlled real-world clinic pilot, subject to release readiness.

[Architecture](ARCHITECTURE.md) · [Status](PROJECT_STATUS.md) · [Roadmap](ROADMAP.md) · [Security](SECURITY.md) · [Tests](TEST_REPORT.md) · [Changelog](CHANGELOG.md) · [Product brief](PRODUCT_BRIEF.md)

## Ownership

This portfolio contains documentation and sanitized synthetic screenshots only. © 2026 Nihal Arfain Ahmed. Tokenify is proprietary; no application source code or open-source license is included. No permission to redistribute the application is granted by this showcase.
