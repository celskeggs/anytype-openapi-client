# ObjectsFilterItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**objects** | **List[str]** | Object Ids to filter by | [optional] 
**property_key** | **str** | The property key to filter on | [optional] 

## Example

```python
from anytype_openapi_client.models.objects_filter_item import ObjectsFilterItem

# TODO update the JSON string below
json = "{}"
# create an instance of ObjectsFilterItem from a JSON string
objects_filter_item_instance = ObjectsFilterItem.from_json(json)
# print the JSON string representation of the object
print(ObjectsFilterItem.to_json())

# convert the object into a dict
objects_filter_item_dict = objects_filter_item_instance.to_dict()
# create an instance of ObjectsFilterItem from a dict
objects_filter_item_from_dict = ObjectsFilterItem.from_dict(objects_filter_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


