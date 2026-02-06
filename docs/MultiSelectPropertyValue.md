# MultiSelectPropertyValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | [**PropertyFormat**](PropertyFormat.md) |  | [optional] 
**id** | **str** | The id of the property | [optional] 
**key** | **str** | The key of the property | [optional] 
**multi_select** | [**List[Tag]**](Tag.md) | The selected tag values of the property | [optional] 
**name** | **str** | The name of the property | [optional] 
**object** | **str** | The data model of the object | [optional] 

## Example

```python
from anytype_openapi_client.models.multi_select_property_value import MultiSelectPropertyValue

# TODO update the JSON string below
json = "{}"
# create an instance of MultiSelectPropertyValue from a JSON string
multi_select_property_value_instance = MultiSelectPropertyValue.from_json(json)
# print the JSON string representation of the object
print(MultiSelectPropertyValue.to_json())

# convert the object into a dict
multi_select_property_value_dict = multi_select_property_value_instance.to_dict()
# create an instance of MultiSelectPropertyValue from a dict
multi_select_property_value_from_dict = MultiSelectPropertyValue.from_dict(multi_select_property_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


