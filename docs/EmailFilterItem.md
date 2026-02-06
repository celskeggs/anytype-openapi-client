# EmailFilterItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**FilterCondition**](FilterCondition.md) |  | [optional] 
**email** | **str** | The email value to filter by | [optional] 
**property_key** | **str** | The property key to filter on | [optional] 

## Example

```python
from anytype_openapi_client.models.email_filter_item import EmailFilterItem

# TODO update the JSON string below
json = "{}"
# create an instance of EmailFilterItem from a JSON string
email_filter_item_instance = EmailFilterItem.from_json(json)
# print the JSON string representation of the object
print(EmailFilterItem.to_json())

# convert the object into a dict
email_filter_item_dict = email_filter_item_instance.to_dict()
# create an instance of EmailFilterItem from a dict
email_filter_item_from_dict = EmailFilterItem.from_dict(email_filter_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


