# anytype_openapi_client.SearchApi

All URIs are relative to *http://127.0.0.1:31009*

Method | HTTP request | Description
------------- | ------------- | -------------
[**search_global**](SearchApi.md#search_global) | **POST** /v1/search | Search objects across all spaces
[**search_space**](SearchApi.md#search_space) | **POST** /v1/spaces/{space_id}/search | Search objects within a space


# **search_global**
> PaginatedResponseObject search_global(anytype_version, search_request, offset=offset, limit=limit)

Search objects across all spaces

Executes a global search over all spaces accessible to the authenticated user. The request body must specify the `query` text (currently matching only name and snippet of an object), optional filters on types (e.g., "page", "task"), and sort directives (default: descending by last modified date). Pagination is controlled via `offset` and `limit` query parameters to facilitate lazy loading in client UIs. The response returns a unified list of matched objects with their metadata and properties.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.paginated_response_object import PaginatedResponseObject
from anytype_openapi_client.models.search_request import SearchRequest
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
    api_instance = anytype_openapi_client.SearchApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    search_request = anytype_openapi_client.SearchRequest() # SearchRequest | The search parameters used to filter and sort the results
    offset = 0 # int | The number of items to skip before starting to collect the result set (optional) (default to 0)
    limit = 100 # int | The number of items to return (optional) (default to 100)

    try:
        # Search objects across all spaces
        api_response = api_instance.search_global(anytype_version, search_request, offset=offset, limit=limit)
        print("The response of SearchApi->search_global:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SearchApi->search_global: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **search_request** | [**SearchRequest**](SearchRequest.md)| The search parameters used to filter and sort the results | 
 **offset** | **int**| The number of items to skip before starting to collect the result set | [optional] [default to 0]
 **limit** | **int**| The number of items to return | [optional] [default to 100]

### Return type

[**PaginatedResponseObject**](PaginatedResponseObject.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The list of objects matching the search criteria |  -  |
**401** | Unauthorized |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_space**
> PaginatedResponseObject search_space(anytype_version, space_id, search_request, offset=offset, limit=limit)

Search objects within a space

Performs a search within a single space (specified by the `space_id` path parameter). Like the global search, it accepts pagination parameters and a JSON payload containing the search `query`, `types`, and sorting preferences. The search is limited to the provided space and returns a list of objects that match the query. This allows clients to implement space‑specific filtering without having to process extraneous results.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.paginated_response_object import PaginatedResponseObject
from anytype_openapi_client.models.search_request import SearchRequest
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
    api_instance = anytype_openapi_client.SearchApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to search in; must be retrieved from ListSpaces endpoint
    search_request = anytype_openapi_client.SearchRequest() # SearchRequest | The search parameters used to filter and sort the results
    offset = 0 # int | The number of items to skip before starting to collect the result set (optional) (default to 0)
    limit = 100 # int | The number of items to return (optional) (default to 100)

    try:
        # Search objects within a space
        api_response = api_instance.search_space(anytype_version, space_id, search_request, offset=offset, limit=limit)
        print("The response of SearchApi->search_space:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SearchApi->search_space: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to search in; must be retrieved from ListSpaces endpoint | 
 **search_request** | [**SearchRequest**](SearchRequest.md)| The search parameters used to filter and sort the results | 
 **offset** | **int**| The number of items to skip before starting to collect the result set | [optional] [default to 0]
 **limit** | **int**| The number of items to return | [optional] [default to 100]

### Return type

[**PaginatedResponseObject**](PaginatedResponseObject.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The list of objects matching the search criteria |  -  |
**401** | Unauthorized |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

