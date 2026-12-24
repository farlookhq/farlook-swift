# RewindRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**compareAsOf** | **String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. | [optional]
**formats** | **[String]** |  | [optional]
**snapshotAsOf** | **String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. | [optional]
**summary** | **[String: AnyCodable]** | Request a summary with true or an object. Optional bounded JSON Schema for structured results. | [optional]
**highlights** | **[String: AnyCodable]** | Request excerpts with true or an object. Set semantic to use AI. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
