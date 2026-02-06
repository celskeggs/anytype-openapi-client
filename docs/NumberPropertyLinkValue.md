# NumberPropertyLinkValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | [optional] 
**number** | **float** | The number value of the property | [optional] 

## Example

```python
from anytype_openapi_client.models.number_property_link_value import NumberPropertyLinkValue

# TODO update the JSON string below
json = "{}"
# create an instance of NumberPropertyLinkValue from a JSON string
number_property_link_value_instance = NumberPropertyLinkValue.from_json(json)
# print the JSON string representation of the object
print(NumberPropertyLinkValue.to_json())

# convert the object into a dict
number_property_link_value_dict = number_property_link_value_instance.to_dict()
# create an instance of NumberPropertyLinkValue from a dict
number_property_link_value_from_dict = NumberPropertyLinkValue.from_dict(number_property_link_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


