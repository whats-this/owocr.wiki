To shorten a link, you'll need to utilize the following method:

```crystal
def shorten(url : String | URI) : String
```

The URI is from the `uri` module in the standard library.
The entire method is quite simple: You give it a URL, it returns an identifier. The identifier is possible to use after any owo domain, such as `awau.moe/{{identifier}}`.