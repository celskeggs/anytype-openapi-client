# PaginatedResponseType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[Type]**](Type.md) | The list of items in the current result set | [optional] 
**pagination** | [**PaginationMeta**](PaginationMeta.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.paginated_response_type import PaginatedResponseType

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResponseType from a JSON string
paginated_response_type_instance = PaginatedResponseType.from_json(json)
# print the JSON string representation of the object
print(PaginatedResponseType.to_json())

# convert the object into a dict
paginated_response_type_dict = paginated_response_type_instance.to_dict()
# create an instance of PaginatedResponseType from a dict
paginated_response_type_from_dict = PaginatedResponseType.from_dict(paginated_response_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


