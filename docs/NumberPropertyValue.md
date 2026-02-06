# NumberPropertyValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | [**PropertyFormat**](PropertyFormat.md) |  | [optional] 
**id** | **str** | The id of the property | [optional] 
**key** | **str** | The key of the property | [optional] 
**name** | **str** | The name of the property | [optional] 
**number** | **float** | The number value of the property | [optional] 
**object** | **str** | The data model of the object | [optional] 

## Example

```python
from anytype_openapi_client.models.number_property_value import NumberPropertyValue

# TODO update the JSON string below
json = "{}"
# create an instance of NumberPropertyValue from a JSON string
number_property_value_instance = NumberPropertyValue.from_json(json)
# print the JSON string representation of the object
print(NumberPropertyValue.to_json())

# convert the object into a dict
number_property_value_dict = number_property_value_instance.to_dict()
# create an instance of NumberPropertyValue from a dict
number_property_value_from_dict = NumberPropertyValue.from_dict(number_property_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


