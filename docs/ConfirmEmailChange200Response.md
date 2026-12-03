# ConfirmEmailChange200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | [optional] 
**token** | **str** | Fresh short-lived JWT. Replace your stored token with this. | [optional] 
**refresh_token** | **str** | Fresh refresh token. Replace your stored refresh token with this. | [optional] 
**expires_in** | **int** | Seconds until the new token expires. | [optional] 

## Example

```python
from mudbase.models.confirm_email_change200_response import ConfirmEmailChange200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ConfirmEmailChange200Response from a JSON string
confirm_email_change200_response_instance = ConfirmEmailChange200Response.from_json(json)
# print the JSON string representation of the object
print(ConfirmEmailChange200Response.to_json())

# convert the object into a dict
confirm_email_change200_response_dict = confirm_email_change200_response_instance.to_dict()
# create an instance of ConfirmEmailChange200Response from a dict
confirm_email_change200_response_from_dict = ConfirmEmailChange200Response.from_dict(confirm_email_change200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


