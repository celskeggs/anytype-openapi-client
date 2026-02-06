# anytype_openapi_client.TagsApi

All URIs are relative to *http://127.0.0.1:31009*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_tag**](TagsApi.md#create_tag) | **POST** /v1/spaces/{space_id}/properties/{property_id}/tags | Create tag
[**delete_tag**](TagsApi.md#delete_tag) | **DELETE** /v1/spaces/{space_id}/properties/{property_id}/tags/{tag_id} | Delete tag
[**get_tag**](TagsApi.md#get_tag) | **GET** /v1/spaces/{space_id}/properties/{property_id}/tags/{tag_id} | Get tag
[**list_tags**](TagsApi.md#list_tags) | **GET** /v1/spaces/{space_id}/properties/{property_id}/tags | List tags
[**update_tag**](TagsApi.md#update_tag) | **PATCH** /v1/spaces/{space_id}/properties/{property_id}/tags/{tag_id} | Update tag


# **create_tag**
> TagResponse create_tag(anytype_version, space_id, property_id, create_tag_request)

Create tag

This endpoint creates a new tag for a given property id in a space. The creation process is subject to rate limiting. The tag is identified by its unique identifier within the specified space. The request must include the tag's name and color. The response includes the tag's details such as its ID, name, and color. This is useful for clients when users want to add new tag options to a property.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.create_tag_request import CreateTagRequest
from anytype_openapi_client.models.tag_response import TagResponse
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
    api_instance = anytype_openapi_client.TagsApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to create the tag in; must be retrieved from ListSpaces endpoint
    property_id = 'property_id_example' # str | The ID of the property to create the tag for; must be retrieved from ListProperties endpoint or obtained from response context
    create_tag_request = anytype_openapi_client.CreateTagRequest() # CreateTagRequest | The tag to create

    try:
        # Create tag
        api_response = api_instance.create_tag(anytype_version, space_id, property_id, create_tag_request)
        print("The response of TagsApi->create_tag:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TagsApi->create_tag: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to create the tag in; must be retrieved from ListSpaces endpoint | 
 **property_id** | **str**| The ID of the property to create the tag for; must be retrieved from ListProperties endpoint or obtained from response context | 
 **create_tag_request** | [**CreateTagRequest**](CreateTagRequest.md)| The tag to create | 

### Return type

[**TagResponse**](TagResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created tag |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**429** | Rate limit exceeded |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_tag**
> TagResponse delete_tag(anytype_version, space_id, property_id, tag_id)

Delete tag

This endpoint “deletes” a tag by marking it as archived. The deletion process is performed safely and is subject to rate limiting. It returns the tag’s details after it has been archived. Proper error handling is in place for situations such as when the tag isn’t found or the deletion cannot be performed because of permission issues.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.tag_response import TagResponse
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
    api_instance = anytype_openapi_client.TagsApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to delete the tag from; must be retrieved from ListSpaces endpoint
    property_id = 'property_id_example' # str | The ID of the property to delete the tag for; must be retrieved from ListProperties endpoint or obtained from response context
    tag_id = 'tag_id_example' # str | The ID of the tag to delete; must be retrieved from ListTags endpoint or obtained from response context

    try:
        # Delete tag
        api_response = api_instance.delete_tag(anytype_version, space_id, property_id, tag_id)
        print("The response of TagsApi->delete_tag:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TagsApi->delete_tag: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to delete the tag from; must be retrieved from ListSpaces endpoint | 
 **property_id** | **str**| The ID of the property to delete the tag for; must be retrieved from ListProperties endpoint or obtained from response context | 
 **tag_id** | **str**| The ID of the tag to delete; must be retrieved from ListTags endpoint or obtained from response context | 

### Return type

[**TagResponse**](TagResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The deleted tag |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Resource not found |  -  |
**410** | Resource deleted |  -  |
**429** | Rate limit exceeded |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_tag**
> TagResponse get_tag(anytype_version, space_id, property_id, tag_id)

Get tag

This endpoint retrieves a tag for a given property id. The tag is identified by its unique identifier within the specified space. The response includes the tag's details such as its ID, name, and color. This is useful for clients to display or when editing a specific tag option.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.tag_response import TagResponse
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
    api_instance = anytype_openapi_client.TagsApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to retrieve the tag from; must be retrieved from ListSpaces endpoint
    property_id = 'property_id_example' # str | The ID of the property to retrieve the tag for; must be retrieved from ListProperties endpoint or obtained from response context
    tag_id = 'tag_id_example' # str | The ID of the tag to retrieve; must be retrieved from ListTags endpoint or obtained from response context

    try:
        # Get tag
        api_response = api_instance.get_tag(anytype_version, space_id, property_id, tag_id)
        print("The response of TagsApi->get_tag:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TagsApi->get_tag: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to retrieve the tag from; must be retrieved from ListSpaces endpoint | 
 **property_id** | **str**| The ID of the property to retrieve the tag for; must be retrieved from ListProperties endpoint or obtained from response context | 
 **tag_id** | **str**| The ID of the tag to retrieve; must be retrieved from ListTags endpoint or obtained from response context | 

### Return type

[**TagResponse**](TagResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The retrieved tag |  -  |
**401** | Unauthorized |  -  |
**404** | Resource not found |  -  |
**410** | Resource deleted |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_tags**
> PaginatedResponseTag list_tags(anytype_version, space_id, property_id)

List tags

This endpoint retrieves a paginated list of tags available for a specific property within a space. Each tag record includes its unique identifier, name, and color. This information is essential for clients to display select or multi-select options to users when they are creating or editing objects. The endpoint also supports pagination through offset and limit parameters.
Supports dynamic filtering via query parameters (e.g., ?name[contains]=urgent). See FilterCondition enum for available conditions.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.paginated_response_tag import PaginatedResponseTag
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
    api_instance = anytype_openapi_client.TagsApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to list tags for; must be retrieved from ListSpaces endpoint
    property_id = 'property_id_example' # str | The ID of the property to list tags for; must be retrieved from ListProperties endpoint or obtained from response context

    try:
        # List tags
        api_response = api_instance.list_tags(anytype_version, space_id, property_id)
        print("The response of TagsApi->list_tags:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TagsApi->list_tags: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to list tags for; must be retrieved from ListSpaces endpoint | 
 **property_id** | **str**| The ID of the property to list tags for; must be retrieved from ListProperties endpoint or obtained from response context | 

### Return type

[**PaginatedResponseTag**](PaginatedResponseTag.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The list of tags |  -  |
**401** | Unauthorized |  -  |
**404** | Property not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_tag**
> TagResponse update_tag(anytype_version, space_id, property_id, tag_id, update_tag_request)

Update tag

This endpoint updates a tag for a given property id in a space. The update process is subject to rate limiting. The tag is identified by its unique identifier within the specified space. The request must include the tag's name and color. The response includes the tag's details such as its ID, name, and color. This is useful for clients when users want to edit existing tags for a property.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.tag_response import TagResponse
from anytype_openapi_client.models.update_tag_request import UpdateTagRequest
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
    api_instance = anytype_openapi_client.TagsApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to update the tag in; must be retrieved from ListSpaces endpoint
    property_id = 'property_id_example' # str | The ID of the property to update the tag for; must be retrieved from ListProperties endpoint or obtained from response context
    tag_id = 'tag_id_example' # str | The ID of the tag to update; must be retrieved from ListTags endpoint or obtained from response context
    update_tag_request = anytype_openapi_client.UpdateTagRequest() # UpdateTagRequest | The tag to update

    try:
        # Update tag
        api_response = api_instance.update_tag(anytype_version, space_id, property_id, tag_id, update_tag_request)
        print("The response of TagsApi->update_tag:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TagsApi->update_tag: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to update the tag in; must be retrieved from ListSpaces endpoint | 
 **property_id** | **str**| The ID of the property to update the tag for; must be retrieved from ListProperties endpoint or obtained from response context | 
 **tag_id** | **str**| The ID of the tag to update; must be retrieved from ListTags endpoint or obtained from response context | 
 **update_tag_request** | [**UpdateTagRequest**](UpdateTagRequest.md)| The tag to update | 

### Return type

[**TagResponse**](TagResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated tag |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Resource not found |  -  |
**410** | Resource deleted |  -  |
**429** | Rate limit exceeded |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

