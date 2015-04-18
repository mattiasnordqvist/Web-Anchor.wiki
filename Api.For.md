First things first.

Let's say you want to call the `posts` method on [this web api](http://jsonplaceholder.typicode.com/).

It looks lite it returns a list of `posts`. So you need to define a class that looks like a `post`.

```csharp
public class Post
{
    public int UserId { get; set; }
    public int Id { get; set; }
    public string Title { get; set; }
    public string Body { get; set; }
}
```

You'll also need an interface describing the api you're going to call.

```csharp
public interface ITypicodeApi 
{
    [Get("posts")]
    Task<List<Post>> GetPosts();
}
```

Internet is asynchronous. That is why we return a `Task` of `List<Post>`.

Now. This interface is used by WebAnchor to generate a HTTP Request. How? 

Like this.

```csharp

// Create the api. Supply host protocol and domain to tell WebAnchor where this api is located.
var api = Api.For<ITypicodeApi>("http://jsonplaceholder.typicode.com");

// And call it
var posts = api.GetPosts().Result;

```
