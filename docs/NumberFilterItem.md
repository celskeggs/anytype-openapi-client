# NumberFilterItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**number** | **float** | The number value to filter by | [optional] 
**property_key** | **str** | The property key to filter on | [optional] 

## Example

```python
from anytype_openapi_client.models.number_filter_item import NumberFilterItem

# TODO update the JSON string below
json = "{}"
# create an instance of NumberFilterItem from a JSON string
number_filter_item_instance = NumberFilterItem.from_json(json)
# print the JSON string representation of the object
print(NumberFilterItem.to_json())

# convert the object into a dict
number_filter_item_dict = number_filter_item_instance.to_dict()
# create an instance of NumberFilterItem from a dict
number_filter_item_from_dict = NumberFilterItem.from_dict(number_filter_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


