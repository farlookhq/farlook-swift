<p align="center">
  <a href="https://farlook.dev"><img src="banner.png" width="100%" alt="Farlook for Swift"></a>
</p>

<p align="center">
  <strong>Swift Package Manager</strong> &nbsp;·&nbsp; <a href="#install">Quickstart</a> &nbsp;·&nbsp; <a href="docs/FarlookAPI.md">Client reference</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs/search">API docs</a> &nbsp;·&nbsp; <a href="https://github.com/farlookhq/farlook-swift/releases">Releases</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs/sdks">All SDKs</a>
</p>

With Farlook, you can find and read web pages in Swift without writing a scraper for each site.

- Search the web and get links with short excerpts.
- Turn a page into Markdown or extract specific fields as JSON.
- Read up to 20 URLs in one background job.
- Compare two archived versions of a pricing page.
- Generate a research report with links to the sources.

## Install

Add the following dependency to `Package.swift` and link the `FarlookSDK` product to your target.

```swift
.package(url: "https://github.com/farlookhq/farlook-swift.git", exact: "0.3.0")
```

## Connect your workspace

For the examples below, create a [workspace key](https://farlook.dev/dashboard/keys) with `usage` access. Set these variables on your server:

```bash
export FARLOOK_BASE_URL="https://farlook.dev"
export FARLOOK_API_KEY="your-workspace-key"
```

> [!TIP]
> Use the origin without `/v1`. Keep the key out of browser bundles, mobile apps and source control.

## Read your balance

Run this first to verify authentication. **Cost: 0 credits.**

Configuration is process-wide. Use one workspace key per process and keep it out of mobile binaries.
Call this from a running application with an active main queue.

```swift
import Foundation
import FarlookSDK

let env = ProcessInfo.processInfo.environment
guard let baseURL = env["FARLOOK_BASE_URL"], let key = env["FARLOOK_API_KEY"] else {
    fatalError("Set FARLOOK_BASE_URL and FARLOOK_API_KEY")
}
FarlookSDKAPI.basePath = baseURL
FarlookSDKAPI.customHeaders["Authorization"] = "Bearer \(key)"
FarlookAPI.usage { usage, error in
    if let error = error { print(error.localizedDescription) }
    else if let usage = usage { print(usage.credits) }
}
```

## What you can build

| Task | Swift methods | Returns |
| :--- | :--- | :--- |
| [Find relevant pages](https://farlook.dev/docs/search) | `search` | Ranked results and excerpts |
| [Read one page](https://farlook.dev/docs/extract) | `extract` | Markdown, text, HTML or structured JSON |
| [Compare past versions](https://farlook.dev/docs/rewind) | `rewind` | Timeline, archived page or diff |
| [Read archived pages](https://farlook.dev/docs/contents) | `contents` | Text and per-URL status for up to 10 URLs |
| [Discover URLs](https://farlook.dev/docs/map) | `map` | Background job |
| [Read multiple pages](https://farlook.dev/docs/crawl) | `crawl` · `batchExtract` | Background job |
| [Write a sourced report](https://farlook.dev/docs/research) | `research` | Background job |
| [Manage jobs](https://farlook.dev/docs/async-jobs) | `jobs` · `job` · `cancelJob` | Status, results or cancellation |
| [Track delivery](https://farlook.dev/docs/register-webhook) | `registerWebhook` · `webhookStatus` | Webhook delivery status |
| [Check usage](https://farlook.dev/docs/usage) | `usage` · `logs` | Balance and request history |

## Farlook Data

See the client reference for `dataCategories`, `dataPlatforms`, `dataPlatform`, `dataMethods`, `dataMethod`, `dataCall`. Pass platform and method separately, with the method input as a JSON object.

The [catalog](https://farlook.dev/docs/data) is free to read and filtered by your key's
permissions (for example `social`). Inspect `available`, `price` and `input_schema`
before calling a method. Each call returns one page and may spend credits.
For the next page, keep the input, add `cursor` from `pagination.next_cursor` and
use a new idempotency key. Reuse a key only for retries of identical input.
Catalog cursors belong to the original list and filters.

## Read a past version

With the `extract` scope, pass `snapshotAsOf` (for example, `2025-01-01`) to
`extract` to read the latest available capture at or before 00:00 UTC
on that date. If there's no capture, Farlook won't fetch the live page.
Each timeline or returned page costs 1 credit. A comparison costs 2 credits.
Generated summaries and semantic highlights together add at most 1 credit per page.

## From request to report

```mermaid
flowchart LR
    A["research"] --> B["job.id"]
    B --> C["job"]
    C -->|pending| C
    C -->|succeeded| D["job.result"]
    C -->|failed or cancelled| E["Stop"]
```

Save the job ID and use a key with the `jobs` scope. Wait between checks or
[register a webhook](https://farlook.dev/docs/register-webhook) to receive the result.
The same pattern applies to map, crawl and batch extraction.

<details>
<summary><strong>Troubleshooting and safe retries</strong></summary>

| HTTP | What to check |
| --- | --- |
| `401` / `403` | Verify the key is active and has the [required scope](https://farlook.dev/docs/authentication). |
| `402` | Check the workspace balance and [credit costs](https://farlook.dev/docs/credits). |
| `429` | Wait for `Retry-After` before retrying. |

For retries of the same submission, reuse its `Idempotency-Key` and keep the payload identical.
Use a fresh key for a new submission. [Error reference](https://farlook.dev/docs/errors)

</details>

<p align="center">
  <a href="https://farlook.dev">Farlook</a> · <a href="https://farlook.dev/pricing">Pricing</a> · <a href="https://github.com/farlookhq/farlook-swift/issues">Report an issue</a> · <a href="https://github.com/farlookhq">More integrations</a>
</p>
