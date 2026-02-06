# PhonePropertyLinkValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | [optional] 
**phone** | **str** | The phone value of the property | [optional] 

## Example

```python
from anytype_openapi_client.models.phone_property_link_value import PhonePropertyLinkValue

# TODO update the JSON string below
json = "{}"
# create an instance of PhonePropertyLinkValue from a JSON string
phone_property_link_value_instance = PhonePropertyLinkValue.from_json(json)
# print the JSON string representation of the object
print(PhonePropertyLinkValue.to_json())

# convert the object into a dict
phone_property_link_value_dict = phone_property_link_value_instance.to_dict()
# create an instance of PhonePropertyLinkValue from a dict
phone_property_link_value_from_dict = PhonePropertyLinkValue.from_dict(phone_property_link_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


