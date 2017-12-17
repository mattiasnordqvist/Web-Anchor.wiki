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

### TreatUrlSegmentSeparatorsInUrlSegmentSubstitutionsAsUrlSegmentSeparators
Defaults to `true`.
When `true` a baselocation like `[BaseLocation("api/v2")]` will create an url like `api/v2`. If false, it would become `api%2Fv2` (the slash is now Url-encoded).

### ParameterToString
Before any object is inserted into the url or used as header or query-parameter, it must be `ToString()`-ed. The default
implementation of ParameterToString will format the value like this `value is IFormattable ? ((IFormattable)value).ToString(null, CultureInfo.InvariantCulture) : value.ToString()`. This logic can basically be replaced by whatever you want.

### ContentSerializer
Defaults to `new JsonContentSerializer(new Newtonsoft.Json.JsonSerializer())`.

### ParameterListTransformers