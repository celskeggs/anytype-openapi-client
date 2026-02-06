# PaginatedResponseTag


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[Tag]**](Tag.md) | The list of items in the current result set | [optional] 
**pagination** | [**PaginationMeta**](PaginationMeta.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.paginated_response_tag import PaginatedResponseTag

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResponseTag from a JSON string
paginated_response_tag_instance = PaginatedResponseTag.from_json(json)
# print the JSON string representation of the object
print(PaginatedResponseTag.to_json())

# convert the object into a dict
paginated_response_tag_dict = paginated_response_tag_instance.to_dict()
# create an instance of PaginatedResponseTag from a dict
paginated_response_tag_from_dict = PaginatedResponseTag.from_dict(paginated_response_tag_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


