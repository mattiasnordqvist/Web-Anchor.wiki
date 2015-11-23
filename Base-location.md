The `[BaseLocation]`-attribute can be used to insert an url segment common for all methods in the interface.

```csharp
[BaseLocation("/api/customers")]
public interface ISomeApi
{
    [Get("")]
    Task<List<Customer>> GetCustomers();

    [Get("/customers/{id}")]
    Task<Customer> GetCustomer(int id);
}

var api = Api.For<ISomeApi>("http://localhost:8080");

var customers = await api.GetCustomers();

// -> http://localhost:8080/api/customers

var customer = await api.GetCustomer(1);

// -> http://localhost:8080/api/customers/1
```


