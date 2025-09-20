# UserSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i32** |  | 
**username** | **String** |  | 
**email** | Option<**String**> |  | 
**enabled** | **bool** |  | 
**role** | [**models::Role**](Role.md) |  | 
**oauth_scopes** | **Vec<String>** |  | 
**avatar_path** | **String** |  | 
**last_login** | Option<**String**> |  | 
**last_active** | Option<**String**> |  | 
**ra_username** | Option<**String**> |  | [optional]
**ra_progression** | Option<[**models::RaProgression**](RAProgression.md)> |  | [optional]
**created_at** | **String** |  | 
**updated_at** | **String** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


