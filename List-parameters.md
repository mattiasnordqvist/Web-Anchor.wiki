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

You want a postfix on all web api calls using lists? You have a few options. Look into [[Parameters transformation]] or maybe create your own PostFixParameterResolverAttribute and apply it at Api-level.

Meybe you even want to index your parameters, so that the result looks something along the lines of
```
// -> HTTP GET http://somewhereoninternet.com/api/customer?country[0]=SE&country[1]=EN
```

Then you definitely need to understand how to use [[Parameters transformation]].