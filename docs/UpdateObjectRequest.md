# UpdateObjectRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**icon** | [**Icon**](Icon.md) |  | [optional] 
**markdown** | **str** | The updated body of the object | [optional] 
**name** | **str** | The name of the object | [optional] 
**properties** | [**List[PropertyLinkWithValue]**](PropertyLinkWithValue.md) | The properties to set for the object; see ListTypes or GetType endpoints for linked properties | [optional] 
**type_key** | **str** | The key of the type of object to set | [optional] 

## Example

```python
from anytype_openapi_client.models.update_object_request import UpdateObjectRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateObjectRequest from a JSON string
update_object_request_instance = UpdateObjectRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateObjectRequest.to_json())

# convert the object into a dict
update_object_request_dict = update_object_request_instance.to_dict()
# create an instance of UpdateObjectRequest from a dict
update_object_request_from_dict = UpdateObjectRequest.from_dict(update_object_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


