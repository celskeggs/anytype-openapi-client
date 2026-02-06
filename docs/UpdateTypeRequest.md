# UpdateTypeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**icon** | [**Icon**](Icon.md) |  | [optional] 
**key** | **str** | The key to set for the type; should always be snake_case, otherwise it will be converted to snake_case | [optional] 
**layout** | [**TypeLayout**](TypeLayout.md) |  | [optional] 
**name** | **str** | The name to set for the type | [optional] 
**plural_name** | **str** | The plural name to set for the type | [optional] 
**properties** | [**List[PropertyLink]**](PropertyLink.md) | The properties to set for the type | [optional] 

## Example

```python
from anytype_openapi_client.models.update_type_request import UpdateTypeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateTypeRequest from a JSON string
update_type_request_instance = UpdateTypeRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateTypeRequest.to_json())

# convert the object into a dict
update_type_request_dict = update_type_request_instance.to_dict()
# create an instance of UpdateTypeRequest from a dict
update_type_request_from_dict = UpdateTypeRequest.from_dict(update_type_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


