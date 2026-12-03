# RequestEmailChangeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current_password** | **str** | The user&#39;s current password. | 
**new_email** | **str** | The new email address to change to. | 

## Example

```python
from mudbase.models.request_email_change_request import RequestEmailChangeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RequestEmailChangeRequest from a JSON string
request_email_change_request_instance = RequestEmailChangeRequest.from_json(json)
# print the JSON string representation of the object
print(RequestEmailChangeRequest.to_json())

# convert the object into a dict
request_email_change_request_dict = request_email_change_request_instance.to_dict()
# create an instance of RequestEmailChangeRequest from a dict
request_email_change_request_from_dict = RequestEmailChangeRequest.from_dict(request_email_change_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


