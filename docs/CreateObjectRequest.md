# CreateObjectRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**body** | **str** | The body of the object | [optional] 
**icon** | [**Icon**](Icon.md) |  | [optional] 
**name** | **str** | The name of the object | [optional] 
**properties** | [**List[PropertyLinkWithValue]**](PropertyLinkWithValue.md) | The properties to set on the object; see ListTypes or GetType endpoints for linked properties | [optional] 
**template_id** | **str** | The id of the template to use | [optional] 
**type_key** | **str** | The key of the type of object to create | 

## Example

```python
from anytype_openapi_client.models.create_object_request import CreateObjectRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateObjectRequest from a JSON string
create_object_request_instance = CreateObjectRequest.from_json(json)
# print the JSON string representation of the object
print(CreateObjectRequest.to_json())

# convert the object into a dict
create_object_request_dict = create_object_request_instance.to_dict()
# create an instance of CreateObjectRequest from a dict
create_object_request_from_dict = CreateObjectRequest.from_dict(create_object_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


