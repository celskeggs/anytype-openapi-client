# FilterItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**property_key** | **str** | The property key to filter on | [optional] 
**text** | **str** | The text value to filter by | [optional] 
**number** | **float** | The number value to filter by | [optional] 
**select** | **str** | Tag Id - for eq/ne conditions (single selection) | [optional] 
**multi_select** | **List[str]** | The tag IDs to filter by | [optional] 
**var_date** | **str** | The date value to filter by. Accepts dates in RFC3339 format (2006-01-02T15:04:05Z) or date-only format (2006-01-02) | [optional] 
**checkbox** | **bool** | The checkbox value to filter by | [optional] 
**files** | **List[str]** | File IDs for contains condition | [optional] 
**url** | **str** | The Url value to filter by | [optional] 
**email** | **str** | The email value to filter by | [optional] 
**phone** | **str** | The phone value to filter by | [optional] 
**objects** | **List[str]** | Object Ids to filter by | [optional] 

## Example

```python
from anytype_openapi_client.models.filter_item import FilterItem

# TODO update the JSON string below
json = "{}"
# create an instance of FilterItem from a JSON string
filter_item_instance = FilterItem.from_json(json)
# print the JSON string representation of the object
print(FilterItem.to_json())

# convert the object into a dict
filter_item_dict = filter_item_instance.to_dict()
# create an instance of FilterItem from a dict
filter_item_from_dict = FilterItem.from_dict(filter_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


