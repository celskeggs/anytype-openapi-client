# EmojiIcon


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**emoji** | **str** | The emoji of the icon | [optional] 
**format** | [**IconFormat**](IconFormat.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.emoji_icon import EmojiIcon

# TODO update the JSON string below
json = "{}"
# create an instance of EmojiIcon from a JSON string
emoji_icon_instance = EmojiIcon.from_json(json)
# print the JSON string representation of the object
print(EmojiIcon.to_json())

# convert the object into a dict
emoji_icon_dict = emoji_icon_instance.to_dict()
# create an instance of EmojiIcon from a dict
emoji_icon_from_dict = EmojiIcon.from_dict(emoji_icon_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


