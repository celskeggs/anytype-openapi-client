# PaginatedResponseSpace


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[Space]**](Space.md) | The list of items in the current result set | [optional] 
**pagination** | [**PaginationMeta**](PaginationMeta.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.paginated_response_space import PaginatedResponseSpace

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResponseSpace from a JSON string
paginated_response_space_instance = PaginatedResponseSpace.from_json(json)
# print the JSON string representation of the object
print(PaginatedResponseSpace.to_json())

# convert the object into a dict
paginated_response_space_dict = paginated_response_space_instance.to_dict()
# create an instance of PaginatedResponseSpace from a dict
paginated_response_space_from_dict = PaginatedResponseSpace.from_dict(paginated_response_space_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


