# PropertyLink


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | [**PropertyFormat**](PropertyFormat.md) |  | 
**key** | **str** | The key of the property | 
**name** | **str** | The name of the property | 

## Example

```python
from anytype_openapi_client.models.property_link import PropertyLink

# TODO update the JSON string below
json = "{}"
# create an instance of PropertyLink from a JSON string
property_link_instance = PropertyLink.from_json(json)
# print the JSON string representation of the object
print(PropertyLink.to_json())

# convert the object into a dict
property_link_dict = property_link_instance.to_dict()
# create an instance of PropertyLink from a dict
property_link_from_dict = PropertyLink.from_dict(property_link_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


