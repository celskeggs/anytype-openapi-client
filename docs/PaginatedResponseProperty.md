# PaginatedResponseProperty


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[ModelProperty]**](ModelProperty.md) | The list of items in the current result set | [optional] 
**pagination** | [**PaginationMeta**](PaginationMeta.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.paginated_response_property import PaginatedResponseProperty

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResponseProperty from a JSON string
paginated_response_property_instance = PaginatedResponseProperty.from_json(json)
# print the JSON string representation of the object
print(PaginatedResponseProperty.to_json())

# convert the object into a dict
paginated_response_property_dict = paginated_response_property_instance.to_dict()
# create an instance of PaginatedResponseProperty from a dict
paginated_response_property_from_dict = PaginatedResponseProperty.from_dict(paginated_response_property_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


