# CreateTypeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**icon** | [**Icon**](Icon.md) |  | [optional] 
**key** | **str** | The key of the type; should always be snake_case, otherwise it will be converted to snake_case | [optional] 
**layout** | [**TypeLayout**](TypeLayout.md) |  | 
**name** | **str** | The name of the type | 
**plural_name** | **str** | The plural name of the type | 
**properties** | [**List[PropertyLink]**](PropertyLink.md) | The properties linked to the type | [optional] 

## Example

```python
from anytype_openapi_client.models.create_type_request import CreateTypeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateTypeRequest from a JSON string
create_type_request_instance = CreateTypeRequest.from_json(json)
# print the JSON string representation of the object
print(CreateTypeRequest.to_json())

# convert the object into a dict
create_type_request_dict = create_type_request_instance.to_dict()
# create an instance of CreateTypeRequest from a dict
create_type_request_from_dict = CreateTypeRequest.from_dict(create_type_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


