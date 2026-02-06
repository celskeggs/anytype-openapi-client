# PhonePropertyValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | [**PropertyFormat**](PropertyFormat.md) |  | [optional] 
**id** | **str** | The id of the property | [optional] 
**key** | **str** | The key of the property | [optional] 
**name** | **str** | The name of the property | [optional] 
**object** | **str** | The data model of the object | [optional] 
**phone** | **str** | The phone value of the property | [optional] 

## Example

```python
from anytype_openapi_client.models.phone_property_value import PhonePropertyValue

# TODO update the JSON string below
json = "{}"
# create an instance of PhonePropertyValue from a JSON string
phone_property_value_instance = PhonePropertyValue.from_json(json)
# print the JSON string representation of the object
print(PhonePropertyValue.to_json())

# convert the object into a dict
phone_property_value_dict = phone_property_value_instance.to_dict()
# create an instance of PhonePropertyValue from a dict
phone_property_value_from_dict = PhonePropertyValue.from_dict(phone_property_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


