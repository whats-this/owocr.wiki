In order to upload files with the newly created `OwO::WhatsThis`, you'll need to use `#upload_file`.
It was defined like so, as shown before:

```crystal
def upload_file(data : File, contenttype : String? = nil) : UploadedFile
```

In all reality, it just calls the `#upload_data` method, but with some data fetched from the file you give, including the entire file itself.

An example use of this method is shown in the `spec/test_endpoints_spec.cr` file, as follows:

```crystal
puts "https://owo.whats-th.is/" + inst.upload_file(File.new "image.png").files[0].url
```

This uploads the `image.png` in the root directory, which contains a calp. The definition of UploadedFile is found here: <https://github.com/Proximyst/owocr/blob/master/src/owocr/uploadedfile.cr>

It is a container for data, or more specifically the data which is returned by the API upon uploading a file, or more. Currently, uploading a single file is the only supported action, therefore it may also always only have up to index `0` in the `files` field. The `files` field contains `UploadedFileData`, which defines following data, with corresponding getters:

```crystal
  hash : String
  name : String
  url  : String
  size : Int64
```

The hash is a full hash of the entire file. It can be used to make sure the uploaded file is identical. The name is the full file name of the file uploaded. It can be used to find which file was of the 3 possible (though not in this library) uploaded files. URL is the endpoint of the uploaded file (i.e. any it can be used after any owo domain such as owo.whats-th.is/{{url}}), and at last, size is the entire file size.