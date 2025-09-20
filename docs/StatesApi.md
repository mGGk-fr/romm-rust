# \StatesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_state_api_states_post**](StatesApi.md#add_state_api_states_post) | **POST** /api/states | Add State
[**delete_states_api_states_delete_post**](StatesApi.md#delete_states_api_states_delete_post) | **POST** /api/states/delete | Delete States
[**get_state_api_states_id_get**](StatesApi.md#get_state_api_states_id_get) | **GET** /api/states/{id} | Get State
[**get_states_api_states_get**](StatesApi.md#get_states_api_states_get) | **GET** /api/states | Get States
[**update_state_api_states_id_put**](StatesApi.md#update_state_api_states_id_put) | **PUT** /api/states/{id} | Update State



## add_state_api_states_post

> models::StateSchema add_state_api_states_post(rom_id, emulator)
Add State

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**rom_id** | **i32** |  | [required] |
**emulator** | Option<**String**> |  |  |

### Return type

[**models::StateSchema**](StateSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_states_api_states_delete_post

> Vec<i32> delete_states_api_states_delete_post()
Delete States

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


## get_state_api_states_id_get

> models::StateSchema get_state_api_states_id_get(id)
Get State

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |

### Return type

[**models::StateSchema**](StateSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_states_api_states_get

> Vec<models::StateSchema> get_states_api_states_get(rom_id, platform_id)
Get States

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**rom_id** | Option<**i32**> |  |  |
**platform_id** | Option<**i32**> |  |  |

### Return type

[**Vec<models::StateSchema>**](StateSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_state_api_states_id_put

> models::StateSchema update_state_api_states_id_put(id)
Update State

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |

### Return type

[**models::StateSchema**](StateSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

