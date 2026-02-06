# PaginationMeta

The pagination metadata for the response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**has_more** | **bool** | Indicates if there are more items available beyond the current result set | [optional] 
**limit** | **int** | The maximum number of items returned in the result set | [optional] 
**offset** | **int** | The number of items skipped before starting to collect the result set | [optional] 
**total** | **int** | The total number of items available for the endpoint | [optional] 

## Example

```python
from anytype_openapi_client.models.pagination_meta import PaginationMeta

# TODO update the JSON string below
json = "{}"
# create an instance of PaginationMeta from a JSON string
pagination_meta_instance = PaginationMeta.from_json(json)
# print the JSON string representation of the object
print(PaginationMeta.to_json())

# convert the object into a dict
pagination_meta_dict = pagination_meta_instance.to_dict()
# create an instance of PaginationMeta from a dict
pagination_meta_from_dict = PaginationMeta.from_dict(pagination_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


