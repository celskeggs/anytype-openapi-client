# FilterExpression

Expression filter with nested AND/OR conditions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**conditions** | [**List[FilterItem]**](FilterItem.md) | List of format-specific filter conditions | [optional] 
**filters** | [**List[FilterExpression]**](FilterExpression.md) | Nested filter expressions for complex logic | [optional] 
**operator** | [**FilterOperator**](FilterOperator.md) |  | [optional] 

## Example

```python
from anytype_openapi_client.models.filter_expression import FilterExpression

# TODO update the JSON string below
json = "{}"
# create an instance of FilterExpression from a JSON string
filter_expression_instance = FilterExpression.from_json(json)
# print the JSON string representation of the object
print(FilterExpression.to_json())

# convert the object into a dict
filter_expression_dict = filter_expression_instance.to_dict()
# create an instance of FilterExpression from a dict
filter_expression_from_dict = FilterExpression.from_dict(filter_expression_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


