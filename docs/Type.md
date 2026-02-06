# Type

The type of the object, or null if the type has been deleted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archived** | **bool** | Whether the type is archived | [optional] 
**icon** | [**Icon**](Icon.md) |  | [optional] 
**id** | **str** | The id of the type (which is unique across spaces) | [optional] 
**key** | **str** | The key of the type (can be the same across spaces for known types) | [optional] 
**layout** | **str** | The layout of the object | [optional] 
**name** | **str** | The name of the type | [optional] 
**object** | **str** | The data model of the object | [optional] 
**plural_name** | **str** | The plural name of the type | [optional] 
**properties** | [**List[ModelProperty]**](ModelProperty.md) | The properties linked to the type | [optional] 

## Example

```python
from anytype_openapi_client.models.type import Type

# TODO update the JSON string below
json = "{}"
# create an instance of Type from a JSON string
type_instance = Type.from_json(json)
# print the JSON string representation of the object
print(Type.to_json())

# convert the object into a dict
type_dict = type_instance.to_dict()
# create an instance of Type from a dict
type_from_dict = Type.from_dict(type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


