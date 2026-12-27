# Security and privacy

## Implemented boundaries

- Supabase Auth for hosted staff; database membership and role checks on privileged operations.
- RLS and explicit restricted API privileges; private tables not directly accessible to anonymous or ordinary authenticated API callers.
- Clinic-scoped transactions and unique token constraints; immutable identities and terminal-state rules; revision and request-ID safeguards.
- Server-side verification PIN checks and registration throttling. Browser recovery credential is high entropy and hashed in the database.
- Minimal anonymous snapshots; doctor Realtime event hints scoped by staff membership.
- Offline/stale state prevents queue mutations; authoritative refetch after failure.
- Local test authentication is separate from hosted Auth; local harness is not for public deployment.

## Observed evidence

Retained local tests cover authorization, rate limits, duplicate retries, scope, session history, terminal states, restart and response loss. Developer reports hosted tests denied cross-clinic access in both directions and anonymous doctor access. Non-destructive cross-clinic modification probes checked the guard, not full adversarial penetration. Both synthetic staff passwords were rotated; prior-session revocation requests were accepted, but issued access tokens may remain valid until expiration. Clinic A PIN rotation reported; Clinic B pending.

## Residual risks and production gates

PINs can be shared; a browser credential does not establish physical presence or a unique person. Clearing browser data or using another device may permit a separate registration. Rate limits mitigate abuse but are not complete attack protection. Browser storage requires XSS defenses. Review public-read abuse, external throttling, security headers, production Auth signup/recovery/session configuration, database grants/RLS, operational monitoring, privacy/retention and hosted backup/restore before a pilot. Validate automatic reconnect and mid-registration interruption remotely.

No real patient data was used in the showcase. Test evidence is synthetic and sanitized. No security certification, compliance certification, penetration-test completion or commercial readiness is claimed. The retained local dependency audit was a point-in-time result, not assurance of current dependencies.

## Responsible handling and ownership

This is a documentation-only proprietary project showcase. Source, live endpoints, credentials, environment files, operational identifiers, database exports and raw evidence are intentionally excluded. Do not publish the actual app or enable public access without the owner's explicit approval. Do not include private information in a public security report; contact the founder privately through an established channel.

## CP10.2 security scope

The local candidate adds deny-by-default staff role checks, email-bound single-use expiring invitation codes, atomic membership changes, duplicate protection, last-owner protection and authenticated staff audits. Only owners administer staff; receptionists cannot perform consultation or session actions. No service-role credential belongs in the client.

Hosted permissions and realtime access after revocation still require controlled validation. Legacy ownerless clinics deliberately block migration until ownership is authorized. No ownership transfer or automatic staff invitation emails. Production approval, full accessibility and formal security/compliance review remain pending. The frozen source package declares UNLICENSED; earlier ISC metadata was not a license grant and is no longer present in that frozen package. This showcase has no open-source license.
