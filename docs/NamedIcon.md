# NamedIcon


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**color** | [**Color**](Color.md) |  | [optional] 
**format** | [**IconFormat**](IconFormat.md) |  | [optional] 
**name** | [**IconName**](IconName.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.named_icon import NamedIcon

# TODO update the JSON string below
json = "{}"
# create an instance of NamedIcon from a JSON string
named_icon_instance = NamedIcon.from_json(json)
# print the JSON string representation of the object
print(NamedIcon.to_json())

# convert the object into a dict
named_icon_dict = named_icon_instance.to_dict()
# create an instance of NamedIcon from a dict
named_icon_from_dict = NamedIcon.from_dict(named_icon_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


