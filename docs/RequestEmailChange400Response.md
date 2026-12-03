# RequestEmailChange400Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **str** |  | [optional] 
**code** | **str** |  | [optional] 

## Example

```python
from mudbase.models.request_email_change400_response import RequestEmailChange400Response

# TODO update the JSON string below
json = "{}"
# create an instance of RequestEmailChange400Response from a JSON string
request_email_change400_response_instance = RequestEmailChange400Response.from_json(json)
# print the JSON string representation of the object
print(RequestEmailChange400Response.to_json())

# convert the object into a dict
request_email_change400_response_dict = request_email_change400_response_instance.to_dict()
# create an instance of RequestEmailChange400Response from a dict
request_email_change400_response_from_dict = RequestEmailChange400Response.from_dict(request_email_change400_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


