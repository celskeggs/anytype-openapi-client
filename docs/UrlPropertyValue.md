# UrlPropertyValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | [**PropertyFormat**](PropertyFormat.md) |  | [optional] 
**id** | **str** | The id of the property | [optional] 
**key** | **str** | The key of the property | [optional] 
**name** | **str** | The name of the property | [optional] 
**object** | **str** | The data model of the object | [optional] 
**url** | **str** | The URL value of the property | [optional] 

## Example

```python
from anytype_openapi_client.models.url_property_value import UrlPropertyValue

# TODO update the JSON string below
json = "{}"
# create an instance of UrlPropertyValue from a JSON string
url_property_value_instance = UrlPropertyValue.from_json(json)
# print the JSON string representation of the object
print(UrlPropertyValue.to_json())

# convert the object into a dict
url_property_value_dict = url_property_value_instance.to_dict()
# create an instance of UrlPropertyValue from a dict
url_property_value_from_dict = UrlPropertyValue.from_dict(url_property_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


