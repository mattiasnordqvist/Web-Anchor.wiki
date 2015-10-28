This transformer finds and applies all `ParameterTransformerAttribute`s on parameter-level, method-level and interface-level.

This works as an extension point where you yourself can implement handy attributes to transform a single parameter when you do not need to modify the entire list.

```csharp
public enum Type
{
    Type0 = 0,
    Type1 = 1
}

public interface IMyApi
{
    [Get("")]
    Task<HttpResponseMessage> Get([AsInt]Type type);
}

public class AsIntAttribute : ParameterTransformerAttribute
{
    public override void Apply(Parameter parameter)
    {
        parameter.Value = (int)parameter.ParameterValue;
    }
}

Api.For<IMyApi>("http://localhost:8080/").Get(Type.Type1);
// -> GET (http://localhost:8080/?type=1)
```