The HttpRequestFactory exposes som properties you can use to change the default behavior of Web-Anchor to suit your own needs:
- `IContentSerializer ContentSerializer`
- `List<IParameterResolver> DefaultParameterResolvers`
- `List<IParameterListTransformer> DefaultParameterListTransformers`

## ContentSerializer
By default a Json ContentSerializer is used to serialize content.

## DefaultParameterResolvers
These are used when generating url parameters (route segments or query string parameters). By default there are two resolvers in the list, `DefaultParameterResolver` and `FormattableParameterResolver` and they are all invoked one after the other to generate a url for the request. With this list you can add your own resolvers to the list if there is something specific you would like to do.

### DefaultParameterResolver
This resolver is the default resolver and will resolve a parameter value by invoking `ToString()` on the parameter. 

### FormattableParameterResolver
This resolver will resolve IFormattable parameters with `CultureInfo.InvariantCulture`. 

### Creating your own Custom Parameter Resolver
Here is an example of a Custom resolver that reverses the value of a parameter and how to plug it in to the library:
```ParameterOfListTransformer
public class ReverseAttribute : IParameterResolver
{
    public void Resolve(Parameter parameter)
    {
        parameter.Value = parameter.Value.Reverse().Aggregate(string.Empty, (x, y) => x + y);
    }
}

var api = Api.For<IDriverApi>("http://localhost:1234", configure: anchor =>
{
    ((HttpRequestFactory)anchor.HttpRequestBuilder).DefaultParameterResolvers.Add(new ReverseAttribute());
});
```
## DefaultParameterListTransformers
Default list parameter transformers are used to transform the parameter list as a whole. Currently there is only one of used by default and that is `ParameterOfListTransformer`.

### ParameterOfListTransformer
This transformer transforms list parameters from one parameter into multiple.

### Creating your own Custom Parameter List Transformer
Here is an example of a list transformer that adds an extra parameter to the list and how to plug it in:
```
public class AddExtraParameterTransformer : IParameterListTransformer
{
    private readonly string _name;
    private readonly object _value;

    public AddExtraParameterTransformer(string name, object value)
    {
        _name = name;
        _value = value;
    }

    public IEnumerable<Parameter> TransformParameters(IEnumerable<Parameter> parameters)
    {
        var parameterList = parameters.ToList();
        parameterList.Add(new Parameter(null, _value, ParameterType.Query) { Name = _name });
        return parameterList;
    }
}

var api = Api.For<IDriverApi>("http://localhost:1234", configure: anchor =>
{
    ((HttpRequestFactory)anchor.HttpRequestBuilder).DefaultParameterListTransformers.Add(new AddExtraParameterTransformer("extra", 3));
});
```