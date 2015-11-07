# Testing the Request

Since there is a lot of transformer magic going on under the hood, there is a good reason to test that your HttpRequestMessages actually are sent as you expect them to. 

_Notice however, that by using these tools, it is not possible to test the effects of the HttpClient used to actually send the request. Like verifying that any default request headers added to the HttpClient are in the request. This is ok, since this behaviour is the behaviour of the HttpClient, not Web Anchor._

To begin with testing your api, head over to the source and check out these files https://github.com/mattiasnordqvist/Web-Anchor/tree/master/WebAnchor.Tests/TestUtils. We will be interested in the InvocationTester, TestTransformer and the WebAnchorTest. You should copy these files to your test project and use them as helping hands when writing your tests. After copying them you can of course change them as much as you like, to support your testing needs. This, however, is how I use them:

## InvocationTester
This class is not used to test anything directly. It is just a helper class.

## WebAnchorTest
This class is a class that I let my own test-classes derive from. Then, I basically call the TestTheRequest-method with my Api-interface and derived ApiSettings. Watch this:

Say I have a created a transformer that always appends a constant query string parameter

```csharp
public class AddExtraParameterTransformer : ParameterListTransformerBase
{
    public override IEnumerable<Parameter> TransformParameters(IEnumerable<Parameter> parameters, ParameterTransformContext parameterTransformContext)
    {
        var parameterList = parameters.ToList();
        parameterList.Add(new Parameter(null, 3, ParameterType.Query) { Name = "extra", Value = 3});
        return parameterList;
    }
}
```

And my settings look like this
```csharp
public class AddExtraParameterSettings : ApiSettings
{
    public AddExtraParameterSettings()
    {
        base.ParameterListTransformers.Add(new AddExtraParameterTransformer());
    }
}
```

Provided that you do have an Api looking like this

```csharp
[BaseLocation("api/customer")]
public interface ICustomerApi
{
    [Get("")]
    Task<HttpResponseMessage> GetCustomers(string filter = null);
}
```

you can test it like this
```csharp
TestTheRequest<ICustomerApi>(api => api.GetCustomers("test"), m =>
{
    Assert.AreEqual(HttpMethod.Get, m.Method);
    Assert.AreEqual("api/customer?filter=test&extra=3", m.RequestUri.ToString());
}, settings: new AddExtraParameterSettings());
```
# Testing the Response

Working on this...