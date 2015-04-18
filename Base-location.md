The `[BaseLocation]`-attribute can be used to insert an url segment common for all methods in the interface.

```csharp
[BaseLocation("/api")]
public interface ISomeApi
{
    [Get("/customer")]
    Task<List<Customer>> GetCustomers();

    [Get("/customer/{id}")]
    Task<Customer> GetCustomer(int id);
}

var api = Api.For<ISomeApi>("http://localhost:8080");

var customers = await api.GetCustomers();

// -> http://localhost:8080/api/customer

var customer = await api.GetCustomer(1);

// -> http://localhost:8080/api/customer/1
```


