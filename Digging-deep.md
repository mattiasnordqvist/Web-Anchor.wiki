WebAnchor has a few extension points where you can replace or change the default behavior. The [Parameters transformers](Parameters-transformation) and [Parameter Resolvers](Parameter-resolving) are involved in serializing parameters into route and query string for the request while [Content Serialization](Content-serialization) is involved in serializing the body of the request.

## Building the request Uri
Here is an example to walk through what steps are involved to build a request. Consider the following api:
```csharp
[BaseLocation("api/customer")]
public interface ICustomerApi
{
    [Get("/{id}")]
    Task<Customer> GetCustomer(int id);

    [Get("")]
    Task<IEnumerable<Customer>> GetCustomers([Alias("filter")]string name);

    [Delete("/{id}")]
    Task<HttpResponseMessage> DeleteCustomer(int id);
}
```
