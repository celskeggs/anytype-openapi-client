# DateFilterItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**var_date** | **str** | The date value to filter by. Accepts dates in RFC3339 format (2006-01-02T15:04:05Z) or date-only format (2006-01-02) | [optional] 
**property_key** | **str** | The property key to filter on | [optional] 

## Example

```python
from anytype_openapi_client.models.date_filter_item import DateFilterItem

# TODO update the JSON string below
json = "{}"
# create an instance of DateFilterItem from a JSON string
date_filter_item_instance = DateFilterItem.from_json(json)
# print the JSON string representation of the object
print(DateFilterItem.to_json())

# convert the object into a dict
date_filter_item_dict = date_filter_item_instance.to_dict()
# create an instance of DateFilterItem from a dict
date_filter_item_from_dict = DateFilterItem.from_dict(date_filter_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


