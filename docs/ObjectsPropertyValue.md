# ObjectsPropertyValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | [**PropertyFormat**](PropertyFormat.md) |  | [optional] 
**id** | **str** | The id of the property | [optional] 
**key** | **str** | The key of the property | [optional] 
**name** | **str** | The name of the property | [optional] 
**object** | **str** | The data model of the object | [optional] 
**objects** | **List[str]** | The object values of the property | [optional] 

## Example

```python
from anytype_openapi_client.models.objects_property_value import ObjectsPropertyValue

# TODO update the JSON string below
json = "{}"
# create an instance of ObjectsPropertyValue from a JSON string
objects_property_value_instance = ObjectsPropertyValue.from_json(json)
# print the JSON string representation of the object
print(ObjectsPropertyValue.to_json())

# convert the object into a dict
objects_property_value_dict = objects_property_value_instance.to_dict()
# create an instance of ObjectsPropertyValue from a dict
objects_property_value_from_dict = ObjectsPropertyValue.from_dict(objects_property_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


