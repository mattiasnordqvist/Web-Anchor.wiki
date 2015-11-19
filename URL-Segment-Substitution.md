URL Segment Substitution refers to the actions taken by Web Anchor to replace stuff like `{xyz}` in your URL with something else.

Values should be provided through a method parameter with a name matching the text enclosed with these guys `{}`.

```csharp
[BaseLocation("api")]
public interface IMyApi
{
    [Get("messages/{id}")]
    Task<HttpResponseMessage> GetMessage(int id);
}
```

Whatever you pass in as id, `{id}` will be replaced with when creating the url. 

Web Anchor will look for `{xyz}` to substitute in both the `BaseLocation`-attribute, and the HTTP-method attribute you're using. So you could do this:

```csharp
[BaseLocation("api/{resource}")]
public interface IMyApi
{
    [Get("{id}")]
    Task<HttpResponseMessage> Get(string resource, int id);
}
```

Even though I see no reason to do the above, this leads us to another interesting idea. What if you could type parameterize your api, and let the type somehow play a part in the url substitution dance.

