So it is pretty common that apis require you to authenticate yourself when you use them. Usually it's done using an Authorization-header. Let's go through a couple of ways to add an header to this api.

```csharp
[BaseLocation("location")]
public interface IApi
{
    [Get("resource")]
    Task<HttpResponseMessage> Get();
}
```

## HttpClient
This method is not even provided by Web Anchor, but by the HttpClient itself. This method will append the Header to all the requests made by the HttpClient, also requests not made through Web Anchor.

```csharp
var httpClient = new HttpClient { BaseAddress = new Uri("http://internet.com/") };
httpClient.DefaultRequestHeaders.Add("Authorization", "Basic 79iou342qkras9");
var api = Api.For<IApi>(httpClient);
var response = await api.Get();
```

## Static Header
If you want to append the Header to only some of the request in the api, you can append a Header-attribute to method in question.

```csharp
[Get("resource")]
[Header("Authorization", "Basic 79iou342qkras9")]
Task<HttpResponseMessage> Get();
```

There is also a specialized version of the Header-attribute you can use.

```csharp
[Get("resource")]
[Authorization("Basic 79iou342qkras9")]
Task<HttpResponseMessage> Get();
```

By the way, the Header and Authorization-attributes can be applied at Interface-level as well, which will append the header to all requests of the api.

## Dynamic Header

The static header way of doing it requires the authorization header value to be a compile-time constant. However, there are ways to get around this.

One is by applying the a Header-attribute to an argument with the name authorization

```csharp
[Get("resource")]
Task<HttpResponseMessage> Get([Header] string authorization);

await api.Get("Basic 79iou342qkras9");
```

If it happens that you want it safe for refactoring, add a header name to the attribute

```csharp
[Get("resource")]
Task<HttpResponseMessage> Get([Header("Authorization")] string auth);
```

Or use the specialized header

```csharp
[Get("resource")]
Task<HttpResponseMessage> Get([Authorization] string auth);
```

There is also a ParameterListTransformer. Just subclass ApiSettings and drop this in the constructor.
´´´csharp
ParameterListTransformers.Add(new AddHeaderTransformer("Authorization", "Basic 79iou342qkras9"));
```

or this

´´´csharp
ParameterListTransformers.Add(new AddAuthorizationTransformer("Basic 79iou342qkras9"));
```

and pass the settings to the Api.For-method

```csharp
var api = Api.For<IApi>("http://internet/", new MySettings());
```