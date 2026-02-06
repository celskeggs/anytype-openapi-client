# anytype_openapi_client.ListsApi

All URIs are relative to *http://127.0.0.1:31009*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_list_objects**](ListsApi.md#add_list_objects) | **POST** /v1/spaces/{space_id}/lists/{list_id}/objects | Add objects to list
[**get_list_objects**](ListsApi.md#get_list_objects) | **GET** /v1/spaces/{space_id}/lists/{list_id}/views/{view_id}/objects | Get objects in list
[**get_list_views**](ListsApi.md#get_list_views) | **GET** /v1/spaces/{space_id}/lists/{list_id}/views | Get list views
[**remove_list_object**](ListsApi.md#remove_list_object) | **DELETE** /v1/spaces/{space_id}/lists/{list_id}/objects/{object_id} | Remove object from list


# **add_list_objects**
> str add_list_objects(anytype_version, space_id, list_id, add_objects_to_list_request)

Add objects to list

Adds one or more objects to a specific list (collection only) by submitting a JSON array of object IDs. Upon success, the endpoint returns a confirmation message. This endpoint is vital for building user interfaces that allow drag‑and‑drop or multi‑select additions to collections, enabling users to dynamically manage their collections without needing to modify the underlying object data.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.add_objects_to_list_request import AddObjectsToListRequest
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
    api_instance = anytype_openapi_client.ListsApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to which the list belongs; must be retrieved from ListSpaces endpoint
    list_id = 'list_id_example' # str | The ID of the list to which objects will be added; must be retrieved from SearchSpace endpoint with types: ['collection', 'set']
    add_objects_to_list_request = anytype_openapi_client.AddObjectsToListRequest() # AddObjectsToListRequest | The list of object IDs to add to the list; must be retrieved from SearchSpace or GlobalSearch endpoints or obtained from response context

    try:
        # Add objects to list
        api_response = api_instance.add_list_objects(anytype_version, space_id, list_id, add_objects_to_list_request)
        print("The response of ListsApi->add_list_objects:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ListsApi->add_list_objects: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to which the list belongs; must be retrieved from ListSpaces endpoint | 
 **list_id** | **str**| The ID of the list to which objects will be added; must be retrieved from SearchSpace endpoint with types: [&#39;collection&#39;, &#39;set&#39;] | 
 **add_objects_to_list_request** | [**AddObjectsToListRequest**](AddObjectsToListRequest.md)| The list of object IDs to add to the list; must be retrieved from SearchSpace or GlobalSearch endpoints or obtained from response context | 

### Return type

**str**

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Objects added successfully |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |
**429** | Rate limit exceeded |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_list_objects**
> PaginatedResponseObject get_list_objects(anytype_version, space_id, list_id, view_id, offset=offset, limit=limit)

Get objects in list

Returns a paginated list of objects associated with a specific list (query or collection) within a space. When a view ID is provided, the objects are filtered and sorted according to the view's configuration. If no view ID is specified, all list objects are returned without filtering and sorting. This endpoint helps clients to manage grouped objects (for example, tasks within a list) by returning information for each item of the list.
Supports dynamic filtering via query parameters (e.g., ?done=false, ?created_date[gte]=2024-01-01, ?tags[in]=urgent,important). For select/tag properties use tag keys, for object properties use object IDs. See FilterCondition enum for available conditions.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.paginated_response_object import PaginatedResponseObject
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
    api_instance = anytype_openapi_client.ListsApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to which the list belongs; must be retrieved from ListSpaces endpoint
    list_id = 'list_id_example' # str | The ID of the list to retrieve objects for; must be retrieved from SearchSpace endpoint with types: ['collection', 'set']
    view_id = 'view_id_example' # str | The ID of the view to retrieve objects for; must be retrieved from ListViews endpoint or omitted if you want to get all objects in the list
    offset = 0 # int | The number of items to skip before starting to collect the result set (optional) (default to 0)
    limit = 56 # int | The number of items to return (optional)

    try:
        # Get objects in list
        api_response = api_instance.get_list_objects(anytype_version, space_id, list_id, view_id, offset=offset, limit=limit)
        print("The response of ListsApi->get_list_objects:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ListsApi->get_list_objects: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to which the list belongs; must be retrieved from ListSpaces endpoint | 
 **list_id** | **str**| The ID of the list to retrieve objects for; must be retrieved from SearchSpace endpoint with types: [&#39;collection&#39;, &#39;set&#39;] | 
 **view_id** | **str**| The ID of the view to retrieve objects for; must be retrieved from ListViews endpoint or omitted if you want to get all objects in the list | 
 **offset** | **int**| The number of items to skip before starting to collect the result set | [optional] [default to 0]
 **limit** | **int**| The number of items to return | [optional] 

### Return type

[**PaginatedResponseObject**](PaginatedResponseObject.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The list of objects associated with the specified list |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_list_views**
> PaginatedResponseView get_list_views(anytype_version, space_id, list_id, offset=offset, limit=limit)

Get list views

Returns a paginated list of views defined for a specific list (query or collection) within a space. Each view includes details such as layout, applied filters, and sorting options, enabling clients to render the list according to user preferences and context. This endpoint is essential for applications that need to display lists in various formats (e.g., grid, table) or with different sorting/filtering criteria.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.paginated_response_view import PaginatedResponseView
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
    api_instance = anytype_openapi_client.ListsApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to which the list belongs; must be retrieved from ListSpaces endpoint
    list_id = 'list_id_example' # str | The ID of the list to retrieve views for; must be retrieved from SearchSpace endpoint with types: ['collection', 'set']
    offset = 0 # int | The number of items to skip before starting to collect the result set (optional) (default to 0)
    limit = 56 # int | The number of items to return (optional)

    try:
        # Get list views
        api_response = api_instance.get_list_views(anytype_version, space_id, list_id, offset=offset, limit=limit)
        print("The response of ListsApi->get_list_views:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ListsApi->get_list_views: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to which the list belongs; must be retrieved from ListSpaces endpoint | 
 **list_id** | **str**| The ID of the list to retrieve views for; must be retrieved from SearchSpace endpoint with types: [&#39;collection&#39;, &#39;set&#39;] | 
 **offset** | **int**| The number of items to skip before starting to collect the result set | [optional] [default to 0]
 **limit** | **int**| The number of items to return | [optional] 

### Return type

[**PaginatedResponseView**](PaginatedResponseView.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The list of views associated with the specified list |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **remove_list_object**
> str remove_list_object(anytype_version, space_id, list_id, object_id)

Remove object from list

Removes a given object from the specified list (collection only) in a space. The endpoint takes the space, list, and object identifiers as path parameters and is subject to rate limiting. It is used for dynamically managing collections without affecting the underlying object data.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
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
    api_instance = anytype_openapi_client.ListsApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to which the list belongs; must be retrieved from ListSpaces endpoint
    list_id = 'list_id_example' # str | The ID of the list from which the object will be removed; must be retrieved from SearchSpace endpoint with types: ['collection', 'set']
    object_id = 'object_id_example' # str | The ID of the object to remove from the list; must be retrieved from SearchSpace or GlobalSearch endpoints or obtained from response context

    try:
        # Remove object from list
        api_response = api_instance.remove_list_object(anytype_version, space_id, list_id, object_id)
        print("The response of ListsApi->remove_list_object:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ListsApi->remove_list_object: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to which the list belongs; must be retrieved from ListSpaces endpoint | 
 **list_id** | **str**| The ID of the list from which the object will be removed; must be retrieved from SearchSpace endpoint with types: [&#39;collection&#39;, &#39;set&#39;] | 
 **object_id** | **str**| The ID of the object to remove from the list; must be retrieved from SearchSpace or GlobalSearch endpoints or obtained from response context | 

### Return type

**str**

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Objects removed successfully |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |
**429** | Rate limit exceeded |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

