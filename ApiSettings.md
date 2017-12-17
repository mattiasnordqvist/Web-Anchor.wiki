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

Settings in ApiSettings are divided into `Request` and `Response` and typically govern details of details of creating the HttpRequestMessage and parsing the HttpResonseMessage. Let's have a look at the available options.

## Request

### InsertMissingSlashBetweenBaseLocationAndVerbAttributeUrl
Defaults to `true`.
If true, forward slashes will be inserted between the url segment of a `[BaseLocation("api")]` and a `[HttpGet("customers")]` creating an url like `api/customers`. If false, forward slashes must be appended manually at the end of `"api"` or beginning of `"customers"` to get the same result, like `[BaseLocation("api")]` and `[HttpGet("/customers")]`. Otherwise the resulting url would look like `apicustomers`

### FormatFormattables
Defaults to `true`.

### TreatUrlSegmentSeparatorsInUrlSegmentSubstitutionsAsUrlSegmentSeparators
Defaults to `true`.

### ContentSerializer
Defaults to `new JsonContentSerializer(new Newtonsoft.Json.JsonSerializer())`.

### ParameterListTransformers