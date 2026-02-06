# Filter


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**format** | [**PropertyFormat**](PropertyFormat.md) |  | [optional] 
**id** | **str** | The id of the filter | [optional] 
**property_key** | **str** | The property key used for filtering | [optional] 
**value** | **str** | The value used for filtering | [optional] 

## Example

```python
from anytype_openapi_client.models.filter import Filter

# TODO update the JSON string below
json = "{}"
# create an instance of Filter from a JSON string
filter_instance = Filter.from_json(json)
# print the JSON string representation of the object
print(Filter.to_json())

# convert the object into a dict
filter_dict = filter_instance.to_dict()
# create an instance of Filter from a dict
filter_from_dict = Filter.from_dict(filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


