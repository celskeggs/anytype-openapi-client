# SearchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filters** | [**FilterExpression**](FilterExpression.md) |  | [optional] 
**query** | **str** | The text to search within object names and content; use types field for type filtering | [optional] 
**sort** | [**SortOptions**](SortOptions.md) |  | [optional] 
**types** | **List[str]** | The types of objects to include in results (e.g., \&quot;page\&quot;, \&quot;task\&quot;, \&quot;bookmark\&quot;); see ListTypes endpoint for valid values | [optional] 

## Example

```python
from anytype_openapi_client.models.search_request import SearchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SearchRequest from a JSON string
search_request_instance = SearchRequest.from_json(json)
# print the JSON string representation of the object
print(SearchRequest.to_json())

# convert the object into a dict
search_request_dict = search_request_instance.to_dict()
# create an instance of SearchRequest from a dict
search_request_from_dict = SearchRequest.from_dict(search_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


