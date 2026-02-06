# anytype_openapi_client.TemplatesApi

All URIs are relative to *http://127.0.0.1:31009*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_template**](TemplatesApi.md#get_template) | **GET** /v1/spaces/{space_id}/types/{type_id}/templates/{template_id} | Get template
[**list_templates**](TemplatesApi.md#list_templates) | **GET** /v1/spaces/{space_id}/types/{type_id}/templates | List templates


# **get_template**
> TemplateResponse get_template(anytype_version, space_id, type_id, template_id)

Get template

Fetches full details for one template associated with a particular type in a space. The response provides the template’s identifier, name, icon, and any other relevant metadata. This endpoint is useful when a client needs to preview or apply a template to prefill object creation fields.

### Example

* Bearer (JWT) Authentication (bearerauth):

```python
import anytype_openapi_client
from anytype_openapi_client.models.template_response import TemplateResponse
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
    api_instance = anytype_openapi_client.TemplatesApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to which the template belongs; must be retrieved from ListSpaces endpoint
    type_id = 'type_id_example' # str | The ID of the type to which the template belongs; must be retrieved from ListTypes endpoint or obtained from response context
    template_id = 'template_id_example' # str | The ID of the template to retrieve; must be retrieved from ListTemplates endpoint or obtained from response context

    try:
        # Get template
        api_response = api_instance.get_template(anytype_version, space_id, type_id, template_id)
        print("The response of TemplatesApi->get_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplatesApi->get_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to which the template belongs; must be retrieved from ListSpaces endpoint | 
 **type_id** | **str**| The ID of the type to which the template belongs; must be retrieved from ListTypes endpoint or obtained from response context | 
 **template_id** | **str**| The ID of the template to retrieve; must be retrieved from ListTemplates endpoint or obtained from response context | 

### Return type

[**TemplateResponse**](TemplateResponse.md)

### Authorization

[bearerauth](../README.md#bearerauth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested template |  -  |
**401** | Unauthorized |  -  |
**404** | Resource not found |  -  |
**410** | Resource deleted |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_templates**
> PaginatedResponseObject list_templates(anytype_version, space_id, type_id, offset=offset, limit=limit)

List templates

This endpoint returns a paginated list of templates that are associated with a specific type within a space. Templates provide pre‑configured structures for creating new objects. Each template record contains its identifier, name, and icon, so that clients can offer users a selection of templates when creating objects.
Supports dynamic filtering via query parameters (e.g., ?name[contains]=invoice). See FilterCondition enum for available conditions.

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
    api_instance = anytype_openapi_client.TemplatesApi(api_client)
    anytype_version = '2025-11-08' # str | The version of the API to use (default to '2025-11-08')
    space_id = 'space_id_example' # str | The ID of the space to which the type belongs; must be retrieved from ListSpaces endpoint
    type_id = 'type_id_example' # str | The ID of the type to retrieve templates for; must be retrieved from ListTypes endpoint or obtained from response context
    offset = 0 # int | The number of items to skip before starting to collect the result set (optional) (default to 0)
    limit = 100 # int | The number of items to return (optional) (default to 100)

    try:
        # List templates
        api_response = api_instance.list_templates(anytype_version, space_id, type_id, offset=offset, limit=limit)
        print("The response of TemplatesApi->list_templates:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplatesApi->list_templates: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **anytype_version** | **str**| The version of the API to use | [default to &#39;2025-11-08&#39;]
 **space_id** | **str**| The ID of the space to which the type belongs; must be retrieved from ListSpaces endpoint | 
 **type_id** | **str**| The ID of the type to retrieve templates for; must be retrieved from ListTypes endpoint or obtained from response context | 
 **offset** | **int**| The number of items to skip before starting to collect the result set | [optional] [default to 0]
 **limit** | **int**| The number of items to return | [optional] [default to 100]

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
**200** | List of templates |  -  |
**401** | Unauthorized |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

