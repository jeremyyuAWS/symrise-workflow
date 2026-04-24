# Audit Policy

## Scope
All events within the Symrise Brief-to-Submission workflow system.

## Requirements

### Immutability
- All audit entries are append-only
- No updates or deletes permitted for any role
- Tamper detection via SHA-256 payload hashing

### Completeness
- Every state transition, agent invocation, agent response, HITL event, error, and retry must be logged
- Zero gaps tolerated — daily integrity verification enforced
- Audit write failure halts workflow execution (write-ahead logging)

### Retention
- Hot storage (Azure Monitor Logs): 30 days
- Cold storage (Azure Blob, immutable): 7 years
- Retention period aligned with EU chemical industry regulatory record-keeping requirements

### Access Control
- Audit log read access: `role:audit` only (plus system admins)
- No role has delete permission on audit logs
- All audit access is itself logged

### Integrity Verification
- Daily automated check: verify all completed workflows have complete audit chains
- Chain validation: every STATE_TRANSITION must have a matching prior state
- Hash verification: spot-check payload hashes against stored payloads
- Alert on any integrity violation → immediate investigation

## Applicable Regulations
- EU Cosmetics Regulation (EC 1223/2009) — product safety record-keeping
- REACH (EC 1907/2006) — chemical substance traceability
- EU AI Act (2024/1776) — AI system transparency and record-keeping
- GDPR — personal data in audit entries (reviewer IDs, initiator IDs)
