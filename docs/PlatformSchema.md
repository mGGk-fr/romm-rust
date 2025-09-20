# PlatformSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**slug** | **String** |  | 
**fs_slug** | **String** |  | 
**rom_count** | **i32** |  | 
**name** | **String** |  | 
**igdb_slug** | Option<**String**> |  | 
**moby_slug** | Option<**String**> |  | 
**custom_name** | Option<**String**> |  | [optional]
**igdb_id** | Option<**i32**> |  | [optional]
**sgdb_id** | Option<**i32**> |  | [optional]
**moby_id** | Option<**i32**> |  | [optional]
**launchbox_id** | Option<**i32**> |  | [optional]
**ss_id** | Option<**i32**> |  | [optional]
**ra_id** | Option<**i32**> |  | [optional]
**hasheous_id** | Option<**i32**> |  | [optional]
**tgdb_id** | Option<**i32**> |  | [optional]
**category** | Option<**String**> |  | [optional]
**generation** | Option<**i32**> |  | [optional]
**family_name** | Option<**String**> |  | [optional]
**family_slug** | Option<**String**> |  | [optional]
**url** | Option<**String**> |  | [optional]
**url_logo** | Option<**String**> |  | [optional]
**firmware** | Option<[**Vec<models::FirmwareSchema>**](FirmwareSchema.md)> |  | [optional]
**aspect_ratio** | Option<**String**> |  | [optional][default to 2 / 3]
**created_at** | **String** |  | 
**updated_at** | **String** |  | 
**fs_size_bytes** | **i32** |  | 
**is_unidentified** | **bool** |  | 
**is_identified** | **bool** |  | 
**missing_from_fs** | **bool** |  | 
**display_name** | **String** |  | [readonly]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


