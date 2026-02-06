# FilesPropertyLinkValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**files** | **List[str]** | The file ids of the property | [optional] 
**key** | **str** |  | [optional] 

## Example

```python
from anytype_openapi_client.models.files_property_link_value import FilesPropertyLinkValue

# TODO update the JSON string below
json = "{}"
# create an instance of FilesPropertyLinkValue from a JSON string
files_property_link_value_instance = FilesPropertyLinkValue.from_json(json)
# print the JSON string representation of the object
print(FilesPropertyLinkValue.to_json())

# convert the object into a dict
files_property_link_value_dict = files_property_link_value_instance.to_dict()
# create an instance of FilesPropertyLinkValue from a dict
files_property_link_value_from_dict = FilesPropertyLinkValue.from_dict(files_property_link_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


