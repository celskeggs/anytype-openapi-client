# EmptyFilterItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**property_key** | **str** | The property key to filter on | [optional] 

## Example

```python
from anytype_openapi_client.models.empty_filter_item import EmptyFilterItem

# TODO update the JSON string below
json = "{}"
# create an instance of EmptyFilterItem from a JSON string
empty_filter_item_instance = EmptyFilterItem.from_json(json)
# print the JSON string representation of the object
print(EmptyFilterItem.to_json())

# convert the object into a dict
empty_filter_item_dict = empty_filter_item_instance.to_dict()
# create an instance of EmptyFilterItem from a dict
empty_filter_item_from_dict = EmptyFilterItem.from_dict(empty_filter_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


