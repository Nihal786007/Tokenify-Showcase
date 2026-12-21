# Testing and validation — CP9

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

## Still open

Clinic B PIN rotation, automatic hosted reconnect without refresh, hosted interrupted-registration recovery, production Auth and database security, privacy and retention, hosted restore, deployment security and monitoring, final CP9 review and explicit public-access approval. See [PROJECT_STATUS.md](PROJECT_STATUS.md).
