We are trying to make Web Anchor as extensible as possible, letting you plug in any specialized behaviour wherever you need it.

# HttpClient

Web Anchor is after all just a wrapper around the HttpClient provided by the .Net framework. Everytime you call `Api.For<YourApi>("http://yourdomain/")`, a new HttpClient is created. You can access and configure this HttpClient as you'd like.

```csharp
var api = Api.For<ITypicodeApi>("http://yourdomain/", configure: anchor =>
{
    anchor.HttpClient.DefaultRequestHeaders.UserAgent.Add(new ProductInfoHeaderValue("MyProduct", "1.0"));
});
```

You say you want to reuse an already existing http client? No problem!

```csharp
var httpClient = new HttpClient { BaseAddress = new Uri("yourdomain") };
var api = Api.For<ITypicodeApi>(httpClient)
```

# IHttpRequestFactory

# IHttpResponseParser

# More ways to extend
There are plenty of other ways to extend Web Anchor. Head over to the Digging deep section if you're interested.