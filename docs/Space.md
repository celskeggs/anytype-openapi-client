# Space

The space

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | The description of the space | [optional] 
**gateway_url** | **str** | The gateway url to serve files and media | [optional] 
**icon** | [**Icon**](Icon.md) |  | [optional] 
**id** | **str** | The id of the space | [optional] 
**name** | **str** | The name of the space | [optional] 
**network_id** | **str** | The network id of the space | [optional] 
**object** | **str** | The data model of the object | [optional] 

## Example

```python
from anytype_openapi_client.models.space import Space

# TODO update the JSON string below
json = "{}"
# create an instance of Space from a JSON string
space_instance = Space.from_json(json)
# print the JSON string representation of the object
print(Space.to_json())

# convert the object into a dict
space_dict = space_instance.to_dict()
# create an instance of Space from a dict
space_from_dict = Space.from_dict(space_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


