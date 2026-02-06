# Member

The member

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**global_name** | **str** | The global name of the member in the network | [optional] 
**icon** | [**Icon**](Icon.md) |  | [optional] 
**id** | **str** | The profile object id of the member | [optional] 
**identity** | **str** | The identity of the member in the network | [optional] 
**name** | **str** | The name of the member | [optional] 
**object** | **str** | The data model of the object | [optional] 
**role** | **str** | The role of the member | [optional] 
**status** | **str** | The status of the member | [optional] 

## Example

```python
from anytype_openapi_client.models.member import Member

# TODO update the JSON string below
json = "{}"
# create an instance of Member from a JSON string
member_instance = Member.from_json(json)
# print the JSON string representation of the object
print(Member.to_json())

# convert the object into a dict
member_dict = member_instance.to_dict()
# create an instance of Member from a dict
member_from_dict = Member.from_dict(member_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


