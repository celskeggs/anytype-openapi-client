# FilesFilterItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**files** | **List[str]** | File IDs for contains condition | [optional] 
**property_key** | **str** | The property key to filter on | [optional] 

## Example

```python
from anytype_openapi_client.models.files_filter_item import FilesFilterItem

# TODO update the JSON string below
json = "{}"
# create an instance of FilesFilterItem from a JSON string
files_filter_item_instance = FilesFilterItem.from_json(json)
# print the JSON string representation of the object
print(FilesFilterItem.to_json())

# convert the object into a dict
files_filter_item_dict = files_filter_item_instance.to_dict()
# create an instance of FilesFilterItem from a dict
files_filter_item_from_dict = FilesFilterItem.from_dict(files_filter_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


