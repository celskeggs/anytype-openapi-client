# PaginatedResponseMember


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[Member]**](Member.md) | The list of items in the current result set | [optional] 
**pagination** | [**PaginationMeta**](PaginationMeta.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.paginated_response_member import PaginatedResponseMember

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResponseMember from a JSON string
paginated_response_member_instance = PaginatedResponseMember.from_json(json)
# print the JSON string representation of the object
print(PaginatedResponseMember.to_json())

# convert the object into a dict
paginated_response_member_dict = paginated_response_member_instance.to_dict()
# create an instance of PaginatedResponseMember from a dict
paginated_response_member_from_dict = PaginatedResponseMember.from_dict(paginated_response_member_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


