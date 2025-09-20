# DetailedRomSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**igdb_id** | Option<**i32**> |  | 
**sgdb_id** | Option<**i32**> |  | 
**moby_id** | Option<**i32**> |  | 
**ss_id** | Option<**i32**> |  | 
**ra_id** | Option<**i32**> |  | 
**launchbox_id** | Option<**i32**> |  | 
**hasheous_id** | Option<**i32**> |  | 
**tgdb_id** | Option<**i32**> |  | 
**platform_id** | **i32** |  | 
**platform_slug** | **String** |  | 
**platform_fs_slug** | **String** |  | 
**platform_name** | **String** |  | 
**platform_custom_name** | Option<**String**> |  | 
**platform_display_name** | **String** |  | 
**fs_name** | **String** |  | 
**fs_name_no_tags** | **String** |  | 
**fs_name_no_ext** | **String** |  | 
**fs_extension** | **String** |  | 
**fs_path** | **String** |  | 
**fs_size_bytes** | **i32** |  | 
**name** | Option<**String**> |  | 
**slug** | Option<**String**> |  | 
**summary** | Option<**String**> |  | 
**alternative_names** | **Vec<String>** |  | 
**youtube_video_id** | Option<**String**> |  | 
**metadatum** | [**models::RomMetadataSchema**](RomMetadataSchema.md) |  | 
**igdb_metadata** | Option<[**models::RomIgdbMetadata**](RomIGDBMetadata.md)> |  | 
**moby_metadata** | Option<[**models::RomMobyMetadata**](RomMobyMetadata.md)> |  | 
**ss_metadata** | Option<[**models::RomSsMetadata**](RomSSMetadata.md)> |  | 
**launchbox_metadata** | Option<[**models::RomLaunchboxMetadata**](RomLaunchboxMetadata.md)> |  | 
**hasheous_metadata** | Option<[**models::RomHasheousMetadata**](RomHasheousMetadata.md)> |  | 
**path_cover_small** | Option<**String**> |  | 
**path_cover_large** | Option<**String**> |  | 
**url_cover** | Option<**String**> |  | 
**has_manual** | **bool** |  | 
**path_manual** | Option<**String**> |  | 
**url_manual** | Option<**String**> |  | 
**is_unidentified** | **bool** |  | 
**is_identified** | **bool** |  | 
**revision** | Option<**String**> |  | 
**regions** | **Vec<String>** |  | 
**languages** | **Vec<String>** |  | 
**tags** | **Vec<String>** |  | 
**crc_hash** | Option<**String**> |  | 
**md5_hash** | Option<**String**> |  | 
**sha1_hash** | Option<**String**> |  | 
**multi** | **bool** |  | 
**files** | [**Vec<models::RomFileSchema>**](RomFileSchema.md) |  | 
**full_path** | **String** |  | 
**created_at** | **String** |  | 
**updated_at** | **String** |  | 
**missing_from_fs** | **bool** |  | 
**siblings** | [**Vec<models::SiblingRomSchema>**](SiblingRomSchema.md) |  | 
**rom_user** | [**models::RomUserSchema**](RomUserSchema.md) |  | 
**merged_ra_metadata** | Option<[**models::RomRaMetadata**](RomRAMetadata.md)> |  | 
**merged_screenshots** | **Vec<String>** |  | 
**user_saves** | [**Vec<models::SaveSchema>**](SaveSchema.md) |  | 
**user_states** | [**Vec<models::StateSchema>**](StateSchema.md) |  | 
**user_screenshots** | [**Vec<models::ScreenshotSchema>**](ScreenshotSchema.md) |  | 
**user_notes** | [**Vec<models::UserNotesSchema>**](UserNotesSchema.md) |  | 
**user_collections** | [**Vec<models::UserCollectionSchema>**](UserCollectionSchema.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


