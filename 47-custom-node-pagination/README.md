# n8n Custom Node: GitHub Enterprise Pagination

![Level](https://img.shields.io/badge/Project-47%20of%2050-6F42C1)
![TypeScript](https://img.shields.io/badge/TypeScript-Node-3178C6)
![API](https://img.shields.io/badge/API-GitHub%20REST-181717)
![Status](https://img.shields.io/badge/Status-Reference%20Implementation-64748B)

A custom n8n community node for making authenticated GitHub REST API GET requests, collecting paginated results, and applying bounded retries with exponential backoff and jitter for selected transient HTTP failures.

**Project 47** in the n8n Enterprise practice series.

> **Scope note:** this README describes the committed TypeScript implementation. It does not claim that every GitHub pagination convention, rate-limit response, or production-hardening control is implemented. Review [Known limitations](#known-limitations) before using it with important workflows.

## Contents

- [What it does](#what-it-does)
- [How the implementation works](#how-the-implementation-works)
- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Requirements](#requirements)
- [Build](#build)
- [Install in n8n](#install-in-n8n)
- [Configure credentials](#configure-credentials)
- [Node parameters](#node-parameters)
- [Example workflow](#example-workflow)
- [Output behavior](#output-behavior)
- [Retry and rate-limit behavior](#retry-and-rate-limit-behavior)
- [Error handling](#error-handling)
- [Verification checklist](#verification-checklist)
- [Troubleshooting](#troubleshooting)
- [Security guidance](#security-guidance)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)

## What it does

The node exposes two operations:

- **List Items** — requests pages and emits each returned record as an n8n item.
- **Get Single Item** — appends an item identifier to the configured resource path and emits the response body.

For list operations, the node supports two request strategies:

| Strategy | Request behavior | Best suited to |
|---|---|---|
| Offset | Sends `per_page` and incrementing `page` query parameters | APIs that accept page-number pagination |
| Cursor | Sends `per_page`, then the previous response's configured cursor value as `after` | APIs that expose a response-body cursor compatible with this convention |

The node also retries HTTP 429 and 5xx failures, with exponential backoff and jitter, and reads selected GitHub rate-limit headers.

## How the implementation works

1. n8n supplies the configured GitHub credential and node parameters.
2. The node builds an authenticated GET request using the credential's Base URL.
3. For `List Items`, it loops through pages until the response contains fewer records than the requested page size, the cursor is absent, or `Max Pages` is reached.
4. Retryable failures are retried with a delay; the implementation stops after its retry limit or three consecutive failed attempts.
5. Each collected record is returned as a separate n8n output item.

### Architecture

```mermaid
flowchart TD
    A[Incoming n8n items] --> B[Read GitHub credential and node parameters]
    B --> C[Build authenticated GET request]
    C --> D{Operation}
    D -->|Get Single Item| E[Request resource path plus item ID]
    D -->|List Items| F{Pagination strategy}
    F -->|Offset| G[Request page and per_page]
    F -->|Cursor| H[Request per_page and after cursor]
    G --> I[Extract records]
    H --> I
    E --> J[Return response body]
    I --> K{More pages and below Max Pages?}
    K -->|Yes| L[Request next page]
    L --> I
    K -->|No| M[Emit one n8n item per record]
    J --> N[Workflow output]
    M --> N
    C -. retryable HTTP failure .-> O[Backoff and retry]
    O --> C
```

## Repository layout

```text
47-custom-node-pagination/
├── credentials/
│   └── GithubApi.credentials.ts
├── nodes/
│   └── GithubEnterprise/
│       ├── GithubEnterprise.node.ts
│       └── github.svg
├── .env.example
├── .gitignore
├── .npmignore
├── package.json
├── package-lock.json
├── tsconfig.json
├── LICENSE.md
└── README.md
```

## Requirements

- Node.js and npm versions compatible with the project's TypeScript/n8n dependencies.
- A running n8n instance compatible with the node APIs used by this package.
- A GitHub Personal Access Token with only the permissions required by the target endpoint.
- Network access from the n8n runtime to the configured GitHub API Base URL.

The package currently declares broad dependency ranges for `n8n-workflow` and `n8n-core`. For repeatable builds and deployments, pin and test compatible versions rather than assuming every n8n release is supported.

## Build

Run the following commands from this directory:

```bash
npm ci
npm run build
```

The build script compiles TypeScript and copies the node icon into the generated `dist` directory.

For development:

```bash
npm run dev
```

The development script runs the TypeScript compiler in watch mode. It does not itself install or reload the package inside a running n8n process.

## Install in n8n

### Option A — custom extensions directory

Set `N8N_CUSTOM_EXTENSIONS` to the absolute path of this package, then restart n8n.

PowerShell example:

```powershell
$env:N8N_CUSTOM_EXTENSIONS = "C:\path\to\agentic-automation-lab\47-custom-node-pagination"
npm run build
# Start or restart n8n in the environment where the variable is set.
```

Linux/macOS example:

```bash
export N8N_CUSTOM_EXTENSIONS="/absolute/path/to/47-custom-node-pagination"
npm run build
# Start or restart n8n in the environment where the variable is set.
```

### Option B — install as a local community package

Build the package, then install it into the n8n user's custom nodes directory using the installation method supported by your n8n version. Restart n8n and check its startup logs for community-node loading errors.

The package's `package.json` declares its compiled node and credential entry points under `dist`; install only after a successful build.

## Configure credentials

1. In n8n, open **Credentials** and create a **GitHub API** credential.
2. Enter the Personal Access Token in the password field.
3. For GitHub.com, retain `https://api.github.com`.
4. For GitHub Enterprise Server, enter the instance's API base URL, following that server's REST API URL format.
5. Save the credential and select it in the GitHub Enterprise node.

Use a fine-grained token where possible and grant access only to the repositories and operations required. The node currently performs GET requests; do not grant write permissions merely because the credential is named GitHub API.

## Node parameters

| Parameter | Operation | Meaning |
|---|---|---|
| Operation | Both | `List Items` or `Get Single Item` |
| Resource Path | Both | API path appended to the configured Base URL |
| Item ID | Get Single Item | Identifier appended to Resource Path |
| Pagination Strategy | List Items | `offset` or `cursor` |
| Data Field | List Items | Response property containing the records; blank means the response body itself must be an array |
| Cursor Field | Cursor | Response property containing the next cursor value |
| Page Size | List Items | Value sent as `per_page` |
| Max Pages | List Items | Maximum number of page requests in one list operation |

### Example values

| Setting | Example |
|---|---|
| Operation | List Items |
| Resource Path | `/repos/OWNER/REPO/issues` |
| Pagination Strategy | offset |
| Data Field | *(blank for an array response)* |
| Page Size | 100 |
| Max Pages | 5 |

The implementation does not currently enforce a GitHub-specific maximum page size or validate every numeric parameter before making the request. Use conservative values and validate the resulting behavior in a test workflow.

## Example workflow

A simple manual test can use a Manual Trigger followed by the GitHub Enterprise node:

```text
Manual Trigger
    |
    v
GitHub Enterprise
    Operation: List Items
    Resource Path: /repos/OWNER/REPO/issues
    Pagination Strategy: offset
    Page Size: 100
    Max Pages: 5
    |
    v
Inspect returned issue items
```

Use a repository you own or are authorized to inspect. The example endpoint is illustrative; substitute the repository owner and name.

For a single item, select **Get Single Item**, set a resource path such as `/repos/OWNER/REPO/issues`, and provide the issue number as Item ID.

## Output behavior

- **List Items:** each element extracted from the fetched pages becomes one n8n item with that element assigned to `json`.
- **Get Single Item:** the response body is assigned to the output item's `json`.
- **No extracted records:** the operation returns an empty output array.
- **continueOnFail enabled:** the current implementation emits an item containing an `error` string for the failed input item and continues.

The node does not currently return page metadata, rate-limit telemetry, the source URL, or a structured per-page execution summary. Downstream workflows should not infer those values from the emitted records.

## Retry and rate-limit behavior

The request helper currently implements:

| Condition | Current behavior |
|---|---|
| HTTP 429 | Retryable |
| HTTP 5xx | Retryable |
| Other HTTP errors | Not retried by this helper |
| Retry attempts | Up to five retries, subject to the three-consecutive-failure stop condition |
| Delay | Exponential delay starting at 1 second, with up to 50% positive jitter; capped base delay is 32 seconds |
| `Retry-After` | Parsed as an integer number of seconds and used when greater than the computed delay |
| `X-RateLimit-Remaining: 0` on a successful response | Waits toward the reset time, capped at 60 seconds |

The three-consecutive-failure guard means the effective retry count can be lower than the configured maximum. The circuit-breaker description is a local retry stop condition, not a persistent circuit breaker shared across workflow executions.

### Important GitHub API detail

GitHub REST endpoints commonly communicate pagination through the HTTP `Link` response header. This implementation does **not** parse and follow `Link` headers automatically. Its offset mode uses `page` and `per_page`; its cursor mode expects a cursor in the response body and sends it as `after`. Confirm that the target endpoint supports the selected convention before relying on complete pagination.

## Error handling

With **Continue On Fail** disabled, the node wraps the error in an n8n `NodeOperationError` and includes the input item index.

With **Continue On Fail** enabled, the node appends a simple error item and continues processing later input items.

Recommended workflow-level handling:

- Route error items to a dedicated review or alert branch.
- Record the execution ID, endpoint path, and failure category without logging tokens or sensitive response bodies.
- Distinguish authentication/permission errors from rate limits and transient server failures.
- Do not automatically replay a workflow until you know whether earlier pages or downstream side effects were already processed.

## Verification checklist

The repository currently contains the node source and build configuration; it does not include a dedicated automated test suite for pagination, retry timing, or n8n integration. Before using it in a critical workflow, verify these cases in a controlled environment:

- [ ] Build succeeds from a clean checkout using `npm ci`.
- [ ] The node and GitHub API credential appear in the n8n editor after restart.
- [ ] Offset mode stops when a page contains fewer records than Page Size.
- [ ] Offset mode stops at Max Pages when every page is full.
- [ ] Cursor mode follows a valid response-body cursor and stops when it is absent.
- [ ] Empty array and configured Data Field responses behave as expected.
- [ ] HTTP 429 and representative 5xx responses follow the bounded retry path.
- [ ] Non-retryable errors fail or emit an error item according to Continue On Fail.
- [ ] Rate-limit reset delays and Retry-After behavior are tested with realistic headers.
- [ ] GitHub.com and the intended GitHub Enterprise Server version are tested separately.
- [ ] Large result sets do not exceed the n8n worker's memory or execution-time limits.

Do not describe these checks as passed until they have actually been executed and their results recorded.

## Troubleshooting

| Symptom | Likely cause / check |
|---|---|
| 401 Unauthorized | Token is invalid, expired, or not accepted by the selected host |
| 403 Forbidden | Token lacks endpoint permissions, organization policy blocks access, or a rate limit is active |
| 404 Not Found | Resource path, repository, item ID, or Enterprise API Base URL is incorrect |
| No records returned | Check response shape and Data Field; blank Data Field expects an array response |
| Cursor mode stops early | Confirm the response contains the configured Cursor Field and that the endpoint accepts the `after` parameter |
| Offset mode misses records | Check whether the endpoint uses page/per_page and whether the Max Pages limit was reached |
| Node not visible | Run the build, verify the custom extension path, restart n8n, and inspect startup logs |
| Repeated retry failures | Inspect status code and response headers; confirm network access and token permissions |

## Security guidance

- Store tokens only in n8n credentials; never hard-code them in workflow JSON, source files, or environment examples.
- Use least-privilege GitHub tokens and rotate/revoke them according to your organization's policy.
- Keep the Base URL restricted to trusted GitHub/GitHub Enterprise hosts. The current credential accepts a configurable URL and does not implement a host allowlist.
- Avoid logging authorization headers, raw credential objects, or sensitive API response bodies.
- Apply request timeouts, concurrency limits, and workflow execution limits appropriate to your n8n deployment.
- Review the node source before installing it in a shared or production n8n instance.

## Known limitations

The current source is intentionally small and should be treated as a learning/reference implementation. In particular:

1. It only issues GET requests; it is not a general-purpose GitHub API client.
2. It does not follow GitHub REST `Link` headers, which are the standard pagination mechanism for many endpoints.
3. Cursor mode assumes a response-body cursor field and an `after` query parameter; this is endpoint-specific rather than universally compatible.
4. The retry helper handles 429 and 5xx, but does not implement the full GitHub primary/secondary rate-limit guidance or classify all relevant 403 responses.
5. The reset wait is capped at 60 seconds; a longer reset window is not fully honored by a single wait.
6. Retry-After parsing currently assumes an integer-seconds value; HTTP-date values are not handled.
7. There is no dedicated test suite, request concurrency control, persistent circuit breaker, or page-level checkpoint/resume.
8. The implementation accumulates all records in memory before returning them; very large result sets can consume substantial worker memory.
9. Resource path and item ID are concatenated directly; callers should supply correctly encoded, trusted values.
10. Dependency ranges are broad and should be pinned and compatibility-tested before a release.

## Roadmap

A robust next version could add:

- GitHub `Link` header parsing with safe next-URL validation.
- Endpoint-configurable cursor parameter names and response paths.
- Primary and secondary rate-limit handling, including relevant 403 responses.
- Retry-After support for both delta-seconds and HTTP-date formats.
- Validated page-size/max-page bounds and URL/path normalization.
- Per-page output or streaming mode for large collections.
- Structured error output and page/rate-limit metadata.
- Unit and integration tests using mocked HTTP responses.
- Pinned n8n/TypeScript dependency compatibility and a repeatable release pipeline.

## Related project

See [Project 46 — Custom Data Transformer](../46-custom-data-transformer/README.md) for a companion node that can reshape records after retrieval.

---

**Repository:** https://github.com/kooroosh1363/agentic-automation-lab  
**Project path:** `47-custom-node-pagination/`  
**License:** MIT (see [LICENSE.md](LICENSE.md))
