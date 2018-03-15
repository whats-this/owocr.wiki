The OwO::WhatsThis client can be found in the `src/owocr/client.cr` file in the source tree.
It is defined as follows:
```crystal
module OwO
  USER_AGENT = "Crystal/OwO.cr " + VERSION

  class WhatsThis
    def initialize(@token : String, @user_agent : String = USER_AGENT)
    def upload_data(data : Bytes, file_name : String, content_type : String) : UploadedFile
    def upload_file(data : File, contenttype : String? = nil) : UploadedFile
    def shorten(url : String | URI) : String
  end
end
```

The USER_AGENT is nothing to worry about in almost all cases. If you wish to override it, simply pass a new agent in the `.new` call, as I'm about to show.

In order to obtain an instance of the class, you'll need to call `OwO::WhatsThis.new "token"`, with an optional ending of `, "user agent"`. If the token is empty, it will raise an exception of type `OwO::Exceptions::InvalidToken`. Any usage of the client where the token is invalid, it will raise an exception of type `OwO::Exceptions::Unauthorized`.