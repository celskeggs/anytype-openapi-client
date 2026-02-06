# CheckboxPropertyLinkValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checkbox** | **bool** | The checkbox value of the property | [optional] 
**key** | **str** |  | [optional] 

## Example

```python
from anytype_openapi_client.models.checkbox_property_link_value import CheckboxPropertyLinkValue

# TODO update the JSON string below
json = "{}"
# create an instance of CheckboxPropertyLinkValue from a JSON string
checkbox_property_link_value_instance = CheckboxPropertyLinkValue.from_json(json)
# print the JSON string representation of the object
print(CheckboxPropertyLinkValue.to_json())

# convert the object into a dict
checkbox_property_link_value_dict = checkbox_property_link_value_instance.to_dict()
# create an instance of CheckboxPropertyLinkValue from a dict
checkbox_property_link_value_from_dict = CheckboxPropertyLinkValue.from_dict(checkbox_property_link_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


