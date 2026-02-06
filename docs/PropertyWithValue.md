# PropertyWithValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | [**PropertyFormat**](PropertyFormat.md) |  | [optional] 
**id** | **str** | The id of the property | [optional] 
**key** | **str** | The key of the property | [optional] 
**name** | **str** | The name of the property | [optional] 
**object** | **str** | The data model of the object | [optional] 
**text** | **str** | The text value of the property | [optional] 
**number** | **float** | The number value of the property | [optional] 
**select** | [**Tag**](Tag.md) |  | [optional] 
**multi_select** | [**List[Tag]**](Tag.md) | The selected tag values of the property | [optional] 
**var_date** | **str** | The date value of the property. Returns dates in RFC3339 format (2006-01-02T15:04:05Z) | [optional] 
**files** | **List[str]** | The file values of the property | [optional] 
**checkbox** | **bool** | The checkbox value of the property | [optional] 
**url** | **str** | The URL value of the property | [optional] 
**email** | **str** | The email value of the property | [optional] 
**phone** | **str** | The phone value of the property | [optional] 
**objects** | **List[str]** | The object values of the property | [optional] 

## Example

```python
from anytype_openapi_client.models.property_with_value import PropertyWithValue

# TODO update the JSON string below
json = "{}"
# create an instance of PropertyWithValue from a JSON string
property_with_value_instance = PropertyWithValue.from_json(json)
# print the JSON string representation of the object
print(PropertyWithValue.to_json())

# convert the object into a dict
property_with_value_dict = property_with_value_instance.to_dict()
# create an instance of PropertyWithValue from a dict
property_with_value_from_dict = PropertyWithValue.from_dict(property_with_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


