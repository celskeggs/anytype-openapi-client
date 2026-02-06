# CreateSpaceRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | The description of the space | [optional] 
**name** | **str** | The name of the space | 

## Example

```python
from anytype_openapi_client.models.create_space_request import CreateSpaceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateSpaceRequest from a JSON string
create_space_request_instance = CreateSpaceRequest.from_json(json)
# print the JSON string representation of the object
print(CreateSpaceRequest.to_json())

# convert the object into a dict
create_space_request_dict = create_space_request_instance.to_dict()
# create an instance of CreateSpaceRequest from a dict
create_space_request_from_dict = CreateSpaceRequest.from_dict(create_space_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


