Here is an example of a Custom resolver that prefixes parameter names and how to plug it in to the library:
```csharp
public class NamePrefixParameterResolver : IParameterResolver
{
    private readonly string _prefix;

    public NamePrefixParameterResolver(string prefix)
    {
        _prefix = prefix;
    }
    public void Resolve(Parameter parameter)
    {
        parameter.Name = string.Format("{0}{1}", _prefix, parameter.Name);
    }
}

var api = Api.For<IDriverApi>("http://localhost:1234", configure: anchor =>
{
    ((HttpRequestFactory)anchor.HttpRequestBuilder).DefaultParameterResolvers
        .Add(new NamePrefixParameterResolver("_"));
});
```