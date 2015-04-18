WebAnchor has a few extension points where you can replace or change the default behavior. The [Parameters transformers](Parameters-transformation) and [Parameter Resolvers](Parameter-resolving) are involved in serializing parameters into route and query string for the request while [Content Serialization](Content-serialization) is involved in serializing the body of the request.

## Building the request Uri
Here is an example to walk through what steps are involved to build a request. Consider the following api and subsequent request to fetch customers:
```csharp
[BaseLocation("api/customer")]
public interface ICustomerApi
{
    [Get("/{type}")]
    Task<IEnumerable<Customer>> GetCustomers(string type, [Alias("id")]List<int> customerIds);
}

var api = Api.For<ICustomerApi>("http://localhost:1234");
var customers = api.GetCustomers("preferred", new []{ 1, 2, 3 });
```
The request that is made will look like this:  
`GET http://localhost:1234/api/customer/preferred?id=1&id=2&id=3`