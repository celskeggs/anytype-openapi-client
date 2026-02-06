# GoneError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**message** | **str** |  | [optional] 
**object** | **str** |  | [optional] 
**status** | **int** |  | [optional] 

## Example

```python
from anytype_openapi_client.models.gone_error import GoneError

# TODO update the JSON string below
json = "{}"
# create an instance of GoneError from a JSON string
gone_error_instance = GoneError.from_json(json)
# print the JSON string representation of the object
print(GoneError.to_json())

# convert the object into a dict
gone_error_dict = gone_error_instance.to_dict()
# create an instance of GoneError from a dict
gone_error_from_dict = GoneError.from_dict(gone_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


