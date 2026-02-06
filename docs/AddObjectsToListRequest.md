# AddObjectsToListRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**objects** | **List[str]** | The list of object IDs to add to the list | [optional] 

## Example

```python
from anytype_openapi_client.models.add_objects_to_list_request import AddObjectsToListRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AddObjectsToListRequest from a JSON string
add_objects_to_list_request_instance = AddObjectsToListRequest.from_json(json)
# print the JSON string representation of the object
print(AddObjectsToListRequest.to_json())

# convert the object into a dict
add_objects_to_list_request_dict = add_objects_to_list_request_instance.to_dict()
# create an instance of AddObjectsToListRequest from a dict
add_objects_to_list_request_from_dict = AddObjectsToListRequest.from_dict(add_objects_to_list_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


