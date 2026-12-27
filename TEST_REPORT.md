# Testing and validation — CP10.2

**Evidence date:** 27 December 2026. All supplied scenarios use synthetic test data. This publication review inspected the frozen archive, closure reports and selected screenshot evidence; it did not rerun Windows tests or connect to hosted databases.

## Current checkpoint

| Evidence | Result |
|---|---|
| Final closure report: automated regression | 161/161 passed; 0 failed; 0 regression skips |
| Supplied consolidated results.txt | 16 PASS entries, 0 failures |
| Builds | Local, hosted-on, hosted-off, standalone passed |
| Browser | Hosted-mode harness, legacy invitation, local, staff and standalone passed |
| TypeScript | PASS |
| Windows launcher | Version expression and PostgreSQL preflight PASS in consolidated run; separate actual BAT run passed according to closure |
| Standalone package | PASS |
| Manual | Owner, receptionist invitation/acceptance, shared queue (operator confirmed), cancellation, owner progression, promotion, revocation, owner continuity: reported PASS |
| Screenshots | 34 generated according to closure; 12 selected supplied and sanitized |

The 16 categories include browser startup checks and do not represent an additional 16 unique automated tests. Raw individual test logs were not included in the selected evidence package. The hosted-mode browser suite is synthetic/mocked; no hosted CP10.2 migration or staff validation is claimed. Separate manual counts and exact synchronization latency were not captured.

Validation repairs recorded in the closure report: isolated synthetic browser databases, accessible select names and launcher dependency marker verification without reinstalling.

## CP10.1 baseline

The preceding closure records 13/13 final validation categories, 4/4 builds, Windows launcher and synthetic authentication/recovery-project verification, including email verification, clinic provisioning, and smartphone QR validation. These are historical reported results, not CP10.2 hosted results. Frozen checkpoint preservation and recovery comparisons were reported by the developer (CP10.1 47/47, CP10.2 63/63); archive byte-integrity was checked in this review, not the encrypted or off-device restore itself.

## CP10.2 limitations

- Hosted staff authorization and realtime revocation, legacy clinic ownership and production migration not verified.
- Automated axe scanning skipped; WCAG conformance and native-language review not established.
- Automatic staff invitation mail not implemented; separate doctor invitation not manually exercised.
- Existing-data BAT upgrade not tested; installed dependency files not individually audited.
- No real patient data, production deployment, clinical testing, measured throughput or certification.

---

# Historical CP9 validation

**Evidence cutoff:** 21 December 2026. Retained local logs inspected for this documentation review; hosted observations supplied by the developer and not independently rerun. All records are synthetic.

## Retained local verification

| Suite | Passed / executed |
|---|---:|
| Queue engine | 14/14 |
| Real PostgreSQL integration | 11/11 |
| Chromium multi-context scenarios | 11/11 |
| Backend restart | 1/1 |
| Standalone interactive smoke | 1/1 |
| Total distinct functional tests | **38/38** |
| Later Windows-hotfix Node / DB regression | 25/25 (rerun, not additional distinct tests) |

Local report/evidence: CP9 test report and Node, browser, restart, standalone, accessibility and launcher-hotfix logs dated 18–19 December. The database suite includes 100 simultaneous registrations with unique contiguous numbers and concurrent duplicate retries. Local browser tests cover interruption/lost response, queue changes, role isolation, language/viewport, keyboard and reconnect. Additional checks include 25 responsive assertions, 9 locale/viewport checks, 7 accessibility scans with zero reported violations, 260px reflow and build guards. These are local Chromium scenarios, not physical phones or accessibility certification. Prior local Supabase-style roles/publication catalog check: 19/19; not the hosted audit below.

The Windows launcher log confirms version validation on Node 24 and simulated versions, dependency marker and packaging checks in the available environment. Founder subsequently confirmed the corrected launcher works on Windows with Node v24.18.0, plus doctor queue, registration and three patient languages. No new Windows run was performed for the portfolio.

## Hosted observations (developer-reported)

| Test | Outcome |
|---|---|
| Hosted configuration audit | 19/19 passed |
| Registration batches attempted | 10, 25, 50 |
| Total successes | 85 after one retry |
| Duplicate token numbers | 0 observed |
| Same-browser repeat | Existing token recovered |
| Clinic A synthetic active-session count | 88 = 9 completed + 1 called + 78 waiting |
| Clinic B synthetic active-session count | 2 waiting |
| Combined synthetic active-session count | 90 |
| Doctor 1 accessing Clinic B | Forbidden |
| Doctor 2 accessing Clinic A | Forbidden |
| Cross-clinic modification probes | Blocked in both tested directions (non-destructive requests) |
| Anonymous doctor dashboard | Blocked |
| Smartphone QR registration | Manually verified |
| Cross-phone current-token sync | Manually verified |
| Offline patient registration | Blocked |
| Persistence after reconnect | Observed |
| Both demo doctor password rotations | Verified by developer |
| Prior-session revocation | Requests accepted; issued access tokens can persist until expiry |
| Clinic A PIN rotation | Reported completed |
| English/Kannada/Hindi patient interfaces | Manually tested |

One hosted registration encountered a connection failure and succeeded on retry. Batches do not establish exact simultaneous concurrency or maximum throughput. The 90 active-session records are a reconciliation snapshot, not the 85 batch total or real patients. No claims of latency, scale, uptime or customer adoption.

## Outstanding at CP9

Clinic B PIN rotation, automatic hosted reconnect without refresh, hosted interrupted-registration recovery, production Auth and database security, privacy and retention, hosted restore, deployment security and monitoring, final CP9 review and explicit public-access approval. See [PROJECT_STATUS.md](PROJECT_STATUS.md).
