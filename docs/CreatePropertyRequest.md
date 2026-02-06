# CreatePropertyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | [**PropertyFormat**](PropertyFormat.md) |  | 
**key** | **str** | The key of the property; should always be snake_case, otherwise it will be converted to snake_case | [optional] 
**name** | **str** | The name of the property | 
**tags** | [**List[CreateTagRequest]**](CreateTagRequest.md) | Tags to create for select/multi_select properties | [optional] 

## Example

```python
from anytype_openapi_client.models.create_property_request import CreatePropertyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePropertyRequest from a JSON string
create_property_request_instance = CreatePropertyRequest.from_json(json)
# print the JSON string representation of the object
print(CreatePropertyRequest.to_json())

# convert the object into a dict
create_property_request_dict = create_property_request_instance.to_dict()
# create an instance of CreatePropertyRequest from a dict
create_property_request_from_dict = CreatePropertyRequest.from_dict(create_property_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


