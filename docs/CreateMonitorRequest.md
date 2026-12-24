# CreateMonitorRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**intervalSeconds** | **Int** |  | [optional] [default to 3600]
**maxPages** | **Int** | Include the starting URL. Set above 1 to discover same-origin links. | [optional] [default to 1]
**alerts** | [**CreateMonitorRequestAlerts**](CreateMonitorRequestAlerts.md) |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
