# 25 — Multi-Database Sync & Conflict Resolution

![Level](https://img.shields.io/badge/Level-Advanced-6F42C1)
![Platform](https://img.shields.io/badge/Platform-n8n%20%7C%20PostgreSQL%20%7C%20MySQL-orange)
![Workflow](https://img.shields.io/badge/Workflow-Inactive-lightgrey)

An n8n reference workflow demonstrating event-driven synchronization concepts across a central PostgreSQL database and a legacy MySQL database. It receives a change event, computes a content fingerprint, retrieves the current central record, classifies the event, routes updates or conflicts, and records audit information.

> **Important — read before importing:** This is a learning/demo artifact, not a production-ready bidirectional synchronization engine. The current export is inactive. Despite the project name and original description, the exported workflow contains no Airtable node or Airtable write path, and it does not implement a complete bidirectional replication protocol. It also contains SQL string interpolation, an incomplete conflict-resolution path, and data-flow assumptions that must be corrected and tested before use. Do not connect it to real patient or customer records.

## What this example demonstrates

- Webhook-based change-event ingestion.
- Content fingerprinting to identify unchanged payloads.
- Retrieval of a central record for comparison.
- A simple anti-loop flag.
- A configurable race-window concept and timestamp comparison.
- Routing between update, manual-review and skip actions.
- Audit logging and Slack notification concepts.

The distinction between a **demonstrated pattern** and a **working guarantee** matters. Hashes, timestamps and routing nodes alone do not provide transactional consistency, exactly-once delivery, conflict-free replication or safe recovery from partial failures.

## Architecture in the exported workflow

![Workflow Diagram](./screenshots/workflow-diagram.png)

```text
Change event (POST)
       |
       v
     Webhook
       |
       v
Hash & Metadata
       |
       v
PostgreSQL: Get Existing
       |
       v
Conflict Resolution
       |
       v
Switch: Routing
   /      |       \
update  conflict  fallback
  |       |          |
  v       +----> Audit Log
MySQL              |
propagation         v
  |              Slack alert
  v
Central update
```

This is a conceptual view of the node connections, not a claim that the current workflow correctly completes every path. In the actual export, the update branch writes PostgreSQL, then MySQL; the other Switch outputs go to the audit node, which is connected to Slack. Review the limitations below before relying on these paths.

## Nodes and responsibilities

| Node | Intended responsibility | Current implementation notes |
| --- | --- | --- |
| Webhook | Accept a source change event | POST path: `db-sync-trigger`; no authentication is configured in the export |
| Code: Hash & Metadata | Generate a payload fingerprint and metadata | Uses a small 32-bit-style rolling hash, not a cryptographic hash |
| PostgreSQL: Get Existing | Retrieve current central state | SQL interpolates `record_id`; query result/input merging needs verification |
| Code: Conflict Resolution | Decide what action should occur | Assumes a `postgresResult` field on the incoming item; the exported flow does not explicitly create it |
| Switch: Routing | Route by `action` | Has explicit update and manual-review rules plus a fallback output |
| PostgreSQL: Update Central | Update the central record | Uses interpolated SQL and UPDATE-only behavior; does not insert a missing row |
| MySQL: Propagate to Legacy | Update the legacy copy | Uses interpolated SQL and does not implement a complete insert/upsert path |
| PostgreSQL: Audit Log | Record action metadata | Connected to non-update Switch outputs; verify all outcomes are audited |
| Slack: Conflict Alert | Notify on conflict/manual review | Connected after the audit node; the sample channel ID must be replaced |

## Event contract

The Code node expects an incoming JSON item with fields similar to:

```json
{
  "record_id": "patient-001",
  "source_system": "mysql",
  "timestamp": "2026-11-24T08:30:00.000Z",
  "payload_data": {
    "name": "Example Person",
    "phone": "+10000000000"
  },
  "sync_version": 4,
  "is_loopback": false
}
```

Use synthetic data only. If adapting the example to healthcare, do not put identifiable patient information into public demos, logs, Slack messages or test payloads.

Validate the event at ingestion. At minimum, check that:

- `record_id` is a non-empty string within a defined length.
- `source_system` is in an allowlist such as `postgresql` or `mysql`.
- `timestamp` is a valid timestamp with an explicit timezone.
- `payload_data` is an object matching a versioned schema.
- `sync_version` is a non-negative integer if supplied.
- `is_loopback` is a boolean and cannot be trusted solely because a public caller set it.

## Current conflict logic

The current Code node attempts these decisions in order:

1. If `is_loopback` is true, return `skip_loop`.
2. If no existing database record is found, return `full_sync`.
3. If the incoming and stored hashes match, return `skip_unchanged`.
4. If the absolute difference between incoming and stored timestamps is under 5,000 ms, return `conflict_manual_review`.
5. Otherwise, if the incoming timestamp is newer, return `propagate_update`; if not, return `skip_outdated`.

The race-window branch sets a `winner` label based on a simple source-priority check, but it still returns `conflict_manual_review`. It does **not** automatically merge or apply the winning source's data. The five-second interval is a heuristic, not proof that two writes are concurrent.

### Hash limitations

The exported code uses a simple 32-bit rolling hash over `JSON.stringify(payload_data)`. It is suitable only as a lightweight demonstration. It can collide, and semantically identical JSON objects with different key ordering may produce different strings. For reliable change detection, define canonical serialization and use a collision-resistant digest such as SHA-256. A hash is a change-detection aid, not an integrity or authentication mechanism.

### Timestamp limitations

Last-write-wins is only as reliable as the timestamps and clock discipline behind it. Prefer source-generated event times plus server-received times, explicit timezone handling, and a documented tie-break policy. Do not assume that timestamps from separate systems are perfectly synchronized.

## Important implementation gaps

The following findings come from inspection of the checked-in `workflow.json`; they are not hypothetical production concerns.

1. **The PostgreSQL lookup result is not explicitly merged with the incoming event.** The conflict Code node reads `$input.first().json` as `incoming` and then expects `incoming.postgresResult?.[0]`. The exported PostgreSQL node is connected directly to the Code node, and no Merge or Set node constructs that property. Confirm the actual PostgreSQL node output and add an explicit merge that preserves both the webhook event and the database row.
2. **The update path is not a full synchronization path.** The central node issues `UPDATE` only. A new record classified as `full_sync` is sent to the Switch fallback/audit route; there is no insert/upsert branch.
3. **Airtable is not integrated in the export.** The README's original three-system claim is not reflected by the nodes or connections. There is no Airtable credential, read, write or trigger node.
4. **The implementation is not truly bidirectional.** The exported graph accepts one webhook event and writes from the update path to PostgreSQL and then MySQL. It does not implement independent, complete outbound/inbound adapters for both systems.
5. **SQL injection risk:** record IDs, payload values, source names, actions and reasons are interpolated into SQL strings. Use parameterized queries for every untrusted value in both PostgreSQL and MySQL nodes.
6. **The conflict policy is not fully applied.** The source-priority branch computes a winner label and requests manual review; it does not resolve the conflict or write the winning state.
7. **Audit coverage is incomplete.** The audit node is connected to the Switch's conflict and fallback outputs, but not to the update output. Successful propagation is therefore not clearly audited by this graph.
8. **Loopback metadata is not demonstrated end-to-end.** The Code node reads the flag, but the shown database writes do not demonstrate how a trusted origin marker is persisted and returned by source-side change capture.
9. **No transaction spans the two databases.** PostgreSQL can update successfully while MySQL fails. There is no outbox, durable retry queue, compensating action or reconciliation process in the export.
10. **Idempotency is not guaranteed.** The README's original claim that repeated events cannot corrupt data is stronger than the implementation supports. There is no durable event ID/unique constraint or processed-event ledger.
11. **No concurrency control is shown.** Two executions can read the same old state and then overwrite one another. Use optimistic locking, row versions or another concurrency-control strategy.
12. **Webhook security and validation are absent.** Add authentication, authorization, payload validation, rate limits and request-size limits before exposing the endpoint.

## Database setup — illustrative schema

The original README proposed a minimal PostgreSQL central table and audit table. The following is a cleaned-up development example, not a complete migration or a production healthcare schema:

```sql
CREATE TABLE IF NOT EXISTS central_patients (
    id              VARCHAR(50) PRIMARY KEY,
    payload_data    JSONB NOT NULL,
    data_hash       VARCHAR(64),
    sync_version    INTEGER NOT NULL DEFAULT 1,
    last_updated    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    source_of_truth VARCHAR(50)
);

CREATE TABLE IF NOT EXISTS sync_audit_log (
    id            BIGSERIAL PRIMARY KEY,
    record_id     VARCHAR(50) NOT NULL,
    source_system VARCHAR(50) NOT NULL,
    action_taken  VARCHAR(50) NOT NULL,
    reason        TEXT,
    event_id      VARCHAR(100),
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_sync_audit_record_created
    ON sync_audit_log (record_id, created_at DESC);
```

A corresponding MySQL development table might be:

```sql
CREATE TABLE IF NOT EXISTS legacy_patients (
    id        VARCHAR(50) PRIMARY KEY,
    name      VARCHAR(100),
    phone     VARCHAR(20),
    last_sync TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

The actual payload schema, field mapping, deletion semantics, privacy classification and retention rules must be agreed before synchronizing real data. The sample tables are not a clinical record system.

## Safe setup workflow

1. **Import inactive.** Import [workflow.json](workflow.json) into a development n8n instance. Do not enable the production webhook.
2. **Create isolated test databases.** Use synthetic records and least-privilege credentials.
3. **Parameterize SQL.** Replace every expression-interpolated SQL value with bound query parameters supported by the installed n8n PostgreSQL/MySQL nodes.
4. **Repair the data flow.** Inspect the PostgreSQL node output and explicitly merge the original event with the lookup result before conflict resolution. Add tests for both row-found and row-not-found cases.
5. **Implement insert/upsert.** Add a safe new-record path for both destinations, with uniqueness and version checks.
6. **Define source adapters.** Decide which systems can originate changes and implement each source's event capture, field mapping and outbound write path. Add Airtable only if it is genuinely required and separately configured.
7. **Choose a conflict policy.** Decide between manual review, source priority, last-write-wins or field-level merge. Document tie-breaking and deletion behavior. Do not label a conflict resolved unless the winning state is actually applied.
8. **Add durable delivery.** Use an outbox/inbox or equivalent event ledger, retries with backoff, idempotency keys and reconciliation for partial failures.
9. **Complete audit coverage.** Record accepted, rejected, skipped, conflicted, retried and successfully propagated events.
10. **Test before activation.** Execute the acceptance checklist below with synthetic data and inspect every node output.

## Suggested acceptance tests

These are recommended tests; the repository currently contains no automated test runner or fixture suite for this project.

| Scenario | Expected safe behavior |
| --- | --- |
| New record | Insert/upsert path creates it in every configured destination and records the event |
| Identical payload | No unnecessary write; record an auditable no-op if required |
| Newer update | Apply only if version/concurrency checks permit it |
| Older update | Reject or quarantine as stale; do not overwrite newer state |
| Near-simultaneous updates | Create a conflict record and follow the documented resolution policy |
| PostgreSQL source priority | Apply the policy only if the source is trusted and the conflict is actually resolved |
| Loopback event | Ignore only when the origin marker is authenticated and matches a known sync operation |
| Duplicate event | Process at most once logically, even if delivery is repeated |
| SQL metacharacters | Treat input as data through parameterized queries |
| Missing central record | Exercise an explicit insert/upsert path |
| MySQL unavailable after PostgreSQL write | Persist the event for retry/reconciliation; do not lose the update |
| Audit insert fails | Surface the failure and prevent an untraceable success state |
| Invalid timestamp/payload | Reject with a clear validation error and audit outcome |
| Airtable event | Test only after an Airtable adapter has actually been implemented |

## Security and privacy

- Never use this demo with real patient data without a formal privacy, security and regulatory review.
- Authenticate webhook senders and authorize each source system independently.
- Use parameterized SQL and least-privilege database accounts.
- Encrypt connections and secrets; keep credentials in n8n's credential store or a managed secrets service.
- Minimize sensitive fields in audit logs and Slack alerts.
- Define retention, deletion, backup and access-review policies.
- Treat source timestamps, loopback flags and event payloads as untrusted until validated.
- Do not send patient details to Slack or third-party services unless explicitly approved and appropriately protected.

## Troubleshooting

| Symptom | What to inspect |
| --- | --- |
| Existing record appears missing | Actual PostgreSQL node output and the missing merge between lookup result and incoming event |
| Conflict node always treats record as new | Whether `postgresResult[0]` is ever populated |
| SQL fails on apostrophes or special characters | Replace string interpolation with bound parameters |
| New records are not propagated | Add and route to an explicit insert/upsert path |
| Infinite sync loop | Verify trusted origin metadata is written and checked on every source adapter |
| Changes are missed | Canonical serialization, digest generation and source event capture |
| Conflicts are mislabeled | Timestamp validity, clock synchronization and documented policy |
| One database is updated but another is stale | Durable retry/outbox and reconciliation status |
| Audit history is incomplete | Ensure every terminal route, including successful updates, records an audit event |
| Slack alert fails | Bot membership, channel ID, permissions and retry handling |

## Recommended next engineering steps

Prioritize in this order:

1. Fix input validation and parameterize every SQL statement.
2. Repair the PostgreSQL result/event merge and verify the conflict algorithm with real node outputs.
3. Implement insert/upsert and complete source adapters; remove the Airtable claim unless that integration is built.
4. Add durable idempotency, optimistic concurrency and a recoverable cross-database delivery pattern.
5. Make audit logging cover every outcome and add operational monitoring.
6. Build automated tests for conflict rules, duplicate delivery, partial failure and loop prevention.
7. Only then consider a controlled pilot with non-sensitive data.

## License

This project is licensed under the MIT License. See the repository license file for the full terms.
