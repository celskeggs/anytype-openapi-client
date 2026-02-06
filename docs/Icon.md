# Icon

The icon of the object, or null if the object has no icon

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**emoji** | **str** | The emoji of the icon | [optional] 
**format** | [**IconFormat**](IconFormat.md) |  | [optional] 
**file** | **str** | The file of the icon | [optional] 
**color** | [**Color**](Color.md) |  | [optional] 
**name** | [**IconName**](IconName.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.icon import Icon

# TODO update the JSON string below
json = "{}"
# create an instance of Icon from a JSON string
icon_instance = Icon.from_json(json)
# print the JSON string representation of the object
print(Icon.to_json())

# convert the object into a dict
icon_dict = icon_instance.to_dict()
# create an instance of Icon from a dict
icon_from_dict = Icon.from_dict(icon_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


