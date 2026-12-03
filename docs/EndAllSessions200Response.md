# EndAllSessions200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | [optional] 
**token** | **str** | Fresh short-lived JWT for the calling session. | [optional] 
**refresh_token** | **str** | Fresh refresh token for the calling session. | [optional] 
**expires_in** | **int** |  | [optional] 

## Example

```python
from mudbase.models.end_all_sessions200_response import EndAllSessions200Response

# TODO update the JSON string below
json = "{}"
# create an instance of EndAllSessions200Response from a JSON string
end_all_sessions200_response_instance = EndAllSessions200Response.from_json(json)
# print the JSON string representation of the object
print(EndAllSessions200Response.to_json())

# convert the object into a dict
end_all_sessions200_response_dict = end_all_sessions200_response_instance.to_dict()
# create an instance of EndAllSessions200Response from a dict
end_all_sessions200_response_from_dict = EndAllSessions200Response.from_dict(end_all_sessions200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


