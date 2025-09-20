# \ConfigApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_exclusion_api_config_exclude_post**](ConfigApi.md#add_exclusion_api_config_exclude_post) | **POST** /api/config/exclude | Add Exclusion
[**add_platform_binding_api_config_system_platforms_post**](ConfigApi.md#add_platform_binding_api_config_system_platforms_post) | **POST** /api/config/system/platforms | Add Platform Binding
[**add_platform_version_api_config_system_versions_post**](ConfigApi.md#add_platform_version_api_config_system_versions_post) | **POST** /api/config/system/versions | Add Platform Version
[**delete_exclusion_api_config_exclude_exclusion_type_exclusion_value_delete**](ConfigApi.md#delete_exclusion_api_config_exclude_exclusion_type_exclusion_value_delete) | **DELETE** /api/config/exclude/{exclusion_type}/{exclusion_value} | Delete Exclusion
[**delete_platform_binding_api_config_system_platforms_fs_slug_delete**](ConfigApi.md#delete_platform_binding_api_config_system_platforms_fs_slug_delete) | **DELETE** /api/config/system/platforms/{fs_slug} | Delete Platform Binding
[**delete_platform_version_api_config_system_versions_fs_slug_delete**](ConfigApi.md#delete_platform_version_api_config_system_versions_fs_slug_delete) | **DELETE** /api/config/system/versions/{fs_slug} | Delete Platform Version
[**get_config_api_config_get**](ConfigApi.md#get_config_api_config_get) | **GET** /api/config | Get Config



## add_exclusion_api_config_exclude_post

> serde_json::Value add_exclusion_api_config_exclude_post()
Add Exclusion

Add platform exclusion to the configuration

### Parameters

This endpoint does not need any parameter.

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## add_platform_binding_api_config_system_platforms_post

> serde_json::Value add_platform_binding_api_config_system_platforms_post()
Add Platform Binding

Add platform binding to the configuration

### Parameters

This endpoint does not need any parameter.

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## add_platform_version_api_config_system_versions_post

> serde_json::Value add_platform_version_api_config_system_versions_post()
Add Platform Version

Add platform version to the configuration

### Parameters

This endpoint does not need any parameter.

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_exclusion_api_config_exclude_exclusion_type_exclusion_value_delete

> serde_json::Value delete_exclusion_api_config_exclude_exclusion_type_exclusion_value_delete(exclusion_type, exclusion_value)
Delete Exclusion

Delete platform binding from the configuration

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**exclusion_type** | **String** |  | [required] |
**exclusion_value** | **String** |  | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_platform_binding_api_config_system_platforms_fs_slug_delete

> serde_json::Value delete_platform_binding_api_config_system_platforms_fs_slug_delete(fs_slug)
Delete Platform Binding

Delete platform binding from the configuration

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**fs_slug** | **String** |  | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_platform_version_api_config_system_versions_fs_slug_delete

> serde_json::Value delete_platform_version_api_config_system_versions_fs_slug_delete(fs_slug)
Delete Platform Version

Delete platform version from the configuration

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**fs_slug** | **String** |  | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_config_api_config_get

> models::ConfigResponse get_config_api_config_get()
Get Config

Get config endpoint  Returns:     ConfigResponse: RomM's configuration

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::ConfigResponse**](ConfigResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

