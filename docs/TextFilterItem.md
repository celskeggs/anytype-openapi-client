# TextFilterItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**property_key** | **str** | The property key to filter on | [optional] 
**text** | **str** | The text value to filter by | [optional] 

## Example

```python
from anytype_openapi_client.models.text_filter_item import TextFilterItem

# TODO update the JSON string below
json = "{}"
# create an instance of TextFilterItem from a JSON string
text_filter_item_instance = TextFilterItem.from_json(json)
# print the JSON string representation of the object
print(TextFilterItem.to_json())

# convert the object into a dict
text_filter_item_dict = text_filter_item_instance.to_dict()
# create an instance of TextFilterItem from a dict
text_filter_item_from_dict = TextFilterItem.from_dict(text_filter_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


