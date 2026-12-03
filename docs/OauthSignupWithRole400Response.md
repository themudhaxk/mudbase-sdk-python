# OauthSignupWithRole400Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **str** |  | [optional] 
**message** | **str** |  | [optional] 

## Example

```python
from mudbase.models.oauth_signup_with_role400_response import OauthSignupWithRole400Response

# TODO update the JSON string below
json = "{}"
# create an instance of OauthSignupWithRole400Response from a JSON string
oauth_signup_with_role400_response_instance = OauthSignupWithRole400Response.from_json(json)
# print the JSON string representation of the object
print(OauthSignupWithRole400Response.to_json())

# convert the object into a dict
oauth_signup_with_role400_response_dict = oauth_signup_with_role400_response_instance.to_dict()
# create an instance of OauthSignupWithRole400Response from a dict
oauth_signup_with_role400_response_from_dict = OauthSignupWithRole400Response.from_dict(oauth_signup_with_role400_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


