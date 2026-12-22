# Project 11 — Smart Contract Management & AI-Assisted Triage

![Level](https://img.shields.io/badge/Level-Intermediate-0D6EFD) ![n8n](https://img.shields.io/badge/Platform-n8n-EA4B71) ![Status](https://img.shields.io/badge/Status-Educational%20Reference-64748B)

An n8n reference workflow for receiving contracts through IMAP, uploading attachments to Google Drive, requesting structured clause extraction from an LLM, routing a preliminary risk classification to Legal, Finance, or Sales, and appending records to Google Sheets.

> **Not legal advice or automatic contract approval.** The committed workflow is a learning example. Its risk scoring is not validated, and the document-extraction path, invalid-result handling, and recording of notification outcomes are incomplete. Human legal review is required for consequential contractual decisions. Do not use it to approve or reject real agreements.

## Architecture — what the export connects

![Existing workflow diagram](screenshots/workflow-diagram.png)

```mermaid
flowchart TD
 A[IMAP email: New Contract] --> B[Google Drive upload attachment]
 B --> C[AI Contract Analysis]
 C --> D[Process Risk Assessment]
 D --> E{Risk level}
 E -->|high: 70+| F[Slack: Legal alert]
 E -->|medium: 40–69| G[Email: Finance]
 E -->|low: under 40| H[Email: Sales]
 F --> I[Append ContractsLog]
 G --> I
 H --> I
```

The three routes are mutually exclusive in the current Switch node; the destination notification happens **before** the Sheets append. A stored row therefore depends on successful completion of the selected notification branch.

## Actual node behavior

| Node | Checked-in configuration | What it does not guarantee |
|---|---|---|
| Email Trigger | IMAP inbox `INBOX`, subject `New Contract`, raw message and attachments | Filtering, attachment presence, attachment security, deduplication and sender trust are not established. |
| Save to Google Drive | Uploads binary field `attachment` to configured Drive/folder | Assumes the binary field has that exact name; does not process multiple attachments or verify document type. |
| AI Contract Analysis | GPT-4 prompt requests parties, dates, obligations, risk score and recommendation | References `$binary.attachment.data` after Drive upload; no text-extraction node or validated contract text. |
| Process Risk Assessment | `JSON.parse` model output, `overall_risk_score || 0`, route thresholds | Invalid, missing or zero-like score can fall through as low risk; no schema checks. |
| Route by Risk Level | High, medium, fallback low | Fallback can include unexpected/invalid outputs. |
| Alert Legal Team | Slack `#legal-alerts` | No proof of acknowledgement or review. |
| Notify Finance Team | Email finance inbox | No approval process or verification of the recipient's access to contract details. |
| Notify Sales Team | Email sales inbox | Claims contract was automatically approved although the graph contains no legal approval. |
| Log to Google Sheets | Appends to `ContractsLog` | Not durable transactional storage; item context after notification may differ from risk summary. |

## Critical implementation findings

### 1. Binary attachment is not extracted contract text

The AI prompt embeds `{{ $binary.attachment.data }}` after the Google Drive upload. A binary buffer or encoded file is **not a reliable plain-text contract**. The upload response may also replace the current item and remove the original binary field. There is no PDF/DOCX/text extraction, OCR fallback, page referencing, or document readability validation in the exported graph.

**Safer approach:** validate MIME type and attachment size; extract readable text with an appropriate parser; confirm text length and page coverage; preserve source-page/section references; route unreadable or encrypted files to manual review. Never represent an empty extraction as a low-risk agreement.

### 2. Missing score defaults to low risk

The Code node uses:

```js
const aiResponse = JSON.parse($input.first().json.message.content);
const riskScore = aiResponse.overall_risk_score || 0;
```

A missing score becomes `0`. No type, range, finite-number, or enum validation occurs. A malformed JSON string throws; a valid but incomplete response can be recorded as low risk and routed to Sales. Before routing, require a numeric score from 0 to 100, checked model fields, and a distinct `MANUAL_REVIEW` state when anything is uncertain.

### 3. Low-risk route makes an unsupported approval claim

The Sales email currently states: **“The contract has been automatically approved and saved to Google Drive.”** There is no human approval gate, authorized signatory check, or legally meaningful agreement state. Change this message before any production use to say that the contract was *received and preliminarily triaged*, pending legal and business approval.

### 4. IDs are timestamp-derived, not deduplication keys

The Code node generates `CONTRACT-` plus `Date.now()`. This identifier does not recognize retries or a duplicate inbound email/attachment, nor does Sheets enforce uniqueness. Use a stable ingestion ID plus attachment hash and a durable uniqueness constraint if repeated messages could create duplicate records, Drive uploads or notifications.

### 5. Data may be lost after notification

The Sheets mapping reads `$json.contract_id`, `$json.parties`, `$json.risk_score` and similar fields immediately after Slack/SMTP nodes. These nodes may return provider-specific output instead of the original summary object; downstream fields can therefore be missing or incorrect. Preserve the canonical contract record and explicitly merge provider receipts before persistence.

### 6. No durable record before external effects

Google Drive upload and Slack/email occur before the Sheets append. If an alert succeeds but Sheets fails, operators may receive the alert without a durable record. For a recoverable design, persist the incoming contract and extracted analysis *before* dispatch, then append notification receipts and human-review decisions.

## Risk routing — demonstration policy only

| Score | Exported route | Intended recipient |
|---|---|---|
| 70–100 | `high` | Legal via Slack |
| 40–69 | `medium` | Finance via SMTP |
| 0–39 | `low` | Sales via SMTP |

These ranges assume an integer score within 0–100. The implementation actually uses numeric `>=70` and `>=40`; it does not validate the model's score or establish whether these thresholds predict real contract risk. Legal applicability, jurisdiction, document completeness and business obligations require a qualified reviewer.

## Suggested normalized contract record (future design)

```json
{
  "contract_id": "DEMO-11-0001",
  "source_message_id": "test-mail-0001",
  "file_sha256": "example-hash-placeholder",
  "document_status": "TEXT_EXTRACTED",
  "analysis_status": "PENDING_HUMAN_REVIEW",
  "risk_score": null,
  "risk_level": "unknown",
  "legal_approval": "NOT_REQUESTED",
  "notification_status": "NOT_SENT",
  "drive_url": null
}
```

This is a **proposed data contract**, not output guaranteed by the workflow. Use an actual cryptographic digest and provider-supplied Drive URL in a real system. Store extracted evidence separately with access controls and document versioning.

## Suggested safer architecture (not implemented)

```mermaid
flowchart TD
 A[IMAP intake] --> B[Validate sender, attachment, type and size]
 B --> C[Persist unique contract and original file]
 C --> D[Extract readable text and evidence spans]
 D --> E{Extraction complete?}
 E -->|No| F[Durable manual-review queue]
 E -->|Yes| G[Optional AI clause extraction]
 G --> H[Validate schema and risk rules]
 H --> I[Human legal and business review]
 I --> J{Authorized decision}
 J -->|Approve| K[Record approval and approved version]
 J -->|Request changes| L[Record required revisions]
 J -->|Reject| M[Record human rejection]
 K --> N[Notify relevant teams and store receipts]
 L --> N
 M --> N
 F --> N
```

An LLM should assist with organizing and citing clauses, **not** automatically approve obligations or replace legal judgment.

## Setup — controlled test only

1. Import [`workflow.json`](workflow.json) into an isolated n8n environment and leave it inactive.
2. Set up a restricted IMAP test inbox and send a synthetic, non-confidential test document with subject `New Contract`.
3. Configure Google Drive and replace `YOUR_GOOGLE_DRIVE_ID` and `YOUR_CONTRACTS_FOLDER_ID` with test destinations.
4. Inspect actual attachment binary keys after IMAP and after upload. Do not assume `attachment` survives all nodes.
5. Implement/verify a file-type-specific text extraction stage before model analysis.
6. Configure an approved OpenAI model and test schema and score validation, including missing/invalid fields.
7. Create a `ContractsLog` sheet with columns `contract_id`, `file_name`, `received_at`, `parties`, `effective_date`, `expiration_date`, `risk_score`, `risk_level`, `recommended_action`, `route_to`, `drive_url`, `processed_at`.
8. Replace `YOUR_GOOGLE_SHEET_ID`; use private test Slack/SMTP destinations.
9. Remove the automatic-approval statement from the Sales email before any live use.
10. Test each branch, failure path, and recorded row; do not connect production legal documents until safeguards are complete.

## Test matrix — objectives, not executed results

| Scenario | Safe expected handling |
|---|---|
| Email has no attachment | Mark invalid and queue for review; no AI risk score. |
| PDF/DOCX binary is unreadable | No low-risk default; request human review. |
| Multiple attachments | Define and test per-file identity and traceability. |
| AI response malformed or score absent | Fail closed to review. |
| Risk score -1, 0, 39, 40, 69, 70, 101 | Validate range and verify boundary routing. |
| Contract re-sent or workflow retried | Do not duplicate records and notifications. |
| Slack succeeds but Sheets append fails | Reconcile alert receipt without resending blindly. |
| Provider output replaces contract object | Log still contains validated original fields. |
| Low-risk route | Never claim legal approval without authorized reviewer decision. |
| Contract contains prompt-injection text | Treat clauses as untrusted data, not instructions. |

## Security, confidentiality and operational controls

Contracts can contain confidential pricing, personal information, trade secrets, and privileged material. Use least-privilege Drive/Sheets/Slack access, restricted review channels, encryption and retention policies, organization-approved processing providers, and explicit access controls over n8n execution histories. Do not publish contracts, keys or real contract excerpts in issues or test fixtures. Verify applicable document-handling and legal requirements before deployment.

## Troubleshooting

| Symptom | Check |
|---|---|
| Drive upload fails | IMAP binary field name, size, file type, Drive ID/folder permissions. |
| AI sees no contract text | Missing extraction stage, binary field lost after upload, encrypted file. |
| Every unreadable contract is marked low risk | `overall_risk_score || 0` fallback. |
| Sheet row lacks contract fields | Data item replaced by Slack or SMTP result. |
| Duplicate contract IDs or alerts | No stable source-message/attachment idempotency. |
| Sales receives approval notice | Template incorrectly says `automatically approved`; replace with triage-only language. |

## Project files

- [workflow.json](workflow.json) — original n8n workflow export, not modified.
- [screenshots/workflow-diagram.png](screenshots/workflow-diagram.png) — original workflow illustration.

**Documentation-only update.** No contracts, workflows, external credentials, or real notifications were changed or executed.

## License

Check the root repository license and permissions before distribution or commercial reuse. This README does not establish an additional license.
