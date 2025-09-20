# \SavesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_save_api_saves_post**](SavesApi.md#add_save_api_saves_post) | **POST** /api/saves | Add Save
[**delete_saves_api_saves_delete_post**](SavesApi.md#delete_saves_api_saves_delete_post) | **POST** /api/saves/delete | Delete Saves
[**get_save_api_saves_id_get**](SavesApi.md#get_save_api_saves_id_get) | **GET** /api/saves/{id} | Get Save
[**get_saves_api_saves_get**](SavesApi.md#get_saves_api_saves_get) | **GET** /api/saves | Get Saves
[**update_save_api_saves_id_put**](SavesApi.md#update_save_api_saves_id_put) | **PUT** /api/saves/{id} | Update Save



## add_save_api_saves_post

> models::SaveSchema add_save_api_saves_post(rom_id, emulator)
Add Save

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**rom_id** | **i32** |  | [required] |
**emulator** | Option<**String**> |  |  |

### Return type

[**models::SaveSchema**](SaveSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_saves_api_saves_delete_post

> Vec<i32> delete_saves_api_saves_delete_post()
Delete Saves

### Parameters

This endpoint does not need any parameter.

### Return type

**Vec<i32>**

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_save_api_saves_id_get

> models::SaveSchema get_save_api_saves_id_get(id)
Get Save

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |

### Return type

[**models::SaveSchema**](SaveSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_saves_api_saves_get

> Vec<models::SaveSchema> get_saves_api_saves_get(rom_id, platform_id)
Get Saves

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**rom_id** | Option<**i32**> |  |  |
**platform_id** | Option<**i32**> |  |  |

### Return type

[**Vec<models::SaveSchema>**](SaveSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_save_api_saves_id_put

> models::SaveSchema update_save_api_saves_id_put(id)
Update Save

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |

### Return type

[**models::SaveSchema**](SaveSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

