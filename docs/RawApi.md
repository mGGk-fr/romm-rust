# \RawApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_raw_asset_api_raw_assets_path_get**](RawApi.md#get_raw_asset_api_raw_assets_path_get) | **GET** /api/raw/assets/{path} | Get Raw Asset
[**head_raw_asset_api_raw_assets_path_head**](RawApi.md#head_raw_asset_api_raw_assets_path_head) | **HEAD** /api/raw/assets/{path} | Head Raw Asset



## get_raw_asset_api_raw_assets_path_get

> serde_json::Value get_raw_asset_api_raw_assets_path_get(path)
Get Raw Asset

Download a single asset file  Args:     request (Request): Fastapi Request object     path (str): Relative path to the asset file  Returns:     FileResponse: Returns a single asset file  Raises:     HTTPException: 404 if asset not found or access denied

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**path** | **String** |  | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## head_raw_asset_api_raw_assets_path_head

> serde_json::Value head_raw_asset_api_raw_assets_path_head(path)
Head Raw Asset

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**path** | **String** |  | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

