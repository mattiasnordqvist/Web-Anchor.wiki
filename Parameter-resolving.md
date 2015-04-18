## Parameter Resolvers
These are used when generating url parameters (route segments or query string parameters). By default there are two resolvers used, `DefaultParameterResolver` and `FormattableParameterResolver` and they are all invoked one after the other to generate a url for the request. With this list you can add your own resolvers to the list if there is something specific you would like to do.

## DefaultParameterResolver
This resolver is the default resolver and will resolve a parameter value by invoking `ToString()` on the parameter. 

## FormattableParameterResolver
This resolver will resolve IFormattable parameters with `CultureInfo.InvariantCulture`. 

## Creating your own Custom Parameter Resolver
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
    ((HttpRequestFactory)anchor.HttpRequestBuilder).DefaultParameterResolvers.Add(new NamePrefixParameterResolver ("_"));
});
```