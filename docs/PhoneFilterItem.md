# PhoneFilterItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**phone** | **str** | The phone value to filter by | [optional] 
**property_key** | **str** | The property key to filter on | [optional] 

## Example

```python
from anytype_openapi_client.models.phone_filter_item import PhoneFilterItem

# TODO update the JSON string below
json = "{}"
# create an instance of PhoneFilterItem from a JSON string
phone_filter_item_instance = PhoneFilterItem.from_json(json)
# print the JSON string representation of the object
print(PhoneFilterItem.to_json())

# convert the object into a dict
phone_filter_item_dict = phone_filter_item_instance.to_dict()
# create an instance of PhoneFilterItem from a dict
phone_filter_item_from_dict = PhoneFilterItem.from_dict(phone_filter_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


