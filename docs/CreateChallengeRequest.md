# CreateChallengeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**app_name** | **str** | The name of the app that is requesting the challenge | [optional] 

## Example

```python
from anytype_openapi_client.models.create_challenge_request import CreateChallengeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateChallengeRequest from a JSON string
create_challenge_request_instance = CreateChallengeRequest.from_json(json)
# print the JSON string representation of the object
print(CreateChallengeRequest.to_json())

# convert the object into a dict
create_challenge_request_dict = create_challenge_request_instance.to_dict()
# create an instance of CreateChallengeRequest from a dict
create_challenge_request_from_dict = CreateChallengeRequest.from_dict(create_challenge_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


