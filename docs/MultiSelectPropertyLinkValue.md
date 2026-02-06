# MultiSelectPropertyLinkValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | [optional] 
**multi_select** | **List[str]** | The selected tags (by key, e.g., \&quot;important\&quot;, or ID, e.g., \&quot;bafyrei...\&quot;) of the property; see ListTags endpoint for valid values | [optional] 

## Example

```python
from anytype_openapi_client.models.multi_select_property_link_value import MultiSelectPropertyLinkValue

# TODO update the JSON string below
json = "{}"
# create an instance of MultiSelectPropertyLinkValue from a JSON string
multi_select_property_link_value_instance = MultiSelectPropertyLinkValue.from_json(json)
# print the JSON string representation of the object
print(MultiSelectPropertyLinkValue.to_json())

# convert the object into a dict
multi_select_property_link_value_dict = multi_select_property_link_value_instance.to_dict()
# create an instance of MultiSelectPropertyLinkValue from a dict
multi_select_property_link_value_from_dict = MultiSelectPropertyLinkValue.from_dict(multi_select_property_link_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


