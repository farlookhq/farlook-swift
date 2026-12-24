# GetMonitor200ResponseMonitor

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  |
**url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**intervalSeconds** | **Int** |  | [default to 3600]
**maxPages** | **Int** | Include the starting URL. Set above 1 to discover same-origin links. | [default to 1]
**channels** | **[String]** |  |
**status** | **String** |  |
**checkedAt** | **String** |  |
**nextCheckAt** | **String** |  |
**failures** | **Int** |  |
**lastChange** | **AnyCodable** |  |
**pages** | [GetMonitor200ResponseMonitorPagesInner] | Included for site monitors. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
