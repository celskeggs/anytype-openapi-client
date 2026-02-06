# MultiSelectFilterItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**multi_select** | **List[str]** | The tag IDs to filter by | [optional] 
**property_key** | **str** | The property key to filter on | [optional] 

## Example

```python
from anytype_openapi_client.models.multi_select_filter_item import MultiSelectFilterItem

# TODO update the JSON string below
json = "{}"
# create an instance of MultiSelectFilterItem from a JSON string
multi_select_filter_item_instance = MultiSelectFilterItem.from_json(json)
# print the JSON string representation of the object
print(MultiSelectFilterItem.to_json())

# convert the object into a dict
multi_select_filter_item_dict = multi_select_filter_item_instance.to_dict()
# create an instance of MultiSelectFilterItem from a dict
multi_select_filter_item_from_dict = MultiSelectFilterItem.from_dict(multi_select_filter_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


