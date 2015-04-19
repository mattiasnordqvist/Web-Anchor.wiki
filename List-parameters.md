List parameters are by default translated to multiple query string parameters with the same name. 

```csharp

public interface MyApi
{
    [Get("/customer")]
    Task<List<Customer>> GetCustomers(IEnumerable<string> discountGroup);
}

...

var api = Api.For<MyApi>("http://somewhereoninternet.com")
var discountGroups = new[] { "bronze", "gold" };
api.GetCustomers(discountGroups);

// -> HTTP GET http://somewhereoninternet.com/api/customer?discountGroup=bronze&discountGroup=gold

```