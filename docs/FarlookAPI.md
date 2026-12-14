# FarlookAPI

All URIs are relative to *https://farlook.invalid*

Method | HTTP request | Description
------------- | ------------- | -------------
[**batchExtract**](FarlookAPI.md#batchextract) | **POST** /v1/batch-extract | Extract a list of public pages
[**cancelJob**](FarlookAPI.md#canceljob) | **POST** /v1/jobs/{id}/cancel | Cancel a job
[**crawl**](FarlookAPI.md#crawl) | **POST** /v1/crawl | Read a bounded set of site pages
[**extract**](FarlookAPI.md#extract) | **POST** /v1/extract | Turn a page into readable content
[**job**](FarlookAPI.md#job) | **GET** /v1/jobs/{id} | Get a job and its result
[**jobs**](FarlookAPI.md#jobs) | **GET** /v1/jobs | List background jobs
[**logs**](FarlookAPI.md#logs) | **GET** /v1/logs | List request logs
[**map**](FarlookAPI.md#map) | **POST** /v1/map | Discover page and sitemap URLs
[**registerWebhook**](FarlookAPI.md#registerwebhook) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook
[**research**](FarlookAPI.md#research) | **POST** /v1/research | Generate a source-linked report
[**search**](FarlookAPI.md#search) | **POST** /v1/search | Find pages across the web
[**usage**](FarlookAPI.md#usage) | **GET** /v1/usage | Read your workspace balance
[**webhookStatus**](FarlookAPI.md#webhookstatus) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status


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

# **extract**
```swift
    open class func extract(extractRequest: ExtractRequest, idempotencyKey: String? = nil, completion: @escaping (_ data: Extract200Response?, _ error: Error?) -> Void)
```

Turn a page into readable content

Fetches one public HTML page and extracts its main content. Optional schema requests structured JSON from the configured model. No JavaScript rendering, browser interactions, PDF/OCR or external-provider fallback.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import FarlookSDK

let extractRequest = extract_request(url: "url_example", formats: ["formats_example"], includeRawHtml: false, schema: 123) // ExtractRequest | 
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

Searches for up to 10 source URLs for mini or 20 for pro, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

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

# **search**
```swift
    open class func search(searchRequest: SearchRequest, idempotencyKey: String? = nil, completion: @escaping (_ data: Search200Response?, _ error: Error?) -> Void)
```

Find pages across the web

Returns ranked search results and formatted search excerpts. Basic and advanced use the same backend. Requested results are billed in blocks of ten.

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

