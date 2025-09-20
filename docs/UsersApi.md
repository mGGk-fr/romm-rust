# \UsersApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_user_api_users_post**](UsersApi.md#add_user_api_users_post) | **POST** /api/users | Add User
[**create_invite_link_api_users_invite_link_post**](UsersApi.md#create_invite_link_api_users_invite_link_post) | **POST** /api/users/invite-link | Create Invite Link
[**create_user_from_invite_api_users_register_post**](UsersApi.md#create_user_from_invite_api_users_register_post) | **POST** /api/users/register | Create User From Invite
[**delete_user_api_users_id_delete**](UsersApi.md#delete_user_api_users_id_delete) | **DELETE** /api/users/{id} | Delete User
[**get_current_user_api_users_me_get**](UsersApi.md#get_current_user_api_users_me_get) | **GET** /api/users/me | Get Current User
[**get_user_api_users_id_get**](UsersApi.md#get_user_api_users_id_get) | **GET** /api/users/{id} | Get User
[**get_users_api_users_get**](UsersApi.md#get_users_api_users_get) | **GET** /api/users | Get Users
[**refresh_retro_achievements_api_users_id_ra_refresh_post**](UsersApi.md#refresh_retro_achievements_api_users_id_ra_refresh_post) | **POST** /api/users/{id}/ra/refresh | Refresh RetroAchievements
[**update_user_api_users_id_put**](UsersApi.md#update_user_api_users_id_put) | **PUT** /api/users/{id} | Update User



## add_user_api_users_post

> models::UserSchema add_user_api_users_post(body_add_user_api_users_post)
Add User

Create user endpoint  Args:     request (Request): Fastapi Requests object     username (str): User username     password (str): User password     email (str): User email     role (str): RomM Role object represented as string  Returns:     UserSchema: Newly created user

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body_add_user_api_users_post** | [**BodyAddUserApiUsersPost**](BodyAddUserApiUsersPost.md) |  | [required] |

### Return type

[**models::UserSchema**](UserSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_invite_link_api_users_invite_link_post

> models::InviteLinkSchema create_invite_link_api_users_invite_link_post(role)
Create Invite Link

Create an invite link for a user.  Args:     request (Request): FastAPI Request object     role (str): The role of the user  Returns:     InviteLinkSchema: Invite link

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**role** | **String** |  | [required] |

### Return type

[**models::InviteLinkSchema**](InviteLinkSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_user_from_invite_api_users_register_post

> models::UserSchema create_user_from_invite_api_users_register_post(body_create_user_from_invite_api_users_register_post)
Create User From Invite

Create user endpoint with invite link  Args:     username (str): User username     email (str): User email     password (str): User password     token (str): Invite link token  Returns:     UserSchema: Newly created user

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body_create_user_from_invite_api_users_register_post** | [**BodyCreateUserFromInviteApiUsersRegisterPost**](BodyCreateUserFromInviteApiUsersRegisterPost.md) |  | [required] |

### Return type

[**models::UserSchema**](UserSchema.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_user_api_users_id_delete

> serde_json::Value delete_user_api_users_id_delete(id)
Delete User

Delete user endpoint  Args:     request (Request): Fastapi Request object     user_id (int): User internal id  Raises:     HTTPException: User is not found in database     HTTPException: User deleting itself     HTTPException: User is the last admin user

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


## get_current_user_api_users_me_get

> models::UserSchema get_current_user_api_users_me_get()
Get Current User

Get current user endpoint  Args:     request (Request): Fastapi Request object  Returns:     UserSchema | None: Current user

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::UserSchema**](UserSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_user_api_users_id_get

> models::UserSchema get_user_api_users_id_get(id)
Get User

Get user endpoint  Args:     request (Request): Fastapi Request object  Returns:     UserSchem: User stored in the RomM's database

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |

### Return type

[**models::UserSchema**](UserSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_users_api_users_get

> Vec<models::UserSchema> get_users_api_users_get()
Get Users

Get all users endpoint  Args:     request (Request): Fastapi Request object  Returns:     list[UserSchema]: All users stored in the RomM's database

### Parameters

This endpoint does not need any parameter.

### Return type

[**Vec<models::UserSchema>**](UserSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## refresh_retro_achievements_api_users_id_ra_refresh_post

> serde_json::Value refresh_retro_achievements_api_users_id_ra_refresh_post(id, body_refresh_retro_achievements_api_users_id_ra_refresh_post)
Refresh RetroAchievements

Refresh RetroAchievements progression data for a user.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | User internal id. | [required] |
**body_refresh_retro_achievements_api_users_id_ra_refresh_post** | Option<[**BodyRefreshRetroAchievementsApiUsersIdRaRefreshPost**](BodyRefreshRetroAchievementsApiUsersIdRaRefreshPost.md)> |  |  |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_user_api_users_id_put

> models::UserSchema update_user_api_users_id_put(id, username, password, email, role, enabled, ra_username, avatar)
Update User

Update user endpoint  Args:     request (Request): Fastapi Requests object     user_id (int): User internal id     form_data (Annotated[UserUpdateForm, Depends): Form Data with user updated info  Raises:     HTTPException: User is not found in database     HTTPException: Username already in use by another user  Returns:     UserSchema: Updated user info

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** |  | [required] |
**username** | Option<**String**> |  |  |
**password** | Option<**String**> |  |  |
**email** | Option<**String**> |  |  |
**role** | Option<**String**> |  |  |
**enabled** | Option<**bool**> |  |  |
**ra_username** | Option<**String**> |  |  |
**avatar** | Option<**std::path::PathBuf**> |  |  |

### Return type

[**models::UserSchema**](UserSchema.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

