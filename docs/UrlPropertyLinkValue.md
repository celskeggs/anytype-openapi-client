# UrlPropertyLinkValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | [optional] 
**url** | **str** | The URL value of the property | [optional] 

## Example

```python
from anytype_openapi_client.models.url_property_link_value import UrlPropertyLinkValue

# TODO update the JSON string below
json = "{}"
# create an instance of UrlPropertyLinkValue from a JSON string
url_property_link_value_instance = UrlPropertyLinkValue.from_json(json)
# print the JSON string representation of the object
print(UrlPropertyLinkValue.to_json())

# convert the object into a dict
url_property_link_value_dict = url_property_link_value_instance.to_dict()
# create an instance of UrlPropertyLinkValue from a dict
url_property_link_value_from_dict = UrlPropertyLinkValue.from_dict(url_property_link_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


