# ConfirmEmailChangeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The 6-digit numeric confirmation code sent to the new address. | 

## Example

```python
from mudbase.models.confirm_email_change_request import ConfirmEmailChangeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ConfirmEmailChangeRequest from a JSON string
confirm_email_change_request_instance = ConfirmEmailChangeRequest.from_json(json)
# print the JSON string representation of the object
print(ConfirmEmailChangeRequest.to_json())

# convert the object into a dict
confirm_email_change_request_dict = confirm_email_change_request_instance.to_dict()
# create an instance of ConfirmEmailChangeRequest from a dict
confirm_email_change_request_from_dict = ConfirmEmailChangeRequest.from_dict(confirm_email_change_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


