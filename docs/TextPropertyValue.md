# TextPropertyValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | [**PropertyFormat**](PropertyFormat.md) |  | [optional] 
**id** | **str** | The id of the property | [optional] 
**key** | **str** | The key of the property | [optional] 
**name** | **str** | The name of the property | [optional] 
**object** | **str** | The data model of the object | [optional] 
**text** | **str** | The text value of the property | [optional] 

## Example

```python
from anytype_openapi_client.models.text_property_value import TextPropertyValue

# TODO update the JSON string below
json = "{}"
# create an instance of TextPropertyValue from a JSON string
text_property_value_instance = TextPropertyValue.from_json(json)
# print the JSON string representation of the object
print(TextPropertyValue.to_json())

# convert the object into a dict
text_property_value_dict = text_property_value_instance.to_dict()
# create an instance of TextPropertyValue from a dict
text_property_value_from_dict = TextPropertyValue.from_dict(text_property_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


