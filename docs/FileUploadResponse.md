# FileUploadResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** | Whether the upload succeeded. | [optional] 
**message** | **str** |  | [optional] 
**file** | [**FileMetadata**](FileMetadata.md) |  | [optional] 
**files** | [**List[FileMetadata]**](FileMetadata.md) | Uploaded file metadata array. The server returns an array even for a single-file upload. Populate from the server files field; fall back to [file] when files is absent. | [optional] 

## Example

```python
from mudbase.models.file_upload_response import FileUploadResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FileUploadResponse from a JSON string
file_upload_response_instance = FileUploadResponse.from_json(json)
# print the JSON string representation of the object
print(FileUploadResponse.to_json())

# convert the object into a dict
file_upload_response_dict = file_upload_response_instance.to_dict()
# create an instance of FileUploadResponse from a dict
file_upload_response_from_dict = FileUploadResponse.from_dict(file_upload_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


