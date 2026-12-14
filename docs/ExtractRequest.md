# ExtractRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. | 
**formats** | **Set<String>** | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional] 
**includeRawHtml** | **Bool** | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. | [optional] [default to false]
**schema** | **AnyCodable** | Optional bounded JSON Schema (object, arrays and primitive types; no external references). | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


