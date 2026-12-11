# n8n Custom Trigger: Bale / Eitaa (Long Polling)

![Project](https://img.shields.io/badge/Project-45%20of%2050-6F42C1)
![Platform](https://img.shields.io/badge/Platform-n8n-EA4B71)
![Language](https://img.shields.io/badge/Language-TypeScript-3178C6)
![License](https://img.shields.io/badge/License-MIT-2EA44F)

A polling trigger node for receiving bot updates from Bale or Eitaa and starting n8n workflow executions. The node uses a Telegram-style Bot API request shape and exposes a single credential type with a platform selector and a password-masked bot token.

**Project 45** in the n8n Enterprise practice series.

> **Implementation status:** This README describes the checked-in TypeScript source and package metadata. The repository does not currently include automated tests or evidence of a production deployment. API compatibility, polling behavior, and credential setup must be verified against the specific Bale/Eitaa bot API and n8n version before operational use.

## Contents

- [Overview](#overview)
- [Architecture and polling lifecycle](#architecture-and-polling-lifecycle)
- [Repository structure](#repository-structure)
- [Requirements](#requirements)
- [Build](#build)
- [Install in n8n](#install-in-n8n)
- [Create and configure bot credentials](#create-and-configure-bot-credentials)
- [Node configuration](#node-configuration)
- [Output schema](#output-schema)
- [Filtering and update-offset behavior](#filtering-and-update-offset-behavior)
- [Error behavior](#error-behavior)
- [Example workflow](#example-workflow)
- [Verification checklist](#verification-checklist)
- [Troubleshooting](#troubleshooting)
- [Security and privacy](#security-and-privacy)
- [Known limitations](#known-limitations)
- [Production readiness checklist](#production-readiness-checklist)
- [Roadmap](#roadmap)

## Overview

The **Bale / Eitaa Trigger** is an n8n polling trigger. Its node description sets `polling: true` and implements the `poll()` method. During polling, it:

1. Reads the selected platform and bot token from the `baleEitaaBot` credential.
2. Selects a platform-specific API base URL.
3. Reads the last stored update ID from node static data.
4. Sends a `POST` request to `getUpdates`.
5. Filters returned updates according to the selected event filter.
6. Emits normalized n8n items containing a small set of convenient fields plus the original update under `raw`.

The node currently supports two update categories: `message` and `callback_query`.

## Architecture and polling lifecycle

```mermaid
flowchart TD
    A[n8n polling scheduler] --> B[Trigger poll method]
    B --> C[Read platform and bot token]
    C --> D[Build platform API URL]
    D --> E[Read node static lastUpdateId]
    E --> F[POST getUpdates with offset and timeout]
    F --> G{Response has updates?}
    G -->|No| H[Return null]
    G -->|Yes| I[Store maximum update_id]
    I --> J{Apply event filter}
    J -->|Message| K[Normalize message update]
    J -->|Callback| L[Normalize callback query]
    J -->|Filtered out| M[Skip update]
    K --> N[Emit n8n items]
    L --> N
    M --> O{Any items remain?}
    O -->|No| H
    O -->|Yes| N
    F -. selected errors .-> P[Return null]
    F -. other errors .-> Q[Throw error]
```

### API base URLs in the current source

| Credential platform | Base URL assembled by the node |
|---|---|
| Bale | `https://tapi.bale.ai/bot<TOKEN>` |
| Eitaa | `https://eitaayar.ir/api/<TOKEN>` |

The implementation appends `/getUpdates` to the selected base URL. These are literal values in the source; confirm current official API documentation and bot-provider requirements before using them. The credential's documentation link points to the Bale developer documentation.

### Poll request

The current source sends a JSON POST body with:

```json
{
  "offset": "<lastUpdateId + 1>",
  "timeout": 25,
  "allowed_updates": ["message", "callback_query"]
}
```

The offset is a numeric value at runtime. The example above uses a string placeholder only to illustrate the expression; it is not a literal request body.

## Repository structure

```text
45-custom-trigger-bale/
├── credentials/
│   └── BaleEitaaBot.credentials.ts
├── nodes/
│   └── BaleEitaaTrigger/
│       ├── BaleEitaaTrigger.node.ts
│       └── baleeitaa.svg
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── tsconfig.json
└── README.md
```

The package metadata registers the compiled node and credential entry points under `dist/`. The build script compiles TypeScript and copies the SVG icon into the compiled node directory.

## Requirements

- Node.js and npm versions compatible with the package's TypeScript and n8n dependencies.
- A self-hosted n8n instance that supports the polling-trigger interfaces used by this node.
- A bot token issued by the relevant Bale or Eitaa bot-management service.
- Outbound network access from the n8n runtime to the selected bot API host.
- A compatible API implementation for the `getUpdates` method and the update fields consumed by this node.

The package declares `n8n-workflow` and `n8n-core` using wildcard dependency versions. Pin and test a supported n8n dependency matrix before distributing the package; do not assume compatibility with every n8n release.

## Build

Run these commands from the project directory:

```bash
cd 45-custom-trigger-bale
npm ci
npm run build
```

The build script runs the TypeScript compiler and copies `baleeitaa.svg` into `dist/nodes/BaleEitaaTrigger/`.

For development-time compilation:

```bash
npm run dev
```

The watch command recompiles TypeScript when source files change. It does not automatically restart n8n or reload an already installed node.

## Install in n8n

Use the installation approach supported by your n8n deployment and version. Build the package before loading it.

### Option A — custom extensions directory

Set `N8N_CUSTOM_EXTENSIONS` to the absolute path of this package in the environment that launches n8n, then restart n8n.

**PowerShell**
```powershell
$env:N8N_CUSTOM_EXTENSIONS = "C:\path\to\agentic-automation-lab\45-custom-trigger-bale"
npm run build
# Start or restart n8n from this PowerShell session.
```

**Linux/macOS**
```bash
export N8N_CUSTOM_EXTENSIONS="/absolute/path/to/45-custom-trigger-bale"
npm run build
# Start or restart n8n from this shell.
```

### Option B — local package installation

For a user-managed n8n installation, one possible layout is:

```bash
npm run build
mkdir -p ~/.n8n/nodes
cd ~/.n8n/nodes
npm install /absolute/path/to/45-custom-trigger-bale
```

Restart n8n and inspect startup logs if the node is not visible. In Docker or another container runtime, the package must be installed or mounted inside the n8n runtime environment; a host-only path is not sufficient.

## Create and configure bot credentials

### Bale

Use the current Bale bot-management process and official documentation to create a bot and obtain its token. The exact bot-creation flow may change; verify it with Bale before onboarding users.

### Eitaa

Use Eitaa's current official bot-management process to create a bot and obtain its token. Confirm the API base URL and token format for the account before configuring the node.

### Add the credential in n8n

1. Open **Credentials** and create **Bale / Eitaa Bot**.
2. Select **Bale** or **Eitaa** in the Platform field.
3. Paste the bot token into **Bot Token**.
4. Save the credential and select it in the trigger node.

The token field is configured as a password field in the credential definition. Do not paste real tokens into workflow notes, screenshots, issue reports, or source files.

## Node configuration

The node currently exposes one parameter:

| Parameter | Options | Default | Behavior |
|---|---|---|---|
| Event Filter | All Events, Messages Only, Callback Queries Only | All Events | Selects which returned update objects are emitted |

Platform and token are configured in the credential, not as node parameters.

## Output schema

Each emitted update is wrapped as an n8n item with this JSON structure:

```json
{
  "updateId": 12345,
  "eventType": "message",
  "chatId": 67890,
  "text": "Hello",
  "raw": {
    "update_id": 12345,
    "message": {
      "chat": { "id": 67890 },
      "text": "Hello"
    }
  }
}
```

| Field | Description |
|---|---|
| `updateId` | Original update's `update_id` |
| `eventType` | `message` when a message object exists; otherwise `callback_query` |
| `chatId` | Chat ID derived from the message or callback query's message |
| `text` | Message text, or callback query data; empty string when neither is available |
| `raw` | Full original update object returned by the API |

The `raw` property can contain additional user and chat data. Treat it as potentially sensitive.

## Filtering and update-offset behavior

The source reads `lastUpdateId` from `getWorkflowStaticData('node')` and sends `offset = lastUpdateId + 1`. When a non-empty result array is received, it calculates the maximum `update_id` and stores it before applying the event filter.

This ordering has an important consequence:

- If the API returns updates that do not match the selected Event Filter, their IDs are still included in the stored maximum.
- Those filtered-out updates will therefore not be fetched again on the next poll.
- The node does not implement a separate per-event acknowledgement queue or replay mechanism.

The offset design is intended to move polling forward, but it is **not an exactly-once delivery guarantee**. Confirm n8n static-data persistence behavior and failure/restart scenarios in the target deployment.

## Error behavior

The current `poll()` implementation handles errors as follows:

| Error condition | Current behavior |
|---|---|
| `ETIMEDOUT` | Returns `null` |
| `ECONNRESET` | Returns `null` |
| `ECONNABORTED` | Returns `null` |
| HTTP status `409` | Returns `null` |
| Other errors | Rethrows the error |

Returning `null` means the current poll produces no items. It does not itself retry the request inside the same `poll()` call.

**HTTP 409 deserves attention:** the source currently suppresses this status without recording a warning or explaining the conflict. If another process is polling with the same bot token, the conflict may indicate competing pollers. Do not treat a 409 as proof of a harmless timeout; investigate the provider response and ensure only the intended polling consumer is active.

## Example workflow

A basic command-routing workflow can be structured as follows:

```text
Bale / Eitaa Trigger
    |
    v
IF: eventType equals "message"
    |
    v
Switch: text
    ├── /start   -> Send welcome response
    ├── /help    -> Send help information
    └── default  -> Route to support or fallback handler
```

To send a response, use an HTTP Request node configured for the selected platform's documented send-message endpoint. Keep the bot token in n8n credentials or a secure credential reference; do not embed a real token in the URL saved in a shared workflow export.

## Verification checklist

The repository does not currently include a dedicated automated test suite. Use this checklist as a test plan; do not mark an item complete until it has been executed and evidence recorded.

- [ ] Clean install succeeds with `npm ci`.
- [ ] `npm run build` succeeds and the SVG is present under `dist/`.
- [ ] The node and credential load in the target n8n version.
- [ ] Bale credentials authenticate against the current Bale API host.
- [ ] Eitaa credentials authenticate against the current Eitaa API host.
- [ ] A message update is normalized with the expected chat ID and text.
- [ ] A callback query update is normalized with the expected chat ID and callback data.
- [ ] Each Event Filter emits only the intended update categories.
- [ ] Filtered-out update IDs behave as documented and are not unexpectedly lost for the intended use case.
- [ ] Empty result arrays return no items.
- [ ] Timeout and connection-reset behavior is observed in a controlled test.
- [ ] HTTP 409 is visible to operators through a deliberate diagnostic strategy.
- [ ] Restart and static-data persistence behavior is tested.
- [ ] Two concurrent pollers using the same token are prevented or detected.
- [ ] Raw update data is handled in accordance with the workflow's privacy requirements.

Record the n8n version, platform, test date, and observed result for each test.

## Troubleshooting

| Symptom | What to check |
|---|---|
| No workflow executions | Confirm the workflow is active, the credential platform/token is correct, and the n8n host can reach the API |
| Bale works but Eitaa does not | Reconfirm Eitaa's current API base URL, token format, and response compatibility |
| Updates are missing | Check Event Filter behavior and whether the offset advanced past filtered updates |
| Duplicate or skipped updates after restart | Inspect node static data persistence and test offset behavior against the provider |
| HTTP 409 | Check for another active poller using the same bot token; inspect provider response details |
| Timeouts appear | Some long-polling timeouts may be expected, but confirm whether the provider closes the request normally |
| Node is not visible | Rebuild, verify the custom extension path, restart n8n, and inspect startup logs |
| Build fails | Check Node/npm compatibility, lockfile consistency, and the n8n/TypeScript dependency versions |

## Security and privacy

- Store bot tokens only in n8n credentials. Never commit tokens or include them in example workflow exports.
- Restrict who can view or edit the credential and workflows that use it.
- The output includes the complete raw update. Minimize downstream logging and retention when messages may contain personal or confidential information.
- Avoid sending raw updates to third-party services unless the data-sharing purpose and permissions are understood.
- Restrict outbound network access to the intended API hosts where practical.
- Rotate and revoke tokens promptly if they are exposed.
- A token embedded in a request URL by the provider's Bot API convention may appear in diagnostic URLs; ensure HTTP request logs and error reports do not expose it.

## Known limitations

1. No automated unit or integration tests are included in this project.
2. The implementation only requests `message` and `callback_query` update types.
3. The implementation uses fixed API base URLs and a fixed long-poll timeout value of 25 seconds.
4. It does not expose configurable polling timeout, batch size, or allowed update types.
5. The stored offset is advanced before Event Filter processing; filtered updates are consumed.
6. Exactly-once delivery, replay, and recovery after a partial execution are not guaranteed.
7. HTTP 409 is silently converted to `null`, which can hide a competing-poller problem.
8. Timeout and connection-reset conditions return `null`; there is no in-call retry or structured diagnostic output.
9. The response handler checks for a `result` array but does not explicitly validate an API-level `ok` flag or each update's shape.
10. The output includes the full raw update, which may contain personal data.
11. The package uses wildcard n8n dependency versions and needs a tested compatibility matrix.
12. Current API URL and Bot API compatibility assumptions must be validated independently for Bale and Eitaa.

## Production readiness checklist

Before connecting this trigger to business-critical workflows:

- [ ] Validate each platform's current official API endpoint, authentication, response schema, and long-poll behavior.
- [ ] Add automated tests for messages, callbacks, empty results, malformed responses, timeouts, and API errors.
- [ ] Decide and document the desired delivery semantics (at-most-once, at-least-once, or another explicit policy).
- [ ] Review when offsets are committed; consider a design that acknowledges only after downstream processing is safely accepted.
- [ ] Add structured diagnostics for 409 and other provider errors without exposing tokens.
- [ ] Prevent concurrent pollers for the same bot token, or document a safe deployment topology.
- [ ] Add configurable timeout and update-type settings if required.
- [ ] Validate response objects before reading nested properties.
- [ ] Define data minimization, execution-log retention, and access controls for raw updates.
- [ ] Pin supported n8n dependencies and test upgrades before release.
- [ ] Run restart, failure, and recovery drills and retain evidence.

## Roadmap

Potential next improvements:

- Add explicit API response validation and platform-specific response adapters.
- Make API base URL and long-poll timeout configurable with safe defaults.
- Improve conflict diagnostics and concurrent-poller protection.
- Define a deliberate offset-commit and replay strategy.
- Add tests for update normalization, filters, error handling, and static-data behavior.
- Add optional output minimization to omit `raw` when not needed.
- Add CI for clean build, linting, tests, and package verification.
- Publish a tested n8n compatibility matrix and release procedure.

## Related project

See [Project 44 — Zarinpal Custom Node](../44-custom-node-zarinpal/README.md) for the preceding custom-node integration in this practice series.

---

**Repository:** https://github.com/kooroosh1363/agentic-automation-lab  
**Project path:** `45-custom-trigger-bale/`  
**Package:** `n8n-nodes-bale-eitaa`  
**License:** MIT (see package metadata)
