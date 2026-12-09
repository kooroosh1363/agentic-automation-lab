# n8n Custom Node: Data Transformer

![Project](https://img.shields.io/badge/Project-46%20of%2050-6F42C1)
![Language](https://img.shields.io/badge/Language-TypeScript-3178C6)
![Platform](https://img.shields.io/badge/Platform-n8n-EA4B71)
![License](https://img.shields.io/badge/License-MIT-2EA44F)

**Project 46** in the n8n Enterprise practice series: a credential-free custom n8n node that provides five JSON transformation operations for workflow data.

> **Implementation status:** This repository contains a TypeScript node implementation and package/build configuration. It does not currently include an automated test suite or published-release evidence. This README documents the behavior visible in the source; it does not claim production certification or verified npm publication.

## Contents

- [Overview](#overview)
- [Operations at a glance](#operations-at-a-glance)
- [Data flow](#data-flow)
- [Operation details](#operation-details)
- [Repository structure](#repository-structure)
- [Requirements](#requirements)
- [Build from source](#build-from-source)
- [Install in n8n](#install-in-n8n)
- [Use the node](#use-the-node)
- [Behavior and edge cases](#behavior-and-edge-cases)
- [Verification checklist](#verification-checklist)
- [Troubleshooting](#troubleshooting)
- [Security and data handling](#security-and-data-handling)
- [Known limitations](#known-limitations)
- [Release and npm publishing](#release-and-npm-publishing)
- [Roadmap](#roadmap)

## Overview

The **Data Transformer** node reshapes incoming n8n items without requiring a Code node for common record transformations. It exposes five operations:

1. Flatten nested objects into dot-notation keys.
2. Deep-merge input objects into one output object.
3. Deduplicate items using a selected top-level field.
4. Group items by a selected top-level field.
5. Keep or remove selected top-level fields.

The node has no credential definition and makes no external network requests. It transforms the data already supplied by the workflow.

## Operations at a glance

| Operation | Input | Output shape | Main use |
|---|---|---|---|
| Flatten | Multiple n8n items | One flattened item per input | Normalize nested records |
| Deep Merge | Multiple n8n items | One merged item | Combine configuration or partial objects |
| Deduplicate | Multiple n8n items | First item for each unique field value | Remove repeated records |
| Group By | Multiple n8n items | One group item per distinct key | Build category or owner buckets |
| Select Fields | Multiple n8n items | One projected item per input | Reduce or shape record fields |

All five operations are implemented in `nodes/DataTransformer/DataTransformer.node.ts`.

## Data flow

```mermaid
flowchart TD
    A[n8n input items] --> B[Data Transformer]
    B --> C{Selected operation}
    C -->|Flatten| D[Flatten each item]
    C -->|Deep Merge| E[Merge items in input order]
    C -->|Deduplicate| F[Keep first value per field key]
    C -->|Group By| G[Collect items by field value]
    C -->|Select Fields| H[Include or exclude top-level keys]
    D --> I[Return n8n output items]
    E --> I
    F --> I
    G --> I
    H --> I
```

The node is synchronous and in-memory: it receives the current input batch, transforms it, and returns the resulting items. It does not persist data or coordinate state across executions.

## Operation details

### 1. Flatten

Recursively converts nested plain objects into keys joined by the configured separator. The default separator is a period (`.`).

**Input**
```json
{
  "user": {
    "name": "Ali",
    "address": {
      "city": "Tehran"
    }
  },
  "active": true
}
```

**Output**
```json
{
  "user.name": "Ali",
  "user.address.city": "Tehran",
  "active": true
}
```

Arrays and `null` values are retained as leaf values; arrays are not expanded into indexed keys. Empty nested objects produce no flattened leaf entry in the current implementation.

### 2. Deep Merge

Combines all input item JSON objects into one output object, processing items in their input order.

- Nested non-array objects are merged recursively when both sides contain objects.
- Later scalar, array, or otherwise non-mergeable values replace earlier values.
- Arrays are replaced, not concatenated or merged by index.

**Input items**
```json
[
  { "user": { "name": "Ali", "city": "Tehran" }, "active": true },
  { "user": { "city": "Sabzevar" }, "role": "admin" }
]
```

**Output item**
```json
{
  "user": { "name": "Ali", "city": "Sabzevar" },
  "active": true,
  "role": "admin"
}
```

### 3. Deduplicate

Keeps the first item encountered for each distinct value of the configured top-level **Field Name**. Later items with the same serialized field value are discarded.

**Input items** (field: `id`)
```json
[
  { "id": 1, "name": "First" },
  { "id": 1, "name": "Duplicate" },
  { "id": 2, "name": "Second" }
]
```

**Output items**
```json
[
  { "id": 1, "name": "First" },
  { "id": 2, "name": "Second" }
]
```

An item without the selected field causes a `NodeOperationError`; it is not silently skipped. Object-valued keys are compared through `JSON.stringify`, so their serialized property order can affect equality.

### 4. Group By

Collects input items by the string representation of a selected top-level field. Each output item has this shape:

```json
{
  "groupKey": "Tehran",
  "count": 2,
  "items": [
    { "city": "Tehran", "name": "Ali" },
    { "city": "Tehran", "name": "Sara" }
  ]
}
```

The current implementation converts missing and `null` field values to the group key `"null"`. Other values are converted with JavaScript's `String()`; therefore values of different types can share a group key if their string representations match.

### 5. Select Fields

Uses a comma-separated list of **top-level** field names and one of two modes:

- **Keep Only:** include fields present in the list.
- **Remove:** exclude fields present in the list.

Example: with fields `id,name` and Keep Only, an input containing `id`, `name`, `email`, and `metadata` returns only `id` and `name`. Nested paths such as `customer.email` are not traversed.

## Repository structure

```text
46-custom-data-transformer/
├── nodes/
│   └── DataTransformer/
│       ├── DataTransformer.node.ts
│       └── datatransformer.svg
├── package.json
├── package-lock.json
├── tsconfig.json
├── LICENSE.md
├── README.md
├── .npmignore
├── .gitignore
└── .env.example
```

The package metadata registers the compiled node entry point at `dist/nodes/DataTransformer/DataTransformer.node.js`. The build script compiles TypeScript and copies the SVG icon into the corresponding `dist` directory.

## Requirements

- Node.js and npm compatible with the project's TypeScript and n8n dependencies.
- An n8n instance compatible with the node interfaces used by this package.
- For npm publication, an npm account with permission to publish the package name.

The package currently declares `n8n-workflow` and `n8n-core` using wildcard dependency ranges and TypeScript using a tilde range. Do not assume compatibility with every n8n release. Pin and test a supported dependency matrix before distributing a production package.

## Build from source

Run from the project directory:

```bash
cd 46-custom-data-transformer
npm ci
npm run build
```

Expected build output includes the compiled JavaScript under `dist/` and the copied node icon. The build script does not run unit tests or an n8n integration test.

For continuous TypeScript compilation during development:

```bash
npm run dev
```

The watch command compiles TypeScript as files change; it does not automatically restart n8n or reload the installed node.

## Install in n8n

Build the package before installing it. Choose the installation method supported by your n8n deployment and version.

### Option A — custom extensions directory

Set `N8N_CUSTOM_EXTENSIONS` to the absolute package directory and restart n8n after building.

**PowerShell**
```powershell
$env:N8N_CUSTOM_EXTENSIONS = "C:\path\to\agentic-automation-lab\46-custom-data-transformer"
npm run build
# Start or restart n8n from this environment.
```

**Linux/macOS**
```bash
export N8N_CUSTOM_EXTENSIONS="/absolute/path/to/46-custom-data-transformer"
npm run build
# Start or restart n8n from this environment.
```

### Option B — install as a local package

Use the custom-node installation location and procedure documented for your n8n version. For a typical user-managed installation:

```bash
npm run build
mkdir -p ~/.n8n/nodes
cd ~/.n8n/nodes
npm install /absolute/path/to/46-custom-data-transformer
```

Restart n8n and inspect startup logs if the node does not appear. Containerized deployments must make the package available inside the n8n runtime; a path on the host alone is not sufficient.

## Use the node

1. Add **Data Transformer** to a workflow.
2. Connect one or more nodes that produce JSON items.
3. Select an operation.
4. Configure the operation-specific fields shown by the node.
5. Execute with representative test data.
6. Inspect the output item count and JSON before connecting downstream actions.

| Parameter | Visible for | Description |
|---|---|---|
| Operation | All | Flatten, Deep Merge, Deduplicate, Group By, or Select Fields |
| Separator | Flatten | String between nested object keys; defaults to `.` |
| Field Name | Deduplicate, Group By | Top-level field used for identity or grouping |
| Fields | Select Fields | Comma-separated top-level field names |
| Mode | Select Fields | Keep Only (`include`) or Remove (`exclude`) |

### Example workflow

```text
Manual Trigger
    |
    v
Set / Edit Fields (create sample items)
    |
    v
Data Transformer
    Operation: Deduplicate
    Field Name: id
    |
    v
Inspect output
```

The node's output depends on the selected operation: Flatten, Deduplicate, and Select Fields normally preserve one output per applicable input item; Deep Merge emits one combined item; Group By emits one item per group.

## Behavior and edge cases

| Case | Current behavior |
|---|---|
| Empty input with Flatten, Deduplicate, Group By, or Select Fields | Returns no output items |
| Empty input with Deep Merge | Emits one empty object |
| Missing Deduplicate field | Throws a node operation error |
| Missing or null Group By field | Uses the group key `"null"` |
| Arrays in Flatten | Preserved as leaf values |
| Arrays in Deep Merge | Later array replaces earlier value |
| Nested field path in Select Fields | Not supported; matching is top-level only |
| Unknown operation value | No explicit validation branch; returns an empty output array |

The node returns transformed JSON objects but does not explicitly preserve input item linking metadata (`pairedItem`). If downstream nodes rely on item linking to reference earlier nodes, verify the behavior in your n8n version and consider adding explicit item-link handling.

## Verification checklist

There is no dedicated test directory or automated test script in the current package. Treat the following as a verification plan, not as completed test results.

- [ ] `npm ci` succeeds from a clean checkout.
- [ ] `npm run build` succeeds and the icon is present in `dist/`.
- [ ] n8n loads the node and displays all five operations.
- [ ] Flatten handles nested objects, arrays, null values, empty objects, and a custom separator.
- [ ] Deep Merge confirms input-order precedence, nested object behavior, and array replacement.
- [ ] Deduplicate keeps the first matching item and errors on a missing field.
- [ ] Group By behavior is checked for null, missing, numeric, and string values.
- [ ] Select Fields include/exclude modes work for top-level keys.
- [ ] Empty-input behavior is verified for each operation.
- [ ] Item linking and downstream expression behavior are checked in the target n8n version.
- [ ] Large input batches are tested for memory and execution-time impact.

Record actual versions and execution evidence before describing a check as passed.

## Troubleshooting

| Symptom | Checks |
|---|---|
| Node does not appear in n8n | Confirm build output, extension path, package registration, and restart logs |
| Build cannot find n8n types | Run `npm ci`; review dependency compatibility and lockfile integrity |
| Icon is missing | Confirm the SVG exists at the source path and rerun `npm run build` |
| Deduplicate fails | Confirm every item contains the configured top-level field |
| Group output looks unexpected | Check string conversion and missing/null values |
| Select Fields returns an empty object | Check spelling and remember that only top-level keys are matched |
| Local install is not visible in Docker n8n | Ensure the package is installed or mounted inside the container, not only on the host |

## Security and data handling

- The node does not define credentials or make outbound HTTP requests; it processes data passed into the workflow.
- Input data may still contain personal, confidential, or regulated information. Apply the same access controls and retention rules as the rest of the workflow.
- Avoid sending sensitive payloads to execution logs or sharing execution exports publicly.
- Review workflow permissions and downstream nodes: a credential-free transformation node does not make the entire workflow credential-free or risk-free.
- The recursive algorithms have no explicit depth, item-count, or payload-size limits. Test untrusted or very large inputs in a resource-limited environment.

## Known limitations

1. No automated unit or integration tests are included in the current project.
2. No explicit validation is provided for all parameter combinations or unknown operation values.
3. Flatten treats arrays as leaf values and omits empty nested objects.
4. Deep Merge replaces arrays and uses later-input precedence; it does not provide configurable merge policies.
5. Deduplicate uses serialized field values as keys; object property ordering can affect equality.
6. Group By stringifies values, so distinct types may collapse into the same group key.
7. Select Fields supports only top-level keys, not nested paths or wildcard selection.
8. The implementation accumulates and transforms the full input batch in memory.
9. Explicit n8n item-link metadata is not added to transformed output items.
10. Wildcard n8n dependency versions require a tested compatibility matrix before release.

## Release and npm publishing

The package metadata declares the name `n8n-nodes-data-transformer`, version `1.0.0`, MIT license, and a `prepublishOnly` build script. This repository's metadata alone does not prove that the name is available or that a release has been published.

Before publishing:

1. Check the package name and current version on npm.
2. Review the package contents and ensure no secrets or local files are included.
3. Run a clean build.
4. Test installation in a disposable n8n instance compatible with the declared dependencies.
5. Review the npm package contents:

```bash
npm pack --dry-run
```

6. Publish only after verification and authorization:

```bash
npm publish --access public
```

For later releases, follow Semantic Versioning:

| Change | Version increment |
|---|---|
| Backward-compatible bug fix | PATCH |
| Backward-compatible operation or feature | MINOR |
| Breaking parameter or output behavior | MAJOR |

Do not run `npm publish` as part of routine repository documentation updates.

## Roadmap

- Add unit tests for each operation and edge case.
- Add input validation and explicit handling for unknown operations.
- Define configurable array and empty-object flatten behavior.
- Add configurable Deep Merge strategies.
- Define stable type-aware semantics for deduplication and grouping.
- Support nested field paths in Select Fields.
- Preserve n8n item linking metadata where appropriate.
- Add batch-size safeguards and benchmark representative payloads.
- Pin and document supported n8n dependency versions.
- Add CI for build, linting, and automated tests.

## Related project

See [Project 47 — GitHub Enterprise Pagination](../47-custom-node-pagination/README.md) for a companion custom node focused on retrieving paginated API data.

---

**Repository:** https://github.com/kooroosh1363/agentic-automation-lab  
**Project path:** `46-custom-data-transformer/`  
**License:** MIT (see [LICENSE.md](LICENSE.md))
