# CheckboxFilterItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checkbox** | **bool** | The checkbox value to filter by | [optional] 
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**property_key** | **str** | The property key to filter on | [optional] 

## Example

```python
from anytype_openapi_client.models.checkbox_filter_item import CheckboxFilterItem

# TODO update the JSON string below
json = "{}"
# create an instance of CheckboxFilterItem from a JSON string
checkbox_filter_item_instance = CheckboxFilterItem.from_json(json)
# print the JSON string representation of the object
print(CheckboxFilterItem.to_json())

# convert the object into a dict
checkbox_filter_item_dict = checkbox_filter_item_instance.to_dict()
# create an instance of CheckboxFilterItem from a dict
checkbox_filter_item_from_dict = CheckboxFilterItem.from_dict(checkbox_filter_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


