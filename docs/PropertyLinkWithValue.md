# PropertyLinkWithValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | [optional] 
**text** | **str** | The text value of the property | [optional] 
**number** | **float** | The number value of the property | [optional] 
**select** | **str** | The selected tag (by key, e.g., \&quot;important\&quot;, or ID, e.g., \&quot;bafyrei...\&quot;) of the property; see ListTags endpoint for valid values | [optional] 
**multi_select** | **List[str]** | The selected tags (by key, e.g., \&quot;important\&quot;, or ID, e.g., \&quot;bafyrei...\&quot;) of the property; see ListTags endpoint for valid values | [optional] 
**var_date** | **str** | The date value of the property. Accepts dates in RFC3339 format (2006-01-02T15:04:05Z) or date-only format (2006-01-02) | [optional] 
**files** | **List[str]** | The file ids of the property | [optional] 
**checkbox** | **bool** | The checkbox value of the property | [optional] 
**url** | **str** | The URL value of the property | [optional] 
**email** | **str** | The email value of the property | [optional] 
**phone** | **str** | The phone value of the property | [optional] 
**objects** | **List[str]** | The object ids of the property | [optional] 

## Example

```python
from anytype_openapi_client.models.property_link_with_value import PropertyLinkWithValue

# TODO update the JSON string below
json = "{}"
# create an instance of PropertyLinkWithValue from a JSON string
property_link_with_value_instance = PropertyLinkWithValue.from_json(json)
# print the JSON string representation of the object
print(PropertyLinkWithValue.to_json())

# convert the object into a dict
property_link_with_value_dict = property_link_with_value_instance.to_dict()
# create an instance of PropertyLinkWithValue from a dict
property_link_with_value_from_dict = PropertyLinkWithValue.from_dict(property_link_with_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


