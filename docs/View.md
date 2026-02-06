# View


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filters** | [**List[Filter]**](Filter.md) | The list of filters | [optional] 
**id** | **str** | The id of the view | [optional] 
**layout** | **str** | The layout of the view | [optional] 
**name** | **str** | The name of the view | [optional] 
**sorts** | [**List[Sort]**](Sort.md) | The list of sorts | [optional] 

## Example

```python
from anytype_openapi_client.models.view import View

# TODO update the JSON string below
json = "{}"
# create an instance of View from a JSON string
view_instance = View.from_json(json)
# print the JSON string representation of the object
print(View.to_json())

# convert the object into a dict
view_dict = view_instance.to_dict()
# create an instance of View from a dict
view_from_dict = View.from_dict(view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


