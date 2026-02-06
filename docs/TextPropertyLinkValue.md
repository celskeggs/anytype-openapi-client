# TextPropertyLinkValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | [optional] 
**text** | **str** | The text value of the property | [optional] 

## Example

```python
from anytype_openapi_client.models.text_property_link_value import TextPropertyLinkValue

# TODO update the JSON string below
json = "{}"
# create an instance of TextPropertyLinkValue from a JSON string
text_property_link_value_instance = TextPropertyLinkValue.from_json(json)
# print the JSON string representation of the object
print(TextPropertyLinkValue.to_json())

# convert the object into a dict
text_property_link_value_dict = text_property_link_value_instance.to_dict()
# create an instance of TextPropertyLinkValue from a dict
text_property_link_value_from_dict = TextPropertyLinkValue.from_dict(text_property_link_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


