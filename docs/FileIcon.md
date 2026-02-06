# FileIcon


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**file** | **str** | The file of the icon | [optional] 
**format** | [**IconFormat**](IconFormat.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.file_icon import FileIcon

# TODO update the JSON string below
json = "{}"
# create an instance of FileIcon from a JSON string
file_icon_instance = FileIcon.from_json(json)
# print the JSON string representation of the object
print(FileIcon.to_json())

# convert the object into a dict
file_icon_dict = file_icon_instance.to_dict()
# create an instance of FileIcon from a dict
file_icon_from_dict = FileIcon.from_dict(file_icon_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


