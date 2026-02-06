# anytype_openapi_client.TypesApi

All URIs are relative to *http://127.0.0.1:31009*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_type**](TypesApi.md#create_type) | **POST** /v1/spaces/{space_id}/types | Create type
[**delete_type**](TypesApi.md#delete_type) | **DELETE** /v1/spaces/{space_id}/types/{type_id} | Delete type
[**get_type**](TypesApi.md#get_type) | **GET** /v1/spaces/{space_id}/types/{type_id} | Get type
[**list_types**](TypesApi.md#list_types) | **GET** /v1/spaces/{space_id}/types | List types
[**update_type**](TypesApi.md#update_type) | **PATCH** /v1/spaces/{space_id}/types/{type_id} | Update type


# **create_type**
> TypeResponse create_type(anytype_version, space_id, create_type_request)

Create type

Creates a new type in the specified space using a JSON payload. The creation process is subject to rate limiting. The payload must include type details such as the name, icon, and layout. The endpoint then returns the full type data, ready to be used for creating objects.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.create_type_request import CreateTypeRequest
from anytype_openapi_client.models.type_response import TypeResponse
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
    api_instance = anytype_openapi_client.TypesApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space in which to create the type; must be retrieved from ListSpaces endpoint
    create_type_request = anytype_openapi_client.CreateTypeRequest() # CreateTypeRequest | The type to create

    try:
        # Create type
        api_response = api_instance.create_type(anytype_version, space_id, create_type_request)
        print("The response of TypesApi->create_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TypesApi->create_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space in which to create the type; must be retrieved from ListSpaces endpoint | 
 **create_type_request** | [**CreateTypeRequest**](CreateTypeRequest.md)| The type to create | 

### Return type

[**TypeResponse**](TypeResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created type |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**429** | Rate limit exceeded |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_type**
> TypeResponse delete_type(anytype_version, space_id, type_id)

Delete type

This endpoint “deletes” an type by marking it as archived. The deletion process is performed safely and is subject to rate limiting. It returns the type’s details after it has been archived. Proper error handling is in place for situations such as when the type isn’t found or the deletion cannot be performed because of permission issues.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.type_response import TypeResponse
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
    api_instance = anytype_openapi_client.TypesApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space from which to delete the type; must be retrieved from ListSpaces endpoint
    type_id = 'type_id_example' # str | The ID of the type to delete; must be retrieved from ListTypes endpoint or obtained from response context

    try:
        # Delete type
        api_response = api_instance.delete_type(anytype_version, space_id, type_id)
        print("The response of TypesApi->delete_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TypesApi->delete_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space from which to delete the type; must be retrieved from ListSpaces endpoint | 
 **type_id** | **str**| The ID of the type to delete; must be retrieved from ListTypes endpoint or obtained from response context | 

### Return type

[**TypeResponse**](TypeResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The deleted type |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Resource not found |  -  |
**410** | Resource deleted |  -  |
**429** | Rate limit exceeded |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_type**
> TypeResponse get_type(anytype_version, space_id, type_id)

Get type

Fetches detailed information about one specific type by its ID. This includes the type’s unique key, name, icon, and layout. This detailed view assists clients in understanding the expected structure and style for objects of that type and in guiding the user interface (such as displaying appropriate icons or layout hints).

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.type_response import TypeResponse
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
    api_instance = anytype_openapi_client.TypesApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space from which to retrieve the type; must be retrieved from ListSpaces endpoint
    type_id = 'type_id_example' # str | The ID of the type to retrieve; must be retrieved from ListTypes endpoint or obtained from response context

    try:
        # Get type
        api_response = api_instance.get_type(anytype_version, space_id, type_id)
        print("The response of TypesApi->get_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TypesApi->get_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space from which to retrieve the type; must be retrieved from ListSpaces endpoint | 
 **type_id** | **str**| The ID of the type to retrieve; must be retrieved from ListTypes endpoint or obtained from response context | 

### Return type

[**TypeResponse**](TypeResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested type |  -  |
**401** | Unauthorized |  -  |
**404** | Resource not found |  -  |
**410** | Resource deleted |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_types**
> PaginatedResponseType list_types(anytype_version, space_id, offset=offset, limit=limit)

List types

This endpoint retrieves a paginated list of types (e.g. 'Page', 'Note', 'Task') available within the specified space. Each type's record includes its unique identifier, type key, display name, icon, and layout. While a type's id is truly unique, a type's key can be the same across spaces for known types, e.g. 'page' for 'Page'. Clients use this information when offering choices for object creation or for filtering objects by type through search.
Supports dynamic filtering via query parameters (e.g. ?name[contains]=task). See FilterCondition enum for available conditions.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.paginated_response_type import PaginatedResponseType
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
    api_instance = anytype_openapi_client.TypesApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to retrieve types from; must be retrieved from ListSpaces endpoint
    offset = 0 # int | The number of items to skip before starting to collect the result set (optional) (default to 0)
    limit = 100 # int | The number of items to return (optional) (default to 100)

    try:
        # List types
        api_response = api_instance.list_types(anytype_version, space_id, offset=offset, limit=limit)
        print("The response of TypesApi->list_types:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TypesApi->list_types: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to retrieve types from; must be retrieved from ListSpaces endpoint | 
 **offset** | **int**| The number of items to skip before starting to collect the result set | [optional] [default to 0]
 **limit** | **int**| The number of items to return | [optional] [default to 100]

### Return type

[**PaginatedResponseType**](PaginatedResponseType.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The list of types |  -  |
**401** | Unauthorized |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_type**
> TypeResponse update_type(anytype_version, space_id, type_id, update_type_request)

Update type

This endpoint updates an existing type in the specified space using a JSON payload. The update process is subject to rate limiting. The payload must include the name and properties to be updated. The endpoint then returns the full type data, ready for further interactions.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.type_response import TypeResponse
from anytype_openapi_client.models.update_type_request import UpdateTypeRequest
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
    api_instance = anytype_openapi_client.TypesApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space in which the type exists; must be retrieved from ListSpaces endpoint
    type_id = 'type_id_example' # str | The ID of the type to update; must be retrieved from ListTypes endpoint or obtained from response context
    update_type_request = anytype_openapi_client.UpdateTypeRequest() # UpdateTypeRequest | The type details to update

    try:
        # Update type
        api_response = api_instance.update_type(anytype_version, space_id, type_id, update_type_request)
        print("The response of TypesApi->update_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TypesApi->update_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space in which the type exists; must be retrieved from ListSpaces endpoint | 
 **type_id** | **str**| The ID of the type to update; must be retrieved from ListTypes endpoint or obtained from response context | 
 **update_type_request** | [**UpdateTypeRequest**](UpdateTypeRequest.md)| The type details to update | 

### Return type

[**TypeResponse**](TypeResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated type |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Resource not found |  -  |
**410** | Resource deleted |  -  |
**429** | Rate limit exceeded |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

