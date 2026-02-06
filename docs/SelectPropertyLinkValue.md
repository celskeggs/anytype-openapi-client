# SelectPropertyLinkValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | [optional] 
**select** | **str** | The selected tag (by key, e.g., \&quot;important\&quot;, or ID, e.g., \&quot;bafyrei...\&quot;) of the property; see ListTags endpoint for valid values | [optional] 

## Example

```python
from anytype_openapi_client.models.select_property_link_value import SelectPropertyLinkValue

# TODO update the JSON string below
json = "{}"
# create an instance of SelectPropertyLinkValue from a JSON string
select_property_link_value_instance = SelectPropertyLinkValue.from_json(json)
# print the JSON string representation of the object
print(SelectPropertyLinkValue.to_json())

# convert the object into a dict
select_property_link_value_dict = select_property_link_value_instance.to_dict()
# create an instance of SelectPropertyLinkValue from a dict
select_property_link_value_from_dict = SelectPropertyLinkValue.from_dict(select_property_link_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


