# \SearchApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**search_cover_api_search_cover_get**](SearchApi.md#search_cover_api_search_cover_get) | **GET** /api/search/cover | Search Cover
[**search_rom_api_search_roms_get**](SearchApi.md#search_rom_api_search_roms_get) | **GET** /api/search/roms | Search Rom



## search_cover_api_search_cover_get

> Vec<models::SearchCoverSchema> search_cover_api_search_cover_get(search_term)
Search Cover

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**search_term** | Option<**String**> |  |  |[default to ]

### Return type

[**Vec<models::SearchCoverSchema>**](SearchCoverSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## search_rom_api_search_roms_get

> Vec<models::SearchRomSchema> search_rom_api_search_roms_get(rom_id, search_term, search_by)
Search Rom

Search for rom in metadata providers  Args:     request (Request): FastAPI request     rom_id (int): Rom ID     source (str): Source of the rom     search_term (str, optional): Search term. Defaults to None.     search_by (str, optional): Search by name or ID. Defaults to \"name\".     search_extended (bool, optional): Search extended info. Defaults to False.  Returns:     list[SearchRomSchema]: List of matched roms

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**rom_id** | **i32** |  | [required] |
**search_term** | Option<**String**> |  |  |
**search_by** | Option<**String**> |  |  |[default to name]

### Return type

[**Vec<models::SearchRomSchema>**](SearchRomSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

