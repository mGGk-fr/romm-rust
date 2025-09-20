# \AuthApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**auth_openid_api_oauth_openid_get**](AuthApi.md#auth_openid_api_oauth_openid_get) | **GET** /api/oauth/openid | Auth Openid
[**login_api_login_post**](AuthApi.md#login_api_login_post) | **POST** /api/login | Login
[**login_via_openid_api_login_openid_get**](AuthApi.md#login_via_openid_api_login_openid_get) | **GET** /api/login/openid | Login Via Openid
[**logout_api_logout_post**](AuthApi.md#logout_api_logout_post) | **POST** /api/logout | Logout
[**request_password_reset_api_forgot_password_post**](AuthApi.md#request_password_reset_api_forgot_password_post) | **POST** /api/forgot-password | Request Password Reset
[**reset_password_api_reset_password_post**](AuthApi.md#reset_password_api_reset_password_post) | **POST** /api/reset-password | Reset Password
[**token_api_token_post**](AuthApi.md#token_api_token_post) | **POST** /api/token | Token



## auth_openid_api_oauth_openid_get

> serde_json::Value auth_openid_api_oauth_openid_get()
Auth Openid

OIDC callback endpoint  Args:     request (Request): Fastapi Request object  Raises:     OIDCDisabledException: OAuth is disabled     OIDCNotConfiguredException: OAuth not configured     AuthCredentialsException: Invalid credentials     UserDisabledException: Auth is disabled  Returns:     RedirectResponse: Redirect to home page

### Parameters

This endpoint does not need any parameter.

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## login_api_login_post

> serde_json::Value login_api_login_post()
Login

Session login endpoint  Args:     request (Request): Fastapi Request object     credentials: Defaults to Depends(HTTPBasic()).  Raises:     CredentialsException: Invalid credentials     UserDisabledException: Auth is disabled

### Parameters

This endpoint does not need any parameter.

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

[HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## login_via_openid_api_login_openid_get

> serde_json::Value login_via_openid_api_login_openid_get()
Login Via Openid

OIDC login endpoint  Args:     request (Request): Fastapi Request object  Raises:     OIDCDisabledException: OAuth is disabled     OIDCNotConfiguredException: OAuth not configured  Returns:     RedirectResponse: Redirect to OIDC provider

### Parameters

This endpoint does not need any parameter.

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## logout_api_logout_post

> serde_json::Value logout_api_logout_post()
Logout

Session logout endpoint  Args:     request (Request): Fastapi Request object

### Parameters

This endpoint does not need any parameter.

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## request_password_reset_api_forgot_password_post

> serde_json::Value request_password_reset_api_forgot_password_post(body_request_password_reset_api_forgot_password_post)
Request Password Reset

Request a password reset link for the user.  Args:     username (str): Username of the user requesting the reset Returns:     None: Returns 200 OK status

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body_request_password_reset_api_forgot_password_post** | [**BodyRequestPasswordResetApiForgotPasswordPost**](BodyRequestPasswordResetApiForgotPasswordPost.md) |  | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## reset_password_api_reset_password_post

> serde_json::Value reset_password_api_reset_password_post(body_reset_password_api_reset_password_post)
Reset Password

Reset password using the token.  Args:     token (str): Reset token from the URL     new_password (str): New user password  Returns:     None: Returns 200 OK status

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body_reset_password_api_reset_password_post** | [**BodyResetPasswordApiResetPasswordPost**](BodyResetPasswordApiResetPasswordPost.md) |  | [required] |

### Return type

[**serde_json::Value**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## token_api_token_post

> models::TokenResponse token_api_token_post(grant_type, scope, username, password, client_id, client_secret, refresh_token)
Token

OAuth2 token endpoint  Args:     form_data (Annotated[OAuth2RequestForm, Depends): Form Data with OAuth2 info  Raises:     HTTPException: Missing refresh token     HTTPException: Invalid refresh token     HTTPException: Missing username or password     HTTPException: Invalid username or password     HTTPException: Client credentials are not yet supported     HTTPException: Invalid or unsupported grant type     HTTPException: Insufficient scope  Returns:     TokenResponse: TypedDict with the new generated token info

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**grant_type** | Option<**String**> |  |  |[default to password]
**scope** | Option<**String**> |  |  |[default to ]
**username** | Option<**String**> |  |  |
**password** | Option<**String**> |  |  |
**client_id** | Option<**String**> |  |  |
**client_secret** | Option<**String**> |  |  |
**refresh_token** | Option<**String**> |  |  |

### Return type

[**models::TokenResponse**](TokenResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

