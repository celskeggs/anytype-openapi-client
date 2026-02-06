# ObjectsPropertyLinkValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | [optional] 
**objects** | **List[str]** | The object ids of the property | [optional] 

## Example

```python
from anytype_openapi_client.models.objects_property_link_value import ObjectsPropertyLinkValue

# TODO update the JSON string below
json = "{}"
# create an instance of ObjectsPropertyLinkValue from a JSON string
objects_property_link_value_instance = ObjectsPropertyLinkValue.from_json(json)
# print the JSON string representation of the object
print(ObjectsPropertyLinkValue.to_json())

# convert the object into a dict
objects_property_link_value_dict = objects_property_link_value_instance.to_dict()
# create an instance of ObjectsPropertyLinkValue from a dict
objects_property_link_value_from_dict = ObjectsPropertyLinkValue.from_dict(objects_property_link_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


