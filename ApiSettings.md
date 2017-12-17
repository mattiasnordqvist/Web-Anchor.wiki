# ApiSettings
There is another way to modify your api on a higher level, by passing an implementation of IApiSettings to the `Api.For`-method or by passing an action to modify the default settings. Here are two examples on how to set the default content-serializer to a serializer that transforms content to FormUrlEncoded content.

### Subclassing DefaultApiSettings
```csharp
Api.For<ITypicodeApi>("http://jsonplaceholder.typicode.com", new MySettings());

...

public class MySettings : DefaultApiSettings
{
    public MySettings()
    {
        Request.ContentSerializer = new FormUrlEncodedSerializer();
    }
}
```

### Configuring DefaultApiSettings
```csharp
var api = Api.For<ITypicodeApi>("http://jsonplaceholder.typicode.com", x => 
{
    x.Request.ContentSerializer = new FormUrlEncodedSerializer();
});
```