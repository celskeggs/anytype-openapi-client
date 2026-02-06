# anytype_openapi_client.MembersApi

All URIs are relative to *http://127.0.0.1:31009*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_member**](MembersApi.md#get_member) | **GET** /v1/spaces/{space_id}/members/{member_id} | Get member
[**list_members**](MembersApi.md#list_members) | **GET** /v1/spaces/{space_id}/members | List members


# **get_member**
> MemberResponse get_member(anytype_version, space_id, member_id)

Get member

Fetches detailed information about a single member within a space. The endpoint returns the member’s identifier, name, icon, identity, global name, status and role. The member_id path parameter can be provided as either the member's ID (starting  with `_participant`) or the member's identity. This is useful for user profile pages, permission management, and displaying member-specific information in collaborative environments.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.member_response import MemberResponse
from anytype_openapi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://127.0.0.1:31009
# See configuration.py for a list of all supported configuration parameters.
configuration = anytype_openapi_client.Configuration(
    host = "http://127.0.0.1:31009"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerauth
configuration = anytype_openapi_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with anytype_openapi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = anytype_openapi_client.MembersApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to get the member from; must be retrieved from ListSpaces endpoint
    member_id = 'member_id_example' # str | Member ID or Identity; must be retrieved from ListMembers endpoint or obtained from response context

    try:
        # Get member
        api_response = api_instance.get_member(anytype_version, space_id, member_id)
        print("The response of MembersApi->get_member:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembersApi->get_member: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to get the member from; must be retrieved from ListSpaces endpoint | 
 **member_id** | **str**| Member ID or Identity; must be retrieved from ListMembers endpoint or obtained from response context | 

### Return type

[**MemberResponse**](MemberResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The member details |  -  |
**401** | Unauthorized |  -  |
**404** | Member not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_members**
> PaginatedResponseMember list_members(anytype_version, space_id, offset=offset, limit=limit)

List members

Returns a paginated list of members belonging to the specified space. Each member record includes the member's profile ID, name, icon (which may be derived from an emoji or image), network identity, global name, status (e.g. joining, active) and role (e.g. Viewer, Editor, Owner). This endpoint supports collaborative features by allowing clients to show who is in a space and manage access rights.
Supports dynamic filtering via query parameters (e.g., ?name[ne]=john). See FilterCondition enum for available conditions.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.paginated_response_member import PaginatedResponseMember
from anytype_openapi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://127.0.0.1:31009
# See configuration.py for a list of all supported configuration parameters.
configuration = anytype_openapi_client.Configuration(
    host = "http://127.0.0.1:31009"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerauth
configuration = anytype_openapi_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with anytype_openapi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = anytype_openapi_client.MembersApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to list members for; must be retrieved from ListSpaces endpoint
    offset = 0 # int | The number of items to skip before starting to collect the result set (optional) (default to 0)
    limit = 100 # int | The number of items to return (optional) (default to 100)

    try:
        # List members
        api_response = api_instance.list_members(anytype_version, space_id, offset=offset, limit=limit)
        print("The response of MembersApi->list_members:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MembersApi->list_members: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to list members for; must be retrieved from ListSpaces endpoint | 
 **offset** | **int**| The number of items to skip before starting to collect the result set | [optional] [default to 0]
 **limit** | **int**| The number of items to return | [optional] [default to 100]

### Return type

[**PaginatedResponseMember**](PaginatedResponseMember.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The list of members in the space |  -  |
**401** | Unauthorized |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

