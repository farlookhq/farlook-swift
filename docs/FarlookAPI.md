# FarlookAPI

All URIs are relative to *https://farlook.invalid*

Method | HTTP request | Description
------------- | ------------- | -------------
[**authStatus**](FarlookAPI.md#authstatus) | **GET** /v1/auth/status | Check your API key
[**batchExtract**](FarlookAPI.md#batchextract) | **POST** /v1/batch-extract | Extract a list of public pages
[**cancelJob**](FarlookAPI.md#canceljob) | **POST** /v1/jobs/{id}/cancel | Cancel a job
[**contents**](FarlookAPI.md#contents) | **POST** /v1/contents | Read archived pages
[**crawl**](FarlookAPI.md#crawl) | **POST** /v1/crawl | Read a bounded set of site pages
[**createMonitor**](FarlookAPI.md#createmonitor) | **POST** /v1/monitors | Schedule page or site checks
[**dataCall**](FarlookAPI.md#datacall) | **POST** /v1/data/{platform}/{method} | Call a Farlook Data method
[**dataCategories**](FarlookAPI.md#datacategories) | **GET** /v1/data/categories | Read Data categories
[**dataMethod**](FarlookAPI.md#datamethod) | **GET** /v1/data/methods/{platform}/{method} | Read Data method
[**dataMethods**](FarlookAPI.md#datamethods) | **GET** /v1/data/methods | Read Data methods
[**dataPlatform**](FarlookAPI.md#dataplatform) | **GET** /v1/data/platforms/{platform} | Read Data platform
[**dataPlatforms**](FarlookAPI.md#dataplatforms) | **GET** /v1/data/platforms | Read Data platforms
[**extract**](FarlookAPI.md#extract) | **POST** /v1/extract | Turn a page into readable content
[**getMonitor**](FarlookAPI.md#getmonitor) | **GET** /v1/monitors/{id} | Inspect a monitor and its pages
[**job**](FarlookAPI.md#job) | **GET** /v1/jobs/{id} | Get a job and its result
[**jobs**](FarlookAPI.md#jobs) | **GET** /v1/jobs | List background jobs
[**logs**](FarlookAPI.md#logs) | **GET** /v1/logs | List request logs
[**map**](FarlookAPI.md#map) | **POST** /v1/map | Discover page and sitemap URLs
[**monitorHistory**](FarlookAPI.md#monitorhistory) | **GET** /v1/monitors/{id}/history | Read change history and alert status
[**monitors**](FarlookAPI.md#monitors) | **GET** /v1/monitors | List workspace monitors
[**registerWebhook**](FarlookAPI.md#registerwebhook) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook
[**research**](FarlookAPI.md#research) | **POST** /v1/research | Generate a source-linked report
[**rewind**](FarlookAPI.md#rewind) | **POST** /v1/rewind | Inspect page history
[**search**](FarlookAPI.md#search) | **POST** /v1/search | Find pages across the web
[**stopMonitor**](FarlookAPI.md#stopmonitor) | **DELETE** /v1/monitors/{id} | Stop a monitor and delete its history
[**usage**](FarlookAPI.md#usage) | **GET** /v1/usage | Read your workspace balance
[**webhookStatus**](FarlookAPI.md#webhookstatus) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status


# **authStatus**
```swift
    open class func authStatus(completion: @escaping (_ data: AuthStatus200Response?, _ error: Error?) -> Void)
```

Check your API key

Verify an active workspace API key and list its permissions. Credits are null without the usage scope.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK


// Check your API key
FarlookAPI.authStatus() { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**AuthStatus200Response**](AuthStatus200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **batchExtract**
```swift
    open class func batchExtract(batchExtractRequest: BatchExtractRequest, idempotencyKey: String? = nil, completion: @escaping (_ data: Map202Response?, _ error: Error?) -> Void)
```

Extract a list of public pages

Creates a background job for up to 20 unique public URLs. Returns successful pages and individual failures; poll the job for results.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let batchExtractRequest = batch_extract_request(urls: ["urls_example"], formats: ["formats_example"], includeRawHtml: false) // BatchExtractRequest |
let idempotencyKey = "idempotencyKey_example" // String | Use a unique key per logical operation and reuse it for retries with identical input. (optional)

// Extract a list of public pages
FarlookAPI.batchExtract(batchExtractRequest: batchExtractRequest, idempotencyKey: idempotencyKey) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **batchExtractRequest** | [**BatchExtractRequest**](BatchExtractRequest.md) |  |
 **idempotencyKey** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cancelJob**
```swift
    open class func cancelJob(id: String, completion: @escaping (_ data: CancelJob200Response?, _ error: Error?) -> Void)
```

Cancel a job

Cancels a pending or running job and refunds its reservation when the transition succeeds. An in-flight upstream call may finish, but its result is discarded. Terminal jobs cannot be cancelled.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let id = "id_example" // String | Job ID returned by map, crawl, batch extract or research.

// Cancel a job
FarlookAPI.cancelJob(id: id) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String** | Job ID returned by map, crawl, batch extract or research. |

### Return type

[**CancelJob200Response**](CancelJob200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **contents**
```swift
    open class func contents(contentsRequest: ContentsRequest, idempotencyKey: String? = nil, completion: @escaping (_ data: Contents200Response?, _ error: Error?) -> Void)
```

Read archived pages

Read up to ten known URLs by a UTC cutoff. Normalized duplicates count once. Check statuses for missing pages. Never contacts the live site. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let contentsRequest = contents_request(ids: ["ids_example"], text: false, snapshotAsOf: "snapshotAsOf_example", summary: "TODO", highlights: "TODO") // ContentsRequest |
let idempotencyKey = "idempotencyKey_example" // String | Use a unique key per logical operation and reuse it for retries with identical input. (optional)

// Read archived pages
FarlookAPI.contents(contentsRequest: contentsRequest, idempotencyKey: idempotencyKey) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **contentsRequest** | [**ContentsRequest**](ContentsRequest.md) |  |
 **idempotencyKey** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]

### Return type

[**Contents200Response**](Contents200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **crawl**
```swift
    open class func crawl(crawlRequest: CrawlRequest, idempotencyKey: String? = nil, completion: @escaping (_ data: Map202Response?, _ error: Error?) -> Void)
```

Read a bounded set of site pages

Follows same-origin links, deduplicates URLs and keeps successful pages when others fail. max_pages limits attempted pages, not guaranteed successes. Stops starting pages after 120 seconds; an in-flight fetch can finish later. Cancellation is checked between pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let crawlRequest = crawl_request(url: "url_example", maxPages: 123, formats: ["formats_example"], includeRawHtml: false) // CrawlRequest |
let idempotencyKey = "idempotencyKey_example" // String | Use a unique key per logical operation and reuse it for retries with identical input. (optional)

// Read a bounded set of site pages
FarlookAPI.crawl(crawlRequest: crawlRequest, idempotencyKey: idempotencyKey) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crawlRequest** | [**CrawlRequest**](CrawlRequest.md) |  |
 **idempotencyKey** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createMonitor**
```swift
    open class func createMonitor(createMonitorRequest: CreateMonitorRequest, completion: @escaping (_ data: CreateMonitor201Response?, _ error: Error?) -> Void)
```

Schedule page or site checks

Create up to 10 schedules per workspace. Identical settings return the existing monitor. Failed checks are free.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let createMonitorRequest = create_monitor_request(url: "url_example", intervalSeconds: 123, maxPages: 123, alerts: create_monitor_request_alerts(email: "email_example", slack: "slack_example", webhook: create_monitor_request_alerts_webhook(url: "url_example", secret: "secret_example"))) // CreateMonitorRequest |

// Schedule page or site checks
FarlookAPI.createMonitor(createMonitorRequest: createMonitorRequest) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMonitorRequest** | [**CreateMonitorRequest**](CreateMonitorRequest.md) |  |

### Return type

[**CreateMonitor201Response**](CreateMonitor201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dataCall**
```swift
    open class func dataCall(platform: String, method: String, requestBody: [String: AnyCodable], idempotencyKey: String? = nil, completion: @escaping (_ data: [String: AnyCodable]?, _ error: Error?) -> Void)
```

Call a Farlook Data method

Check the scope and availability in GET /v1/data/methods/{platform}/{method}. Only methods marked Available accept live requests. Start allows 50 successful Social requests per workspace per UTC month, including pages. Reuse cursors with the same input. Replays outside the permitted retention period return 409.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let platform = "platform_example" // String | Platform identifier, e.g. twitter.
let method = "method_example" // String | Method identifier, e.g. profile.
let requestBody = "TODO" // [String: AnyCodable] |
let idempotencyKey = "idempotencyKey_example" // String | Use a unique key per logical operation and reuse it for retries with identical input. (optional)

// Call a Farlook Data method
FarlookAPI.dataCall(platform: platform, method: method, requestBody: requestBody, idempotencyKey: idempotencyKey) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **String** | Platform identifier, e.g. twitter. |
 **method** | **String** | Method identifier, e.g. profile. |
 **requestBody** | [**[String: AnyCodable]**](AnyCodable.md) |  |
 **idempotencyKey** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]

### Return type

**[String: AnyCodable]**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dataCategories**
```swift
    open class func dataCategories(category: String? = nil, platform: String? = nil, q: String? = nil, limit: Int? = nil, cursor: String? = nil, completion: @escaping (_ data: [String: AnyCodable]?, _ error: Error?) -> Void)
```

Read Data categories

List the categories visible to this key. Filter by category, platform or search text.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let category = "category_example" // String | Catalog category. (optional)
let platform = "platform_example" // String | Catalog platform. (optional)
let q = "q_example" // String | Catalog q. (optional)
let limit = 987 // Int | Catalog limit. (optional)
let cursor = "cursor_example" // String | Catalog cursor. (optional)

// Read Data categories
FarlookAPI.dataCategories(category: category, platform: platform, q: q, limit: limit, cursor: cursor) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category** | **String** | Catalog category. | [optional]
 **platform** | **String** | Catalog platform. | [optional]
 **q** | **String** | Catalog q. | [optional]
 **limit** | **Int** | Catalog limit. | [optional]
 **cursor** | **String** | Catalog cursor. | [optional]

### Return type

**[String: AnyCodable]**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dataMethod**
```swift
    open class func dataMethod(platform: String, method: String, completion: @escaping (_ data: [String: AnyCodable]?, _ error: Error?) -> Void)
```

Read Data method

Inspect the input and output schemas, page price, limits and examples for one method.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let platform = "platform_example" // String | Platform identifier.
let method = "method_example" // String | Method identifier.

// Read Data method
FarlookAPI.dataMethod(platform: platform, method: method) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **String** | Platform identifier. |
 **method** | **String** | Method identifier. |

### Return type

**[String: AnyCodable]**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dataMethods**
```swift
    open class func dataMethods(category: String? = nil, platform: String? = nil, q: String? = nil, limit: Int? = nil, cursor: String? = nil, completion: @escaping (_ data: [String: AnyCodable]?, _ error: Error?) -> Void)
```

Read Data methods

Browse method IDs, prices and delivery status. Planned Social schemas may change before release and have no published price. Only verified entries are available.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let category = "category_example" // String | Catalog category. (optional)
let platform = "platform_example" // String | Catalog platform. (optional)
let q = "q_example" // String | Catalog q. (optional)
let limit = 987 // Int | Catalog limit. (optional)
let cursor = "cursor_example" // String | Catalog cursor. (optional)

// Read Data methods
FarlookAPI.dataMethods(category: category, platform: platform, q: q, limit: limit, cursor: cursor) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category** | **String** | Catalog category. | [optional]
 **platform** | **String** | Catalog platform. | [optional]
 **q** | **String** | Catalog q. | [optional]
 **limit** | **Int** | Catalog limit. | [optional]
 **cursor** | **String** | Catalog cursor. | [optional]

### Return type

**[String: AnyCodable]**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dataPlatform**
```swift
    open class func dataPlatform(platform: String, completion: @escaping (_ data: [String: AnyCodable]?, _ error: Error?) -> Void)
```

Read Data platform

Look up a platform and its category identifiers. Use the platform filter to list its methods.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let platform = "platform_example" // String | Platform identifier.

// Read Data platform
FarlookAPI.dataPlatform(platform: platform) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **String** | Platform identifier. |

### Return type

**[String: AnyCodable]**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dataPlatforms**
```swift
    open class func dataPlatforms(category: String? = nil, platform: String? = nil, q: String? = nil, limit: Int? = nil, cursor: String? = nil, completion: @escaping (_ data: [String: AnyCodable]?, _ error: Error?) -> Void)
```

Read Data platforms

Find platforms by name or identifier.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let category = "category_example" // String | Catalog category. (optional)
let platform = "platform_example" // String | Catalog platform. (optional)
let q = "q_example" // String | Catalog q. (optional)
let limit = 987 // Int | Catalog limit. (optional)
let cursor = "cursor_example" // String | Catalog cursor. (optional)

// Read Data platforms
FarlookAPI.dataPlatforms(category: category, platform: platform, q: q, limit: limit, cursor: cursor) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category** | **String** | Catalog category. | [optional]
 **platform** | **String** | Catalog platform. | [optional]
 **q** | **String** | Catalog q. | [optional]
 **limit** | **Int** | Catalog limit. | [optional]
 **cursor** | **String** | Catalog cursor. | [optional]

### Return type

**[String: AnyCodable]**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **extract**
```swift
    open class func extract(extractRequest: ExtractRequest, idempotencyKey: String? = nil, completion: @escaping (_ data: Extract200Response?, _ error: Error?) -> Void)
```

Turn a page into readable content

Extracts a public page or supported document, including PDFs with a text layer. A configured renderer can retry dynamic pages. Optional schema requests structured JSON after extraction. Browser actions and OCR are unavailable. Set snapshotAsOf for archive-only extraction with optional summary and highlights. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let extractRequest = extract_request(url: "url_example", formats: ["formats_example"], includeRawHtml: false, schema: 123, snapshotAsOf: "snapshotAsOf_example", summary: "TODO", highlights: "TODO") // ExtractRequest |
let idempotencyKey = "idempotencyKey_example" // String | Use a unique key per logical operation and reuse it for retries with identical input. (optional)

// Turn a page into readable content
FarlookAPI.extract(extractRequest: extractRequest, idempotencyKey: idempotencyKey) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **extractRequest** | [**ExtractRequest**](ExtractRequest.md) |  |
 **idempotencyKey** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]

### Return type

[**Extract200Response**](Extract200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMonitor**
```swift
    open class func getMonitor(id: String, completion: @escaping (_ data: GetMonitor200Response?, _ error: Error?) -> Void)
```

Inspect a monitor and its pages

Read the latest status, alert channels and discovered page schedules for a workspace monitor.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let id = "id_example" // String | Monitor ID returned by creation or listing.

// Inspect a monitor and its pages
FarlookAPI.getMonitor(id: id) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String** | Monitor ID returned by creation or listing. |

### Return type

[**GetMonitor200Response**](GetMonitor200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **job**
```swift
    open class func job(id: String, completion: @escaping (_ data: Map202Response?, _ error: Error?) -> Void)
```

Get a job and its result

Poll this endpoint until status is succeeded, failed or cancelled. The result field appears after success.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let id = "id_example" // String | Job ID returned by map, crawl, batch extract or research.

// Get a job and its result
FarlookAPI.job(id: id) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String** | Job ID returned by map, crawl, batch extract or research. |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **jobs**
```swift
    open class func jobs(limit: Int? = nil, cursor: String? = nil, type: ModelType_jobs? = nil, status: Status_jobs? = nil, completion: @escaping (_ data: Jobs200Response?, _ error: Error?) -> Void)
```

List background jobs

Lists jobs belonging to the API key’s workspace, newest first.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let limit = 987 // Int | Page size. (optional) (default to 50)
let cursor = "cursor_example" // String | Use next_cursor from the previous response. Newest records first. (optional)
let type = "type_example" // String | Filter by operation. (optional)
let status = "status_example" // String | Filter by job status. (optional)

// List background jobs
FarlookAPI.jobs(limit: limit, cursor: cursor, type: type, status: status) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **Int** | Page size. | [optional] [default to 50]
 **cursor** | **String** | Use next_cursor from the previous response. Newest records first. | [optional]
 **type** | **String** | Filter by operation. | [optional]
 **status** | **String** | Filter by job status. | [optional]

### Return type

[**Jobs200Response**](Jobs200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **logs**
```swift
    open class func logs(limit: Int? = nil, cursor: String? = nil, operation: Operation_logs? = nil, statusCode: Int? = nil, completion: @escaping (_ data: Logs200Response?, _ error: Error?) -> Void)
```

List request logs

Returns workspace request records, newest first. Paginate using next_cursor.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let limit = 987 // Int | Page size. (optional) (default to 50)
let cursor = "cursor_example" // String | Use next_cursor from the previous response. Newest records first. (optional)
let operation = "operation_example" // String | Filter by billed operation. (optional)
let statusCode = 987 // Int | Filter by HTTP status. (optional)

// List request logs
FarlookAPI.logs(limit: limit, cursor: cursor, operation: operation, statusCode: statusCode) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **Int** | Page size. | [optional] [default to 50]
 **cursor** | **String** | Use next_cursor from the previous response. Newest records first. | [optional]
 **operation** | **String** | Filter by billed operation. | [optional]
 **statusCode** | **Int** | Filter by HTTP status. | [optional]

### Return type

[**Logs200Response**](Logs200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **map**
```swift
    open class func map(mapRequest: MapRequest, idempotencyKey: String? = nil, completion: @escaping (_ data: Map202Response?, _ error: Error?) -> Void)
```

Discover page and sitemap URLs

Discovers page links and same-origin sitemap URLs, including robots.txt directives and nested sitemaps. Accepts a page or sitemap URL. Returns at most 500 URLs; processes at most 5 sitemap documents and 8 total fetches within 45 seconds. Page links can include external URLs; sitemap fetches stay on the exact origin. Results are bounded, not a guaranteed complete site inventory.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let mapRequest = map_request(url: "url_example", formats: ["formats_example"]) // MapRequest |
let idempotencyKey = "idempotencyKey_example" // String | Use a unique key per logical operation and reuse it for retries with identical input. (optional)

// Discover page and sitemap URLs
FarlookAPI.map(mapRequest: mapRequest, idempotencyKey: idempotencyKey) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mapRequest** | [**MapRequest**](MapRequest.md) |  |
 **idempotencyKey** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **monitorHistory**
```swift
    open class func monitorHistory(id: String, before: Int? = nil, completion: @escaping (_ data: MonitorHistory200Response?, _ error: Error?) -> Void)
```

Read change history and alert status

Read up to 50 changes per page from the last 365 days, newest first. Use next_before for older changes.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let id = "id_example" // String | Monitor ID returned by creation or listing.
let before = 987 // Int | Exclusive cursor from next_before. (optional)

// Read change history and alert status
FarlookAPI.monitorHistory(id: id, before: before) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String** | Monitor ID returned by creation or listing. |
 **before** | **Int** | Exclusive cursor from next_before. | [optional]

### Return type

[**MonitorHistory200Response**](MonitorHistory200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **monitors**
```swift
    open class func monitors(completion: @escaping (_ data: Monitors200Response?, _ error: Error?) -> Void)
```

List workspace monitors

Read schedules and their latest check status, ordered by URL.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK


// List workspace monitors
FarlookAPI.monitors() { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**Monitors200Response**](Monitors200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **registerWebhook**
```swift
    open class func registerWebhook(id: String, registerWebhookRequest: RegisterWebhookRequest, idempotencyKey: String? = nil, completion: @escaping (_ data: WebhookStatus200Response?, _ error: Error?) -> Void)
```

Register a completion webhook

Register one public HTTPS callback per job. A terminal job is delivered with a signed status notification, with up to five attempts.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let id = "id_example" // String | Job ID returned by map, crawl, batch extract or research.
let registerWebhookRequest = register_webhook_request(url: "url_example", secret: "secret_example") // RegisterWebhookRequest |
let idempotencyKey = "idempotencyKey_example" // String | Use a unique key per logical operation and reuse it for retries with identical input. (optional)

// Register a completion webhook
FarlookAPI.registerWebhook(id: id, registerWebhookRequest: registerWebhookRequest, idempotencyKey: idempotencyKey) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String** | Job ID returned by map, crawl, batch extract or research. |
 **registerWebhookRequest** | [**RegisterWebhookRequest**](RegisterWebhookRequest.md) |  |
 **idempotencyKey** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]

### Return type

[**WebhookStatus200Response**](WebhookStatus200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **research**
```swift
    open class func research(researchRequest: ResearchRequest, idempotencyKey: String? = nil, completion: @escaping (_ data: Map202Response?, _ error: Error?) -> Void)
```

Generate a source-linked report

Searches for up to 10 source URLs in either mode, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let researchRequest = research_request(query: "query_example", mode: "mode_example", formats: ["formats_example"]) // ResearchRequest |
let idempotencyKey = "idempotencyKey_example" // String | Use a unique key per logical operation and reuse it for retries with identical input. (optional)

// Generate a source-linked report
FarlookAPI.research(researchRequest: researchRequest, idempotencyKey: idempotencyKey) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **researchRequest** | [**ResearchRequest**](ResearchRequest.md) |  |
 **idempotencyKey** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rewind**
```swift
    open class func rewind(rewindRequest: RewindRequest, idempotencyKey: String? = nil, completion: @escaping (_ data: Rewind200Response?, _ error: Error?) -> Void)
```

Inspect page history

Read one archived URL with snapshotAsOf. For diff add compareAsOf and formats [\"diff\"]. For recent capture dates use formats [\"timeline\"] alone. Coverage is limited to the three latest eligible collections per cutoff. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let rewindRequest = rewind_request(url: "url_example", compareAsOf: "compareAsOf_example", formats: ["formats_example"], snapshotAsOf: "snapshotAsOf_example", summary: "TODO", highlights: "TODO") // RewindRequest |
let idempotencyKey = "idempotencyKey_example" // String | Use a unique key per logical operation and reuse it for retries with identical input. (optional)

// Inspect page history
FarlookAPI.rewind(rewindRequest: rewindRequest, idempotencyKey: idempotencyKey) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rewindRequest** | [**RewindRequest**](RewindRequest.md) |  |
 **idempotencyKey** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]

### Return type

[**Rewind200Response**](Rewind200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search**
```swift
    open class func search(searchRequest: SearchRequest, idempotencyKey: String? = nil, completion: @escaping (_ data: Search200Response?, _ error: Error?) -> Void)
```

Find pages across the web

Returns up to 10 ranked search results and formatted excerpts. Basic and advanced use the same backend and price.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let searchRequest = search_request(query: "query_example", searchDepth: "searchDepth_example", maxResults: 123, formats: ["formats_example"]) // SearchRequest |
let idempotencyKey = "idempotencyKey_example" // String | Use a unique key per logical operation and reuse it for retries with identical input. (optional)

// Find pages across the web
FarlookAPI.search(searchRequest: searchRequest, idempotencyKey: idempotencyKey) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **searchRequest** | [**SearchRequest**](SearchRequest.md) |  |
 **idempotencyKey** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]

### Return type

[**Search200Response**](Search200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stopMonitor**
```swift
    open class func stopMonitor(id: String, completion: @escaping (_ data: StopMonitor200Response?, _ error: Error?) -> Void)
```

Stop a monitor and delete its history

Permanently delete the schedule, snapshots, history and pending notifications.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let id = "id_example" // String | Monitor ID returned by creation or listing.

// Stop a monitor and delete its history
FarlookAPI.stopMonitor(id: id) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String** | Monitor ID returned by creation or listing. |

### Return type

[**StopMonitor200Response**](StopMonitor200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **usage**
```swift
    open class func usage(completion: @escaping (_ data: Usage200Response?, _ error: Error?) -> Void)
```

Read your workspace balance

Returns the current credit balance, plan and USD balance in integer cents. The workspace is determined by the API key.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK


// Read your workspace balance
FarlookAPI.usage() { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**Usage200Response**](Usage200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **webhookStatus**
```swift
    open class func webhookStatus(id: String, completion: @escaping (_ data: WebhookStatus200Response?, _ error: Error?) -> Void)
```

Read webhook delivery status

Read attempts and delivery status for a job in your workspace.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let id = "id_example" // String | Job ID returned by map, crawl, batch extract or research.

// Read webhook delivery status
FarlookAPI.webhookStatus(id: id) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String** | Job ID returned by map, crawl, batch extract or research. |

### Return type

[**WebhookStatus200Response**](WebhookStatus200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)
