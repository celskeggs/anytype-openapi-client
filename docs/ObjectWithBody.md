# ObjectWithBody

The object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archived** | **bool** | Whether the object is archived | [optional] 
**icon** | [**Icon**](Icon.md) |  | [optional] 
**id** | **str** | The id of the object | [optional] 
**layout** | **str** | The layout of the object | [optional] 
**markdown** | **str** | The markdown body of the object | [optional] 
**name** | **str** | The name of the object | [optional] 
**object** | **str** | The data model of the object | [optional] 
**properties** | [**List[PropertyWithValue]**](PropertyWithValue.md) | The properties of the object | [optional] 
**snippet** | **str** | The snippet of the object, especially important for notes as they don&#39;t have a name | [optional] 
**space_id** | **str** | The id of the space the object is in | [optional] 
**type** | [**Type**](Type.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.object_with_body import ObjectWithBody

# TODO update the JSON string below
json = "{}"
# create an instance of ObjectWithBody from a JSON string
object_with_body_instance = ObjectWithBody.from_json(json)
# print the JSON string representation of the object
print(ObjectWithBody.to_json())

# convert the object into a dict
object_with_body_dict = object_with_body_instance.to_dict()
# create an instance of ObjectWithBody from a dict
object_with_body_from_dict = ObjectWithBody.from_dict(object_with_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


