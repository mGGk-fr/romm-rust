# \FirmwareApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_firmware_api_firmware_post**](FirmwareApi.md#add_firmware_api_firmware_post) | **POST** /api/firmware | Add Firmware
[**delete_firmware_api_firmware_delete_post**](FirmwareApi.md#delete_firmware_api_firmware_delete_post) | **POST** /api/firmware/delete | Delete Firmware
[**get_firmware_api_firmware_id_get**](FirmwareApi.md#get_firmware_api_firmware_id_get) | **GET** /api/firmware/{id} | Get Firmware
[**get_firmware_content_api_firmware_id_content_file_name_get**](FirmwareApi.md#get_firmware_content_api_firmware_id_content_file_name_get) | **GET** /api/firmware/{id}/content/{file_name} | Get Firmware Content
[**get_platform_firmware_api_firmware_get**](FirmwareApi.md#get_platform_firmware_api_firmware_get) | **GET** /api/firmware | Get Platform Firmware
[**head_firmware_content_api_firmware_id_content_file_name_head**](FirmwareApi.md#head_firmware_content_api_firmware_id_content_file_name_head) | **HEAD** /api/firmware/{id}/content/{file_name} | Head Firmware Content



## add_firmware_api_firmware_post

> models::AddFirmwareResponse add_firmware_api_firmware_post(platform_id, files)
Add Firmware

Upload firmware files endpoint  Args:     request (Request): Fastapi Request object     platform_slug (str): Slug of the platform where to upload the files     files (list[UploadFile], optional): List of files to upload  Raises:     HTTPException  Returns:     AddFirmwareResponse: Standard message response

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform_id** | **i32** |  | [required] |
**files** | [**Vec<std::path::PathBuf>**](std::path::PathBuf.md) |  | [required] |

### Return type

[**models::AddFirmwareResponse**](AddFirmwareResponse.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_firmware_api_firmware_delete_post

> models::BulkOperationResponse delete_firmware_api_firmware_delete_post()
Delete Firmware

Delete firmware endpoint  Args:     request (Request): Fastapi Request object.         {             \"firmware\": List of firmware IDs to delete         }     delete_from_fs (bool, optional): Flag to delete rom from filesystem. Defaults to False.  Returns:     BulkOperationResponse: Bulk operation response with details

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::BulkOperationResponse**](BulkOperationResponse.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_firmware_api_firmware_id_get

> models::FirmwareSchema get_firmware_api_firmware_id_get(id)
Get Firmware

Get firmware endpoint  Args:     request (Request): Fastapi Request object     id (int): Firmware internal id  Returns:     FirmwareSchema: Firmware stored in the database

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |

### Return type

[**models::FirmwareSchema**](FirmwareSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_firmware_content_api_firmware_id_content_file_name_get

> serde_json::Value get_firmware_content_api_firmware_id_content_file_name_get(id, file_name)
Get Firmware Content

Download firmware endpoint  Args:     request (Request): Fastapi Request object     id (int): Rom internal id     file_name (str): Required due to a bug in emulatorjs  Returns:     FileResponse: Returns the firmware file

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |
**file_name** | **String** |  | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_platform_firmware_api_firmware_get

> Vec<models::FirmwareSchema> get_platform_firmware_api_firmware_get(platform_id)
Get Platform Firmware

Get firmware endpoint  Args:     request (Request): Fastapi Request object  Returns:     list[FirmwareSchema]: Firmware stored in the database

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform_id** | Option<**i32**> |  |  |

### Return type

[**Vec<models::FirmwareSchema>**](FirmwareSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## head_firmware_content_api_firmware_id_content_file_name_head

> serde_json::Value head_firmware_content_api_firmware_id_content_file_name_head(id, file_name)
Head Firmware Content

Head firmware content endpoint  Args:     request (Request): Fastapi Request object     id (int): Rom internal id     file_name (str): Required due to a bug in emulatorjs  Returns:     FileResponse: Returns the response with headers

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |
**file_name** | **String** |  | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

