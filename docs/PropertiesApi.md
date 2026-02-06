# anytype_openapi_client.PropertiesApi

All URIs are relative to *http://127.0.0.1:31009*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_property**](PropertiesApi.md#create_property) | **POST** /v1/spaces/{space_id}/properties | Create property
[**delete_property**](PropertiesApi.md#delete_property) | **DELETE** /v1/spaces/{space_id}/properties/{property_id} | Delete property
[**get_property**](PropertiesApi.md#get_property) | **GET** /v1/spaces/{space_id}/properties/{property_id} | Get property
[**list_properties**](PropertiesApi.md#list_properties) | **GET** /v1/spaces/{space_id}/properties | List properties
[**update_property**](PropertiesApi.md#update_property) | **PATCH** /v1/spaces/{space_id}/properties/{property_id} | Update property


# **create_property**
> PropertyResponse create_property(anytype_version, space_id, create_property_request)

Create property

Creates a new property in the specified space using a JSON payload. The creation process is subject to rate limiting. The payload must include property details such as the name and format. The endpoint then returns the full property data, ready for further interactions.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.create_property_request import CreatePropertyRequest
from anytype_openapi_client.models.property_response import PropertyResponse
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
    api_instance = anytype_openapi_client.PropertiesApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to create the property in; must be retrieved from ListSpaces endpoint
    create_property_request = anytype_openapi_client.CreatePropertyRequest() # CreatePropertyRequest | The property to create

    try:
        # Create property
        api_response = api_instance.create_property(anytype_version, space_id, create_property_request)
        print("The response of PropertiesApi->create_property:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PropertiesApi->create_property: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to create the property in; must be retrieved from ListSpaces endpoint | 
 **create_property_request** | [**CreatePropertyRequest**](CreatePropertyRequest.md)| The property to create | 

### Return type

[**PropertyResponse**](PropertyResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created property |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**429** | Rate limit exceeded |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_property**
> PropertyResponse delete_property(anytype_version, space_id, property_id)

Delete property

This endpoint "deletes" a property by marking it as archived. The deletion process is performed safely and is subject to rate limiting. It returns the property’s details after it has been archived. Proper error handling is in place for situations such as when the property isn’t found or the deletion cannot be performed because of permission issues.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.property_response import PropertyResponse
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
    api_instance = anytype_openapi_client.PropertiesApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to which the property belongs; must be retrieved from ListSpaces endpoint
    property_id = 'property_id_example' # str | The ID of the property to delete; must be retrieved from ListProperties endpoint or obtained from response context

    try:
        # Delete property
        api_response = api_instance.delete_property(anytype_version, space_id, property_id)
        print("The response of PropertiesApi->delete_property:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PropertiesApi->delete_property: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to which the property belongs; must be retrieved from ListSpaces endpoint | 
 **property_id** | **str**| The ID of the property to delete; must be retrieved from ListProperties endpoint or obtained from response context | 

### Return type

[**PropertyResponse**](PropertyResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The deleted property |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Resource not found |  -  |
**410** | Resource deleted |  -  |
**429** | Rate limit exceeded |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_property**
> PropertyResponse get_property(anytype_version, space_id, property_id)

Get property

Fetches detailed information about one specific property by its ID. This includes the property’s unique identifier, name and format. This detailed view assists clients in showing property options to users and in guiding the user interface (such as displaying appropriate input fields or selection options).

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.property_response import PropertyResponse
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
    api_instance = anytype_openapi_client.PropertiesApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to which the property belongs; must be retrieved from ListSpaces endpoint
    property_id = 'property_id_example' # str | The ID of the property to retrieve; must be retrieved from ListProperties endpoint or obtained from response context

    try:
        # Get property
        api_response = api_instance.get_property(anytype_version, space_id, property_id)
        print("The response of PropertiesApi->get_property:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PropertiesApi->get_property: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to which the property belongs; must be retrieved from ListSpaces endpoint | 
 **property_id** | **str**| The ID of the property to retrieve; must be retrieved from ListProperties endpoint or obtained from response context | 

### Return type

[**PropertyResponse**](PropertyResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested property |  -  |
**401** | Unauthorized |  -  |
**404** | Resource not found |  -  |
**410** | Resource deleted |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_properties**
> PaginatedResponseProperty list_properties(anytype_version, space_id, offset=offset, limit=limit)

List properties

Retrieves a paginated list of properties available within a specific space. Each property record includes its unique identifier, name and format. This information is essential for clients to understand the available properties for filtering or creating objects.
Supports dynamic filtering via query parameters (e.g., ?name[contains]=date). See FilterCondition enum for available conditions.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.paginated_response_property import PaginatedResponseProperty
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
    api_instance = anytype_openapi_client.PropertiesApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to list properties for; must be retrieved from ListSpaces endpoint
    offset = 0 # int | The number of items to skip before starting to collect the result set (optional) (default to 0)
    limit = 100 # int | The number of items to return (optional) (default to 100)

    try:
        # List properties
        api_response = api_instance.list_properties(anytype_version, space_id, offset=offset, limit=limit)
        print("The response of PropertiesApi->list_properties:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PropertiesApi->list_properties: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to list properties for; must be retrieved from ListSpaces endpoint | 
 **offset** | **int**| The number of items to skip before starting to collect the result set | [optional] [default to 0]
 **limit** | **int**| The number of items to return | [optional] [default to 100]

### Return type

[**PaginatedResponseProperty**](PaginatedResponseProperty.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The list of properties in the specified space |  -  |
**401** | Unauthorized |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_property**
> PropertyResponse update_property(anytype_version, space_id, property_id, update_property_request)

Update property

This endpoint updates an existing property in the specified space using a JSON payload. The update process is subject to rate limiting. The payload must include the name to be updated. The endpoint then returns the full property data, ready for further interactions.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.property_response import PropertyResponse
from anytype_openapi_client.models.update_property_request import UpdatePropertyRequest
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
    api_instance = anytype_openapi_client.PropertiesApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to which the property belongs; must be retrieved from ListSpaces endpoint
    property_id = 'property_id_example' # str | The ID of the property to update; must be retrieved from ListProperties endpoint or obtained from response context
    update_property_request = anytype_openapi_client.UpdatePropertyRequest() # UpdatePropertyRequest | The property to update

    try:
        # Update property
        api_response = api_instance.update_property(anytype_version, space_id, property_id, update_property_request)
        print("The response of PropertiesApi->update_property:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PropertiesApi->update_property: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to which the property belongs; must be retrieved from ListSpaces endpoint | 
 **property_id** | **str**| The ID of the property to update; must be retrieved from ListProperties endpoint or obtained from response context | 
 **update_property_request** | [**UpdatePropertyRequest**](UpdatePropertyRequest.md)| The property to update | 

### Return type

[**PropertyResponse**](PropertyResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated property |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Resource not found |  -  |
**410** | Resource deleted |  -  |
**429** | Rate limit exceeded |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

