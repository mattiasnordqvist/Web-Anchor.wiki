Parameters transformations are used to transform the parameter list as a whole. That means, any single transformer can add, remove or modify the list of parameters. To understand how to do this, here is some information on the Parameter object

## Parameter
The very first transformer in the transformer pipeline is the ParameterCreatorTransformer. It is responsible of creating the basic set of parameters that can be derived from the arguments of your api method. Each parameter created gets a set of properties set, which you will have access to when you want to perform additional transformations. Let's look at them one by one.

### ParameterInfo
A System.Reflection.ParameterInfo object that contains the reflected information about an argument type and it's attributes.

### ParameterValue
The passed argument, as an object.

### Type
The Type of the ParameterValue.

The nature of the properties above is that they are read only. When you think about it, this is the input you've got from your Api interface definition and how the consumer uses it.

### Name
This is the outputted name of the parameter. In case this parameter is a query-string parameter, it is the name of the query-string parameter that will be used in the generated request. As an example, the Alias-attribute tranformer modifies this value. If the parameter is an url-segment, this is the name of the {}-enclosed substitutionparameter name. If the parameter is the body content, Name is not used.

### Value
This is the value of the outputted parameter. That is, the value of a query-string parameter, the value that a {}-enclosed url-segment is replaced with, or the body content to be serialized.

These two properties are the ones you will be modifying.

### ParameterType
This is the property defining if this parameter is a query-string parameter, an url segment or the body content.
_Can't really remember why this is read-only. :/_

### ParentParameter
_Needs explanation_

## ParameterTransformContext
When transforming parameters, you also have access to something called the ParameterTransformContext. It contains the following information


### ApiInvocation
Contains the System.Reflection.MethodInfo of the invoked method on your Api interface. Use this to extract attributes used on the method, the return value or the containing class.
Also contains a method GetArgumentValue(int index) you can use to retrieve the values of the arguments initially passed to the invoked method.

### MethodInfo
A shortcut to the ApiInvocation.Method.

## Creating your own Custom Parameter List Transformer
Here is an example of a list transformer that adds an extra parameter to the list and how to plug it in:
```csharp
public class AddExtraParameterTransformer : IParameterListTransformer
{
    private readonly string _name;
    private readonly object _value;

    public AddExtraParameterTransformer(string name, object value)
    {
        _name = name;
        _value = value;
    }

    public IEnumerable<Parameter> TransformParameters(IEnumerable<Parameter> parameters, ParameterTransformContext parameterTransformContext)
    {
        var parameterList = parameters.ToList();
        parameterList.Add(new Parameter(null, _value, ParameterType.Query) { Name = _name });
        return parameterList;
    }
}

// THIS CODE IS NOT UP TO DATE
var api = Api.For<IDriverApi>("http://localhost:1234", configure: anchor =>
{
    ((HttpRequestFactory)anchor.HttpRequestBuilder).DefaultParameterListTransformers.Add(new AddExtraParameterTransformer("extra", 3));
});
```