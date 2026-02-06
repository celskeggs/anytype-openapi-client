# PaginatedResponseView


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[View]**](View.md) | The list of items in the current result set | [optional] 
**pagination** | [**PaginationMeta**](PaginationMeta.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.paginated_response_view import PaginatedResponseView

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResponseView from a JSON string
paginated_response_view_instance = PaginatedResponseView.from_json(json)
# print the JSON string representation of the object
print(PaginatedResponseView.to_json())

# convert the object into a dict
paginated_response_view_dict = paginated_response_view_instance.to_dict()
# create an instance of PaginatedResponseView from a dict
paginated_response_view_from_dict = PaginatedResponseView.from_dict(paginated_response_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


