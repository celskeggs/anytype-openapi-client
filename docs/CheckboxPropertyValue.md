# CheckboxPropertyValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checkbox** | **bool** | The checkbox value of the property | [optional] 
**format** | [**PropertyFormat**](PropertyFormat.md) |  | [optional] 
**id** | **str** | The id of the property | [optional] 
**key** | **str** | The key of the property | [optional] 
**name** | **str** | The name of the property | [optional] 
**object** | **str** | The data model of the object | [optional] 

## Example

```python
from anytype_openapi_client.models.checkbox_property_value import CheckboxPropertyValue

# TODO update the JSON string below
json = "{}"
# create an instance of CheckboxPropertyValue from a JSON string
checkbox_property_value_instance = CheckboxPropertyValue.from_json(json)
# print the JSON string representation of the object
print(CheckboxPropertyValue.to_json())

# convert the object into a dict
checkbox_property_value_dict = checkbox_property_value_instance.to_dict()
# create an instance of CheckboxPropertyValue from a dict
checkbox_property_value_from_dict = CheckboxPropertyValue.from_dict(checkbox_property_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


