# PaginatedResponseObject


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[Object]**](Object.md) | The list of items in the current result set | [optional] 
**pagination** | [**PaginationMeta**](PaginationMeta.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.paginated_response_object import PaginatedResponseObject

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResponseObject from a JSON string
paginated_response_object_instance = PaginatedResponseObject.from_json(json)
# print the JSON string representation of the object
print(PaginatedResponseObject.to_json())

# convert the object into a dict
paginated_response_object_dict = paginated_response_object_instance.to_dict()
# create an instance of PaginatedResponseObject from a dict
paginated_response_object_from_dict = PaginatedResponseObject.from_dict(paginated_response_object_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


