# \RomsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_rom_api_roms_post**](RomsApi.md#add_rom_api_roms_post) | **POST** /api/roms | Add Rom
[**add_rom_manuals_api_roms_id_manuals_post**](RomsApi.md#add_rom_manuals_api_roms_id_manuals_post) | **POST** /api/roms/{id}/manuals | Add Rom Manuals
[**delete_roms_api_roms_delete_post**](RomsApi.md#delete_roms_api_roms_delete_post) | **POST** /api/roms/delete | Delete Roms
[**get_rom_api_roms_id_get**](RomsApi.md#get_rom_api_roms_id_get) | **GET** /api/roms/{id} | Get Rom
[**get_rom_content_api_roms_id_content_file_name_get**](RomsApi.md#get_rom_content_api_roms_id_content_file_name_get) | **GET** /api/roms/{id}/content/{file_name} | Get Rom Content
[**get_romfile_api_romsfiles_id_get**](RomsApi.md#get_romfile_api_romsfiles_id_get) | **GET** /api/romsfiles/{id} | Get Romfile
[**get_romfile_content_api_romsfiles_id_content_file_name_get**](RomsApi.md#get_romfile_content_api_romsfiles_id_content_file_name_get) | **GET** /api/romsfiles/{id}/content/{file_name} | Get Romfile Content
[**get_roms_api_roms_get**](RomsApi.md#get_roms_api_roms_get) | **GET** /api/roms | Get Roms
[**head_rom_content_api_roms_id_content_file_name_head**](RomsApi.md#head_rom_content_api_roms_id_content_file_name_head) | **HEAD** /api/roms/{id}/content/{file_name} | Head Rom Content
[**update_rom_api_roms_id_put**](RomsApi.md#update_rom_api_roms_id_put) | **PUT** /api/roms/{id} | Update Rom
[**update_rom_user_api_roms_id_props_put**](RomsApi.md#update_rom_user_api_roms_id_props_put) | **PUT** /api/roms/{id}/props | Update Rom User



## add_rom_api_roms_post

> serde_json::Value add_rom_api_roms_post(x_upload_platform, x_upload_filename)
Add Rom

Upload a single rom.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_upload_platform** | **i32** | Platform internal id. | [required] |
**x_upload_filename** | **String** | The name of the file being uploaded. | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## add_rom_manuals_api_roms_id_manuals_post

> serde_json::Value add_rom_manuals_api_roms_id_manuals_post(id, x_upload_filename)
Add Rom Manuals

Upload manuals for a rom.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | Rom internal id. | [required] |
**x_upload_filename** | **String** | The name of the file being uploaded. | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_roms_api_roms_delete_post

> models::BulkOperationResponse delete_roms_api_roms_delete_post(body_delete_roms_api_roms_delete_post)
Delete Roms

Delete roms.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body_delete_roms_api_roms_delete_post** | [**BodyDeleteRomsApiRomsDeletePost**](BodyDeleteRomsApiRomsDeletePost.md) |  | [required] |

### Return type

[**models::BulkOperationResponse**](BulkOperationResponse.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_rom_api_roms_id_get

> models::DetailedRomSchema get_rom_api_roms_id_get(id)
Get Rom

Retrieve a rom by ID.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | Rom internal id. | [required] |

### Return type

[**models::DetailedRomSchema**](DetailedRomSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_rom_content_api_roms_id_content_file_name_get

> serde_json::Value get_rom_content_api_roms_id_content_file_name_get(id, file_name, file_ids)
Get Rom Content

Download a rom.  This endpoint serves the content of the requested rom, as: - A single file for single file roms. - A zipped file for multi-part roms, including a .m3u file if applicable.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | Rom internal id. | [required] |
**file_name** | **String** | Zip file output name | [required] |
**file_ids** | Option<**String**> | Comma-separated list of file ids to download for multi-part roms. |  |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_romfile_api_romsfiles_id_get

> models::RomFileSchema get_romfile_api_romsfiles_id_get(id)
Get Romfile

Retrieve a rom file by ID.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | Rom file internal id. | [required] |

### Return type

[**models::RomFileSchema**](RomFileSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_romfile_content_api_romsfiles_id_content_file_name_get

> serde_json::Value get_romfile_content_api_romsfiles_id_content_file_name_get(id, file_name)
Get Romfile Content

Download a rom file.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | Rom file internal id. | [required] |
**file_name** | **String** | File name to download | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_roms_api_roms_get

> models::CustomLimitOffsetPageSimpleRomSchema get_roms_api_roms_get(with_char_index, search_term, platform_id, collection_id, virtual_collection_id, smart_collection_id, matched, favourite, duplicate, playable, missing, has_ra, verified, group_by_meta_id, selected_genre, selected_franchise, selected_collection, selected_company, selected_age_rating, selected_status, selected_region, selected_language, order_by, order_dir, limit, offset)
Get Roms

Retrieve roms.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**with_char_index** | Option<**bool**> | Whether to get the char index. |  |[default to true]
**search_term** | Option<**String**> | Search term to filter roms. |  |
**platform_id** | Option<**i32**> | Platform internal id. |  |
**collection_id** | Option<**i32**> | Collection internal id. |  |
**virtual_collection_id** | Option<**String**> | Virtual collection internal id. |  |
**smart_collection_id** | Option<**i32**> | Smart collection internal id. |  |
**matched** | Option<**bool**> | Whether the rom matched a metadata source. |  |
**favourite** | Option<**bool**> | Whether the rom is marked as favourite. |  |
**duplicate** | Option<**bool**> | Whether the rom is marked as duplicate. |  |
**playable** | Option<**bool**> | Whether the rom is playable from the browser. |  |
**missing** | Option<**bool**> | Whether the rom is missing from the filesystem. |  |
**has_ra** | Option<**bool**> | Whether the rom has RetroAchievements data. |  |
**verified** | Option<**bool**> | Whether the rom is verified by Hasheous from the filesystem. |  |
**group_by_meta_id** | Option<**bool**> | Whether to group roms by metadata ID (IGDB / Moby / ScreenScraper / RetroAchievements / LaunchBox). |  |[default to false]
**selected_genre** | Option<**String**> | Associated genre. |  |
**selected_franchise** | Option<**String**> | Associated franchise. |  |
**selected_collection** | Option<**String**> | Associated collection. |  |
**selected_company** | Option<**String**> | Associated company. |  |
**selected_age_rating** | Option<**String**> | Associated age rating. |  |
**selected_status** | Option<**String**> | Game status, set by the current user. |  |
**selected_region** | Option<**String**> | Associated region tag. |  |
**selected_language** | Option<**String**> | Associated language tag. |  |
**order_by** | Option<**String**> | Field to order results by. |  |[default to name]
**order_dir** | Option<**String**> | Order direction, either 'asc' or 'desc'. |  |[default to asc]
**limit** | Option<**i32**> | Page size limit |  |[default to 50]
**offset** | Option<**i32**> | Page offset |  |[default to 0]

### Return type

[**models::CustomLimitOffsetPageSimpleRomSchema**](CustomLimitOffsetPage_SimpleRomSchema_.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## head_rom_content_api_roms_id_content_file_name_head

> serde_json::Value head_rom_content_api_roms_id_content_file_name_head(id, file_name, file_ids)
Head Rom Content

Retrieve head information for a rom file download.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | Rom internal id. | [required] |
**file_name** | **String** | File name to download | [required] |
**file_ids** | Option<**String**> | Comma-separated list of file ids to download for multi-part roms. |  |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_rom_api_roms_id_put

> models::DetailedRomSchema update_rom_api_roms_id_put(id, remove_cover, unmatch_metadata, artwork)
Update Rom

Update a rom.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | Rom internal id. | [required] |
**remove_cover** | Option<**bool**> | Whether to remove the cover image for this rom. |  |[default to false]
**unmatch_metadata** | Option<**bool**> | Whether to remove the metadata matches for this game. |  |[default to false]
**artwork** | Option<**std::path::PathBuf**> |  |  |

### Return type

[**models::DetailedRomSchema**](DetailedRomSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_rom_user_api_roms_id_props_put

> models::RomUserSchema update_rom_user_api_roms_id_props_put(id, body_update_rom_user_api_roms_id_props_put)
Update Rom User

Update rom data associated to the current user.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | Rom internal id. | [required] |
**body_update_rom_user_api_roms_id_props_put** | Option<[**BodyUpdateRomUserApiRomsIdPropsPut**](BodyUpdateRomUserApiRomsIdPropsPut.md)> |  |  |

### Return type

[**models::RomUserSchema**](RomUserSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

