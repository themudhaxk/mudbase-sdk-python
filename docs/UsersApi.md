# mudbase.UsersApi

All URIs are relative to *https://cloud.mudbase.dev*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_me_bootstrap_get**](UsersApi.md#api_me_bootstrap_get) | **GET** /api/me/bootstrap | Dashboard bootstrap (session + orgs + default org + projects)
[**cancel_email_change**](UsersApi.md#cancel_email_change) | **GET** /api/users/email-change/cancel | Cancel a pending email change (abort link)
[**change_password**](UsersApi.md#change_password) | **PATCH** /api/users/password | Change password
[**confirm_email_change**](UsersApi.md#confirm_email_change) | **POST** /api/users/email-change/confirm | Confirm an email address change
[**disable2_fa**](UsersApi.md#disable2_fa) | **POST** /api/users/2fa/disable | Disable 2FA
[**end_all_sessions**](UsersApi.md#end_all_sessions) | **POST** /api/users/sessions/end-all | Sign out all sessions
[**end_all_sessions_for_user**](UsersApi.md#end_all_sessions_for_user) | **POST** /api/users/{userId}/sessions/end-all | Sign out all sessions for a user (server-side)
[**erase_user_data**](UsersApi.md#erase_user_data) | **POST** /api/users/me/erase | Delete user data (GDPR Article 17)
[**export_user_data**](UsersApi.md#export_user_data) | **GET** /api/users/me/export | Export user data (GDPR Article 15)
[**get_current_user**](UsersApi.md#get_current_user) | **GET** /api/users/me | Get current user profile
[**link_o_auth_provider**](UsersApi.md#link_o_auth_provider) | **GET** /api/users/me/oauth-providers/link/{provider} | Link OAuth provider to account
[**list_o_auth_providers**](UsersApi.md#list_o_auth_providers) | **GET** /api/users/me/oauth-providers | List linked OAuth providers
[**request_email_change**](UsersApi.md#request_email_change) | **POST** /api/users/email-change/request | Request an email address change
[**resend_verification_email**](UsersApi.md#resend_verification_email) | **POST** /api/users/resend-verification | Resend verification email
[**setup2_fa**](UsersApi.md#setup2_fa) | **POST** /api/users/2fa/setup | Setup 2FA
[**unlink_o_auth_provider**](UsersApi.md#unlink_o_auth_provider) | **DELETE** /api/users/me/oauth-providers/{provider} | Unlink OAuth provider
[**update_user_profile**](UsersApi.md#update_user_profile) | **PATCH** /api/users/update | Update user profile
[**verify2_fa**](UsersApi.md#verify2_fa) | **POST** /api/users/2fa/verify | Verify and enable 2FA
[**verify_email**](UsersApi.md#verify_email) | **POST** /api/users/verify-email | Verify email address (organization and project)


# **api_me_bootstrap_get**
> ApiMeBootstrapGet200Response api_me_bootstrap_get()

Dashboard bootstrap (session + orgs + default org + projects)

Consolidated dashboard warmup in a single round-trip. Returns the session user, the user's organizations, the resolved default organization, and that org's projects. Shapes match GET /api/auth/session, GET /api/orgs and GET /api/projects.

### Example

* Bearer (JWT) Authentication (OrgBearerAuth):

```python
import mudbase
from mudbase.models.api_me_bootstrap_get200_response import ApiMeBootstrapGet200Response
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)

    try:
        # Dashboard bootstrap (session + orgs + default org + projects)
        api_response = api_instance.api_me_bootstrap_get()
        print("The response of UsersApi->api_me_bootstrap_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->api_me_bootstrap_get: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ApiMeBootstrapGet200Response**](ApiMeBootstrapGet200Response.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Bootstrap payload |  -  |
**401** | Authentication required |  -  |
**500** | Failed to load bootstrap data |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cancel_email_change**
> CancelEmailChange200Response cancel_email_change(token)

Cancel a pending email change (abort link)

Public endpoint. No authentication required.

Called automatically when the account owner clicks the cancel link in the notice
email sent to their current address after a change request was submitted. The link
embeds a single-use token that expires 25 hours after the original request.

The response is always a plain message and never reveals account-specific details.
If the token is invalid, expired, or already used, a generic response is returned
without confirming account existence.


### Example


```python
import mudbase
from mudbase.models.cancel_email_change200_response import CancelEmailChange200Response
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)


# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)
    token = 'token_example' # str | The single-use cancel token embedded in the notice email link.

    try:
        # Cancel a pending email change (abort link)
        api_response = api_instance.cancel_email_change(token)
        print("The response of UsersApi->cancel_email_change:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->cancel_email_change: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**| The single-use cancel token embedded in the notice email link. | 

### Return type

[**CancelEmailChange200Response**](CancelEmailChange200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Always 200 for any token lookup outcome. The &#x60;message&#x60; field indicates what happened:  - &#x60;\&quot;Your email change has been cancelled. No change was made to your account.\&quot;&#x60; - request was pending and is now cancelled. - &#x60;\&quot;This email change request has already been cancelled.\&quot;&#x60; - the token is valid but the request was already in cancelled status (idempotent). - &#x60;\&quot;The email change has already been confirmed and cannot be cancelled.\&quot;&#x60; - the email swap completed before the cancel arrived. - &#x60;\&quot;This cancellation link is not valid or has already been used.\&quot;&#x60; - token not found in the system. - &#x60;\&quot;This cancellation link has expired. The change request also expired and no change was made.\&quot;&#x60; - 25-hour TTL has passed.  |  -  |
**400** | Token query parameter missing from the request. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **change_password**
> MessageResponse change_password(change_password_request)

Change password

Change the current user's password. Accepts JWT Bearer token (OrgBearerAuth or ProjectBearerAuth - both are the same JWT token format). API keys are not supported for this endpoint.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.change_password_request import ChangePasswordRequest
from mudbase.models.message_response import MessageResponse
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)
    change_password_request = {"currentPassword":"OldPassword123!","newPassword":"NewSecurePass123!"} # ChangePasswordRequest | 

    try:
        # Change password
        api_response = api_instance.change_password(change_password_request)
        print("The response of UsersApi->change_password:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->change_password: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **change_password_request** | [**ChangePasswordRequest**](ChangePasswordRequest.md)|  | 

### Return type

[**MessageResponse**](MessageResponse.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Password changed |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **confirm_email_change**
> ConfirmEmailChange200Response confirm_email_change(confirm_email_change_request)

Confirm an email address change

Complete a pending email-address change by submitting the 6-digit code that was sent
to the new address.

On success:
- The user's email address is updated immediately.
- All existing sessions (other devices or browsers) are invalidated.
- A fresh token pair is returned for the calling session so it remains active.
- A `user.email.changed` webhook event is fired (project-scoped users only).

**Attempt limit:** after 5 wrong submissions the pending request is voided. The user
must submit a new request to try again.

**Rate limit:** 10 requests per user (or IP) per 15 minutes.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.confirm_email_change200_response import ConfirmEmailChange200Response
from mudbase.models.confirm_email_change_request import ConfirmEmailChangeRequest
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)
    confirm_email_change_request = {"code":"481923"} # ConfirmEmailChangeRequest | 

    try:
        # Confirm an email address change
        api_response = api_instance.confirm_email_change(confirm_email_change_request)
        print("The response of UsersApi->confirm_email_change:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->confirm_email_change: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **confirm_email_change_request** | [**ConfirmEmailChangeRequest**](ConfirmEmailChangeRequest.md)|  | 

### Return type

[**ConfirmEmailChange200Response**](ConfirmEmailChange200Response.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Email updated. Use the returned token pair immediately. |  -  |
**400** | Bad request. The &#x60;code&#x60; field indicates the specific failure:  | Code | Meaning | |------|---------| | &#x60;WRONG_CODE&#x60; | The submitted code is incorrect. Remaining attempts are noted in &#x60;error&#x60;. | | &#x60;MAX_ATTEMPTS&#x60; | 5 wrong submissions. The pending request is voided. | | &#x60;CODE_EXPIRED&#x60; | The 10-minute TTL has passed. Submit a new request. |  |  -  |
**401** | Authentication required |  -  |
**404** | &#x60;code: NO_PENDING_REQUEST&#x60; - no active email-change request exists for this user. Either none was submitted, or it was already confirmed. Note: a request voided by &#x60;MAX_ATTEMPTS&#x60; keeps its record with &#x60;codeAttempts &gt;&#x3D; 5&#x60; and returns &#x60;MAX_ATTEMPTS&#x60; (400) on subsequent confirm calls, not this code.  |  -  |
**409** | &#x60;code: EMAIL_TAKEN&#x60; - the requested address was registered by another user in the same project between the request and confirm steps. The pending request is cancelled. Submit a new request with a different address.  |  -  |
**429** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **disable2_fa**
> MessageResponse disable2_fa(disable2_fa_request)

Disable 2FA

Disable two-factor authentication for the current user. Requires JWT Bearer token authentication. Both OrgBearerAuth and ProjectBearerAuth are supported (they use the same JWT token format). API keys are not supported for this endpoint.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.disable2_fa_request import Disable2FARequest
from mudbase.models.message_response import MessageResponse
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)
    disable2_fa_request = {"password":"SecurePass123!","token":"123456"} # Disable2FARequest | 

    try:
        # Disable 2FA
        api_response = api_instance.disable2_fa(disable2_fa_request)
        print("The response of UsersApi->disable2_fa:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->disable2_fa: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **disable2_fa_request** | [**Disable2FARequest**](Disable2FARequest.md)|  | 

### Return type

[**MessageResponse**](MessageResponse.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | 2FA disabled |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **end_all_sessions**
> EndAllSessions200Response end_all_sessions()

Sign out all sessions

Revoke every active session for the authenticated end-user across all devices and
browsers. The calling session stays alive and receives a fresh token pair.

Any token issued before this call is rejected on the next authenticated request.

This action writes an audit log entry but does not fire a webhook.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.end_all_sessions200_response import EndAllSessions200Response
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)

    try:
        # Sign out all sessions
        api_response = api_instance.end_all_sessions()
        print("The response of UsersApi->end_all_sessions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->end_all_sessions: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**EndAllSessions200Response**](EndAllSessions200Response.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | All other sessions revoked. Use the returned token pair immediately. |  -  |
**401** | Authentication required |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **end_all_sessions_for_user**
> EndAllSessionsForUser200Response end_all_sessions_for_user(user_id)

Sign out all sessions for a user (server-side)

Server-side endpoint. Requires a project-scoped API key.

Ends all sessions for the specified end-user. The user must belong to the project
associated with the API key. Attempting to act on a user from a different project
returns `404` without leaking account existence.

This is a server-initiated action. No fresh token pair is returned (the caller is
an API key, not a user session). This action writes an audit log entry.

JWT caller tokens are not accepted. End users who want to revoke their own sessions
should use `POST /api/users/sessions/end-all`.


### Example

* Api Key Authentication (ApiKeyAuth):

```python
import mudbase
from mudbase.models.end_all_sessions_for_user200_response import EndAllSessionsForUser200Response
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKeyAuth
configuration.api_key['ApiKeyAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKeyAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)
    user_id = '685acbe0e129932fbb7a0fc2' # str | The MongoDB ObjectId of the user whose sessions should be ended.

    try:
        # Sign out all sessions for a user (server-side)
        api_response = api_instance.end_all_sessions_for_user(user_id)
        print("The response of UsersApi->end_all_sessions_for_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->end_all_sessions_for_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **str**| The MongoDB ObjectId of the user whose sessions should be ended. | 

### Return type

[**EndAllSessionsForUser200Response**](EndAllSessionsForUser200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Sessions ended. |  -  |
**400** | Invalid user ID format. |  -  |
**403** | Forbidden. Either the API key is not scoped to a project, or a user JWT was supplied instead of an API key.  |  -  |
**404** | User not found in this project. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **erase_user_data**
> EraseUserData200Response erase_user_data(erase_user_data_request)

Delete user data (GDPR Article 17)

Request account erasure (right to be forgotten). Anonymizes PII, revokes all sessions
and API keys, and disables the account immediately (not a grace period - the effect is
immediate and irreversible). Accepts JWT Bearer token (OrgBearerAuth or ProjectBearerAuth
- both are the same JWT token format). API keys are not supported for this endpoint.

Requires re-proving your current password (skipped only for OAuth-only accounts with no
password set) and, if 2FA is enabled, a fresh TOTP code - the same step-up re-authentication
already required by the less-destructive `PATCH /api/users/password` and
`POST /api/users/2fa/disable`.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.erase_user_data200_response import EraseUserData200Response
from mudbase.models.erase_user_data_request import EraseUserDataRequest
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)
    erase_user_data_request = {"confirm":"DELETE","currentPassword":"CurrentPassword123!"} # EraseUserDataRequest | 

    try:
        # Delete user data (GDPR Article 17)
        api_response = api_instance.erase_user_data(erase_user_data_request)
        print("The response of UsersApi->erase_user_data:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->erase_user_data: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **erase_user_data_request** | [**EraseUserDataRequest**](EraseUserDataRequest.md)|  | 

### Return type

[**EraseUserData200Response**](EraseUserData200Response.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Account erased |  -  |
**400** | Missing/invalid confirm, currentPassword, or totpToken |  -  |
**401** | Authentication required |  -  |
**409** | Sole owner of one or more organizations - transfer or delete them first |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **export_user_data**
> ExportUserData200Response export_user_data()

Export user data (GDPR Article 15)

Export all user data in JSON format for GDPR data portability compliance. Accepts JWT Bearer token (OrgBearerAuth or ProjectBearerAuth - both are the same JWT token format). API keys are not supported for this endpoint.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.export_user_data200_response import ExportUserData200Response
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)

    try:
        # Export user data (GDPR Article 15)
        api_response = api_instance.export_user_data()
        print("The response of UsersApi->export_user_data:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->export_user_data: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ExportUserData200Response**](ExportUserData200Response.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | User data export |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_current_user**
> GetCurrentUser200Response get_current_user()

Get current user profile

Get the current authenticated user's profile.
Accepts JWT Bearer token (OrgBearerAuth or ProjectBearerAuth - both are the same JWT token format).


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.get_current_user200_response import GetCurrentUser200Response
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)

    try:
        # Get current user profile
        api_response = api_instance.get_current_user()
        print("The response of UsersApi->get_current_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->get_current_user: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**GetCurrentUser200Response**](GetCurrentUser200Response.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | User profile |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **link_o_auth_provider**
> link_o_auth_provider(provider, project_id=project_id)

Link OAuth provider to account

Initiate OAuth flow to link a new provider to the current account. Accepts JWT Bearer token (OrgBearerAuth or ProjectBearerAuth - both are the same JWT token format). API keys are not supported for this endpoint.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)
    provider = 'google' # str | 
    project_id = '65f1a2b3c4d5e6f7a8b9c0d1' # str |  (optional)

    try:
        # Link OAuth provider to account
        api_instance.link_o_auth_provider(provider, project_id=project_id)
    except Exception as e:
        print("Exception when calling UsersApi->link_o_auth_provider: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **provider** | **str**|  | 
 **project_id** | **str**|  | [optional] 

### Return type

void (empty response body)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**302** | Redirect to OAuth provider |  -  |
**400** | Bad request |  -  |
**401** | Authentication required |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_o_auth_providers**
> ListOAuthProviders200Response list_o_auth_providers()

List linked OAuth providers

Get all OAuth providers linked to the current user's account. Accepts JWT Bearer token (OrgBearerAuth or ProjectBearerAuth - both are the same JWT token format). API keys are not supported for this endpoint.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.list_o_auth_providers200_response import ListOAuthProviders200Response
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)

    try:
        # List linked OAuth providers
        api_response = api_instance.list_o_auth_providers()
        print("The response of UsersApi->list_o_auth_providers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->list_o_auth_providers: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ListOAuthProviders200Response**](ListOAuthProviders200Response.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of linked OAuth providers |  -  |
**401** | Authentication required |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **request_email_change**
> RequestEmailChange200Response request_email_change(request_email_change_request)

Request an email address change

Initiate an email-address change for the authenticated end-user.

The user must supply their current password. If the credentials are correct and the
new address is not already taken within the same project, Mudbase:

- Sends a 6-digit confirmation code to the **new** address (expires in 10 minutes).
- Sends a cancel notice with a single-use abort link to the **current** address
  (valid for 25 hours).

Only one pending change request exists per user at a time. A new request cancels
any previous pending one.

**Rate limit:** 3 requests per user (or IP) per hour.

**Restriction:** accounts that authenticate exclusively through a linked provider
(no local password) are rejected with code `NO_PASSWORD`.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.request_email_change200_response import RequestEmailChange200Response
from mudbase.models.request_email_change_request import RequestEmailChangeRequest
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)
    request_email_change_request = {"currentPassword":"MyCurrentP@ss1","newEmail":"new-address@example.com"} # RequestEmailChangeRequest | 

    try:
        # Request an email address change
        api_response = api_instance.request_email_change(request_email_change_request)
        print("The response of UsersApi->request_email_change:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->request_email_change: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request_email_change_request** | [**RequestEmailChangeRequest**](RequestEmailChangeRequest.md)|  | 

### Return type

[**RequestEmailChange200Response**](RequestEmailChange200Response.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Code sent successfully |  -  |
**400** | Bad request. The &#x60;code&#x60; field indicates the specific failure:  | Code | Meaning | |------|---------| | &#x60;WRONG_PASSWORD&#x60; | The supplied &#x60;currentPassword&#x60; is incorrect. | | &#x60;NO_PASSWORD&#x60; | The account has no local password (SSO or OAuth-only). | | &#x60;SAME_EMAIL&#x60; | The new email is the same as the current one. |  |  -  |
**401** | Authentication required |  -  |
**409** | Conflict. &#x60;code: EMAIL_TAKEN&#x60; means another user in the same project already uses that address. Email uniqueness is scoped per project.  |  -  |
**429** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resend_verification_email**
> MessageResponse resend_verification_email()

Resend verification email

Sends a new verification email to the authenticated user. Rate limited
(e.g. 3 requests per 15 minutes per user). For project-scoped users the
link includes project context.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.message_response import MessageResponse
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)

    try:
        # Resend verification email
        api_response = api_instance.resend_verification_email()
        print("The response of UsersApi->resend_verification_email:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->resend_verification_email: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**MessageResponse**](MessageResponse.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Verification email sent |  -  |
**400** | Email already verified |  -  |
**429** | Too many requests (rate limit) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **setup2_fa**
> TwoFASetupResponse setup2_fa()

Setup 2FA

Setup two-factor authentication for the current user. Requires JWT Bearer token authentication. Both OrgBearerAuth and ProjectBearerAuth are supported (they use the same JWT token format). API keys are not supported for this endpoint.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.two_fa_setup_response import TwoFASetupResponse
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)

    try:
        # Setup 2FA
        api_response = api_instance.setup2_fa()
        print("The response of UsersApi->setup2_fa:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->setup2_fa: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**TwoFASetupResponse**](TwoFASetupResponse.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | 2FA setup data |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **unlink_o_auth_provider**
> UnlinkOAuthProvider200Response unlink_o_auth_provider(provider)

Unlink OAuth provider

Remove an OAuth provider from the current account. Cannot unlink if it's the only authentication method. Requires JWT Bearer token authentication. Both OrgBearerAuth and ProjectBearerAuth are supported (they use the same JWT token format). API keys are not supported for this endpoint.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.unlink_o_auth_provider200_response import UnlinkOAuthProvider200Response
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)
    provider = 'github' # str | 

    try:
        # Unlink OAuth provider
        api_response = api_instance.unlink_o_auth_provider(provider)
        print("The response of UsersApi->unlink_o_auth_provider:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->unlink_o_auth_provider: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **provider** | **str**|  | 

### Return type

[**UnlinkOAuthProvider200Response**](UnlinkOAuthProvider200Response.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Provider unlinked successfully |  -  |
**400** | Bad request |  -  |
**401** | Authentication required |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_user_profile**
> UpdateUserProfile200Response update_user_profile(update_user_request)

Update user profile

Update the current user's profile. Requires JWT Bearer token authentication. Both OrgBearerAuth and ProjectBearerAuth are supported (they use the same JWT token format). API keys are not supported for this endpoint.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.update_user_profile200_response import UpdateUserProfile200Response
from mudbase.models.update_user_request import UpdateUserRequest
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)
    update_user_request = {"firstName":"John","lastName":"Doe","avatar":"https://example.com/avatar.jpg"} # UpdateUserRequest | 

    try:
        # Update user profile
        api_response = api_instance.update_user_profile(update_user_request)
        print("The response of UsersApi->update_user_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->update_user_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_user_request** | [**UpdateUserRequest**](UpdateUserRequest.md)|  | 

### Return type

[**UpdateUserProfile200Response**](UpdateUserProfile200Response.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Profile updated |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **verify2_fa**
> MessageResponse verify2_fa(verify2_fa_request)

Verify and enable 2FA

Verify and enable two-factor authentication for the current user. Accepts JWT Bearer token (OrgBearerAuth or ProjectBearerAuth - both are the same JWT token format). API keys are not supported for this endpoint.


### Example

* Bearer (JWT) Authentication (OrgBearerAuth):
* Bearer (JWT) Authentication (ProjectBearerAuth):

```python
import mudbase
from mudbase.models.message_response import MessageResponse
from mudbase.models.verify2_fa_request import Verify2FARequest
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): OrgBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure Bearer authorization (JWT): ProjectBearerAuth
configuration = mudbase.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)
    verify2_fa_request = {"token":"123456"} # Verify2FARequest | 

    try:
        # Verify and enable 2FA
        api_response = api_instance.verify2_fa(verify2_fa_request)
        print("The response of UsersApi->verify2_fa:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->verify2_fa: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **verify2_fa_request** | [**Verify2FARequest**](Verify2FARequest.md)|  | 

### Return type

[**MessageResponse**](MessageResponse.md)

### Authorization

[OrgBearerAuth](../README.md#OrgBearerAuth), [ProjectBearerAuth](../README.md#ProjectBearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | 2FA enabled |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **verify_email**
> MessageResponse verify_email(verify_email_request)

Verify email address (organization and project)

Verifies the user's email using the token from the link sent at signup.
Works for both organization (platform) and project-based signups; the token
is from the verification link (e.g. verify-email?token=... for org, or
verify-email?token=...&project=... for project).


### Example


```python
import mudbase
from mudbase.models.message_response import MessageResponse
from mudbase.models.verify_email_request import VerifyEmailRequest
from mudbase.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://cloud.mudbase.dev
# See configuration.py for a list of all supported configuration parameters.
configuration = mudbase.Configuration(
    host = "https://cloud.mudbase.dev"
)


# Enter a context with an instance of the API client
with mudbase.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mudbase.UsersApi(api_client)
    verify_email_request = {"token":"a1b2c3d4..."} # VerifyEmailRequest | 

    try:
        # Verify email address (organization and project)
        api_response = api_instance.verify_email(verify_email_request)
        print("The response of UsersApi->verify_email:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UsersApi->verify_email: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **verify_email_request** | [**VerifyEmailRequest**](VerifyEmailRequest.md)|  | 

### Return type

[**MessageResponse**](MessageResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Email verified |  -  |
**400** | Invalid verification token |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

