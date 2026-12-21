# Architecture — CP9 / v0.9.0 RC

## Modes and trust boundaries

| Mode | Implementation | Purpose |
|---|---|---|
| Standalone | React and in-memory model | Synthetic UX demonstration; not a secured service |
| Local | React build, loopback Express, real embedded PostgreSQL | Development and Windows testing; synthetic staff login and local HTTP-only session cookie |
| Hosted | React build, Supabase Auth, PostgREST RPC, PostgreSQL, Realtime | Shared clinic queue; release verification in progress |

The local backend executes the same database migrations as the hosted design. Local auth is a trusted test shim, not Supabase production auth. A public frontend key is not a privileged server secret; no privileged key belongs in a browser.

```mermaid
flowchart TD
 subgraph Clients["Untrusted browsers"]
 P["Patient QR / portal"] --> C["Browser recovery credential"]
 D["Doctor dashboard"]
 end
 subgraph Cloud["Hosted service"]
 A["Supabase Auth"] -->|"Staff JWT"| D
 R["Restricted public RPC interface"]
 S["Clinic membership / authorization"]
 X["Private PostgreSQL tables: RLS and explicit privileges"]
 L["Clinic-scoped transaction lock"]
 Q["Session and token state"]
 H["Audit and history"]
 E["Staff RLS event hints"]
 end
 C -->|"Anonymous registration / PIN"| R
 D -->|"Authenticated commands"| R
 R --> S
 S --> X
 R -->|"Validated anonymous operations"| X
 X --> L
 L --> Q
 Q --> H
 Q --> E
 E -->|"Realtime signal; then refetch"| D
 R -->|"Minimal patient snapshot, 4s visible polling"| P
 R -->|"Doctor snapshot, 3s polling fallback"| D
```

Diagrams omit internal names, project identifiers and operational configuration. Anonymous operations are restricted to patient-specific functions; staff operations independently verify membership rather than trusting a client-provided clinic identity.

## Concurrency and recovery

- A clinic row lock serializes registrations and queue-changing commands within that clinic; separate clinics can progress independently. Server allocates token numbers and timestamps.
- Unique constraints enforce one active session per clinic, one currently called token per session, and uniqueness of token numbers and browser registration hashes within a session.
- Same browser can recover an existing token; registration credential is random and stored as a hash on the server. Clearing browser storage or switching devices is not proof of a unique physical person.
- Staff commands use expected session/revision and request IDs to protect against duplicate and stale actions; database rules protect terminal states and token identity.
- Morning/evening session lifecycle is explicit. Closing with confirmation cancels pending tokens; history and audit remain. No automatic midnight reset. UTC timestamps displayed in India time.

## Synchronization and network failure

Hosted doctors receive clinic-scoped, membership-RLS Realtime hints then fetch snapshots, with 3-second visible polling fallback. Hosted patients poll a minimized snapshot every 4 seconds while visible; no anonymous broadcast or patient Realtime subscription. Local mode uses PostgreSQL NOTIFY, clinic-scoped server-sent hints and polling (8-second patient fallback). No background notification guarantee.

Offline or stale state disables mutations. Reconnect and visibility events initiate authoritative refresh; ambiguous failures should refetch before retry. Actual hosted automatic reconnect without manual refresh and interrupted registration recovery are still release gates.

## Data boundaries

Patients see clinic display identity, queue counts/current token and their own token state, not the full queue or another clinic's private records. Doctors receive their authorized clinic queue and session history. No clinical records, patient names, diagnoses or phone numbers are required by the present token workflow. Private database roles and RLS limit direct access; staff-only event publication limits live hints. PINs are session verification, not proof of physical attendance.

## Deployment status

Founder reports the hosted app runs via Netlify and Supabase after migrations and Auth setup. Deployment access privacy, production settings, monitoring, backup recovery and direct remote repeat testing remain unverified by this documentation review.
