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

Even though I see no reason to do the above, this leads us to another interesting idea. What if you could type parameterize your api, and let the type somehow play a part in the url substitution dance. Now this may be too much for you right now, but you can read up on the details on ParameterListTransformerers later.

```csharp
public class UseTypeInUrlAttribute : ParameterListTransformerAttribute
{
    public override IEnumerable<Parameter> TransformParameters(IEnumerable<Parameter> parameters, ParameterTransformContext parameterTransformContext)
    {
        var list = parameters.ToList();
        if (parameterTransformContext.MethodInfo.DeclaringType.GetGenericArguments().Any())
        {
            var value = parameterTransformContext.MethodInfo.DeclaringType.GetGenericArguments().First().Name.ToLower();
            list.Add(new Parameter(null, value, ParameterType.Route)
            {
                Name = "type"
            });
        }
        return list;
    }
}
```

Then you could define your api like this

```csharp
[BaseLocation("/api")]
[UseTypeInUrl]
public interface IAnyResourceApi<T>
{
    [Get("/{type}/{id}")]
    Task<T> Get(int id);
}
```

The name of the type of T will be lowercased and put in the url.

```csharp

    var customer = Api.For<IAnyReourceApi<Customer>().Get(1); // -> /api/customer/1

```

One last thing. We URL encode anything that will eventually end up in the url. So if you pass in `Hello there` as a parameter for url segment substitution, `Hello%20there` is what will be put in the URL. This is fine most times, and we actually make one exception to this. In the example above, if you pass `messages/sent` as `resource` we will not replace the `/` with `%2F`. If you wish to change this default behaviour, there is an option available in the ApiSettings.