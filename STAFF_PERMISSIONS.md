# CP10.2 staff permissions

The local release candidate uses individual authenticated accounts and clinic-scoped memberships. UI visibility is a convenience, not a security boundary; server-side permissions deny unauthorized calls.

| Operation | Owner | Doctor | Receptionist |
|---|:---:|:---:|:---:|
| View queue / manual registration / cancel waiting | Yes | Yes | Yes |
| Call, complete, recall, change priority | Yes | Yes | No |
| Start, pause, resume, close session | Yes | Yes | No |
| Rotate registration PIN / view history | Yes | Yes | No |
| Edit clinic profile / manage staff / view staff audit | Yes | No | No |

Owners may invite doctors and receptionists, change non-owner roles and remove staff. Ownership transfer is out of scope. Codes expire and acceptance is bound to the intended verified email and clinic; atomic membership creation, duplicate prevention and replay protection are designed into the restricted server operation. Staff administration and queue activity record authenticated actors and server timestamps. No secrets or unnecessary patient data should be logged.

CP10.2 was validated locally; hosted staff RPC permission checks and realtime revocation after removal remain pending. Automatic invitation emails are not implemented: codes must be shared privately. See [security](SECURITY.md) and [test report](TEST_REPORT.md).
