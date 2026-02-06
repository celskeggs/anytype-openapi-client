# anytype_openapi_client.AuthApi

All URIs are relative to *http://127.0.0.1:31009*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_api_key**](AuthApi.md#create_api_key) | **POST** /v1/auth/api_keys | Create API Key
[**create_auth_challenge**](AuthApi.md#create_auth_challenge) | **POST** /v1/auth/challenges | Create Challenge


# **create_api_key**
> CreateApiKeyResponse create_api_key(anytype_version, create_api_key_request)

Create API Key

After receiving a `challenge_id` from the `/v1/auth/challenges` endpoint, the client calls this endpoint to provide the corresponding 4-digit code along with the challenge ID. The endpoint verifies that the challenge solution is correct and, if it is, returns an `api_key`. This endpoint is central to the authentication process, as it validates the user's identity and issues a key that can be used for further interactions with the API.

### Example


```python
import anytype_openapi_client
from anytype_openapi_client.models.create_api_key_request import CreateApiKeyRequest
from anytype_openapi_client.models.create_api_key_response import CreateApiKeyResponse
from anytype_openapi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://127.0.0.1:31009
# See configuration.py for a list of all supported configuration parameters.
configuration = anytype_openapi_client.Configuration(
    host = "http://127.0.0.1:31009"
)


# Enter a context with an instance of the API client
with anytype_openapi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = anytype_openapi_client.AuthApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    create_api_key_request = anytype_openapi_client.CreateApiKeyRequest() # CreateApiKeyRequest | The request body containing the challenge ID and code

    try:
        # Create API Key
        api_response = api_instance.create_api_key(anytype_version, create_api_key_request)
        print("The response of AuthApi->create_api_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthApi->create_api_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **create_api_key_request** | [**CreateApiKeyRequest**](CreateApiKeyRequest.md)| The request body containing the challenge ID and code | 

### Return type

[**CreateApiKeyResponse**](CreateApiKeyResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The API key that can be used in the Authorization header for subsequent requests |  -  |
**400** | Bad request |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_auth_challenge**
> CreateChallengeResponse create_auth_challenge(anytype_version, create_challenge_request)

Create Challenge

Generates a one-time authentication challenge for granting API access to the user's vault. Upon providing a valid `app_name`, the server issues a unique `challenge_id` and displays a 4-digit code within the Anytype Desktop. The `challenge_id` must then be used with the `/v1/auth/api_keys` endpoint to solve the challenge and retrieve an authentication token. This mechanism ensures that only trusted applications and authorized users gain access.

### Example


```python
import anytype_openapi_client
from anytype_openapi_client.models.create_challenge_request import CreateChallengeRequest
from anytype_openapi_client.models.create_challenge_response import CreateChallengeResponse
from anytype_openapi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://127.0.0.1:31009
# See configuration.py for a list of all supported configuration parameters.
configuration = anytype_openapi_client.Configuration(
    host = "http://127.0.0.1:31009"
)


# Enter a context with an instance of the API client
with anytype_openapi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = anytype_openapi_client.AuthApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    create_challenge_request = anytype_openapi_client.CreateChallengeRequest() # CreateChallengeRequest | The request body containing the app name

    try:
        # Create Challenge
        api_response = api_instance.create_auth_challenge(anytype_version, create_challenge_request)
        print("The response of AuthApi->create_auth_challenge:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthApi->create_auth_challenge: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **create_challenge_request** | [**CreateChallengeRequest**](CreateChallengeRequest.md)| The request body containing the app name | 

### Return type

[**CreateChallengeResponse**](CreateChallengeResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The challenge ID associated with the started challenge |  -  |
**400** | Bad request |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

