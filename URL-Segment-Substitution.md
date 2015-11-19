URL Segment Substitution refers to the actions taken by Web Anchor to replace stuff like {xyz} in your URL with something else.

Values should be provided through a method parameter with a name matching the text enclosed with these guys {}.

```csharp
[BaseLocation("api")]
public interface IMyApi
{
    [Get("messages/{id}")]
    Task<HttpResponseMessage> GetMessage(int id);
}
```

Whatever you pass in as id, `{id}` will be replaced with when creating the url. 
