# UrlFilterItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**property_key** | **str** | The property key to filter on | [optional] 
**url** | **str** | The Url value to filter by | [optional] 

## Example

```python
from anytype_openapi_client.models.url_filter_item import UrlFilterItem

# TODO update the JSON string below
json = "{}"
# create an instance of UrlFilterItem from a JSON string
url_filter_item_instance = UrlFilterItem.from_json(json)
# print the JSON string representation of the object
print(UrlFilterItem.to_json())

# convert the object into a dict
url_filter_item_dict = url_filter_item_instance.to_dict()
# create an instance of UrlFilterItem from a dict
url_filter_item_from_dict = UrlFilterItem.from_dict(url_filter_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


