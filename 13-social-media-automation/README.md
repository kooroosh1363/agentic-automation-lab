# Project 13 — AI Social Media Content & Analytics Automation

![Level](https://img.shields.io/badge/Level-Intermediate-0D6EFD) ![n8n](https://img.shields.io/badge/Platform-n8n-EA4B71) ![Status](https://img.shields.io/badge/Status-Educational%20Reference-64748B)

An educational n8n workflow demonstrating scheduled trend retrieval, AI-generated platform-specific copy, a Google Sheets content calendar, email review requests, a generic social-post HTTP request, and AI-assisted analytics reporting.

> **Not ready for unattended publishing.** The checked-in workflow **does not enforce human approval**: its publishing node runs directly after sending the review-request email. The publisher and trend/analytics endpoints are placeholders. Do not connect live social credentials or activate the publishing branch before implementing and testing the safeguards described here.

## Contents

- [Current architecture](#current-architecture)
- [Implementation inventory](#implementation-inventory)
- [Critical audit findings](#critical-audit-findings)
- [Configuration and controlled testing](#configuration-and-controlled-testing)
- [Proposed content and publishing contract](#proposed-content-and-publishing-contract)
- [Safer architecture](#safer-architecture)
- [Verification matrix](#verification-matrix)
- [Operations and troubleshooting](#operations-and-troubleshooting)
- [Security and editorial safeguards](#security-and-editorial-safeguards)
- [Release checklist](#release-checklist)

## Current architecture

![Workflow diagram](screenshots/workflow-diagram.png)

### Scheduled content path

~~~mermaid
flowchart TD
 A[Monday 09:00 schedule] --> B[GET placeholder trends API]
 B --> C[GPT-4 content generator]
 C --> D[Format three platform posts]
 D --> E[Append ContentCalendar rows]
 E --> F[Send approval-request email]
 F --> G[POST to generic publishing endpoint]
~~~

**There is no approval callback, wait-for-approval node, approval decision check, or confirmed scheduling service** between the email and publishing HTTP node.

### Analytics path

~~~mermaid
flowchart TD
 A[Every day 10:00] --> B[GET placeholder social analytics API]
 B --> C[GPT-4 insights]
 C --> D[Email report marked Weekly]
~~~

The analytics cron is daily while the email subject calls the output weekly. No explicit seven-day period filter or reproducible KPI aggregation is implemented.

## Implementation inventory

| Node | Exported behavior | Qualification |
|---|---|---|
| Weekly Content Schedule | Cron `0 9 * * 1` | Monday 09:00 in the effective workflow timezone. |
| Fetch Industry Trends | GET `https://api.example.com/trends/industry` | Placeholder, no real trend provider configured. |
| AI Content Generator | GPT-4 asks for LinkedIn, Twitter/X, Instagram copy, image idea, recommended posting times | Prompted JSON is not a validated schema or fact-check. |
| Format Posts | Calls `JSON.parse` and produces three items | Assumes all model fields exist with correct types. |
| Save to Content Calendar | Appends to `ContentCalendar` | No uniqueness key, revision history or transactional approval state. |
| Send for Approval | Emails marketing manager | Sending the email is **not approval**; body repeats `$json.content` three times. |
| Publish to Social Media | HTTP POST to constructed `api.<platform>.com/v1/posts` URL | Generic URL and token placeholder; no platform-specific API contracts. |
| Daily Analytics Schedule | Cron `0 10 * * *` | Daily, not weekly. |
| Fetch Social Analytics | GET `https://api.example.com/analytics/social` | Placeholder, no verified metrics data. |
| AI Analytics Insights | GPT-4 asks for engagement and recommendations | Model output is not a deterministic metric calculation. |
| Send Weekly Report | Parses model output into an email | Runs after each daily trigger; array and JSON fields are not validated. |

## Critical audit findings

### 1. Approval email does not gate publishing

The graph connects `Send for Approval → Publish to Social Media` unconditionally. Replying "APPROVED" to the email has no effect because there is no inbound approval listener or decision validation. The publish request may execute before a manager reads the email.

**Required design change:** create a durable `PENDING_APPROVAL` state, notify reviewers, validate the reviewer's identity and the exact immutable draft, and publish only after an explicit `APPROVED` decision. A rejected, expired or edited draft must never enter the publishing route without reapproval.

### 2. The approval email shows the same item in all three sections

`Format Posts` outputs **three independent items**. The email references `$json.content` in the LinkedIn, Twitter and Instagram blocks without selecting the relevant platform item. The same post text can therefore appear in all three sections of an email, and the email node may run once per item. Aggregate the three drafts into a single review package with separate platform fields and a stable content batch ID.

### 3. Publisher uses an invented generic URL

The expression `https://api.{{ $json.platform.toLowerCase() }}.com/v1/posts` is not a working universal LinkedIn, X or Instagram publishing API. Each provider has different authentication, media requirements, endpoint paths, scopes, rate limits, response shapes and scheduling capabilities. The bearer token is currently a literal placeholder in the exported node.

Additionally, the input to Publish is the output from `Send for Approval`; SMTP nodes may replace the current item. As a result, `$json.platform`, `$json.content` and `$json.best_time` may be absent when building the HTTP request. Preserve the approved draft and provider configuration explicitly.

### 4. No reliable scheduling or publication receipts

The node sends `scheduled_time` in a generic POST body, but there is no evidence that the target provider supports scheduling with that field or that the requested time is normalized with a timezone. The export does not persist provider post IDs, accepted status, actual publish time, failures or retry attempts. A successful HTTP request alone should not be described as a confirmed published post.

### 5. The content calendar tracks intention, not outcome

The Sheets append sets `status: pending_approval` before email and publishing. No later update to `approved`, `scheduled`, `published` or `failed` is connected. A later rerun may append duplicate rows and can repeat external posting. Use stable IDs, a version/content hash, transactional state transitions and per-channel idempotency/reconciliation.

### 6. Model and source data are untrusted

The content generator parses `message.content` without schema validation. Missing `best_posting_times` or an unexpected JSON shape can cause Code-node errors. A malformed trend feed could propagate unsupported claims, copyrighted text or prompt-injection instructions into public content. Independently verify facts and attribution; check length limits, platform formatting and acceptable imagery before approval.

### 7. Report frequency and engagement metrics are misleading

`Daily Analytics Schedule` runs every day at 10:00, yet the email labels itself "Weekly Social Media Performance Report". The analytics model receives the raw HTTP output and is asked to provide an engagement rate without deterministic numerator, denominator, date window, timezone or per-platform metric definitions. Validate metrics and calculate rates in code from trusted counts before asking AI for optional narrative interpretation.

## Configuration and controlled testing

1. Import [workflow.json](workflow.json) into an isolated n8n instance; leave it **inactive**.
2. Confirm that the Monday 09:00 and daily 10:00 cron schedules align with your workflow timezone.
3. Replace the two `api.example.com` sources with authorized test feeds; verify response schemas and usage terms.
4. Configure an available AI model and check the actual structured response path. Validate content fields and posting-time values.
5. Create a Google Sheet with a `ContentCalendar` tab and headers: `platform`, `content`, `image_idea`, `best_time`, `status`, `created_at`. Replace `YOUR_GOOGLE_SHEET_ID`.
6. Configure a restricted SMTP test mailbox and review the three generated post items separately.
7. **Disable or disconnect Publish to Social Media** while testing the approval email. Do not use real platform tokens.
8. Implement approval capture, verified reviewer identity, explicit approved payload, and version/hash binding before testing any publishing path.
9. Use authorized sandbox/test integrations for each actual platform API, not a shared invented URL.
10. Test analytics against known synthetic counts and verify that reporting frequency matches its title.

Credentials must remain in n8n's credential store or an approved secret manager. Never paste real tokens into workflow JSON or commit them to the repository.

## Proposed content and publishing contract

A future system should persist one review batch and independently track each platform's delivery:

~~~json
{
  "batch_id": "DEMO-13-2026-W52",
  "source_ids": ["trend-demo-1"],
  "review_status": "PENDING_APPROVAL",
  "approved_by": null,
  "approved_at": null,
  "draft_version": 1,
  "posts": [
    {
      "post_id": "DEMO-13-LINKEDIN",
      "platform": "linkedin",
      "content": "Synthetic example copy.",
      "content_hash": "EXAMPLE_HASH_NOT_REAL",
      "scheduled_at": null,
      "publish_status": "NOT_SENT",
      "provider_post_id": null
    }
  ]
}
~~~

All values above are synthetic. This contract is **proposed**, not produced by the existing workflow. An actual content hash should be computed from the canonical approved payload, and review authority must come from an authenticated identity provider.

## Safer architecture

~~~mermaid
flowchart TD
 A[Authorized trend sources] --> B[Normalize and preserve provenance]
 B --> C[AI drafts with strict schema]
 C --> D[Fact and platform policy checks]
 D --> E[Persist versioned drafts]
 E --> F[Notify reviewer]
 F --> G{Authenticated exact-draft decision}
 G -->|Rejected or expired| H[Persist no-send state]
 G -->|Approved| I[Queue per-platform publish jobs]
 I --> J[Execute official platform integration]
 J --> K[Store provider receipts and reconciliation]
 K --> L[Aggregate metrics in fixed time window]
 L --> M[AI narrative from validated metrics]
 M --> N[One period-accurate report]
~~~

Review, scheduling, publishing, and reporting are **separate stateful operations**, not a single uninterrupted chain of nodes.

## Verification matrix

| Scenario | Expected outcome after hardening |
|---|---|
| Approval email sent, manager does not respond | No publishing; remains pending or expires. |
| Reviewer rejects draft | Permanent no-send state for that version. |
| Draft edited after approval | Existing approval invalidated; new review required. |
| Three draft items | One clear review package with platform-specific content. |
| SMTP response omits platform fields | Published request still uses persisted approved post, not SMTP output. |
| Provider rejects or rate-limits post | Durable error and safe retry, without duplicating successful posts. |
| Same schedule rerun | No duplicate calendar rows or provider posts. |
| Invalid AI JSON or missing posting time | Manual/content review, no publishing. |
| Misleading source text or prompt injection | Treat source as data and require editorial verification. |
| Daily analytics run | Report correctly says daily unless weekly aggregation is implemented. |
| Zero impressions/reach | Engagement calculation reports unavailable, not infinite or invented values. |

These are **test objectives**, not passed results. No live publishing or service execution was performed as part of this documentation update.

## Operations and troubleshooting

| Symptom | Investigation |
|---|---|
| Approval email triggers publish immediately | Expected from current graph: there is no approval gate. Disconnect publishing. |
| Repeated content in three email sections | Each item uses the same `$json.content` expression. |
| Publishing URL is invalid | Platform-specific endpoint is not configured. |
| Publishing expression cannot read platform | SMTP output changed the item context. |
| Calendar shows only pending items | There is no status update after the append. |
| Generated post fails on parse | Validate model JSON and required fields. |
| Analytics email arrives daily | Daily cron `0 10 * * *` contradicts "Weekly" title. |
| Engagement percentage is inconsistent | Missing deterministic per-platform KPI definitions. |

## Security and editorial safeguards

- Treat trend APIs and retrieved text as untrusted, including possible prompt-injection content.
- Verify claims, source attribution, copyright permissions, brand tone, and platform terms before approval.
- Use limited-permission provider credentials, private reviewer channels, and explicit role permissions.
- Persist audit trails for draft versions, reviewers, decisions, scheduled jobs and provider receipts.
- Protect customer data, analytics tokens and n8n execution logs; use appropriate retention.
- Provide an operator-controlled pause/kill switch and a process to correct or remove bad posts.

## Release checklist

- [ ] Real trend and analytics APIs configured and tested.
- [ ] AI response schema, claim checks and per-platform length limits validated.
- [ ] Draft packages uniquely identified and stored durably.
- [ ] Authenticated reviewer confirms exact draft; no automatic publishing.
- [ ] Platform-specific official publishing adapters and scopes configured.
- [ ] Scheduling timezone and delayed execution implemented and verified.
- [ ] Publication receipts, failures, deduplication and recovery persisted.
- [ ] Content calendar updated from actual provider outcomes.
- [ ] Weekly/daily reporting reconciled with deterministic metric definitions.
- [ ] Integration and failure-injection tests completed before any live activation.

## Project files

- [workflow.json](workflow.json) — existing workflow export (unchanged).
- [screenshots/workflow-diagram.png](screenshots/workflow-diagram.png) — existing diagram.

**Change scope:** Documentation only. No workflow, credentials, social account, scheduled post or public content was changed.
