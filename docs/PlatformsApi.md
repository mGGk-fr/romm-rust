# \PlatformsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_platform_api_platforms_post**](PlatformsApi.md#add_platform_api_platforms_post) | **POST** /api/platforms | Add Platform
[**delete_platform_api_platforms_id_delete**](PlatformsApi.md#delete_platform_api_platforms_id_delete) | **DELETE** /api/platforms/{id} | Delete Platform
[**get_platform_api_platforms_id_get**](PlatformsApi.md#get_platform_api_platforms_id_get) | **GET** /api/platforms/{id} | Get Platform
[**get_platforms_api_platforms_get**](PlatformsApi.md#get_platforms_api_platforms_get) | **GET** /api/platforms | Get Platforms
[**get_supported_platforms_api_platforms_supported_get**](PlatformsApi.md#get_supported_platforms_api_platforms_supported_get) | **GET** /api/platforms/supported | Get Supported Platforms
[**update_platform_api_platforms_id_put**](PlatformsApi.md#update_platform_api_platforms_id_put) | **PUT** /api/platforms/{id} | Update Platform



## add_platform_api_platforms_post

> models::PlatformSchema add_platform_api_platforms_post(body_add_platform_api_platforms_post)
Add Platform

Create a platform.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body_add_platform_api_platforms_post** | [**BodyAddPlatformApiPlatformsPost**](BodyAddPlatformApiPlatformsPost.md) |  | [required] |

### Return type

[**models::PlatformSchema**](PlatformSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_platform_api_platforms_id_delete

> serde_json::Value delete_platform_api_platforms_id_delete(id)
Delete Platform

Delete a platform.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | Platform id. | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_platform_api_platforms_id_get

> models::PlatformSchema get_platform_api_platforms_id_get(id)
Get Platform

Retrieve a platform by ID.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | Platform id. | [required] |

### Return type

[**models::PlatformSchema**](PlatformSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_platforms_api_platforms_get

> Vec<models::PlatformSchema> get_platforms_api_platforms_get()
Get Platforms

Retrieve platforms.

### Parameters

This endpoint does not need any parameter.

### Return type

[**Vec<models::PlatformSchema>**](PlatformSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_supported_platforms_api_platforms_supported_get

> Vec<models::PlatformSchema> get_supported_platforms_api_platforms_supported_get()
Get Supported Platforms

Retrieve the list of supported platforms.

### Parameters

This endpoint does not need any parameter.

### Return type

[**Vec<models::PlatformSchema>**](PlatformSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_platform_api_platforms_id_put

> models::PlatformSchema update_platform_api_platforms_id_put(id, body_update_platform_api_platforms_id_put)
Update Platform

Update a platform.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | Platform id. | [required] |
**body_update_platform_api_platforms_id_put** | Option<[**BodyUpdatePlatformApiPlatformsIdPut**](BodyUpdatePlatformApiPlatformsIdPut.md)> |  |  |

### Return type

[**models::PlatformSchema**](PlatformSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

