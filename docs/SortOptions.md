# SortOptions

The sorting options for the search results

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**direction** | [**SortDirection**](SortDirection.md) |  | [optional] [default to SortDirection.NUMBER_Desc]
**property_key** | [**SortProperty**](SortProperty.md) |  | [optional] [default to SortProperty.NUMBER_LastModifiedDate]

## Example

```python
from anytype_openapi_client.models.sort_options import SortOptions

# TODO update the JSON string below
json = "{}"
# create an instance of SortOptions from a JSON string
sort_options_instance = SortOptions.from_json(json)
# print the JSON string representation of the object
print(SortOptions.to_json())

# convert the object into a dict
sort_options_dict = sort_options_instance.to_dict()
# create an instance of SortOptions from a dict
sort_options_from_dict = SortOptions.from_dict(sort_options_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


