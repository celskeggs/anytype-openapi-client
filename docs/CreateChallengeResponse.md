# CreateChallengeResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**challenge_id** | **str** | The challenge id associated with the displayed code and needed to solve the challenge for api_key | [optional] 

## Example

```python
from anytype_openapi_client.models.create_challenge_response import CreateChallengeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CreateChallengeResponse from a JSON string
create_challenge_response_instance = CreateChallengeResponse.from_json(json)
# print the JSON string representation of the object
print(CreateChallengeResponse.to_json())

# convert the object into a dict
create_challenge_response_dict = create_challenge_response_instance.to_dict()
# create an instance of CreateChallengeResponse from a dict
create_challenge_response_from_dict = CreateChallengeResponse.from_dict(create_challenge_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


