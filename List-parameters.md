List parameters are by default translated to multiple query string parameters with the same name. 

```csharp

public interface MyApi
{
    [Get("/customer")]
    Task<List<Customer>> GetCustomers(IEnumerable<string> country);
}

...

var api = Api.For<MyApi>("http://somewhereoninternet.com")
var countries = new[] { "SE", "EN" };
api.GetCustomers(countries);

// -> HTTP GET http://somewhereoninternet.com/api/customer?country=SE&country=EN

```

Some web apis needs list element names postfixed with `[]`. Easy.

```csharp
[Get("/customer")]
Task<List<Customer>> GetCustomers([Alias("country[]")]IEnumerable<string> country);

// -> HTTP GET http://somewhereoninternet.com/api/customer?country[]=SE&country[]=EN
```

You want a postfix on all web api calls using lists? You have a few options. Look into [[Parameters transformation]] and maybe create your own PostFixParameterTransformerAttribute and apply it at Api-level.

Maybe you want your list to translate to just a single query string parameter, with comma-seperated values.
```csharp
// -> HTTP GET http://somewhereoninternet.com/api/customer?country=SE,EN
```

Then you definitely need to understand how to use [[Parameters transformation]]. This is a pretty normal situation, so maybe we should include it as an option by default. [#18](https://github.com/mattiasnordqvist/Web-Anchor/issues/18)