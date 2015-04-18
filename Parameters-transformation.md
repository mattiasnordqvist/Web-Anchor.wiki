## Parameter List Transformers
Parameter list transformations are used to transform the parameter list as a whole. Currently there is only one of used by default and that is `ParameterOfListTransformer` which transforms list parameters from one parameter into multiple.

## Creating your own Custom Parameter List Transformer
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