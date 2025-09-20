# \CollectionsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_collection_api_collections_post**](CollectionsApi.md#add_collection_api_collections_post) | **POST** /api/collections | Add Collection
[**add_smart_collection_api_collections_smart_post**](CollectionsApi.md#add_smart_collection_api_collections_smart_post) | **POST** /api/collections/smart | Add Smart Collection
[**delete_collection_api_collections_id_delete**](CollectionsApi.md#delete_collection_api_collections_id_delete) | **DELETE** /api/collections/{id} | Delete Collection
[**delete_smart_collection_api_collections_smart_id_delete**](CollectionsApi.md#delete_smart_collection_api_collections_smart_id_delete) | **DELETE** /api/collections/smart/{id} | Delete Smart Collection
[**get_collection_api_collections_id_get**](CollectionsApi.md#get_collection_api_collections_id_get) | **GET** /api/collections/{id} | Get Collection
[**get_collections_api_collections_get**](CollectionsApi.md#get_collections_api_collections_get) | **GET** /api/collections | Get Collections
[**get_smart_collection_api_collections_smart_id_get**](CollectionsApi.md#get_smart_collection_api_collections_smart_id_get) | **GET** /api/collections/smart/{id} | Get Smart Collection
[**get_smart_collections_api_collections_smart_get**](CollectionsApi.md#get_smart_collections_api_collections_smart_get) | **GET** /api/collections/smart | Get Smart Collections
[**get_virtual_collection_api_collections_virtual_id_get**](CollectionsApi.md#get_virtual_collection_api_collections_virtual_id_get) | **GET** /api/collections/virtual/{id} | Get Virtual Collection
[**get_virtual_collections_api_collections_virtual_get**](CollectionsApi.md#get_virtual_collections_api_collections_virtual_get) | **GET** /api/collections/virtual | Get Virtual Collections
[**update_collection_api_collections_id_put**](CollectionsApi.md#update_collection_api_collections_id_put) | **PUT** /api/collections/{id} | Update Collection
[**update_smart_collection_api_collections_smart_id_put**](CollectionsApi.md#update_smart_collection_api_collections_smart_id_put) | **PUT** /api/collections/smart/{id} | Update Smart Collection



## add_collection_api_collections_post

> models::CollectionSchema add_collection_api_collections_post(artwork)
Add Collection

Create collection endpoint  Args:     request (Request): Fastapi Request object  Returns:     CollectionSchema: Just created collection

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**artwork** | Option<**std::path::PathBuf**> |  |  |

### Return type

[**models::CollectionSchema**](CollectionSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## add_smart_collection_api_collections_smart_post

> models::SmartCollectionSchema add_smart_collection_api_collections_smart_post()
Add Smart Collection

Create smart collection endpoint  Args:     request (Request): Fastapi Request object  Returns:     SmartCollectionSchema: Just created smart collection

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::SmartCollectionSchema**](SmartCollectionSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_collection_api_collections_id_delete

> serde_json::Value delete_collection_api_collections_id_delete(id)
Delete Collection

Delete collections endpoint  Args:     request (Request): Fastapi Request object     {         \"collections\": List of rom's ids to delete     }  Raises:     HTTPException: Collection not found

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_smart_collection_api_collections_smart_id_delete

> serde_json::Value delete_smart_collection_api_collections_smart_id_delete(id)
Delete Smart Collection

Delete smart collection endpoint  Args:     request (Request): Fastapi Request object     id (int): Smart collection id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_collection_api_collections_id_get

> models::CollectionSchema get_collection_api_collections_id_get(id)
Get Collection

Get collections endpoint  Args:     request (Request): Fastapi Request object     id (int, optional): Collection id. Defaults to None.  Returns:     CollectionSchema: Collection

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |

### Return type

[**models::CollectionSchema**](CollectionSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_collections_api_collections_get

> Vec<models::CollectionSchema> get_collections_api_collections_get()
Get Collections

Get collections endpoint  Args:     request (Request): Fastapi Request object     id (int, optional): Collection id. Defaults to None.  Returns:     list[CollectionSchema]: List of collections

### Parameters

This endpoint does not need any parameter.

### Return type

[**Vec<models::CollectionSchema>**](CollectionSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_smart_collection_api_collections_smart_id_get

> models::SmartCollectionSchema get_smart_collection_api_collections_smart_id_get(id)
Get Smart Collection

Get smart collection endpoint  Args:     request (Request): Fastapi Request object     id (int): Smart collection id  Returns:     SmartCollectionSchema: Smart collection

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |

### Return type

[**models::SmartCollectionSchema**](SmartCollectionSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_smart_collections_api_collections_smart_get

> Vec<models::SmartCollectionSchema> get_smart_collections_api_collections_smart_get()
Get Smart Collections

Get smart collections endpoint  Args:     request (Request): Fastapi Request object  Returns:     list[SmartCollectionSchema]: List of smart collections

### Parameters

This endpoint does not need any parameter.

### Return type

[**Vec<models::SmartCollectionSchema>**](SmartCollectionSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_virtual_collection_api_collections_virtual_id_get

> models::VirtualCollectionSchema get_virtual_collection_api_collections_virtual_id_get(id)
Get Virtual Collection

Get virtual collections endpoint  Args:     request (Request): Fastapi Request object     id (str): Virtual collection id  Returns:     VirtualCollectionSchema: Virtual collection

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::VirtualCollectionSchema**](VirtualCollectionSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_virtual_collections_api_collections_virtual_get

> Vec<models::VirtualCollectionSchema> get_virtual_collections_api_collections_virtual_get(r#type, limit)
Get Virtual Collections

Get virtual collections endpoint  Args:     request (Request): Fastapi Request object  Returns:     list[VirtualCollectionSchema]: List of virtual collections

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**r#type** | **String** |  | [required] |
**limit** | Option<**i32**> |  |  |

### Return type

[**Vec<models::VirtualCollectionSchema>**](VirtualCollectionSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_collection_api_collections_id_put

> models::CollectionSchema update_collection_api_collections_id_put(id, remove_cover, is_public, artwork)
Update Collection

Update collection endpoint  Args:     request (Request): Fastapi Request object  Returns:     CollectionSchema: Updated collection

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |
**remove_cover** | Option<**bool**> |  |  |[default to false]
**is_public** | Option<**bool**> |  |  |
**artwork** | Option<**std::path::PathBuf**> |  |  |

### Return type

[**models::CollectionSchema**](CollectionSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_smart_collection_api_collections_smart_id_put

> models::SmartCollectionSchema update_smart_collection_api_collections_smart_id_put(id, is_public)
Update Smart Collection

Update smart collection endpoint  Args:     request (Request): Fastapi Request object     id (int): Smart collection id  Returns:     SmartCollectionSchema: Updated smart collection

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |
**is_public** | Option<**bool**> |  |  |

### Return type

[**models::SmartCollectionSchema**](SmartCollectionSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

