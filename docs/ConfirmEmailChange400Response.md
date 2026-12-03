# ConfirmEmailChange400Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **str** |  | [optional] 
**code** | **str** |  | [optional] 

## Example

```python
from mudbase.models.confirm_email_change400_response import ConfirmEmailChange400Response

# TODO update the JSON string below
json = "{}"
# create an instance of ConfirmEmailChange400Response from a JSON string
confirm_email_change400_response_instance = ConfirmEmailChange400Response.from_json(json)
# print the JSON string representation of the object
print(ConfirmEmailChange400Response.to_json())

# convert the object into a dict
confirm_email_change400_response_dict = confirm_email_change400_response_instance.to_dict()
# create an instance of ConfirmEmailChange400Response from a dict
confirm_email_change400_response_from_dict = ConfirmEmailChange400Response.from_dict(confirm_email_change400_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


