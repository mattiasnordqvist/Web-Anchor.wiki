WebAnchor has a few extension points where you can replace or change the default behavior. The [Parameters transformers](Parameters-transformation) is involved in working out parts of the route, query string and body  for the request while [Content Serialization](Content-serialization) is involved in serializing the body of the request.

## Building the request Uri
Here is an example to walk through what steps are involved to build a request. Consider the following api and subsequent request to fetch customers:
```csharp
[BaseLocation("api/customer")]
public interface ICustomerApi
{
    [Get("/{type}")]
    Task<List<Customer>> GetCustomers(string type, [Alias("id")]List<int> customerIds);
}

var api = Api.For<ICustomerApi>("http://localhost:1234");
var customers = api.GetCustomers("preferred", new []{ 1, 2, 3 });

// -> HTTP GET http://localhost:1234/api/customer/preferred?id=1&id=2&id=3
```
What has happened under the hood is that the base-address stated when creating the api, together with route from the `[BaseLocation]` -attribute and the `[Get]`-attribute route are all concatenated into a route like  `http://localhost:1234/api/customer/{type}`. The next step is that the invocation parameters are created like 
```
{ Name = "type", Value = null }, 
{ Name = "customerIds", Value = null }
``` 
After this, the invocation parameters are passed through a list of _Parameters Transformers_. By default, there are five transformers; `ParameterOfListTransformer`, `DefaultParameterResolver`, `FormattableParameterResolver`, `ParameterListTransformerAttributeTransformer` and `ParameterTransformerAttributeTransformer`, and they are executed in order.
Let's start with the `ParameterOfListTransformer` which will split the list parameters: 
```
{ Name = "type", Value = null }, 
{ Name = "customerIds", Value = null }, 
{ Name = "customerIds", Value = null }, 
{ Name = "customerIds", Value = null }
```
Next up is the `DefaultParameterResolver` and the `FormattableParameterResolver` which will set the parameter values: 
```
{ Name = "type", Value = "preferred" }, 
{ Name = "customerIds", Value = 1 }, 
{ Name = "customerIds", Value = 2 }, 
{ Name = "customerIds", Value = 3 }
```
Last are the `ParameterListTransformerAttributeTransformer` and `ParameterTransformerAttributeTransformer` which are both working with attributes attached to the api, method or parameter. We call these _Parameter List Transformer Attributes_ and _Parameter Transformer Attributes_. In this example there is one custom attribute used for the _customerIds_ (`[Alias]`) which will be invoked by the `ParameterTransformerAttributeTransformer` and resolve the parameters like this:
```
{ Name = "type", Value = "preferred" }, 
{ Name = "id", Value = 1 }, 
{ Name = "id", Value = 2 }, 
{ Name = "id", Value = 3 }
```
The next step is to match up which parameters are to be used for route segement substitution, querystring or for the request body. In this example we have _type_ which will be used for route segment substitution and _customerIds_ which will be placed in the querystring, since no match exists in the route. We can also determine that no parameter is decorated with the `[Content]` -attribute and therefore the request body will be empty. The request is now ready to be issued!