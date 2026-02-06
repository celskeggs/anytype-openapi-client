# SelectFilterItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**property_key** | **str** | The property key to filter on | [optional] 
**select** | **str** | Tag Id - for eq/ne conditions (single selection) | [optional] 

## Example

```python
from anytype_openapi_client.models.select_filter_item import SelectFilterItem

# TODO update the JSON string below
json = "{}"
# create an instance of SelectFilterItem from a JSON string
select_filter_item_instance = SelectFilterItem.from_json(json)
# print the JSON string representation of the object
print(SelectFilterItem.to_json())

# convert the object into a dict
select_filter_item_dict = select_filter_item_instance.to_dict()
# create an instance of SelectFilterItem from a dict
select_filter_item_from_dict = SelectFilterItem.from_dict(select_filter_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


