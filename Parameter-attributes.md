It is possible to modify the way method parameters impacts the final HttpRequestMessage. Before we look at how you can create your own attributes, let's look how some pre-packed attributes work.

# Alias

The alias attribute can be used to change how a url parameter is named.

Let's say you need to call an url which looks like this
```
/api/customer?order-by=name
```

It happens that the dash character is not an allowed character in parameter names in C#, so the following code would not compile.

```csharp
[BaseLocation("api/customer")]
public interface ICustomerApi
{
    [Get("")]
    Task<HttpResponseMessage> GetCustomer(string order-by);
}
```

This is where the Alias Attribute comes in handy.

```csharp
[BaseLocation("api/customer")]
public interface ICustomerApi
{
    [Get("")]
    Task<HttpResponseMessage> GetCustomer([Alias("order-by")]string orderBy);
}
```