# SmartCollectionSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** |  | 
**description** | Option<**String**> |  | [optional][default to ]
**rom_ids** | **Vec<i32>** |  | 
**rom_count** | **i32** |  | 
**path_cover_small** | Option<**String**> |  | 
**path_cover_large** | Option<**String**> |  | 
**path_covers_small** | **Vec<String>** |  | 
**path_covers_large** | **Vec<String>** |  | 
**is_public** | Option<**bool**> |  | [optional][default to false]
**is_favorite** | Option<**bool**> |  | [optional][default to false]
**is_virtual** | Option<**bool**> |  | [optional][default to false]
**is_smart** | Option<**bool**> |  | [optional][default to true]
**created_at** | **String** |  | 
**updated_at** | **String** |  | 
**id** | **i32** |  | 
**filter_criteria** | [**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md) |  | 
**filter_summary** | **String** |  | 
**user_id** | **i32** |  | 
**user__username** | **String** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


