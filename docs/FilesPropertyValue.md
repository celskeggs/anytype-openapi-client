# FilesPropertyValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**files** | **List[str]** | The file values of the property | [optional] 
**format** | [**PropertyFormat**](PropertyFormat.md) |  | [optional] 
**id** | **str** | The id of the property | [optional] 
**key** | **str** | The key of the property | [optional] 
**name** | **str** | The name of the property | [optional] 
**object** | **str** | The data model of the object | [optional] 

## Example

```python
from anytype_openapi_client.models.files_property_value import FilesPropertyValue

# TODO update the JSON string below
json = "{}"
# create an instance of FilesPropertyValue from a JSON string
files_property_value_instance = FilesPropertyValue.from_json(json)
# print the JSON string representation of the object
print(FilesPropertyValue.to_json())

# convert the object into a dict
files_property_value_dict = files_property_value_instance.to_dict()
# create an instance of FilesPropertyValue from a dict
files_property_value_from_dict = FilesPropertyValue.from_dict(files_property_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


