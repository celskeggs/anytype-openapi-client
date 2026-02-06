# SelectPropertyValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | [**PropertyFormat**](PropertyFormat.md) |  | [optional] 
**id** | **str** | The id of the property | [optional] 
**key** | **str** | The key of the property | [optional] 
**name** | **str** | The name of the property | [optional] 
**object** | **str** | The data model of the object | [optional] 
**select** | [**Tag**](Tag.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.select_property_value import SelectPropertyValue

# TODO update the JSON string below
json = "{}"
# create an instance of SelectPropertyValue from a JSON string
select_property_value_instance = SelectPropertyValue.from_json(json)
# print the JSON string representation of the object
print(SelectPropertyValue.to_json())

# convert the object into a dict
select_property_value_dict = select_property_value_instance.to_dict()
# create an instance of SelectPropertyValue from a dict
select_property_value_from_dict = SelectPropertyValue.from_dict(select_property_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


