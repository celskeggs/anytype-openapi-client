# DatePropertyValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **str** | The date value of the property. Returns dates in RFC3339 format (2006-01-02T15:04:05Z) | [optional] 
**format** | [**PropertyFormat**](PropertyFormat.md) |  | [optional] 
**id** | **str** | The id of the property | [optional] 
**key** | **str** | The key of the property | [optional] 
**name** | **str** | The name of the property | [optional] 
**object** | **str** | The data model of the object | [optional] 

## Example

```python
from anytype_openapi_client.models.date_property_value import DatePropertyValue

# TODO update the JSON string below
json = "{}"
# create an instance of DatePropertyValue from a JSON string
date_property_value_instance = DatePropertyValue.from_json(json)
# print the JSON string representation of the object
print(DatePropertyValue.to_json())

# convert the object into a dict
date_property_value_dict = date_property_value_instance.to_dict()
# create an instance of DatePropertyValue from a dict
date_property_value_from_dict = DatePropertyValue.from_dict(date_property_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


