# \FeedsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**platforms_webrcade_feed_api_webrcade_feed_get**](FeedsApi.md#platforms_webrcade_feed_api_webrcade_feed_get) | **GET** /api/webrcade/feed | Platforms Webrcade Feed
[**tinfoil_index_feed_api_tinfoil_feed_get**](FeedsApi.md#tinfoil_index_feed_api_tinfoil_feed_get) | **GET** /api/tinfoil/feed | Tinfoil Index Feed



## platforms_webrcade_feed_api_webrcade_feed_get

> models::WebrcadeFeedSchema platforms_webrcade_feed_api_webrcade_feed_get()
Platforms Webrcade Feed

Get webrcade feed endpoint https://docs.webrcade.com/feeds/format/  Args:     request (Request): Fastapi Request object  Returns:     WebrcadeFeedSchema: Webrcade feed object schema

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::WebrcadeFeedSchema**](WebrcadeFeedSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## tinfoil_index_feed_api_tinfoil_feed_get

> models::TinfoilFeedSchema tinfoil_index_feed_api_tinfoil_feed_get(slug)
Tinfoil Index Feed

Get tinfoil custom index feed endpoint https://blawar.github.io/tinfoil/custom_index/  Args:     request (Request): Fastapi Request object     slug (str, optional): Platform slug. Defaults to \"switch\".  Returns:     TinfoilFeedSchema: Tinfoil feed object schema

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | Option<**String**> |  |  |[default to switch]

### Return type

[**models::TinfoilFeedSchema**](TinfoilFeedSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

