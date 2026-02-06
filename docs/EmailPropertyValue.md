# EmailPropertyValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **str** | The email value of the property | [optional] 
**format** | [**PropertyFormat**](PropertyFormat.md) |  | [optional] 
**id** | **str** | The id of the property | [optional] 
**key** | **str** | The key of the property | [optional] 
**name** | **str** | The name of the property | [optional] 
**object** | **str** | The data model of the object | [optional] 

## Example

```python
from anytype_openapi_client.models.email_property_value import EmailPropertyValue

# TODO update the JSON string below
json = "{}"
# create an instance of EmailPropertyValue from a JSON string
email_property_value_instance = EmailPropertyValue.from_json(json)
# print the JSON string representation of the object
print(EmailPropertyValue.to_json())

# convert the object into a dict
email_property_value_dict = email_property_value_instance.to_dict()
# create an instance of EmailPropertyValue from a dict
email_property_value_from_dict = EmailPropertyValue.from_dict(email_property_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


