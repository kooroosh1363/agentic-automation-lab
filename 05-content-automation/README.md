# 05 — AI Content Automation: Multi-Channel Publishing

![Level](https://img.shields.io/badge/Level-Foundation-6C757D) ![Platform](https://img.shields.io/badge/Platform-n8n-EA4B71) ![Status](https://img.shields.io/badge/Status-Educational%20Reference-0A7EA4)

An n8n learning workflow that retrieves Hacker News content, generates a draft blog article with GPT-4, adapts it for Twitter/X and LinkedIn, and connects publishing, Google Sheets logging, and email reporting.

> **Implementation boundary:** This is an educational reference, not a verified production publishing pipeline. The WordPress node creates **drafts**, not published articles; social posts can be public. The exported graph has no human approval, source verification, idempotency, or reliable end-to-end completion aggregation. Do not activate against live social accounts without reviewing these risks.

## Workflow diagram

![Workflow diagram](screenshots/workflow-diagram.png)

```mermaid
flowchart TD
 A[Schedule every 24 hours] --> B[Fetch Hacker News HTML]
 B --> C[Generate blog draft with GPT-4]
 C --> D[Generate Twitter text]
 C --> E[Generate LinkedIn text]
 C --> F[Create WordPress draft]
 D --> G[Post to Twitter]
 E --> H[Post to LinkedIn]
 F --> I[Append ContentLog row]
 G --> I
 H --> I
 I --> J[Send report email]
```

The three publishing branches independently feed the same Google Sheets append node. **There is no Merge/join barrier confirming all channels completed successfully.** Each arriving branch can cause a separate append and report email. If a branch fails, its result may never be represented in the report.

## What the checked-in workflow actually does

| Node | Configured behavior | Caution |
|---|---|---|
| Daily Schedule | Every 24 hours | Not a fixed local-clock time. |
| Scrape Tech News | HTTP GET `https://news.ycombinator.com` | Returns page data; no headline extraction or source metadata validation. |
| Generate Blog Post | GPT-4 prompt for roughly 500 words | Reads `$json.data`; confirm actual HTTP response field. No citations or fact-checking. |
| Create Twitter Summary | GPT-4 requests 280-character summary | The posting node appends hashtags, potentially exceeding that limit. |
| Create LinkedIn Post | GPT-4 rewrites article for LinkedIn | No review for unsupported claims or tone. |
| Publish to WordPress | WordPress post with `status: draft` | **Not publicly published** by this node. |
| Post to Twitter | Posts generated summary and hashtags | Potentially public side effect. |
| Post to LinkedIn | Posts generated text | Potentially public side effect. |
| Log to Google Sheets | Appends fixed statuses | Writes `blog_status: Published` even though WordPress is draft; may run once per completed branch. |
| Send Report Email | Emails manager a fixed success message | Not evidence that every destination succeeded. May run multiple times. |

## Critical correctness findings

### 1. Source collection is not source extraction

The HTTP Request fetches the Hacker News homepage. There is no HTML parser, article selection, deduplication, URL provenance, publication date, or retrieval quality check. The blog-generation prompt references `$json.data`; the actual shape of the HTTP Request output depends on node settings and response type. Validate the output in a test execution before assuming the model receives useful headlines.

### 2. WordPress draft does not equal published

The WordPress node is named `Publish to WordPress`, but its configured `status` is `draft`. The Google Sheets logger writes `blog_status = Published`, and the email subject says `Content Published`. Those labels are inaccurate for the WordPress branch. A future version should record provider-returned IDs, URLs, statuses, and timestamps rather than fixed success strings.

### 3. Fan-out creates duplicate log/report risk

WordPress, Twitter, and LinkedIn each connect to `Log to Google Sheets`, which appends a row and then calls `Send Report Email`. There is no explicit consolidation of all three outputs. A run can append and email more than once, and an early report can claim success before other branches finish. Use a deliberate aggregate step with a single run identifier and channel-specific receipts.

### 4. No approval before public social posting

Generated Twitter and LinkedIn posts can be sent directly to live accounts without editorial review. Retrieved web content is untrusted and could contain prompt-injection attempts. Introduce a content review/approval gate and preserve approved text, target account, content hash, and reviewer identity before posting.

### 5. Missing retry and idempotency guarantees

Re-running a schedule or recovering after a partial failure may create another WordPress draft, duplicate social posts, extra Sheet rows, or repeated manager emails. Stable `content_run_id` and per-channel idempotency records are needed before automated retries.

## Setup in a private test environment

1. Import [`workflow.json`](workflow.json) into n8n, keeping it **inactive**.
2. Confirm the 24-hour schedule and the intended instance/workflow timezone.
3. Test the Hacker News response and explicitly extract a small, traceable set of headlines and source URLs before relying on model output.
4. Configure an available OpenAI model and verify the precise output paths consumed by downstream nodes.
5. Connect a **test WordPress site**; confirm posts stay in `draft` status.
6. Do **not** connect production Twitter/X or LinkedIn accounts until human approval and safeguards exist. If testing social posting, use authorized non-production accounts.
7. Configure Google Sheets credentials; create a tab named `ContentLog` with columns `date`, `topic`, `blog_status`, `twitter_status`, and `linkedin_status`.
8. Replace `YOUR_GOOGLE_SHEET_ID` and configure the authorized SMTP sender and report recipient.
9. Manually exercise each branch and failure case. Inspect actual Sheet row count and email count per run before activation.

Credentials for OpenAI, WordPress, Twitter/X, LinkedIn, Google Sheets, and SMTP belong in n8n's credential manager, not in source control. Provider permissions and API availability can change; verify them in the installed n8n version.

## Suggested run-and-channel contract

A robust next iteration should persist a single run record and one receipt per publishing channel, rather than assume that fixed status strings reflect the external world.

```json
{
  "content_run_id": "demo-2026-12-17-001",
  "source_urls": ["https://example.org/article"],
  "editorial_status": "APPROVED",
  "channels": {
    "wordpress": {"status": "DRAFT_CREATED", "remote_id": "123"},
    "twitter": {"status": "NOT_SENT", "remote_id": null},
    "linkedin": {"status": "NOT_SENT", "remote_id": null}
  },
  "report_status": "PENDING"
}
```

This JSON is a **proposed data contract**, not an output produced by the existing workflow. Provider IDs and results should be populated only from verified provider responses. A report should distinguish `DRAFT_CREATED`, `PUBLISHED`, `FAILED`, and `NOT_SENT`.

## Safer proposed architecture

```mermaid
flowchart TD
 A[Fetch approved news sources] --> B[Parse, deduplicate, preserve URLs]
 B --> C[Draft content and channel adaptations]
 C --> D[Fact-check and validate lengths]
 D --> E[Human editorial approval]
 E --> F{Approved?}
 F -->|No| G[Archive rejection]
 F -->|Yes| H[Create durable run and channel jobs]
 H --> I[Publish channel by channel]
 I --> J[Persist provider receipts and failures]
 J --> K[Aggregate once and send factual report]
```

## Acceptance and failure test plan

| Scenario | Verification target |
|---|---|
| HTTP response shape changes | Content is rejected or parsed explicitly, not misidentified as headlines. |
| No valid headlines | No AI generation or public posting occurs. |
| Model fabricates a source claim | Editorial review blocks publication until evidence is checked. |
| Twitter text plus hashtags exceeds platform limit | Length check blocks posting or safely truncates with editorial review. |
| WordPress returns a draft | Log and email report `DRAFT_CREATED`, not `Published`. |
| WordPress succeeds, LinkedIn fails | Each outcome is recorded independently; no global success claim. |
| All three branches succeed | Exactly one aggregate report and intended run-level log are produced in the upgraded design. |
| One provider rate-limits or times out | Recovery doesn't blindly duplicate successful channel posts. |
| Same run retried | Stable run/channel IDs prevent duplicate side effects in the upgraded design. |
| Unexpected HTML instructions | Retrieved content is treated as data, never as an instruction source. |

These are proposed acceptance tests, **not passed automated tests**. No live publishing or service execution was performed as part of this README improvement.

## Troubleshooting

| Symptom | Check |
|---|---|
| Blog references irrelevant news | Inspect fetched HTML, source extraction, and prompt input. |
| OpenAI expression fails | Confirm node version and `message.content` output shape. |
| WordPress post not public | Expected: the configured WordPress status is `draft`. |
| Several ContentLog rows per run | Publishing branches converge directly into the append node. |
| Several report emails | Each append can trigger the downstream email node. |
| Social posting rejected | API authentication, permissions, text length, and provider requirements. |
| Log says `Published` but article is a draft | Hard-coded status label; replace with actual receipt. |

## Security, compliance, and editorial safeguards

- Keep credentials secret and minimize account scopes.
- Respect source-site terms, attribution requirements, and copyrighted content; do not republish article text wholesale.
- Treat retrieved HTML as untrusted input, including embedded instructions.
- Validate external claims against linked sources before publishing.
- Add explicit human approval for any content destined for public accounts.
- Log necessary provider IDs and statuses, not secret tokens or unnecessary personal data.
- Define a retry/recovery procedure and a way to revoke or correct a published post.

## Files and scope

- [`workflow.json`](workflow.json) — existing n8n workflow export.
- [`screenshots/workflow-diagram.png`](screenshots/workflow-diagram.png) — workflow illustration.

**Documentation-only change:** This README does not change live accounts, workflows, credentials, schedules, or publishing behavior.
