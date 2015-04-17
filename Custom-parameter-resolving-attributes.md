You can implement your own attributes to decorate your parameters. Fact is, that the Alias attribute is implemented in the same way as another customer attribute would be.

```
public class AliasAttribute : ParameterResolverAttribute
{
    private readonly string _alias;

    public AliasAttribute(string alias)
    {
        _alias = alias;
    }

    public override void Resolve(Parameter parameter)
    {
        parameter.Name = _alias;
    }
}
```

The key is to extend the ParameterResolverAttribute and implement the Resolve method.
